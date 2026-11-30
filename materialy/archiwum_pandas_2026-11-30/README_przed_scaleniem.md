# Python - iteracja 3: dane tabelaryczne i pipeline sprzedazy

Ta iteracja rozwija umiejetnosci z iteracji 1 i 2. Najpierw poznajemy Pandas na malych tabelach zapisanych w kodzie. Od lekcji 02 budujemy projekt `commerce_pipeline`: od wczytania plikow do raportu uruchamianego z terminala i sprawdzanego testami.

## Kolejnosc lekcji

| Lekcja | Zakres |
| --- | --- |
| [01. Wprowadzenie do Pandas](teoria/01_pandas_wprowadzenie.md) | Series, DataFrame, male przyklady i porownanie z Polars. Bez pipeline'u. |
| [02. Odczyt i inspekcja CSV](teoria/02_pandas_podstawy.md) | Poczatek projektu: odczyt i podglad zamowien. |
| [03. Transformacje i joiny](teoria/03_pandas_transformacje_i_joiny.md) | Oczyszczanie, walidacja, odrzucenia, polaczenie z klientami i agregacje. |
| [04. Daty i strefy czasowe](teoria/04_daty_i_strefy_czasowe.md) | Daty ze strefa, UTC, zmiana czasu i zakres raportu. |
| [05. Parquet i schemat](teoria/05_parquet_i_schemat.md) | Typowany zapis poprawnych danych i raportu oraz odczyt kontrolny. |
| [06. Polars](teoria/06_polars_pipeline.md) | Ten sam raport przez wyrazenia Polars oraz plan lazy. |
| [07. Typowanie i Pydantic](teoria/07_typowanie_i_pydantic.md) | Opis struktury slownika i sprawdzanie kontraktu przed zapisem. |
| [08. Uruchamianie przez argparse](teoria/08_argparse_pipeline.md) | Sciezki i daty przekazywane z terminala; kody zakonczenia. |
| [09. Testy danych i pipeline'u](teoria/09_testy_danych_pipeline.md) | Regresje, jakosc tabel, zgodnosc silnikow, pliki i CLI. |

## Dane i praca z projektem

Dane do projektu sa w [materialy/dane](materialy/README.md). Sa wymyslone i celowo zawieraja bledy. W lekcji 02 kopiujemy dwa CSV do `commerce_pipeline/data/raw`. Nie poprawiamy ich recznie: bledy maja obsluzyc funkcje pipeline'u. Lekcja 01 korzysta tylko z malych tabel zawartych w jej kodzie.

Kazda lekcja ma zadanie w [zadania](zadania/README.md). Pierwsze cwiczenia utrwalaja operacje na malych tabelach; zadania 02-09 rozwijaja jeden projekt. Kolejne funkcje dopisujemy w lekcji, ktora je wyjasnia.

Python: **3.12 lub nowszy**. Biblioteki instalujemy w srodowisku tego projektu, zgodnie z kolejnymi lekcjami. Pandas i Polars nie wymagaja konta w zewnetrznym serwisie. Do tej iteracji nie potrzebujemy API ani PostgreSQL.

## Reguly, ktore pozostaja niezmienne

- Dopuszczone statusy: `paid`, `pending`, `cancelled`. Inne statusy sa bledem rekordu.
- Kwoty przeliczamy przez `Decimal` na calkowita liczbe groszy. Nie zaokraglamy niepoprawnych kwot i nie sumujemy pieniedzy jako float.
- Wszystkie rekordy powielonego ID zamowienia sa odrzucane. Nie zgadujemy, ktory duplikat jest poprawny.
- Nieznany klient oznacza odrzucenie zamowienia. Pusty kraj istniejacego klienta oznacza `UNKNOWN`.
- Bledny rekord trafia do odrzucen. Bledny naglowek CSV lub niejednoznaczna tabela klientow zatrzymuja dostawe.
- Od lekcji 04 data zamowienia musi miec przesuniecie wzgledem UTC. Okres raportu wyznaczamy wedlug dat UTC.
- `record_number` to numer rekordu danych liczony od 1 po naglowku, nie numer fizycznej linii CSV.

Po lekcji 03 spodziewamy sie 8 poprawnych i 7 odrzuconych rekordow; walidacja dat dochodzi w lekcji 04. Od lekcji 04 bez filtra dat mamy **15 wejsciowych, 7 poprawnych, 8 odrzuconych, 5 paid, 41050 groszy przychodu**. Dokladne wyniki i przyczyny zmian sa opisane w lekcjach.

Nie zakladamy, ze DataFrame miesci kazdy plik. W tej iteracji uczymy sie przetwarzania tabel mieszczacych sie w pamieci. Generatory i partie danych z poprzedniej iteracji nadal sa potrzebnymi narzedziami.
