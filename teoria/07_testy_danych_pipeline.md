# 07. Testy: funkcje, dane i pliki

[Cwiczenia](../zadania/07_testy_danych_pipeline.md)

Pracujemy w osobnym, pustym katalogu, np. testing_examples. Nie potrzebujemy kodu z innych lekcji. Korzystamy z pytest, Pandas i PyArrow:

```powershell
python -m pip install "pytest>=8,<10" pandas pyarrow
```

## 1. Problem: program dziala, ale wynik moze byc bledny

Brak wyjatku nie oznacza poprawnego raportu. Funkcja moze doliczyc pending do przychodu albo pominac paid o kwocie zero.

**Rozwiazanie:** zapisujemy wymagania jako testy, ktore mozna uruchamiac po kazdej zmianie.

Test przygotowuje dane, wykonuje operacje i porownuje wynik z oczekiwaniem. Oczekiwanie ustalamy niezaleznie od testowanej funkcji. Porownanie wyniku funkcji z drugim wywolaniem tej samej funkcji nie sprawdzi jej poprawnosci.

| Rodzaj testu | Co sprawdza? | Przyklad |
| --- | --- | --- |
| Jednostkowy | Jedna funkcje lub mala regule. | Dodanie oplaty do kwoty. |
| Integracyjny | Wspolprace kilku elementow. | Zapis Parquet i prawdziwy odczyt. |
| Calego programu | Zachowanie przy uruchomieniu. | Argumenty terminala i kod zakonczenia. |

Test danych moze dzialac na roznych poziomach: sprawdzac kwoty w malej tabeli albo typ kolumny w zapisanym pliku. Tu zaczynamy od jednostkowych, potem wykonujemy jeden test integracyjny.

## 2. Problem: potrzebujemy malej funkcji o jednoznacznych zasadach

**Rozwiazanie:** najpierw ustalamy zachowanie, potem testujemy konkretne przypadki.

Utworz plik pricing.py. Kwoty sa calkowitymi, nieujemnymi groszami; bool nie jest poprawna kwota.

```python
# file: pricing.py
def add_delivery(amount_grosze: int, delivery_grosze: int = 500) -> int:
    for value in (amount_grosze, delivery_grosze):
        if type(value) is not int:
            raise TypeError("Amounts must be int")
        if value < 0:
            raise ValueError("Amounts must be non-negative")
    return amount_grosze + delivery_grosze
```

Funkcja dodaje dwie kwoty. Domyslna dostawa kosztuje 500 groszy. Przy zlym typie zglasza TypeError, przy ujemnej wartosci ValueError. Zero jest poprawne.

Kontrole zapisujemy jako if i raise, nie jako assert. Asercje sluzyly beda testom; uruchomienie Pythona z -O moze je wylaczyc, wiec nie powinny byc jedyna walidacja danych w funkcji.

## 3. Problem: chcemy automatycznie sprawdzic pierwszy wynik

**Rozwiazanie:** tworzymy funkcje testowa z instrukcja assert.

Utworz katalog tests i plik tests/test_pricing.py:

```python
# file: tests/test_pricing.py
from pricing import add_delivery


def test_default_delivery_is_added():
    # Given
    amount = 12050

    # When
    actual = add_delivery(amount)

    # Then
    assert actual == 12550
```

Given oznacza przygotowanie danych, When wykonanie operacji, Then sprawdzenie wyniku. Nie sa to specjalne slowa Pythona, tylko sposob uporzadkowania testu.

Nazwa pliku zaczyna sie od test_, podobnie nazwa funkcji. pytest je odnajdzie i uruchomi. assert zglasza blad testu, jesli warunek nie jest prawdziwy.

Uruchom z katalogu zawierajacego pricing.py:

```powershell
python -m pytest tests/test_pricing.py -q
```

Oczekujemy jednego przejscia. Gdy oczekiwany wynik omylkowo zmienimy na 12551, test ma sie nie powiesc. Nie poprawiamy wtedy funkcji bez ustalenia, ktora wartosc jest zgodna z wymaganiem.

## 4. Problem: jedna poprawna kwota nie sprawdza zer i bledow

**Rozwiazanie:** dodajemy przypadki oraz testy oczekiwanych wyjatkow.

Zastap tests/test_pricing.py ponizsza pelna wersja:

