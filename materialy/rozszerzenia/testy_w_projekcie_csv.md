# Uzupelnienie projektu CSV: testy

Ten warsztat zachowuje dotychczasowy kod projektu. Aktualna, samodzielna lekcja znajduje sie [tutaj](../../teoria/07_testy_danych_pipeline.md).

[Zadanie do wykonania](zadanie_testy_w_projekcie_csv.md)

Pracujemy na projekcie po lekcji 06. Testy z poprzedniej iteracji nadal sa potrzebne. Teraz sprawdzamy dodatkowo tabele: wartosci w kolumnach, typy, powiazania z klientami, sumy pieniedzy i wynik po ponownym odczytaniu Parquet.

## 1. Dlaczego samo uruchomienie nie wystarczy?

Pipeline moze zapisac plik i zakonczyc sie bez bledu, mimo ze polaczenie z klientami powielilo zamowienia. Moze tez policzyc poprawna sume, ale zgubic zerowe paid. Oba bledy moga pozostac niewidoczne w ogolnym komunikacie „zapisano dane”.

Test jest wykonywalnym wymaganiem. Jezeli poprawne paid o kwocie zero ma pozostac w danych, przygotowujemy taki rekord i sprawdzamy jego obecnosc. Oczekiwania zapisujemy niezaleznie od testowanej funkcji; nie wyliczamy expected przez ponowne wywolanie tej samej funkcji.

Nie piszemy testow po to, aby wyjscie bylo zawsze zielone. Pisząc nowe wymaganie, najpierw mozna zobaczyc test, ktory nie przechodzi. Po poprawie funkcji ten sam test powinien przejsc.

## 2. Co sprawdzamy i na jakim poziomie?

| Poziom | Co uruchamiamy naprawde | Przyklad |
| --- | --- | --- |
| Jednostkowy | Funkcje na malej tabeli lub pojedynczej wartosci. | Zamiana tekstu kwoty na grosze. |
| Integracyjny | Kilka warstw albo prawdziwy format pliku. | Zapis Parquet i odczyt jego schematu. |
| Pipeline'u | Nasze etapy i prawdziwe lokalne CSV. | Wczytanie, odrzucenia, raport i zapis do tmp_path. |
| CLI | Nowy proces Pythona z argumentami. | Brak wymaganego argumentu daje kod 2. |

Test calego pipeline'u sprawdza tutaj wspolprace naszych etapow na lokalnych CSV. Nie sprawdza uslug zewnetrznych ani uruchomienia na serwerze.

## 3. Reguly i przypadki brzegowe

Zanim dopiszemy test, ustalamy oczekiwane zachowanie.

| Przypadek | Oczekiwanie |
| --- | --- |
| Paid o kwocie 0 | Pozostaje w clean i zwieksza paid_orders_count. |
| Nieznany status refunded | Odrzucenie, nie automatyczna zamiana na pending. |
| Kwota NaN, nieskonczona, ujemna lub 1.001 | Odrzucenie bez zaokraglania. |
| Dwa wystapienia ID zamowienia | Oba trafiaja do odrzucen. |
| Dwa wystapienia ID klienta w wymiarze | Blad calej dostawy; nie wybieramy pierwszego klienta. |
| Zamowienie nieznanego klienta | Odrzucenie z zachowaniem record_number. |
| Pusty kraj istniejacego klienta | UNKNOWN. |
| Data bez strefy | Odrzucenie przez warstwe dat projektu CSV. |
| Brak rekordow paid | Pusty raport o poprawnym schemacie. |
| Wszystkie rekordy odrzucone | Pusty clean ze stabilnymi typami, komplet odrzucen. |
| Poprawne zamowienie poza okresem | Poza raportem, ale nie w odrzuceniach. |

Testy musza pilnowac takze tego, co jest dozwolone. Sprawdzanie samych bledow moze ukryc funkcje, ktora odrzuca wszystkie rekordy.

## 4. Przygotowanie testow

