# 07. Cwiczenia: testy funkcji, danych i plikow

[Powrot do lekcji](../teoria/07_testy_danych_pipeline.md)

Zestaw zawiera 10 zadan.

Pracuj w osobnym katalogu, korzystajac z pricing.py i reporting.py opisanych w lekcji. Odpowiedzia sa testy oraz wynik python -m pytest -q. Nie potrzebujesz projektu, API ani rzeczywistych danych klientow. Nie zmieniaj regul funkcji, aby dopasowac je do blednego oczekiwania.

## 1. Granice poprawnych kwot

Dopisz parametryzowane testy add_delivery dla par:

```python
cases = [
    (0, 0, 0),
    (1, 0, 1),
    (0, 1, 1),
    (99, 1, 100),
    (1_000_000, 0, 1_000_000),
]
```

Sprawdz dokladny wynik. Osobno sprawdz obie wartosci ujemne, tekst, float, None i bool w kazdym z argumentow. Wymagaj odpowiednio ValueError lub TypeError, nie dowolnego wyjatku. Funkcja ma nadal przyjmowac poprawne zero.

## 2. Raport z zerowym paid i pending

```python
import pandas as pd

orders = pd.DataFrame([
    {"order_id": 1, "status": "paid", "country": "PL", "amount_grosze": 0},
    {"order_id": 2, "status": "pending", "country": "PL", "amount_grosze": 9999},
    {"order_id": 3, "status": "paid", "country": "DE", "amount_grosze": 1000},
    {"order_id": 4, "status": "paid", "country": "PL", "amount_grosze": 1000},
]).astype({"order_id": "int64", "status": "string", "country": "string", "amount_grosze": "int64"})
```

Przygotuj fixture z tymi danymi. Napisz niezaleznie oczekiwany DataFrame dla country_report i sprawdz wartosci, kolejnosc, indeks oraz typy. Wymagania funkcji: paid w raporcie, sortowanie po przychodzie malejaco, potem po kraju rosnaco.

Przychody DE i PL sa rowne, wiec sprawdz tez rozstrzygniecie remisu. Wynik expected nie moze byc wyliczony przez country_report.

## 3. Brak sprzedazy a blad danych

Sprawdz niezaleznie: pusta typowana tabele, tabele tylko z pending/cancelled oraz kopie poprawnych danych ze statusem refunded. Dwa pierwsze przypadki daja pusty raport z poprawnym schematem. Trzeci ma wywolac ValueError z komunikatem o nieobslugiwanym statusie.

Nie zastapuj bledu statusu pustym raportem i nie wylaczaj kontroli typow, aby test przeszedl.

## 4. Niezmiennosc wejscia

Sprawdz, ze country_report nie zmienia danych wejsciowych przy poprawnym wykonaniu oraz po zgloszeniu bledu nieznanego statusu. Porownaj tabele przed i po wywolaniu razem z typami i indeksami.

Przygotuj dane tak, aby kazdy test otrzymywal niezalezna tabele. Przed mutacja potrzebna do sprawdzenia blednego statusu utworz osobna kopie.

## 5. Zapis i odczyt w tmp_path

Zapisz wynik country_report do Parquet w tmp_path, a nastepnie go odczytaj. Sprawdz zgodnosc wartosci i kolejnosci z zapisanym raportem oraz fizyczne typy obu kolumn liczbowych: int64.

Powtorz probe dla pustego raportu. Ma miec zero wierszy i te same kolumny oraz typy liczbowe, a nie brak pliku. Nie mockuj zapisu ani odczytu: w tym tescie maja rzeczywiscie wspolpracowac z formatem Parquet. Nie zapisuj do katalogow z innych cwiczen.

## 6. Pelna lista dozwolonych statusow

Przygotuj parametryzowane testy country_report na jednowierszowej tabeli z krajem PL i kwota 0. Sprawdz osobno statusy paid, pending i cancelled oraz refunded, pusty tekst, None i PAID.

Paid ma dac jeden wiersz raportu z jednym zamowieniem i zerowym przychodem. Pending i cancelled daja pusty raport z poprawnym schematem. Pozostale wartosci maja zglaszac ValueError o nieobslugiwanym statusie. Nie uznawaj kazdego statusu innego niz cancelled za paid.

## 7. Rowne liczby, rozne typy

Przygotuj poprawny, recznie zapisany expected dla raportu z zadania 2. Utworz jego osobna kopie, w ktorej revenue_grosze ma typ float64, ale te same wartosci liczbowe.

Napisz test pokazujacy, ze porownanie z kontrola typow odrzuca taka kopie przez AssertionError. Test ma przejsc wlasnie dlatego, ze przewiduje odrzucenie blednej tabeli; nie zostawiaj celowo czerwonego testu w zestawie.

Sprawdz tez, ze prawdziwy country_report przechodzi porownanie z poprawnym expected. Nie zmieniaj funkcji ani nie wylaczaj kontroli typow.

## 8. Powtarzalnosc i niezaleznosc wynikow

Wywolaj country_report dwa razy na tym samym wejsciu i sprawdz identyczne wartosci, typy, indeksy i kolejnosc.

Nastepnie zmien kwote tylko w pierwszym zwroconym raporcie i wywolaj funkcje ponownie. Nowy wynik ma zgadzac sie z niezaleznym expected, a nie ze zmodyfikowanym raportem. Sprawdz tez brak zmian w wejsciowych orders.

Nie tworz oczekiwania przez skopiowanie wyniku, ktory przed chwila celowo zmieniono.

## 9. Zgodnosc Pandas i Polars nie zastapi expected

```python
import pandas as pd

comparison_orders = pd.DataFrame([
    {"order_id": 11, "status": "paid", "country": "PL", "amount_grosze": 0},
    {"order_id": 12, "status": "paid", "country": "DE", "amount_grosze": 500},
    {"order_id": 13, "status": "paid", "country": "CZ", "amount_grosze": 0},
    {"order_id": 14, "status": "pending", "country": "PL", "amount_grosze": 9000},
]).astype({"order_id": "int64", "status": "string", "country": "string", "amount_grosze": "int64"})
```

Przetestuj country_report i krotki odpowiednik raportu w Polars o tych samych regulach. Zapisz oczekiwane wiersze recznie. Kazdy wynik porownaj osobno z tym oczekiwaniem, a potem porownaj oba wyniki ze soba.

Raport musi zawierac takze kraje majace jedynie zerowe paid. Sprawdz nazwy kolumn i kolejnosc wierszy. Rozna szerokosc typu licznika w bibliotekach nie musi byc bledem; wartosci groszy pozostaja calkowite.

Test nie moze przejsc tylko dlatego, ze obie implementacje zgubily te same zerowe grupy.

## 10. Pusty Parquet, brak pliku i zero bajtow

W tmp_path przygotuj poprawny Parquet pustego raportu oraz osobny plik zero_bytes.parquet o rozmiarze zero bajtow. Trzecia sciezka ma wskazywac plik, ktory nie istnieje.

Napisz trzy oddzielne testy odczytu. Poprawny pusty raport daje DataFrame bez wierszy z kolumnami country, orders_count i revenue_grosze oraz poprawnymi typami. Brak pliku ma wywolac FileNotFoundError, a plik zero bajtow blad formatu Parquet.

Uzywaj rzeczywistego odczytu z silnikiem pyarrow. Nie zamieniaj zadnego bledu na pusta tabele i nie mockuj operacji na pliku.

