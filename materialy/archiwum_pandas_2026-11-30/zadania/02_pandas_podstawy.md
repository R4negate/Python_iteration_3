# 02. Zadanie: przyjecie dostawy zamowien

[Powrot do lekcji](../teoria/02_pandas_podstawy.md)

## Kontekst i wymagania wstepne

Fikcyjny sklep przekazal dwa CSV. Przed liczeniem sprzedazy trzeba ustalic,
co faktycznie dotarlo. Pracuj na projekcie z lekcji 02, Pythonie 3.12+
i Pandas. Wykorzystaj kolejne uruchamialne etapy pokazane w teorii.

Celem jest odczyt, kontrola formatu i podglad dostawy.
Skopiuj `orders.csv` i `customers.csv` z `materialy/dane` do `data/raw`
swojego projektu. Zachowaj dane surowe bez zmian.

## Wymagany rezultat

1. Zachowaj pakiet `commerce_pipeline` z pustym `__init__.py`.
2. W `commerce_pipeline/ingestion.py` udostepnij `read_orders(path)`
   i `read_customers(path)`, zwracajace DataFrame.
3. Odczytuj CSV ze srednikiem, polami typu `string` i
   `keep_default_na=False`. Zastosuj docelowa kontrole z sekcji 8:
   znaku NUL, skladni CSV, dokladnego naglowka i szerokosci rekordow.
   Nazwy kolumn umiesc w `commerce_pipeline/schemas.py`.
4. Zamowieniom dodaj `record_number` typu `int64`, numerowany od 1.
   Numeruj rekordy danych po naglowku, nie fizyczne linie tekstu.
5. W `commerce_pipeline/inspection.py` zachowaj `inspect_delivery`
   i `inspect_selection`. W `main.py` pozostaw ich wywolania w funkcji
   `main` i punkt wejscia. Sam import modulu nie moze czytac plikow ani drukowac.
6. Pokaz rozmiary obu tabel, pierwsze trzy zamowienia z widocznym indeksem,
   typy, `info()`, zliczenie statusow i liczbe brakow.
7. Porownaj `orders["amount"]` i `orders[["amount"]]`:
   wydrukuj typ i ksztalt obu wynikow.
8. Wybierz `order_id` pierwszego rekordu przez `loc` oraz `iloc`.
   Porownaj zakresy `loc[0:2]` i `iloc[0:2]` na tych samych kolumnach.
9. Utworz pomocnicza Series statusow po `.str.strip().str.lower()`.
   Pokaz poczatek maski `paid`, liczbe wybranych rekordow i ich indeks.
   Wybierz trzeci rekord przez pozycje. Policz tez `pending` lub `cancelled`
   oraz `paid` klienta 2, uzywajac `&`, `|` i nawiasow.
10. Utworz kopie podgladu i zmien w niej status przez `loc`.
    Pokaz, ze surowy status nadal zawiera spacje. Policz puste kwoty
    i literalne napisy `NaN`.
11. Zachowaj kwoty jako tekst i wszystkie rekordy dostawy.
    Ocena kwot, dat oraz duplikatow nalezy do kolejnych etapow projektu.

## Uruchomienie i oczekiwane wyniki

Uruchom z katalogu zawierajacego `main.py`:

```powershell
python main.py
python -c "import main; print('import OK')"
```

Drugie polecenie powinno wypisac tylko `import OK`.
W pierwszym wydruku sprawdz ponizsze wartosci; format tabel moze zalezec
od wersji Pandas.

| Kontrola | Oczekiwany wynik |
| --- | --- |
| Zamowienia / klienci | `(15, 6)` / `(4, 3)` |
| Typ i ksztalt pojedynczej kolumny | `Series (15,)` |
| Typ i ksztalt tabeli jednej kolumny | `DataFrame (15, 1)` |
| Pierwszy `order_id` przez loc / iloc | `1001` / `1001` |
| Liczba wierszy loc[0:2] / iloc[0:2] | `3` / `2` |
| Poczatek maski paid | `[True, True, False, True]` |
| Paid / pending lub cancelled / paid klienta 2 | `12` / `2` / `5` |
| Trzeci rekord paid przez pozycje | `1004` |
| Status w kopii / surowy status | `paid` / `' PAID '` |
| Puste kwoty / literalne NaN | `0` / `1` |

## Proby kontrolne odczytu