W katalogu projektu, obok main.py, utworz katalog tests. Pliki zaczynajace sie od test_ beda wyszukiwane przez pytest. Nie umieszczamy ich w pakiecie z kodem produkcyjnym i nie importujemy ich z main.py.

W terminalu aktywnego srodowiska:

```powershell
python -m pip install "pytest>=8,<10"
python -m pytest --version
```

Nie podmieniamy bibliotek testowanym kodem. Pandas, Polars, PyArrow i Pydantic maja byc zainstalowane po poprzednich lekcjach; ich brak powinien byc widoczny, a nie ukryty przez skip.

Pierwszy plik to tests/test_amounts.py. Ponizszy blok jest jego pelna zawartoscia:

```python
import pytest

from commerce_pipeline.transformations import parse_amount_cents


@pytest.mark.parametrize(
    ("text", "expected"),
    [
        ("120,50", 12050),
        ("80.00", 8000),
        ("0", 0),
        (" 1.20 ", 120),
        ("1.000", 100),
        ("0.29", 29),
    ],
)
def test_amount_is_converted_to_exact_cents(text, expected):
    assert parse_amount_cents(text) == expected


@pytest.mark.parametrize(
    "text",
    ["", "bad", "NaN", "Infinity", "-1", "1.001"],
)
def test_invalid_amount_is_rejected(text):
    with pytest.raises(ValueError):
        parse_amount_cents(text)
```

parametrize uruchamia te sama funkcje osobno dla kazdego zestawu danych. Pierwszy test sprawdza dopuszczone zapisy. Drugi wymaga ValueError. Jesli funkcja zwroci 0 zamiast zglosic blad, test nie przejdzie.

1.000 to dokladnie 1, a nie kwota wymagajaca zaokraglenia. 1.001 ma ulamek grosza i jest niepoprawne. Ten podzial wynika z wartosci kwoty, nie tylko z liczby znakow po separatorze.

Uruchom:

```powershell
python -m pytest tests/test_amounts.py -q
```

Oczekujemy 12 przejsc. Sprawdzamy dokladnosc wynikow dla tych przypadkow. Zapis 0.29 pomaga wykryc bledna konwersje int(float(text) * 100), ktora moze obciac kwote do 28 groszy. Sam test wyniku nie dowodzi, jakich typow funkcja uzywa wewnatrz.

## 5. Fixture: przygotowanie tych samych danych do kilku testow

Utworz tests/conftest.py:

```python
from pathlib import Path

import pytest

from commerce_pipeline.ingestion import read_customers, read_orders


@pytest.fixture
def raw_dir() -> Path:
    return Path(__file__).resolve().parents[1] / "data" / "raw"


@pytest.fixture
def raw_orders(raw_dir):
    return read_orders(raw_dir / "orders.csv")


@pytest.fixture
def raw_customers(raw_dir):
    return read_customers(raw_dir / "customers.csv")
```

conftest.py jest plikiem rozpoznawanym przez pytest. Test otrzymuje fixture przez nazwe parametru, bez importowania jej funkcji. raw_orders zalezy od raw_dir: pytest najpierw przygotuje sciezke, potem wczyta tabele.

parents[1] przechodzi z tests/conftest.py do glownego katalogu projektu. Nie zalezymy od katalogu, z ktorego IDE uruchomilo testy.

Domyslny zakres fixture to pojedynczy test. Wczytujemy nowy DataFrame dla kolejnego testu, wiec zmiana w jednym nie zanieczyszcza pozostalych. Nie przyspieszamy malego cwiczenia przez wspoldzielenie mutowalnej tabeli w calym procesie.

## 6. Porownywanie DataFrame: dlaczego nie zwykle ==?

Dla dwoch tabel zapis actual == expected daje tabele porownan, nie jeden bool. Potrzebujemy sprawdzenia calej struktury.

Samodzielny przyklad do uruchomienia w konsoli projektu:

```python
import pandas as pd
from pandas.testing import assert_frame_equal

actual = pd.DataFrame({
    "country": pd.Series(["PL"], dtype="string"),
    "paid_orders_count": pd.Series([1], dtype="int64"),
    "paid_revenue_cents": pd.Series([12050], dtype="int64"),
})
expected = actual.copy()
assert_frame_equal(actual, expected)
```

