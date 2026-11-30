# 03. Cwiczenia: Parquet i schemat

[Powrot do lekcji](../teoria/03_parquet_i_schemat.md)

Zestaw zawiera 10 zadan.

Odpowiedzia jest kod Python oraz wyniki jego dzialania. Nie buduj pakietu ani pipeline'u. Zadania korzystaja ze wspolnej tabeli ponizej; rozwiazuj je na jej osobnych kopiach i nie zmieniaj wejscia.

```python
import pandas as pd

orders = pd.DataFrame({
    "order_id": pd.Series(["007", "008", "009"], dtype="string"),
    "amount_grosze": pd.Series([10000, 0, 5000], dtype="int64"),
    "country": pd.Series(["PL", None, "DE"], dtype="string"),
    "ordered_at_utc": pd.to_datetime([
        "2024-08-01T10:00:00Z",
        "2024-08-02T11:00:00Z",
        "2024-08-03T12:00:00Z",
    ], utc=True),
})
```

Wszystkie pliki zapisuj w osobnym katalogu parquet_tasks wzgledem katalogu roboczego. Nie uzywaj nazw plikow z innych cwiczen. Ponowny zapis pod ta sama sciezka moze nadpisac wynik poprzedniego uruchomienia.

## 1. Zapis i odczyt

Zapisz orders jako orders.parquet z kompresja Snappy i bez indeksu Pandas. Odczytaj plik jako DataFrame. Sprawdz kodem wartosci ID, kwot, obecnosci brakow oraz czasu razem ze strefa. Indeks techniczny nie moze stac sie dodatkowa kolumna.

## 2. Tylko potrzebne dane

Odczytaj z pliku z zadania 1 tylko order_id i amount_grosze. Nastepnie wykonaj odczyt tych samych kolumn tylko dla kwot co najmniej 5000 groszy. Wypisz nazwy kolumn, liste wybranych ID i sume wybranych kwot.

## 3. Jawny schemat

Zapisz ta sama tabele do orders_typed.parquet przez tabele Arrow. Okresl jawnie nazwy, kolejnosc i typy:

- order_id: tekst, bez brakow.
- amount_grosze: int64, bez brakow.
- country: tekst, brak dozwolony.
- ordered_at_utc: timestamp z mikrosekundami i UTC, bez brakow.

Nie eksportuj indeksu. Sprawdz dokladny zestaw i kolejnosc kolumn przed konwersja. Po zapisie odczytaj schemat pliku i porownaj go z wymaganym.

## 4. Pusta tabela

Z orders przygotuj tabele bez wierszy. Zapisz ja jako empty_orders.parquet z tym samym jawnym schematem co w zadaniu 3. Odczytaj plik i sprawdz liczbe rekordow oraz zgodnosc schematu. Nie dodawaj fikcyjnego rekordu ani jednego wiersza wypelnionego brakami.

## 5. Bledne wejscie a reguly biznesowe

Przygotuj osobne kopie orders:

- z kwota 10000.5 w pierwszym wierszu;
- z brakiem order_id w pierwszym wierszu;
- bez kolumny amount_grosze;
- z dodatkowa kolumna debug;
- z kwota -1 w pierwszym wierszu.

Wymagaj dokladnie kolumn i schematu z zadania 3, bez niebezpiecznej konwersji. Dodatkowo kwota nie moze byc ujemna. Pokaz kodem, ze kazda z tych kopii zostaje odrzucona przed zapisem wadliwego pliku. Kwoty nie zaokraglaj ani nie zmieniaj na zero, a dodatkowej kolumny nie usuwaj po cichu.

Na koniec sprawdz, ze oryginalne orders nadal mozna zapisac: zawiera przeciez poprawne zero kwoty i dozwolony brak kraju. Wypisz wynik kontroli kazdej proby.

## 6. Kompresja bez zmiany wartosci

Zapisz orders do compression_none.parquet bez kompresji oraz compression_snappy.parquet z kompresja Snappy. Uzyj w obu plikach schematu z zadania 3, bez indeksu Pandas.

Odczytaj oba pliki i sprawdz zgodnosc wartosci oraz fizycznych schematow. Wypisz rozmiar kazdego pliku w bajtach. Nie zakladaj, ze przy trzech rekordach plik skompresowany musi byc mniejszy; nie uzalezniaj od tego poprawnosci rozwiazania.

## 7. Czytnik odrzucajacy niezgodny schemat

Przygotuj trzy osobne pliki:

- schema_ok.parquet ze schematem z zadania 3;
- schema_float.parquet z amount_grosze fizycznie zapisanym jako liczba zmiennoprzecinkowa;
- schema_missing.parquet bez kolumny country.

Wszystkie wartosci kwot w drugim pliku moga byc calkowite, ale jego typ ma pozostac zmiennoprzecinkowy. Dwa wadliwe pliki sa celowymi probkami do testowania czytnika.

Napisz funkcje odczytu, ktora najpierw sprawdzi rzeczywisty schemat i dopiero przy zgodnosci zwroci DataFrame. Ma przyjac pierwszy plik, a odrzucic pozostale z ValueError. Nie narzucaj schematu podczas odczytu, aby ukryc roznice typow lub brak pola. Pomijaj tylko dodatkowe metadane pochodzenia tabeli, nie typy ani dopuszczalnosc brakow.

## 8. Maly raport z wlasnym schematem

Na orders przygotuj raport country, orders_count, revenue_grosze dla wszystkich rekordow. Tylko na potrzeby raportu brak kraju zastap UNKNOWN. Posortuj po przychodzie malejaco, potem po kraju rosnaco.

Zapisz country_report.parquet z jawnym schematem: country jako string, obie kolumny liczbowe jako int64; wszystkie trzy pola bez brakow. Odczytaj raport, sprawdz kolejnosc, wartosci i rzeczywisty schemat. Suma raportu musi zgadzac sie z suma kwot wejsciowych, a UNKNOWN z przychodem zero nie moze zniknac.

## 9. Nadpisanie pliku a polaczenie partii

Przygotuj first_batch jako pierwsze dwa wiersze orders i second_batch jako ostatni wiersz.

Zapisz first_batch do replace_demo.parquet, a nastepnie zapisz second_batch pod ta sama sciezka. Odczytaj wynik i sprawdz, ze zawiera tylko druga partie.

Nastepnie polacz obie oryginalne partie w pamieci i zapisz je do combined_orders.parquet. Wynik ma zawierac wszystkie rekordy w kolejnosci pierwsza partia, potem druga, bez kolumny indeksu i z zachowaniem schematu z zadania 3. Nie probuj dopisywac bajtow do istniejacego pliku Parquet.

## 10. Precyzja czasu w schemacie

```python
precise = orders.iloc[[0]].copy()
precise["ordered_at_utc"] = pd.to_datetime(
    ["2024-08-01T10:00:00.123456Z"], utc=True,
)

too_precise = orders.iloc[[0]].copy()
too_precise["ordered_at_utc"] = pd.to_datetime(
    ["2024-08-01T10:00:00.123456001Z"], utc=True,
)
```

Docelowy schemat jest taki jak w zadaniu 3: czas UTC z precyzja mikrosekund.

Zapisz precise do microsecond_orders.parquet i potwierdz po odczycie, ze ulamek sekundy zostal zachowany. Osobno sprobuj bezpiecznie przygotowac do tego samego schematu too_precise. Ta proba ma zostac odrzucona przed zapisem, bo zgubilaby czesc czasu.

Nie obcinaj ani nie zaokraglaj czasu. Po nieudanej probie sprawdz, ze poprawny microsecond_orders.parquet nadal ma te same dane i bajty.
