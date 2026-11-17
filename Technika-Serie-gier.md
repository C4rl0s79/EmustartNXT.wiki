<!-- wiki: z repozytorium EmustartNXT (scripts/publish_wiki.py) — zmiany wprowadzaj w repozytorium: openwiki/przeplywy/serie-gier.md -->

# Serie gier (IGDB)

Na listach Lumena gry jednej serii stoją razem, pod nazwą serii, w kolejności wydania. Przynależności do serii nie
da się wyczytać z samego tytułu, więc źródłem jest **IGDB** — zapytania robi **serwer EmuStart** swoimi kluczami
(te same co do grafik), a wynik jest jeden dla wszystkich klientów. Bez wyniku IGDB seria powstaje z tytułu,
a ręczne poprawki gracza mają pierwszeństwo.

## Serwer (`emustart/emustart/igdbseries.py`)

- **Dopasowanie** przeniesione z PyLinks Web: warianty nazwy, próg podobieństwa `SERIES_MATCH_MIN = 0.80` (błędna
  seria gorsza niż jej brak), bez modów i forków; dla edycji (GOTY, Director's Cut) gra bazowa z `version_parent`;
  remake / remaster / port dostaje do układania datę oryginału (`order_ts`).
- **Seria = kolekcja, grupa = franczyza:** nazwą serii jest najwęższa kolekcja IGDB z co najmniej dwiema grami,
  a franczyza to grupa nad seriami (`_result`: `name` = kolekcja, `group` = franczyza). Franczyza jako seria łączyła
  niezależne serie (np. „Dungeons & Dragons” — Baldur's Gate, Eye of the Beholder). Gra z samą franczyzą: puste
  `name` — Lumen bierze serię z tytułu.
- **Baza:** `<dane serwera>/series.sqlite`, klucz `system|tytuł` (system EmuStart albo `pc`).
- **Harmonogram:** wątek w tle sprawdza gry serwera (katalog GOG, potem biblioteka emulatorów) 15 minut po
  starcie i raz na dobę; limit IGDB 4 zapytania/s, zapis po każdej porcji; „nie znaleziono” — ponownie po 30 dniach
  (`RECHECK`).
- **API:** `GET /v1/series` — wszystkie znane serie z polem `progress`; `GET /v1/series/progress` — sam postęp;
  `POST /v1/series` — tytuły spoza serwera (gry Steam, skróty) na początek kolejki ([API /v1](Technika-API-v1)).
  Postęp widać też na karcie grafik w panelu serwera. Bez kluczy IGDB na serwerze serie powstają z tytułów.

## Lumen

**Pobieranie** (`lumen/src/main/series.ts`, `SeriesService`): metoda silnika `series_sync` dosyła tytuły, których
serwer nie zna, i odbiera wynik; zapis w pliku (działa bez serwera). Odświeżanie co 6 godzin, a co 3 minuty, gdy
serwer jeszcze sprawdza tytuły tego Lumena. Wynik trafia do okien **osobnym kanałem** — pełna mapa raz, potem
tylko zmiany — a nie w migawce biblioteki (każda zmiana wysyłała ponad 40 tys. gier do okna i Decka). Postęp:
pasek pod „EmuStart” i Ustawienia → Konta i sklepy → EmuStart → „Serie z IGDB” (z powodem braku serii).

**Rozpoznawanie i układanie** (`lumen/src/shared/series.ts`, czyste funkcje):

- seria **nie miesza platform**: klucz zawiera zakres (`seriesScope` — `steam`, `gog`, skrót albo `es:<system>`);
  mieszanie platform to ręczne grupy;
- klucz bez przedrostków marki („Sid Meier's”, „Tom Clancy's”…), znaków ™®©, z „&” = „and”, a tytuł bez dopisków
  wydania (Gold / Enhanced / Definitive / GOTY Edition, Remastered, HD…);
- seria stoi na liście **pod własną nazwą** (`arrangeSeries`), nie w miejscu pierwszej gry;
  `arrangeSeries` zapamiętuje dla zwróconej listy klucze, pod którymi postawił bloki serii
  (`placedSeriesKeys(lista)`; lista nie z `arrangeSeries` — `undefined`); skok po literach w trybie TV bierze z nich
  literę gry w bloku, więc nie zatrzymuje się w środku serii ([Lumen — tryb TV](Technika-Lumen-tryb-TV));
- kolejność (`orderSeries`): miejsce ustawione przez gracza, potem data oryginału z IGDB dla każdej gry, która ją
  ma, gry bez niej — między znane po numerze części (arabskim lub rzymskim), dalej data wydania i tytuł.

**Poprawki gracza** (`prefs.series`, `SeriesPref`): inna nazwa serii, „nie należy do serii”, miejsce w serii,
grupa. Okno „Seria” (`lumen/src/renderer/src/modals/SeriesEditor.tsx`, z Opcji gry): grupa → seria → gry tej
platformy, które gracz ma (jedna pozycja na grę, z rokiem oryginału i źródłem), wybór serii i grupy z listy
z wyszukiwaniem, „Utwórz serię” na miejscu, przesuwanie gry „Wcześniej / Później”.

## Testy

`emustart/tests/test_igdb_series.py`, `emustart/tests/test_series_sync.py`, `lumen/tests/series.test.ts`,
`lumen/tests/seriesSync.test.ts`.


## Pliki źródłowe

- [`emustart/emustart/igdbseries.py`](https://github.com/C4rl0s79/EmustartNXT/blob/main/emustart/emustart/igdbseries.py)
- [`lumen/src/main/series.ts`](https://github.com/C4rl0s79/EmustartNXT/blob/main/lumen/src/main/series.ts)
- [`lumen/src/shared/series.ts`](https://github.com/C4rl0s79/EmustartNXT/blob/main/lumen/src/shared/series.ts)

---
_Strona wygenerowana przez OpenWiki z kodu repozytorium; fragmenty oznaczone „TODO: do weryfikacji” nie zostały jeszcze sprawdzone._