assert_frame_equal sprawdza wartosci, osie, kolejnosc i domyslnie typy. Sukces niczego nie wypisuje. Zmien w expected liczbe groszy, a komunikat wskaze roznice.

Nie sortujemy kazdej tabeli automatycznie przed testem. Jesli wymaganie nakazuje sortowanie raportu, jego kolejnosc tez musi byc sprawdzona. Gdy kolejnosc nie jest czescia umowy, mozna jawnie posortowac obie strony i wyzerowac indeks przez reset_index(drop=True).

### Mala regula biznesowa przed testem calosci

Utworz tests/test_country_report.py. Ten test sprawdza tylko obliczenia, bez plikow i konfiguracji.

```python
import pandas as pd
from pandas.testing import assert_frame_equal

from commerce_pipeline.transformations import build_country_report


def test_zero_paid_counts_but_pending_does_not():
    orders = pd.DataFrame([
        {"order_id": "1", "status": "paid", "country": "PL", "amount_cents": 0},
        {"order_id": "2", "status": "pending", "country": "PL", "amount_cents": 999},
    ])
    expected = pd.DataFrame({
        "country": pd.Series(["PL"], dtype="string"),
        "paid_orders_count": pd.Series([1], dtype="int64"),
        "paid_revenue_cents": pd.Series([0], dtype="int64"),
    })

    actual = build_country_report(orders)

    assert_frame_equal(actual, expected)
```

Mamy jedno paid o kwocie zero oraz jedno pending z dodatnia kwota. Oczekujemy jednego oplaconego zamowienia i zerowego przychodu. Gdy funkcja usunie zero, zniknie wiersz raportu. Gdy doliczy pending, wzrosna licznik i suma. Jeden maly przypadek pilnuje dwoch konkretnych regul.

expected jest zapisane niezaleznie od testowanej funkcji. Nie kopiujemy tutaj actual, bo wtedy test porownywalby wynik z nim samym.

Uruchom python -m pytest tests/test_country_report.py -q. Oczekujemy jednego przejscia.

## 7. Test calego przeplywu na naszych CSV

Utworz tests/test_course_pipeline.py:

```python
import pandas as pd
from pandas.testing import assert_frame_equal

from commerce_pipeline.config import PipelineConfig
from commerce_pipeline.pipeline import run_pipeline


def test_pipeline_produces_expected_report(raw_dir, tmp_path):
    config = PipelineConfig(
        orders_path=raw_dir / "orders.csv",
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
    )

    result = run_pipeline(config)

    assert result["raw_count"] == 15
    assert result["clean_count"] == 7
    assert result["rejected_count"] == 8
    assert result["selected_count"] == 7
    assert result["out_of_period_count"] == 0
    assert result["paid_count"] == 5
    assert result["paid_revenue_cents"] == 41050

    report = pd.read_parquet(config.output_dir / "country_report.parquet")
    expected = pd.DataFrame({
        "country": ["DE", "PL", "UNKNOWN"],
        "paid_orders_count": [3, 1, 1],
        "paid_revenue_cents": [29000, 12050, 0],
    })
    assert_frame_equal(report, expected, check_dtype=False)

    rejected = pd.read_csv(
        config.output_dir / "rejected_orders.csv",
        sep=";",
        dtype="string",
        keep_default_na=False,
    )
    assert len(rejected) == 8
    assert rejected["record_number"].is_unique
```

tmp_path jest fixture pytest tworzaca osobny katalog tymczasowy dla testu. Nie zapisujemy do codziennego data/out i nie usuwamy recznie wynikow innych uruchomien.

Test wykonuje prawdziwy odczyt, transformacje i zapis. Nie potrzebuje mockow, bo lokalne male pliki sa kontrolowane. Mockowanie read_orders na tym poziomie usuneloby z testu wlasnie wspolprace, ktora chcemy sprawdzic.

