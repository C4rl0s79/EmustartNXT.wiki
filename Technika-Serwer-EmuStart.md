<!-- wiki: z repozytorium EmustartNXT (scripts/publish_wiki.py) — zmiany wprowadzaj w repozytorium: openwiki/architektura/serwer-emustart.md -->

# EmuStart Server

Serwer gier to **osobny program** od klienta EmuStart: `emustart/server_main.py`, zbudowany jako
`EmuStartServer.exe`. Udostępnia urządzeniom bibliotekę gier, grafiki, konta, emulatory, BIOS-y,
synchronizację zapisów i archiwum GOG przez API `/v1/…` (zob. [API /v1](Technika-API-v1)).

## Tryby uruchomienia

Docstring `emustart/server_main.py`:

| Polecenie | Działanie |
|---|---|
| `EmuStartServer.exe` / `--panel` | okno panelu serwera (stan, konfiguracja, urządzenia, konta, aktualizacja); uruchamia serwer, jeśli nie odpowiada |
| `EmuStartServer.exe --service` | serwer bez okna (zadanie Harmonogramu „EmuStart Server”) |
| `EmuStartServer.exe --install` | autostart z Windows, zapora, skrót w menu Start (jako administrator) |
| `EmuStartServer.exe --login-link` | link logowania urządzenia do schowka (komputer bez aparatu) |

- Panel i `--login-link` działają na koncie użytkownika i logują do
  `%LOCALAPPDATA%\EmuStart Server\logs\panel.log` (`boot.user_logs()`); panel łączy się z serwerem
  przez `127.0.0.1` (`srvadmin.ping`), a gdy ten nie odpowiada — próbuje go uruchomić.
- `--service`/`--install` logują do `logs\emustart.log` obok programu.
- `--login-link` prosi działający serwer o kod (`POST /admin/login_code` na `127.0.0.1` z nagłówkiem
  `X-EmuStart: 1`) i kopiuje link (jednorazowy, ważny 10 minut) do schowka.

### `--install` (wymaga administratora, tylko wersja zbudowana)

`remote.install_autostart` (`emustart/emustart/remote.py`):

1. `icacls` na folderze programu: pełny dostęp tylko SYSTEM i Administratorzy, zwykli użytkownicy —
   odczyt (żeby nikt nie podmienił DLL wykonywanej przez serwer na koncie SYSTEM);
2. `schtasks`: zadanie „EmuStart Server” przy starcie systemu, konto SYSTEM, `--service`; potem
   PowerShell zdejmuje limit czasu zadania i ustawia 3 ponowienia co minutę po awarii;
3. skrót „EmuStart Server” do panelu w menu Start dla wszystkich użytkowników;
4. reguły zapory `EmuStart Server` (port zwykły) i `EmuStart Server (szyfrowany)` (port + 1).

## Katalog danych `server\`

