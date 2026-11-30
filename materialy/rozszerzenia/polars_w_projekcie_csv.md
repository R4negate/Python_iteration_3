# Uzupelnienie projektu CSV: raport Polars

[Zadanie projektowe](zadanie_polars_w_projekcie_csv.md)

Ten warsztat zachowuje kod raportu Polars i porownania eksportu dla kontynuacji projektu w dalszych lekcjach. Samodzielna lekcja Polars jest [osobnym materialem](../../teoria/04_polars_pipeline.md).

## Punkt wyjscia i cel

Pracujemy nadal w projekcie `commerce_pipeline`, w Pythonie 3.12 lub nowszym.
Analizujemy fikcyjne zamowienia sklepu zapisane w lokalnych plikach.
Polars to biblioteka do pracy z tabelami, podobnie jak poznane juz Pandas.
W Polars opiszemy obliczenia wyrazeniami, a nastepnie wykonamy caly plan raportu.
Instalacja nowej biblioteki wymaga dostepu do repozytorium pakietow.

Wymagane sa podstawy z lekcji 01-03 oraz projekt CSV z koncowej czesci Pandas, przygotowany wedlug uzupelnien [dat](daty_w_projekcie_csv.md) i [eksportu Parquet](parquet_w_projekcie_csv.md). Samodzielne lekcje 02 i 03 nie wymagaja budowania tego projektu.

Stan projektu przed ta lekcja obejmuje:
- odczyt tekstowych CSV i rozumienie Series oraz DataFrame w Pandas;
- normalizacja kwot do groszy, statusow i identyfikatorow;
- laczenie zamowien z klientami oraz odrzucanie osieroconych zamowien;
- jawna walidacja dat, przeliczenie do UTC i eksport Parquet ze schematem.

Przed zajeciami wykonaj w katalogu projektu `python main.py`.
To nadal podstawowa komenda pipeline'u: przygotowuje dane i eksport z uzupelnienia projektu CSV.
Sprawdz obecnosc `data/out/clean_orders.parquet`.
W tej lekcji uzywamy eksportu BEZ filtra okresu.
Ma zawierac 7 poprawnych zamowien, w tym 5 paid o wartosci 41050 groszy.
Osiem odrzutow pozostaje w osobnym CSV.
Surowe `data/raw/orders.csv` oraz `data/raw/customers.csv` pozostaja niezmienione.

Biezacy katalog terminala to katalog projektu, zawierajacy `main.py`.
W nim jest drugi katalog `commerce_pipeline/`: to pakiet z modulami.
Importy maja postac `from commerce_pipeline.storage import read_clean`.
Plik `commerce_pipeline/__init__.py` z lekcji 01 identyfikuje zwykly pakiet.
Sciezka nowego modulu wzgledem katalogu projektu to
`commerce_pipeline/polars_report.py`, nie `commerce_pipeline/commerce_pipeline/polars_report.py`.

**Cel:** odczytac kanoniczny Parquet, policzyc ten sam raport paid w Polars
i porownac wynik z funkcja Pandas `build_country_report`.
Odczyt surowych danych, oczyszczanie i eksport pozostaja w modulach projektu CSV oraz jego uzupelnien.
Pandas bedzie wersja odniesienia, z ktora porownamy wynik Polars.

## 1. Nowa zaleznosc i kontrola srodowiska

W aktywnym srodowisku projektu wykonaj:

```powershell
python --version
python -m pip install "polars>=1,<2"
python -c "import polars as pl; print(pl.__version__)"
```

`python -m pip` uruchamia instalator tego samego interpretera co program.
`>=1,<2` dopuszcza wydania glownej wersji 1, bez automatycznego przejscia do 2.
Alias `pl` jest umownym, krotszym imieniem modulu `polars`.
Pandas i PyArrow z uzupelnienia projektu CSV nadal sa potrzebne do porownania i Parquet.

Jesli import nie dziala, sprawdz interpreter terminala i interpreter IDE.
Samo zainstalowanie pakietu w innym srodowisku nie rozwiazuje problemu.
Zapisz zaleznosc obok dotychczasowych zaleznosci projektu.

## 2. Series i DataFrame od zera