Utworz pomocniczy plik `check_delivery.py` obok `main.py` i wstaw
caly ponizszy kod. To osobny skrypt kontrolny, a nie punkt wejscia projektu.
`assert` zatrzyma skrypt, jesli wynik jest inny niz oczekiwany.
`TemporaryDirectory` tworzy katalog na pliki probne i usuwa go po zakonczeniu
bloku `with`. Proby nie zmieniaja `data/raw`.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from commerce_pipeline.ingestion import read_customers, read_orders
from commerce_pipeline.schemas import ORDER_COLUMNS


def main() -> None:
    orders = read_orders(Path("data/raw/orders.csv"))
    customers = read_customers(Path("data/raw/customers.csv"))
    assert orders.shape == (15, 6)
    assert customers.shape == (4, 3)
    assert str(orders["record_number"].dtype) == "int64"
    assert orders["record_number"].tolist() == list(range(1, 16))
    assert orders.loc[0, "order_id"] == orders.iloc[0, 0] == "1001"
    before = orders.copy()
    status = orders["status"].str.strip().str.lower()
    assert int((status == "paid").sum()) == 12
    assert int(((status == "paid") & (orders["customer_id"] == "2")).sum()) == 5
    assert orders.equals(before)
    assert orders.loc[0, "status"] == " PAID "
    assert int(orders["amount"].isna().sum()) == 0
    assert int((orders["amount"] == "NaN").sum()) == 1
    print("Dane warsztatowe: OK")

    header = ";".join(ORDER_COLUMNS) + "\n"
    bad_inputs = {
        "bez_naglowka": "",
        "zly_naglowek": header.replace("order_id", "id", 1),
        "inna_kolejnosc": "customer_id;order_id;status;amount;ordered_at\n",
        "dodatkowa_kolumna": header.rstrip("\n") + ";extra\n",
        "za_malo_pol": header + "1;2;paid;10\n",
        "za_duzo_pol": header + "1;2;paid;10;2024-08-01;extra\n",
        "zly_cudzyslow": header + '1;2;"paid;10;2024-08-01\n',
        "znak_NUL": header + "1;2;pa\x00id;10;2024-08-01\n",
    }
    with TemporaryDirectory() as directory:
        path = Path(directory) / "orders.csv"
        path.write_text(header, encoding="utf-8")
        empty = read_orders(path)
        assert empty.shape == (0, 6)
        assert list(empty.columns) == ORDER_COLUMNS + ["record_number"]
        assert str(empty["record_number"].dtype) == "int64"
        print("Sam naglowek: OK")
        for name, text in bad_inputs.items():
            path.write_text(text, encoding="utf-8")
            try:
                read_orders(path)
            except ValueError:
                print(name + ": ValueError OK")
            else:
                raise AssertionError("Oczekiwano ValueError: " + name)
        path.write_text(header + '1;2;"pa\nid";10;2024-08-01\n', encoding="utf-8")
        multiline = read_orders(path)
        assert multiline.shape == (1, 6)
        assert multiline.loc[0, "status"] == "pa\nid"
        assert multiline["record_number"].tolist() == [1]
        print("Pole z nowa linia: OK")


if __name__ == "__main__":
    main()
```

Uruchom z katalogu projektu:

```powershell
python check_delivery.py
```

Oczekuj `Dane warsztatowe: OK`, `Sam naglowek: OK`,
osmiu komunikatow zakonczonych `ValueError OK`
i `Pole z nowa linia: OK`.
Proby wadliwego formatu wywoluja bezposrednio `read_orders`.
Pelny podglad wybiera konkretne pozycje i jest przeznaczony dla dolaczonej dostawy.

## Co oddac

Oddaj kod projektu, `check_delivery.py` oraz wyniki trzech polecen:
`python main.py`, kontroli importu i `python check_delivery.py`.
Wyniki moga byc skopiowanym wydrukiem terminala; nie jest potrzebny opis pisemny.

## Kryteria odbioru

- `python main.py` daje powyzsze wyniki dla dolaczonych danych.
- Piec kolumn zamowien z CSV pozostaje tekstowych.
- Dane surowe zachowuja spacje, wielkosc liter i literalne NaN.
- Wybor maska i zmiana kopii pozostawiaja surowa tabele bez zmian.
- Series i DataFrame maja oczekiwane typy i wymiary.
- Indeks po filtrowaniu jest zachowany, a pozycja nie jest mylona z etykieta.
- Bledny format dostawy daje `ValueError`; zadna proba nie jest cicho pomijana.
- Naglowek bez rekordow daje pusta tabele z kolumnami i typem numeru rekordu.
- Sam import `main` nie odczytuje danych ani nie drukuje ich podgladu.