check_dtype=False wylacza sprawdzanie typow WSZYSTKICH kolumn, nie tylko stringow. Uzywamy go tu ze wzgledu na roznice reprezentacji tekstu, ale samo takie porownanie przepusciloby tez np. float zamiast int. Dlatego fizyczne typy obu plikow sprawdzamy osobno w nastepnym tescie. Dla dwoch tabel tworzonych w ten sam sposob pozostawiamy domyslne sprawdzanie typow.

## 8. Typy pliku to osobne wymaganie

Dopisz do tego samego pliku test:

```python
import pyarrow as pa
import pyarrow.parquet as pq


def test_clean_parquet_has_required_types(raw_dir, tmp_path):
    config = PipelineConfig(
        orders_path=raw_dir / "orders.csv",
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
    )
    run_pipeline(config)

    schema = pq.read_schema(config.output_dir / "clean_orders.parquet")

    assert schema.field("amount_cents").type == pa.int64()
    assert schema.field("ordered_at_utc").type == pa.timestamp("us", tz="UTC")
    assert schema.field("order_id").type == pa.string()

    report_schema = pq.read_schema(config.output_dir / "country_report.parquet")
    assert report_schema.field("country").type == pa.string()
    assert report_schema.field("paid_orders_count").type == pa.int64()
    assert report_schema.field("paid_revenue_cents").type == pa.int64()
```

Importy przenosimy na gore pliku. pq.read_schema odczytuje opis kolumn. Porownanie do pa.int64 sprawdza typ calkowity, a nie tylko to, czy przykladowe liczby wygladaja jak calkowite.

Powyzej sprawdzilismy niepuste pliki. Teraz dopisz do tests/test_course_pipeline.py osobny przypadek pustej dostawy. Plik ma prawidlowy naglowek, ale nie ma rekordow.

```python
def test_empty_delivery_keeps_output_schemas(raw_dir, tmp_path):
    orders_path = tmp_path / "orders.csv"
    orders_path.write_text(
        "order_id;customer_id;status;amount;ordered_at\n",
        encoding="utf-8",
    )
    config = PipelineConfig(
        orders_path=orders_path,
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
    )

    result = run_pipeline(config)

    assert result["raw_count"] == 0
    assert result["clean_count"] == 0
    assert result["rejected_count"] == 0
    for name in ("clean_orders.parquet", "country_report.parquet"):
        assert len(pd.read_parquet(config.output_dir / name)) == 0
    clean_schema = pq.read_schema(config.output_dir / "clean_orders.parquet")
    report_schema = pq.read_schema(config.output_dir / "country_report.parquet")
    assert clean_schema.field("amount_cents").type == pa.int64()
    assert clean_schema.field("ordered_at_utc").type == pa.timestamp("us", tz="UTC")
    assert report_schema.field("country").type == pa.string()
    assert report_schema.field("paid_orders_count").type == pa.int64()
    assert report_schema.field("paid_revenue_cents").type == pa.int64()
    rejected = pd.read_csv(config.output_dir / "rejected_orders.csv", sep=";")
    assert len(rejected) == 0
    assert "rejection_reason" in rejected.columns
```

Importy pd, pa i pq znajduja sie juz na gorze tego pliku. write_text przygotowuje osobne wejscie w tmp_path, nie zmienia dostarczonych CSV. Sprawdzamy jednoczesnie pusta zawartosc i zachowanie typow. Arrow moze odczytac typ takze z pustej, jawnie typowanej kolumny Pandas; nasz schemat ustala dodatkowo dokladny kontrakt eksportu.

## 9. Okres raportu i zerowe paid

Dopisz:

```python
from datetime import date


def test_august_is_selected_using_utc_dates(raw_dir, tmp_path):
    config = PipelineConfig(
        orders_path=raw_dir / "orders.csv",
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
        start=date(2024, 8, 1),
        end=date(2024, 8, 31),
    )

    result = run_pipeline(config)
    clean = pd.read_parquet(config.output_dir / "clean_orders.parquet")

    assert result["clean_count"] == 7
    assert result["selected_count"] == 5
    assert result["out_of_period_count"] == 2
    assert result["rejected_count"] == 8
    assert result["paid_count"] == 3
    assert result["paid_revenue_cents"] == 20050
    assert "1009" not in set(clean["order_id"])
    assert "1010" not in set(clean["order_id"])
    zero_paid = clean.loc[clean["order_id"].eq("1004")]
    assert len(zero_paid) == 1
    assert zero_paid.iloc[0]["amount_cents"] == 0
```