```python
# file: tests/test_pricing.py
import pytest

from pricing import add_delivery


def test_default_delivery_is_added():
    assert add_delivery(12050) == 12550


@pytest.mark.parametrize(
    ("amount", "delivery", "expected"),
    [(0, 500, 500), (12050, 500, 12550), (100, 0, 100)],
)
def test_known_amounts(amount, delivery, expected):
    assert add_delivery(amount, delivery) == expected


@pytest.mark.parametrize(("amount", "delivery"), [(-1, 500), (100, -1)])
def test_rejects_negative_amounts(amount, delivery):
    with pytest.raises(ValueError, match="non-negative"):
        add_delivery(amount, delivery)


@pytest.mark.parametrize(
    ("amount", "delivery"),
    [("100", 500), (True, 500), (100, False), (100.0, 500)],
)
def test_rejects_invalid_types(amount, delivery):
    with pytest.raises(TypeError, match="must be int"):
        add_delivery(amount, delivery)
```

parametrize uruchamia test osobno dla kazdego zestawu wartosci. Pierwsza lista ma trzy przypadki, wiec daje trzy testy, mimo jednej definicji funkcji.

pytest.raises wymaga konkretnego wyjatku. Jesli funkcja zamiast odrzucic -1 zwroci liczbe, test nie przejdzie. match dodatkowo sprawdza fragment komunikatu wyrazeniem regularnym.

Ten plik zawiera lacznie 10 przypadkow. Sprawdzamy zarowno to, co ma przechodzic, jak i to, co ma byc odrzucone.

## 5. Problem: chcemy sprawdzic raport, a nie tylko pojedyncza liczbe

**Rozwiazanie:** przygotowujemy mala tabele i niezaleznie zapisany wynik.

Utworz reporting.py. Dane tego cwiczenia maja podane kraje, unikalne ID i poprawne nieujemne grosze typu calkowitego. Funkcja odrzuca nieznany status, ale nie jest pelnym walidatorem wszystkich danych wejsciowych.

```python
# file: reporting.py
import pandas as pd


def country_report(orders: pd.DataFrame) -> pd.DataFrame:
    if not orders["status"].isin(["paid", "pending", "cancelled"]).all():
        raise ValueError("Unsupported status")

    paid = orders.loc[orders["status"] == "paid"]
    return (
        paid.groupby("country", as_index=False)
        .agg(
            orders_count=("order_id", "size"),
            revenue_grosze=("amount_grosze", "sum"),
        )
        .sort_values(["revenue_grosze", "country"], ascending=[False, True], ignore_index=True)
        .astype({"country": "string", "orders_count": "int64", "revenue_grosze": "int64"})
    )
```

Zasady: tylko paid uczestnicza w raporcie, zero zwieksza licznik, przychod sortujemy malejaco, kraj przy remisie rosnaco. Pusty raport ma zachowac trzy kolumny i ich typy.

Dane do testow umiesc w tests/conftest.py:

```python
# file: tests/conftest.py
import pandas as pd
import pytest


@pytest.fixture
def orders():
    return pd.DataFrame([
        {"order_id": 1, "status": "paid", "country": "PL", "amount_grosze": 0},
        {"order_id": 2, "status": "pending", "country": "PL", "amount_grosze": 999},
        {"order_id": 3, "status": "paid", "country": "DE", "amount_grosze": 1000},
        {"order_id": 4, "status": "paid", "country": "PL", "amount_grosze": 2000},
    ]).astype({"order_id": "int64", "status": "string", "country": "string", "amount_grosze": "int64"})
```

Fixture to funkcja przygotowujaca dane testowe. Zapis @pytest.fixture rejestruje ja w pytest. conftest.py jest rozpoznawany automatycznie. Test otrzymuje dane przez parametr orders, bez importowania tej funkcji.

Domyslnie kazdy test otrzymuje nowy wynik fixture. Zmiana tabeli w jednym tescie nie powinna zmienic danych innych testow.

Utworz tests/test_report.py:

```python
# file: tests/test_report.py
import pandas as pd
from pandas.testing import assert_frame_equal
import pyarrow as pa
import pyarrow.parquet as pq
import pytest

from reporting import country_report


def test_report_values_order_and_types(orders):
    expected = pd.DataFrame({
        "country": pd.Series(["PL", "DE"], dtype="string"),
        "orders_count": pd.Series([2, 1], dtype="int64"),
        "revenue_grosze": pd.Series([2000, 1000], dtype="int64"),
    })

    actual = country_report(orders)

    assert_frame_equal(actual, expected)


def test_input_is_not_modified(orders):
    before = orders.copy(deep=True)

    country_report(orders)

    assert_frame_equal(orders, before)
```

