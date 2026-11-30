# Uzupelnienie projektu CSV: zadanie z dat

[Warsztat projektowy](daty_w_projekcie_csv.md)

## Kontekst i przygotowanie

Fikcyjny sklep potrzebuje raportu wedlug dni UTC. Dostawca przekazuje teksty ISO
z roznymi offsetami. Brak offsetu oznacza odrzucenie rekordu.
Rozbuduj projekt po lekcjach 01 i 02.
Wymagany jest Python 3.12+, pandas i dzialajace laczenie zamowien z klientami.
Do demonstracji nazwanych stref na Windows zainstaluj `python -m pip install tzdata`.
Nie zmieniaj `data/raw/orders.csv` ani `data/raw/customers.csv`.
Wszystkie kwoty sa w PLN; techniczne `amount_cents` oznacza liczbe groszy.

## Wymagania

1. Utworz `commerce_pipeline/dates.py` wewnatrz pakietu z `__init__.py`.
2. Zaimplementuj `parse_utc(value: str) -> datetime`. Wymagaj niepustego tekstu,
   poprawnej daty ISO oraz jawnego offsetu. Wynik ma byc aware w UTC.
   Brak offsetu ma miec osobny, czytelny komunikat. Niepoprawny zapis i konwersja
   poza zakres lat Pythona takze maja zglaszac `ValueError`.
3. Zaimplementuj `add_utc_dates(clean) -> (clean, rejected)`. Nie zmieniaj wejscia.
   Zachowaj oryginalny `ordered_at`, dodaj `ordered_at_utc` o typie `datetime64[us, UTC]`.
   W `schemas.py` dodaj ten typ i `CLEAN_COLUMNS` z dziewiecioma kolumnami z lekcji.
   Migawke `_raw_record` zachowaj do kontroli dat, a usun dopiero z koncowego clean.
4. Niepoprawne daty kieruj do odrzutow. Zachowaj wszystkie oryginalne pola CSV,
   `record_number` i niepusty `rejection_reason`. Nie zapisuj znormalizowanej kwoty jako surowego `amount`.
5. Zaimplementuj `select_period(clean, start=None, end=None)` z granicami typu `date`.
   Oba wskazane dni maja nalezec do okresu UTC. Brak granicy oznacza brak ograniczenia.
6. Obsluz odwrocony zakres jako blad i `end=date.max` bez przepelnienia kalendarza.
   Nie wybieraj daty wedlug tekstu przed litera `T` ani wedlug lokalnego zegara.
7. Zaktualizuj `commerce_pipeline/pipeline.py`: sprawdzaj daty po laczeniu klientow i przed raportem.
   Zlacz odrzuty z normalizacji, laczenia i dat bez utraty rekordow.
8. Pokaz raport calosci oraz raport sierpnia 2024 UTC. Nie zaliczaj wierszy poza okresem do odrzutow.
   `main.py` ma tylko importowac `run_lesson` i wywolywac ja przez `main()` oraz straznik uruchomienia.
9. W kodzie prob pokaz wyniki `replace(tzinfo=...)` i `astimezone(...)` dla
   `2024-08-01T10:00:00+02:00`: odpowiednio 10:00 i 08:00 z offsetem UTC.
   Dla `2024-10-27T02:30:00+02:00` i `2024-10-27T02:30:00+01:00`
   sprawdz asercja, ze wyniki w UTC dzieli jedna godzina.

## Sprawdzenie na dostawie szkoleniowej

Uruchom `python main.py` z katalogu projektu.
Oczekiwane liczniki calosci: raw 15, clean 7, rejected 8, paid 5, revenue 41050 groszy.
Raport calosci: DE 3/29000, PL 1/12050, UNKNOWN 1/0; kolejnosc wedlug przychodu malejaco.
Sierpien UTC: selected 5, out_of_period 2, paid 3, revenue 20050 groszy; rejected nadal 8.
`1009` i `1010` sa poprawne, ale poza sierpniem UTC. `1011` ma byc odrzucone.
Odrzucenia `1013` musza zawierac oba rekordy, nie tylko jeden identyfikator.
Numer rekordu nie jest numerem linii ani nowym indeksem po filtrowaniu.

## Proby brzegowe

Wykonuj je na osobnych obiektach w pamieci, nie przez zmiany oryginalnych CSV.
W lekcji, w sekcji 8, znajdziesz kompletne bloki z importami i odbudowa `enriched`.
Probe wszystkich dat naive przygotuj na kopii `raw` przed normalizacja i laczeniem,
aby migawki surowych pol odpowiadaly sprawdzanym danym.
Dla oczekiwanego bledu uzyj `try/except` z `else` zglaszajacym `AssertionError`,
albo poznanego wczesniej `pytest.raises`.

| Proba | Wymagane zachowanie |
|---|---|
| Z i dodatni/ujemny offset | konwersja jednej chwili do UTC |
| pusta data lub bledny dzien miesiaca | odrzut, bez domyslnej daty |
| data naive | odrzut z osobnym komunikatem braku offsetu |
| lokalne jesienne 02:30 bez offsetu | odrzut, bez zgadywania fold |
| start=end | caly jeden dzien UTC |
| czas dokladnie na poczatku | wybrany |
| czas dokladnie na poczatku nastepnego dnia po end | niewybrany |
| tylko start, tylko end, zadna granica | odpowiednio jednostronny lub pelny wybor |
| odwrocony zakres | `ValueError`; brak wyjatku powoduje blad testu |
| granica jako tekst, datetime lub liczba | `ValueError`, zarowno dla start, jak i end |
| end=date.max | bez OverflowError |
| konwersja daty poza zakres lat Pythona | `ValueError`, np. 0001-01-01T00:00:00+14:00 |
| pusta tabela i wszystkie daty bledne | stabilne kolumny i typ UTC |
| wejscie przed i po funkcji | identyczne dane zrodlowe |

## Material do oddania

Odpowiedz stanowi kod `dates.py`, aktualnych `schemas.py`, `pipeline.py` i `main.py`,
kod prob lub testow oraz wyniki uruchomienia `python main.py` i tych kontroli.
Wyniki maja obejmowac oba raporty, liczniki oraz przejscie prob brzegowych.