Zamowienie 1009 ma w UTC czas 1 wrzesnia o 01:30, a 1010 ma 31 lipca o 22:30. Oba wypadaja poza sierpien, mimo sierpniowej daty w oryginalnym zapisie. Test wykrywa filtrowanie po dacie zrodlowej zamiast po UTC.

Nie oczekujemy 10 odrzucen. Te dwa poprawne rekordy powiekszaja out_of_period_count, nie rejected_count. Wszystkie 15 rekordow nadal potrafimy rozliczyc.

## 10. Pandas i Polars maja dac to samo

Dopisz:

```python
from commerce_pipeline.polars_report import country_report_lazy


def test_polars_report_matches_pandas_report(raw_dir, tmp_path):
    config = PipelineConfig(
        orders_path=raw_dir / "orders.csv",
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
    )
    run_pipeline(config)

    pandas_report = pd.read_parquet(
        config.output_dir / "country_report.parquet",
    )
    polars_report = country_report_lazy(
        config.output_dir / "clean_orders.parquet",
    ).collect().to_pandas()

    assert_frame_equal(
        polars_report,
        pandas_report,
        check_dtype=False,
    )
```

To test zgodnosci implementacji tej samej reguly. Nie mierzy szybkosci i sam nie dowodzi poprawnosci biznesowej: obie implementacje moglyby popelnic ten sam blad. Dlatego pozostawiamy tez niezalezny expected z trzech konkretnych krajow.

Nie pomijamy testu tylko dlatego, ze Polars nie jest zainstalowany. Po lekcji 04 jest wymagana zaleznoscia tego cwiczenia.

## 11. CLI testujemy tak jak uzywa go czlowiek

Utworz tests/test_cli_process.py:

```python
from pathlib import Path
import subprocess
import sys


PROJECT_DIR = Path(__file__).resolve().parents[1]


def test_cli_requires_paths():
    completed = subprocess.run(
        [sys.executable, "main.py"],
        cwd=PROJECT_DIR,
        capture_output=True,
        text=True,
        check=False,
    )

    assert completed.returncode == 2
    assert "--orders" in completed.stderr
```

subprocess.run uruchamia nowy proces. sys.executable wskazuje ten sam interpreter, ktory uruchomil pytest. Lista argumentow nie wymaga shell=True; nie sklejamy polecenia z przypadkowych tekstow.

cwd ustawia katalog roboczy nowego procesu. capture_output przechwytuje stdout i stderr, a text=True oddaje je jako stringi. check=False pozwala samemu sprawdzic kod zakonczenia; kod 2 jest w tym tescie oczekiwanym zachowaniem, nie awaria testu.

## 12. Kontrola jakosci w uruchomieniu a assert w testach

quality.validate_outputs nalezy do kodu produkcyjnego: przy niezgodnych sumach zglasza ValueError i zatrzymuje eksport. Test sprawdza, czy ten mechanizm reaguje.

Nie zastępujemy walidacji produkcyjnej instrukcja assert. Python uruchomiony z -O moze usunac asercje. Testy uruchamiamy normalnie, a warunki bezpieczenstwa w pipeline zapisujemy jako if i raise.

Kontrola ilosci nie wystarcza sama. 15 = 7 + 8 nadal moze byc prawda, gdy ten sam rekord policzylismy dwa razy, a inny zgubilismy. Potrzebujemy unikalnych record_number oraz braku wspolnych numerow w clean i rejected.

Dopisz do tests/test_course_pipeline.py ponizszy test. Czytamy poprawny wynik, celowo powielamy numer pochodzenia i sprawdzamy reakcje kontroli. Nie zmieniamy danych na dysku.