W katalogu projektu uruchom `python`. Fragmenty z sekcji 2-5 wykonuj po kolei
w tej samej konsoli: kolejne kroki korzystaja z tabeli `sample`.
Sa to male eksperymenty; pliki projektu utworzymy dopiero w sekcjach 6-7.

```python
import polars as pl

amounts = pl.Series("amount_cents", [12050, 8000, 0])
print(amounts.name)
print(amounts.dtype)
print(amounts.sum())
```

Series to nazwana, jednowymiarowa kolumna danych.
Pierwszy argument to nazwa, drugi to wartosci.
Dla tych liczb otrzymamy nazwe `amount_cents`, typ `Int64` i sume `20050`.
`Int64` oznacza liczbe calkowita zapisywana na 64 bitach.
Nie dzielimy kwot przez 100 na potrzeby obliczen.

Utworz teraz mala tabele z tych samych danych biznesowych:

```python
import polars as pl

sample = pl.DataFrame(
    {
        "country": ["PL", "DE", "UNKNOWN"],
        "status": ["paid", "paid", "paid"],
        "amount_cents": [12050, 8000, 0],
    }
)
print(sample.shape)
print(sample.schema)
print(sample["amount_cents"])
```

Slownik mapuje nazwy kolumn na listy o tej samej dlugosci.
DataFrame to tabela z wieloma kolumnami.
`shape` zwraca pare: liczba wierszy, liczba kolumn; tutaj `(3, 3)`.
`schema` pokazuje nazwy i typy, m.in. tekstowy `String` i calkowity `Int64`.
Nawiasy z nazwa jednej kolumny zwracaja Series, nie cala tabele.
To rozroznienie jest podobne do Pandas, ale metod nie przenosimy mechanicznie.

## 3. Wyrazenie to przepis, nie gotowa kolumna

Kontynuuj konsole z tabela `sample` z sekcji 2.

```python
import polars as pl

expression = pl.col("amount_cents")
print(type(expression).__name__)
print(sample.select(expression))
print(sample.select(expression.sum().alias("total_cents")))
```

`pl.col("amount_cents")` buduje obiekt Expr: opis operacji na nazwanej kolumnie.
Nie odczytuje samodzielnie pliku ani nie zawiera wartosci kolumny.
`select` daje wyrazeniu kontekst tabeli i wybiera wynikowe kolumny.
Pierwszy select zwraca tabele trzech kwot.
Drugi zwraca jeden wiersz z `total_cents = 20050`.
`sum()` opisuje sumowanie, a `alias()` nadaje nazwe wynikowi.

Wyrazenia skladamy z malych operacji.
Nie trzeba pisac petli po wierszach ani funkcji Python dla kazdej kwoty.
Nowe wyrazenie nie zmienia poprzedniego obiektu tabeli.

```python
import polars as pl

paid = sample.filter(pl.col("status") == "paid")
positive_paid = paid.filter(pl.col("amount_cents") > 0)
print(sample.height, paid.height, positive_paid.height)
```

`filter` zachowuje wiersze, dla ktorych warunek jest prawdziwy.
Operator `==` porownuje, a `>` sprawdza wieksza wartosc.
`height` to liczba wierszy; wynik to `3 3 2`.
Obie metody zwracaja nowe ramki; `sample` nadal ma trzy wiersze.

Drugi filtr sluzy tylko pokazaniu skladni.
NIE dodajemy go do raportu: zamowienie paid o wartosci zero nadal jest paid.
Usuniecie zera zgubiloby kraj UNKNOWN oraz zmienilo licznik zamowien.
Status wybieramy jawnie jako paid, nie jako "wszystko poza cancelled".
Pojawienie sie nowego statusu nie moze automatycznie rozszerzac przychodu.

## 4. Grupowanie i agregacje

Nadal pracujemy na tabeli `sample` w tej samej konsoli.

```python
import polars as pl

sample_report = (
    sample
    .filter(pl.col("status") == "paid")
    .group_by("country")
    .agg(
        pl.len().cast(pl.Int64).alias("paid_orders_count"),
        pl.col("amount_cents").sum().cast(pl.Int64).alias("paid_revenue_cents"),
    )
    .sort(
        ["paid_revenue_cents", "country"],
        descending=[True, False],
    )
)
print(sample_report.to_dicts())
```

