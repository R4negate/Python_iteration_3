# Python - iteracja 3

## Lekcje

1. [Pandas: od podstaw do transformacji, joinow i pivotow](teoria/01_pandas.md).
2. [Daty i strefy czasowe](teoria/02_daty_i_strefy_czasowe.md).
3. [Parquet i schemat eksportu](teoria/03_parquet_i_schemat.md).
4. [Polars](teoria/04_polars_pipeline.md).
5. [Typowanie i Pydantic](teoria/05_typowanie_i_pydantic.md).
6. [Argparse i konfiguracja](teoria/06_argparse_pipeline.md).
7. [Testy funkcji, danych i plikow](teoria/07_testy_danych_pipeline.md).

## Materialy i zadania

[Zadania](zadania/README.md) odpowiadaja lekcjom. Odpowiedzia jest kod i wynik dzialania. [Dane projektu](materialy/README.md) kopiujemy dopiero przy problemie 26 lekcji Pandas, do commerce_pipeline/data/raw. Wczesniejsze problemy zawieraja dane bezposrednio w kodzie.

Pracujemy na Pythonie 3.12 lub nowszym. Biblioteki instalujemy w srodowisku projektu, gdy pojawiaja sie w lekcji.

Lekcje 02-07 sa krotkimi, samodzielnymi materialami o datach, Parquet, Polars, typach i walidacji, argumentach terminala oraz testach. Przyklady nie potrzebuja projektu ani wejsciowych CSV. Lekcje 03 i 04 zapisuja wlasne male tabele do osobnych katalogow cwiczen. Polars porownujemy z Pandas na tych samych danych.

Opcjonalne warsztaty projektu CSV sa w osobnych uzupelnieniach: [daty](materialy/rozszerzenia/daty_w_projekcie_csv.md), [eksport Parquet](materialy/rozszerzenia/parquet_w_projekcie_csv.md), [raport Polars](materialy/rozszerzenia/polars_w_projekcie_csv.md), [kontrola Pydantic](materialy/rozszerzenia/pydantic_w_projekcie_csv.md), [argparse](materialy/rozszerzenia/argparse_w_projekcie_csv.md) i [testy](materialy/rozszerzenia/testy_w_projekcie_csv.md).

## Punkty kontrolne projektu

- Po czesci CSV lekcji 01: 15 raw, 8 poprawnych, 7 odrzuconych; 6 paid i 44050 groszy.
- Po [uzupelnieniu warstwy dat projektu CSV](materialy/rozszerzenia/daty_w_projekcie_csv.md), w opcjonalnym warsztacie CSV: 7 poprawnych, 8 odrzuconych; 5 paid i 41050 groszy.
- Po wyborze sierpnia 2024 wedlug UTC: 5 wybranych poprawnych, 2 poza okresem, 8 odrzuconych; 3 paid i 20050 groszy.

W projekcie statusy maja jawna liste paid/pending/cancelled. Kwoty przeliczamy dokladnie przez Decimal na calkowite grosze. Powielone order_id odrzucamy w calosci; wadliwa tabela klientow zatrzymuje dostawe. Zerowe paid pozostaje poprawnym rekordem. Surowe CSV sa niezmienne.

[Poprzednie wersje trzech lekcji](materialy/archiwum_pandas_2026-11-30/) zachowano jako archiwum. Aktualnym materialem jest jedna lekcja 01.