Serwer trzyma wszystko poza grami w podkatalogu `server` obok programu (`paths.SERVER`,
`emustart/emustart/paths.py`): `config.json`, `library.sqlite`, `media\` (grafiki), konta, certyfikat.
Skopiowanie katalogu programu przenosi serwer. Przy pierwszym starcie `--service` przenosi tam
`config.json` i folder `data` z wersji 0.x (`use_server_layout(migrate=True)`).

## Start serwera (`_server_mode`)

Kolejno (`emustart/server_main.py`):

1. `srvapi.ServerApi()`, wspólny klucz serwera (`remote.ensure_token`, działa tylko na tym komputerze);
2. folder profili (`remote.init_nas`) — zapisy klientów przez serwer;
3. gdy ustawiono `gog_depots_dir` — indeks archiwum GOG w tle (`gogarchive.refresh`) i reguły zapisów
   gier GOG (`saverules.update_async`, raz na tydzień);
4. harmonogramy w tle: kopie kont raz dziennie (`acctbackup`), nowe wersje emulatorów raz dziennie
   (`emustore.scheduler`), programy do pobrania ze strony serwera (`clientdist.scheduler`), pamięć procesu
   w logu (`memwatch.start` — pierwszy wpis po 10 min, potem co godzinę; także przed i po indeksie GOG) i serie
   gier z IGDB (`igdbseries.scheduler` — 15 min po starcie, potem raz na dobę; zob.
   [Serie gier](Technika-Serie-gier));
5. import kluczy źródeł grafik z `server\art_keys.json` (plik jest potem usuwany);
6. HTTP na `0.0.0.0:<server_port>` (domyślnie **8740**, `remote.DEFAULT_PORT`); po restarcie z panelu
   (`--restarted`) czeka do 30 s na zwolnienie portu;
7. port szyfrowany (`_start_tls`) i — jeśli włączony — port publiczny oraz tunel.

## Porty i reguły dostępu

| Port | Domyślnie | Ustawienie | Kto | Co |
|---|---|---|---|---|
| zwykły (HTTP) | 8740 | `server_port` | ten komputer, LAN, Tailscale | panel/UI/`/api` i `/admin` tylko z `127.0.0.1`; `/v1` tylko z `127.0.0.1` |
| szyfrowany (HTTPS) | zwykły + 1 | `server_tls_port` | ten komputer, LAN, Tailscale | `/v1` dla urządzeń, grafiki |
| publiczny (HTTPS) | 8742 | `server_public_port`, włącza `server_public` | internet (UPnP) | tylko `/v1/`, `/media/`, `/assets/` z tokenem urządzenia + strona serwera |

Reguły w `emustart/emustart/server.py`:

- `_near`: port zwykły i szyfrowany przyjmują tylko adresy prywatne, loopback, link-local i Tailscale
  (`100.64.0.0/10`); zapytanie z internetu dostaje 403 i ostrzeżenie w logu (raz na godzinę na port).
- `_v1_ok`: `/v1` tylko przez TLS, albo z loopbacku bez nagłówka `CF-Connecting-IP` (od 0.43).
- `_local_ui`: interfejs, `/api` i `/admin` tylko z loopbacku, z `Host: 127.0.0.1:<port>` lub
  `localhost:<port>` (ochrona przed DNS rebinding), nigdy z portu publicznego ani tunelu; dodatkowo
  `POST` wymaga `X-EmuStart: 1`.
- `refuse`: przed odmową doczytuje treść zapytania (do 1 MB), żeby Windows nie zrywał połączenia RST.

### Certyfikat (`emustart/emustart/tls.py`)

Serwer tworzy własny certyfikat (EC P-256, 20 lat) w katalogu serwera. Klienci nie sprawdzają go
w urzędzie certyfikacji, tylko porównują odcisk SHA-256 z odciskiem z kodu QR / logowania
(„przypięcie”). Klucz prywatny `tls-key.pem` jest zaszyfrowany losowym hasłem, a hasło chronione DPAPI
komputera (`tls-key.pass`) — kopia folderu na innym komputerze jest bezużyteczna. Przeniesienie
serwera: panel → „Przygotuj przeniesienie” (plik `przeniesienie.emustart`). Bez biblioteki
`cryptography` port szyfrowany się nie otwiera.

### Dostęp z internetu (`emustart/emustart/public.py`)

Włączany w panelu („Dostęp z internetu”). Serwer prosi router przez UPnP o przekierowanie portu
publicznego i odnawia je co 20 minut, wykrywa CGNAT, podaje klientom adres zewnętrzny jako rodzaj
`public`. Bez tokenu urządzenia działają tylko `/v1/enroll/request`, `/v1/enroll/poll`,
`/v1/auth/challenge`, `/v1/auth/token`. 20 błędnych kluczy w 10 minut z jednego adresu → blokada
na 30 minut; najwyżej 32 połączenia naraz z jednego adresu.

## Panel serwera i strona serwera

- `/admin/…` — API panelu (`emustart/emustart/srvadmin.py`), wyłącznie z tego komputera.
- Strona serwera (`emustart/emustart/webportal.py`, pliki `web/portal/`) — logowanie Google na
  zaproszenie, kod logowania, programy do pobrania; dostępna także z portu publicznego.
- W panelu (`emustart/web/server.html`, `server.js`): archiwum GOG z listą „Bez archiwum” (gry GOG Managera bez
  rekordu w archiwum), postęp serii z IGDB na karcie grafik, wgrywanie paczek motywów trybu TV Lumena
  (`emustart/emustart/themes.py` — [Motywy trybu TV](Technika-Motywy-TV)).

## Archiwum GOG i pamięć

Archiwum depotów GOG (`gog_depots_dir`) indeksuje `emustart/emustart/gogarchive.py`; zbiór chunków buildu
trzyma w zwięzłej postaci (`ChunkSet` — posortowane tablice skrótów i rozmiarów zamiast słowników), bo przy
milionach chunków słowniki zajmowały gigabajty. Przepływ instalacji w kliencie opisuje
[Gry GOG z archiwum serwera](Technika-Gry-GOG).

## Powiązane

- [Gry GOG z archiwum serwera](Technika-Gry-GOG), [Serie gier](Technika-Serie-gier),
  [Motywy trybu TV](Technika-Motywy-TV)
- [Konfiguracja, porty, ścieżki i logi](Technika-Konfiguracja-porty-ścieżki-i-logi)
- [Rozwiązywanie problemów](Technika-Rozwiązywanie-problemów)
- Dokumentacja użytkownika: `emustart/docs/wiki/EmuStart-Server.md`,
  `emustart/docs/wiki/Serwer-dla-Androida.md`


## Pliki źródłowe

- [`emustart/emustart/gogarchive.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/gogarchive.py)
- [`emustart/emustart/igdbseries.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/igdbseries.py)
- [`emustart/emustart/memwatch.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/memwatch.py)
- [`emustart/emustart/paths.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/paths.py)
- [`emustart/emustart/public.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/public.py)
- [`emustart/emustart/remote.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/remote.py)
- [`emustart/emustart/server.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/server.py)
- [`emustart/emustart/tls.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/tls.py)
- [`emustart/server_main.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/server_main.py)

---
_Strona wygenerowana przez OpenWiki z kodu repozytorium; fragmenty oznaczone „TODO: do weryfikacji” nie zostały jeszcze sprawdzone._