Nawiasy pozwalaja zapisac jeden lancuch w wielu liniach.
`group_by("country")` dzieli wiersze na grupy o tym samym kraju.
`agg` wyznacza agregaty osobno w kazdej grupie.
`pl.len()` liczy wiersze, a nie tylko niepuste kwoty.
`cast(pl.Int64)` ustala docelowy typ licznika.
Alias daje wynikowi nazwe zgodna z kontraktem raportu.
Suma kwot pozostaje w groszach. Wszystkie kwoty sa w PLN; nie przeliczamy walut.

`sort` przyjmuje dwie kolumny i odpowiadajace im kierunki.
`True` oznacza malejaco dla przychodu, `False` rosnaco dla kraju.
Kolejnosc grup przed sortowaniem nie stanowi gwarancji biznesowej.
Drugi klucz rozstrzyga remis przychodow w sposob powtarzalny.
`to_dicts()` tworzy liste slownikow Python; przyda sie do porownania wynikow.

Oczekiwane wiersze malejaco wedlug przychodu:
- PL: 1 zamowienie, 12050 groszy;
- DE: 1 zamowienie, 8000 groszy;
- UNKNOWN: 1 zamowienie, 0 groszy.

Nie sa to jeszcze liczby dla pelnego zbioru.
To tylko trzywierszowy przyklad, ktory mozna policzyc recznie.

## 5. Eager i lazy: kiedy nastepuje wykonanie?

W tej samej konsoli odczytaj plik utworzony przez `python main.py`:

```python
from pathlib import Path

import polars as pl

path = Path("data/out/clean_orders.parquet")
eager = pl.read_parquet(path)
lazy = pl.scan_parquet(path)
print(type(eager).__name__)
print(type(lazy).__name__)
print(lazy.collect_schema())
```

Eager oznacza wykonanie operacji od razu.
`read_parquet` odczytuje tabele i zwraca DataFrame.
Lazy oznacza budowanie planu; `scan_parquet` zwraca LazyFrame.
Plan opisuje zrodlo i kolejne operacje, ale nie jest jeszcze tabela wynikowa.
Mozemy go rozbudowac, zanim poprosimy Polars o obliczenie wyniku.
`collect_schema()` rozwiazuje schemat, moze wiec wymagac dostepu do metadanych pliku.
Nie jest dowodem, ze odczytano juz wszystkie wiersze.

Kontynuuj z obiektem `lazy` utworzonym powyzej:

```python
import polars as pl

query = lazy.filter(pl.col("status") == "paid").select("country", "amount_cents")
print(query.explain())
result = query.collect()
print(result.shape)
```

`explain()` pokazuje plan zapytania, a nie raport biznesowy.
`collect()` uruchamia plan i tworzy wynikowa tabele DataFrame w pamieci.
Dla calego zestawu wynik ma rozmiar `(5, 2)`.
Dokladny tekst planu zalezy od wersji biblioteki.
Szukaj skanowania Parquet, potrzebnych kolumn i filtra paid.

Silnik moze przesunac wybor kolumn i filtr blizej odczytu.
To ogranicza niepotrzebna prace, ale nie jest obietnica stalego zuzycia RAM.
Grupowanie, sortowanie i koncowy wynik tez potrzebuja pamieci.
Polars nie jest zawsze szybszy od Pandas.
Dla siedmiu wierszy koszt uruchomienia moze dominowac nad obliczeniami.
Najpierw sprawdzamy poprawnosc, dopiero potem mierzymy konkretny przypadek.

## 6. Docelowy modul raportu

Utworz plik `commerce_pipeline/polars_report.py`.
Wklej do niego caly ponizszy kod. Funkcja przyjmuje sciezke kanonicznego
clean Parquet i zwraca plan raportu. Moment wykonania wybierze jej wywolujacy.

Kanoniczny oznacza tu eksport utworzony przez `write_outputs` z uzupelnienia projektu CSV:
ma ustalony schemat i przeszedl walidacje danych oraz raportu przed zapisem.
Kwoty sa nieujemne, a `build_country_report` sprawdza sume paid i licznik
wzgledem `INT64_MAX`, czyli `2**63 - 1`. Sume kontrolna liczy na liczbach
calkowitych Pythona, zanim wykona agregacje w typie int64.
Skoro suma wszystkich nieujemnych kwot paid miesci sie w int64, miesci sie
w nim rowniez suma kazdego kraju. Ta sama zasada dotyczy licznikow.
Dlatego zrodlem tej funkcji jest zatwierdzony eksport z uzupelnienia projektu CSV, a nie dowolny Parquet.