Dla DataFrame zwykle == daje tabele porownan, a nie pojedynczy wynik calego testu. assert_frame_equal sprawdza wartosci, kolejnosc, indeksy i typy. Nie wylaczamy kontroli typow tylko po to, aby ukryc roznice.

PL ma dwa paid, w tym zerowe. Pending z kwota 999 nie powieksza zadnej sumy. expected wpisujemy recznie zgodnie z ta regula, nie tworzymy go jako kopii actual.

## 6. Problem: brak sprzedazy nie moze zepsuc schematu raportu

**Rozwiazanie:** osobno sprawdzamy puste wejscie i niepuste wejscie bez paid.

Dopisz do tests/test_report.py:

```python
# append: tests/test_report.py
@pytest.mark.parametrize("selection", ["empty", "no_paid"])
def test_empty_report_keeps_schema(orders, selection):
    source = orders.iloc[0:0].copy() if selection == "empty" else orders.loc[orders["status"] == "pending"]
    expected = pd.DataFrame({
        "country": pd.Series(dtype="string"),
        "orders_count": pd.Series(dtype="int64"),
        "revenue_grosze": pd.Series(dtype="int64"),
    })

    actual = country_report(source)

    assert_frame_equal(actual, expected)


def test_unknown_status_is_rejected(orders):
    damaged = orders.copy()
    damaged.loc[0, "status"] = "refunded"

    with pytest.raises(ValueError, match="Unsupported status"):
        country_report(damaged)
```

Dwa pierwsze przypadki maja dac zero wierszy, nie sztuczny rekord z zerem. Nieznany status to z kolei blad, a nie powod, aby udawac brak sprzedazy.

## 7. Problem: tabele trzeba jeszcze poprawnie zapisac i odczytac

**Rozwiazanie:** wykonujemy prawdziwy zapis do katalogu tymczasowego testu.

Dopisz do tests/test_report.py:

```python
# append: tests/test_report.py
def test_parquet_roundtrip(orders, tmp_path):
    report = country_report(orders)
    path = tmp_path / "report.parquet"

    report.to_parquet(path, engine="pyarrow", index=False)
    restored = pd.read_parquet(path, engine="pyarrow")

    assert_frame_equal(restored, report)
    schema = pq.read_schema(path)
    assert schema.field("country").type in (pa.string(), pa.large_string())
    assert schema.field("orders_count").type == pa.int64()
    assert schema.field("revenue_grosze").type == pa.int64()
```

tmp_path jest wbudowana fixture pytest: przekazuje osobny katalog jako Path. Nie zapisujemy do wynikow innych cwiczen. Ten test sprawdza wspolprace z formatem Parquet, dlatego nie mockujemy odczytu ani zapisu.

Dopuszczamy dwa typy tekstowe Arrow: string i large_string, bo reprezentacja moze zalezec od konfiguracji Pandas. Dla licznikow i groszy wymagamy dokladnie int64.

Porownanie z report sprawdza odtworzenie danych. Poprawnosc samych obliczen kontroluje niezalezny expected z testu raportu. Test zapisu nie zastapi testu reguly biznesowej.

## 8. Problem: chcemy uruchomic i zrozumiec wyniki testow

**Rozwiazanie:** uruchamiamy odpowiedni zakres i czytamy pierwsza istotna roznice.

```powershell
python -m pytest -q
python -m pytest tests/test_report.py -v
python -m pytest -k rejects -v
```

-q skraca wynik, -v pokazuje nazwy przypadkow, -k wybiera testy pasujace do wyrazenia. Po zapisaniu wszystkich blokow tej lekcji mamy 16 przypadkow.

Przy niepowodzeniu ustalamy, czy problemem jest kod, oczekiwanie czy dane testowe. Test sprawdzajacy tylko, ze funkcja nie zglosila bledu, nie wykryje zlej sumy.

Zielony wynik potwierdza sprawdzone przypadki, nie wszystkie mozliwe dane. Nowa regula dostaje nowy test. Mock przydaje sie np. do kontrolowania odpowiedzi zewnetrznego API; nie jest wymagany do kazdego testu.

## Dokumentacja

- [pytest: pierwsze kroki](https://docs.pytest.org/en/stable/getting-started.html)
- [pytest: parametryzacja](https://docs.pytest.org/en/stable/how-to/parametrize.html)
- [pytest: katalog tmp_path](https://docs.pytest.org/en/stable/how-to/tmp_path.html)
- [Pandas: porownywanie DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.testing.assert_frame_equal.html)