```python
import pytest

from commerce_pipeline.quality import validate_outputs


def test_reconciliation_rejects_duplicate_source_number(raw_dir, raw_orders, tmp_path):
    config = PipelineConfig(
        orders_path=raw_dir / "orders.csv",
        customers_path=raw_dir / "customers.csv",
        output_dir=tmp_path / "out",
    )
    run_pipeline(config)
    clean = pd.read_parquet(config.output_dir / "clean_orders.parquet")
    report = pd.read_parquet(config.output_dir / "country_report.parquet")
    rejected = pd.read_csv(
        config.output_dir / "rejected_orders.csv",
        sep=";", dtype="string", keep_default_na=False,
    )
    rejected["record_number"] = rejected["record_number"].astype("int64")
    damaged = clean.copy()
    first_number = damaged.iloc[0]["record_number"]
    second_index = damaged.index[1]
    damaged.loc[second_index, "record_number"] = first_number

    with pytest.raises(ValueError, match="duplicate record_number"):
        validate_outputs(raw_orders, damaged, rejected, report)
```

iloc[0] wybiera pierwszy wiersz po pozycji. index[1] pobiera etykiete drugiego wiersza. Przypisanie przez loc zmienia tylko numer pochodzenia drugiego rekordu; liczba wierszy i kwoty pozostaja bez zmian.

Parametr match w pytest.raises sprawdza tekst wyjatku wyrazeniem regularnym. Wymagamy komunikatu o powielonym record_number, zeby test nie przeszedl przez inny przypadkowy ValueError. Po usunieciu kontroli unikalnosci ten test powinien przestac przechodzic.

## 13. Kolejne testy do samodzielnego dopisania

Wykorzystaj wymagania z zadania: puste dane, brak paid, podwojne ID klienta, wszystkie rekordy odrzucone, nieznany status, powtorne uruchomienie i bledny naglowek. Nie zmieniaj oryginalnych CSV: tworz male dane w tescie lub pliki w tmp_path.

Dla testu braku zmian surowego wejscia odczytaj bajty CSV przed i po uruchomieniu, a nastepnie porownaj. Dla testu blednej dostawy sprawdz, ze nie zostal opublikowany pozornie poprawny raport. Samo raises nie sprawdza skutkow ubocznych.

## 14. Uruchomienie i odczyt wyniku

```powershell
python -m pytest -q
python -m pytest tests/test_course_pipeline.py -v
python -m pytest -k august -v
```

-q skraca podsumowanie, -v pokazuje nazwy przypadkow, -k wybiera testy po fragmencie nazwy. Po dopisaniu kolejnych testow liczba przypadkow wzrosnie; nie oceniamy rozwiazania po jednej konkretnej liczbie zielonych kropek.

Blad porownania tabel czytamy od pierwszej roznicy: nazwa kolumny, indeks, typ albo wartosc. Nie wylaczamy kolejnych sprawdzen, zeby ukryc blad. Najpierw ustalamy, czy pomylone jest wymaganie, dane oczekiwane czy implementacja.

## 15. Co potwierdzilismy?

Testy jednostkowe sprawdzaja wybrane reguly. Integracyjne sprawdzaja prawdziwe pliki i zgodnosc warstw. Test procesu sprawdza uruchomienie CLI. Wszystkie bazuja na fikcyjnych, kontrolowanych danych.

Zielony wynik potwierdza opisane przypadki, nie wszystkie mozliwe dane. Nowa regula biznesowa powinna dostac osobny test z niezaleznie ustalonym wynikiem.

## Dokumentacja

- [Porownywanie tabel Pandas](https://pandas.pydata.org/docs/reference/api/pandas.testing.assert_frame_equal.html).
- [Fixtures i tmp_path w pytest](https://docs.pytest.org/en/stable/how-to/tmp_path.html).
- [Parametryzacja pytest](https://docs.pytest.org/en/stable/how-to/parametrize.html).
- [Uruchamianie procesow przez subprocess](https://docs.python.org/3/library/subprocess.html).
