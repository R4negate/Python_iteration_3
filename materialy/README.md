# Materialy

Fikcyjne dane do lokalnego projektu `commerce_pipeline`, bez API i bazy danych:

- [dane/orders.csv](dane/orders.csv): 15 zamowien, separator `;`.
- [dane/customers.csv](dane/customers.csv): 4 klientow, separator `;`.

Czytaj kolumny jako tekst, bez domyslnego rozpoznawania NA. Puste pole kraju
oraz literalne `NaN` w kwocie sa celowe. Pole kraju czwartego klienta jest
cytowane jako `" de "`, aby zachowac spacje z obu stron. Dane zawieraja tez
duplikaty, osierocone zamowienie, nieznany status i date bez strefy.
Nie poprawiaj plikow zrodlowych, tylko przetwarzaj ich kopie w pamieci.

Po normalizacji i joinie, przed kontrola dat: 8 clean, 7 rejected,
6 paid, 44050 groszy. Po kontroli dat: 7 clean, 8 rejected,
5 paid, 41050 groszy. Raport: DE 3/29000, PL 1/12050, UNKNOWN 1/0.
Okres UTC 2024-08-01..2024-08-31: 5 selected, 2 out_of_period,
3 paid, 20050 groszy; nadal 8 rejected. Wiersze poza okresem nie sa bledne.

Instrukcje cwiczen: [zadania](../zadania/README.md).

Lekcje 02-07 sa samodzielne i nie potrzebuja tych CSV. Opcjonalne warsztaty projektu znajduja sie w uzupelnieniach: [daty](rozszerzenia/daty_w_projekcie_csv.md), [eksport Parquet](rozszerzenia/parquet_w_projekcie_csv.md), [raport Polars](rozszerzenia/polars_w_projekcie_csv.md), [kontrola Pydantic](rozszerzenia/pydantic_w_projekcie_csv.md), [argparse](rozszerzenia/argparse_w_projekcie_csv.md) i [testy](rozszerzenia/testy_w_projekcie_csv.md).