```python
from pathlib import Path

import polars as pl


def country_report_lazy(input_path: Path) -> pl.LazyFrame:
    return (
        pl.scan_parquet(input_path)
        .filter(pl.col("status") == "paid")
        .group_by("country")
        .agg(
            pl.len().cast(pl.Int64).alias("paid_orders_count"),
            pl.col("amount_cents").sum().cast(pl.Int64).alias("paid_revenue_cents"),
        )
        .sort(
            ["paid_revenue_cents", "country"],
            descending=[True, False],
        )
    )
```

Adnotacja `Path` opisuje oczekiwany argument, a `-> pl.LazyFrame` wynik.
Sama adnotacja nie sprawdza istnienia pliku.
Blad sciezki lub schematu moze ujawnic sie podczas rozwiazywania planu lub collect.
Nie przechwytujemy go przez zwrocenie pustego raportu.
Brak pliku nie oznacza zera zamowien.

To kompletna zawartosc nowego modulu. Nadal korzystamy z funkcji Pandas
`build_country_report` i schematu z uzupelnienia projektu CSV do kontroli wyniku.

## 7. Uruchamialny punkt kontrolny i porownanie z Pandas

`main.py` pozostaje podstawowym punktem wejscia pipeline'u i nie wymaga zmian.
Utworz obok niego `compare_reports.py` z calym ponizszym kodem.
To dodatkowe narzedzie kontrolne: czyta gotowy eksport i porownuje oba raporty,
nie zastepuje uruchomienia pipeline'u.

```python
from pathlib import Path

import polars as pl

from commerce_pipeline.polars_report import country_report_lazy
from commerce_pipeline.storage import read_clean
from commerce_pipeline.transformations import build_country_report


def compare_reports() -> None:
    path = Path("data/out/clean_orders.parquet")
    clean = read_clean(path)
    expected = build_country_report(clean).to_dict(orient="records")
    query = country_report_lazy(path)
    print(query.explain())
    result = query.collect()
    expected_columns = ["country", "paid_orders_count", "paid_revenue_cents"]
    expected_schema = {
        "country": pl.String,
        "paid_orders_count": pl.Int64,
        "paid_revenue_cents": pl.Int64,
    }
    if result.columns != expected_columns or dict(result.schema) != expected_schema:
        raise ValueError(f"Niepoprawny schemat raportu: {result.schema}")
    actual = result.to_dicts()
    if actual != expected:
        raise ValueError(f"Rozne raporty: {actual!r} != {expected!r}")
    print(actual)
    print(
        f"clean={len(clean)} paid={result['paid_orders_count'].sum()} "
        f"revenue_cents={result['paid_revenue_cents'].sum()}"
    )
    print("Raporty zgodne")


def main() -> None:
    compare_reports()


if __name__ == "__main__":
    main()
```

`read_clean` to funkcja z uzupelnienia projektu CSV, nie nowa funkcja Polars.
`orient="records"` daje w Pandas liste slownikow, taka jak `to_dicts()` w Polars.
Porownujemy wartosci i kolejnosc, a nie dekoracyjny wydruk tabel.
Najpierw sprawdzamy nazwy, kolejnosc kolumn i typy w `result.schema`.
`dict(result.schema)` zamienia opis schematu na slownik nazwa -> typ.
Obie kolumny liczbowe musza miec typ `pl.Int64`, a kraj typ `pl.String`.
Robimy to przed `to_dicts()`, bo po konwersji do obiektow Pythona porownanie
moze uznac `29000.0` i `29000` za rowne, mimo roznych typow kolumn.
`!=` wykrywa roznice; `raise ValueError` przerywa bledny przebieg.
`!r` we f-stringu pokazuje reprezentacje obiektu przydatna do diagnostyki.
`main` tego narzedzia tylko wywoluje funkcje; logika pozostaje w `compare_reports`.
Warunek `__name__` chroni przed wykonaniem przy samym imporcie.

Po utworzeniu plikow wykonaj w terminalu `python -X utf8 compare_reports.py`.
Opcja `-X utf8` wlacza UTF-8, aby Windows obsluzyl takze znaki w wydruku planu.
Po planie zapytania oczekuj listy trzech slownikow oraz podsumowania:

```text
[{'country': 'DE', 'paid_orders_count': 3, 'paid_revenue_cents': 29000}, {'country': 'PL', 'paid_orders_count': 1, 'paid_revenue_cents': 12050}, {'country': 'UNKNOWN', 'paid_orders_count': 1, 'paid_revenue_cents': 0}]
clean=7 paid=5 revenue_cents=41050
Raporty zgodne
```

Suma licznikow wynosi 5, suma przychodow 41050.
Jesli widzisz 20050, sprawdz, czy plik nie pochodzi z eksportu tylko sierpnia UTC.
Zamowienia 1009 i 1010 sa poprawne, lecz ich dzien UTC wypada poza sierpniem.

### Jak przeczytac plan raportu

`query.explain()` z narzedzia kontrolnego pokazuje juz caly raport,
z grupowaniem i sortowaniem. Ponizej przykladowy wydruk z pominietym
jednym krokiem posrednim, zaznaczonym jako `...`. Szczegoly zapisu moga
roznic sie miedzy wersjami biblioteki:

```text
SORT BY [descending: [true, false]] [col("paid_revenue_cents"), col("country")]
  AGGREGATE[maintain_order: false]
    [len().cast(Int64).alias("paid_orders_count"), col("amount_cents").sum().alias("paid_revenue_cents")] BY [col("country")]
    FROM
    ...
      Parquet SCAN [data/out/clean_orders.parquet]
      PROJECT 3/9 COLUMNS
      SELECTION: col("status") == "paid"
      ESTIMATED ROWS: 7
```

Czytaj plan od bloku zrodla `Parquet SCAN` ku operacjom nad nim:

1. `Parquet SCAN` wskazuje plik wejsciowy.
2. `PROJECT 3/9 COLUMNS` oznacza wybor trzech z dziewieciu kolumn clean:
   `status`, `country` i `amount_cents`. Reszta nie jest potrzebna do raportu.
3. `SELECTION` oznacza filtr paid zastosowany przy skanowaniu.
   Polars moze polaczyc filtr z odczytem zamiast tworzyc osobna tabele posrednia.
4. `BY [col("country")]` i `AGGREGATE` tworza grupy krajow, licza zamowienia
   i sumuja ich kwoty. Tu wiele zamowien DE daje jeden wiersz raportu.
5. `SORT BY` ustawia kraje wedlug przychodu malejaco, a przy remisie
   wedlug nazwy kraju rosnaco. W `descending: [true, false]` pierwszy
   kierunek dotyczy przychodu, drugi kraju.

Wciecia pokazuja, ktora operacja korzysta z wyniku poprzedniej.
`maintain_order: false` oznacza, ze grupowanie nie zachowuje kolejnosci
pojawiania sie grup; ostateczna kolejnosc ustala nasze `sort`.
`ESTIMATED ROWS: 7` to szacowana liczba wierszy zrodla, nie wynik filtra paid.
Po filtrze sa tylko dwa pola potrzebne do agregacji: kraj i kwota.
Wybor kolumn i filtr sa czescia skanowania; nie trzeba odczytywac nazw klientow
ani identyfikatorow zamowien tylko po to, aby policzyc przychod kraju.
Samo wypisanie planu nie wykonuje agregacji. Wynik powstaje przy `collect()`.

## 8. Pusty wynik, diagnostyka i granice

### Pusty kanoniczny plik

Otworz konsole przez `python` w katalogu projektu i wykonaj caly fragment.
Sprawdzimy te sama funkcje `country_report_lazy`, ktora liczy pelny raport.
`pyarrow.parquet` z uzupelnienia projektu CSV pozwoli zapisac pusta kopie tabeli
z zachowaniem wszystkich dziewieciu pol, ich typow i zakazu null.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import polars as pl
import pyarrow.parquet as pq

from commerce_pipeline.polars_report import country_report_lazy
from commerce_pipeline.storage import read_clean

source = Path("data/out/clean_orders.parquet")
read_clean(source)
table = pq.read_table(source)
with TemporaryDirectory() as directory:
    empty_path = Path(directory) / "empty_clean.parquet"
    pq.write_table(table.slice(0, 0), empty_path)
    assert read_clean(empty_path).empty
    query = country_report_lazy(empty_path)
    planned_schema = query.collect_schema()
    result = query.collect()
    assert result.shape == (0, 3)
    assert result.columns == ["country", "paid_orders_count", "paid_revenue_cents"]
    assert dict(result.schema) == {
        "country": pl.String,
        "paid_orders_count": pl.Int64,
        "paid_revenue_cents": pl.Int64,
    }
    assert result.schema == planned_schema
    print(result.shape)
    print("Pusty kanoniczny Parquet OK")
```

`slice(0, 0)` wybiera zero wierszy od pozycji 0, zachowujac schemat Arrow.
`TemporaryDirectory` tworzy osobny katalog i usuwa go po wyjsciu z bloku `with`.
Glowny eksport pozostaje bez zmian. Pusty plik nadal ma prawidlowy naglowek
Parquet i schemat; nie jest plikiem o rozmiarze zero bajtow.
Oczekiwany wydruk to `(0, 3)` oraz `Pusty kanoniczny Parquet OK`.
Raport ma zero wierszy, nie jeden sztuczny wiersz z zerem.

`collect_schema()` ustala typy i nazwy bez wykonania agregacji.
`collect()` oblicza wynik; tutaj wywolujemy je tylko raz.
Zachowany `result` pozwala sprawdzic rozmiar, typy i wartosci bez ponownego
wykonywania planu. Ponowne `collect()` mogloby ponownie wykonac obliczenia.

### Pozostale proby

W zadaniu przygotujesz rowniez osobny eksport bez paid oraz eksport z remisem
przychodow. Uzyj kopii clean i znanego `write_outputs`, aby zachowac walidacje
przed zapisem. Dla braku paid wybierz istniejace wiersze pending/cancelled.
Dla remisu wybierz po jednym paid z DE i PL i na kopii ustaw obu kwote 100
groszy. Oczekuj DE przed PL, po jednym zamowieniu i po 100 groszy.
Surowe pliki oraz glowny eksport pozostaw niezmienione.

### Diagnostyka

Przy szukaniu bledow sprawdzaj po kolei:
- `FileNotFoundError`: katalog roboczy i sciezke do eksportu z uzupelnienia projektu CSV;
- blad kolumny: `collect_schema()`, nazwe `amount_cents`, nie surowe `amount`;
- za duzy licznik: czy filtr paid jest przed agregacja;
- brak UNKNOWN: czy ktos dopisal filtr kwoty dodatniej;
- rozna kolejnosc: oba klucze sortowania oraz ich kierunki;
- inne sumy: czy Pandas i Polars czytaja TEN SAM eksport i okres.

Limit pojedynczej kwoty z lekcji 01 nie jest limitem sumy wielu zamowien.
Bezpieczenstwo sumy zapewnia kontrola zakresu calego raportu przed publikacja
kanonicznego pliku w 04. Sama funkcja Polars nie powtarza tej walidacji.
`cast(pl.Int64)` ustala typ wyniku, ale nie naprawia przepelnienia, ktore
nastapilo wczesniej. Zmiana zrodla na dowolny plik wymagalaby osobnej kontroli
danych i zakresu sum przed obliczeniem raportu, nie konwersji kwot do float.

## 9. Zastosowanie w projekcie

Wykonaj [zadanie projektowe](zadanie_polars_w_projekcie_csv.md).
Pozostaw Pandas jako wersje referencyjna i Polars jako alternatywny czytnik raportowy.
Do kolejnej lekcji potrzebny jest dzialajacy eksport z uzupelnienia projektu CSV i zgodny raport z lekcji 04.

## Dokumentacja zrodlowa

- [Polars: dane i struktury](https://docs.pola.rs/user-guide/concepts/data-types-and-structures/)
- [Polars: wyrazenia i konteksty](https://docs.pola.rs/user-guide/concepts/expressions-and-contexts/)
- [Polars: scan_parquet](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_parquet.html)
- [Polars: plan zapytania](https://docs.pola.rs/user-guide/lazy/query-plan/)
