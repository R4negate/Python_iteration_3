# Uzupelnienie projektu CSV: zadanie z Polars

[Warsztat projektowy](polars_w_projekcie_csv.md)

Wymagany eksport przygotuj wedlug [uzupelnienia projektu CSV](parquet_w_projekcie_csv.md). Samodzielna lekcja 03 zawiera male przyklady, nie komplet modulow tego projektu.

## Kontekst

Analityk sklepu chce niezaleznie sprawdzic raport Pandas.
Zrodlem jest kanoniczny plik clean z uzupelnienia projektu CSV, nie kolejne czytanie surowego CSV.
Pracujemy na lokalnych fikcyjnych danych szkoleniowych.
Pracuj w tym samym projekcie `commerce_pipeline`.

## Wymagania

1. Zachowaj surowe CSV i dotychczasowe eksporty bez zmian.
2. Dodaj zaleznosc Polars przez `python -m pip` w aktywnym srodowisku.
3. Utworz `commerce_pipeline/polars_report.py`.
4. Zaimplementuj `country_report_lazy(input_path: Path) -> pl.LazyFrame`.
5. Czytaj dane przez `pl.scan_parquet`, nie przez Pandas ani eager read.
6. Uwzgledniaj wylacznie status `paid`.
7. Grupuj po `country`, zachowujac rowniez paid o kwocie zero.
8. Zwracaj kolumny `country`, `paid_orders_count`, `paid_revenue_cents`.
9. Ustal typy licznika i przychodu jako `pl.Int64`, a kraju jako `pl.String`.
10. Sortuj po przychodzie malejaco, potem po kraju rosnaco.
11. Nie wykonuj `collect()` wewnatrz funkcji tworzacej plan.
12. W `compare_reports.py` uruchom plan w `compare_reports()` i pokaz `explain()`.
13. Przed `to_dicts()` sprawdz nazwy i kolejnosc kolumn oraz schemat wyniku.
14. Porownaj wartosci i kolejnosc z `build_country_report` dla tego samego pliku.
15. Zachowaj `python main.py` jako podstawowa komende pipeline'u. Osobna
    komenda `python -X utf8 compare_reports.py` sluzy tylko do kontroli eksportu.
16. Pozostaw `main()` narzedzia kontrolnego jako wywolanie `compare_reports()`.
17. Korzystaj z modulow wprowadzonych do lekcji 04 wlacznie.

Funkcja raportowa przyjmuje kanoniczny eksport z `write_outputs` z uzupelnienia projektu CSV.
Walidacja przed zapisem musi obejmowac nieujemne kwoty oraz granice int64
sumy paid i licznika. Rzutowanie wyniku w Polars nie zastepuje tej kontroli.

## Kontrole do wykonania

- Pelny eksport: DE 3/29000, PL 1/12050, UNKNOWN 1/0.
- Suma: 5 paid i 41050 groszy; clean ma 7 wierszy.
- Wiersze pending i cancelled nie zwiekszaja licznika paid.
- Zerowe paid zwieksza licznik, ale nie zwieksza przychodu.
- Pusty kanoniczny plik sprawdzony przez `country_report_lazy` daje `(0, 3)`
  oraz schemat `country: String`, `paid_orders_count: Int64`,
  `paid_revenue_cents: Int64`.
- Niepusty plik tylko z pending/cancelled daje ten sam pusty schemat raportu.
- Dwa kraje z rownym przychodem sa uporzadkowane alfabetycznie:
  dla dwoch paid po 100 groszy oczekuj DE 1/100 przed PL 1/100.
- Nieistniejacy plik powoduje blad, a nie raport udajacy brak sprzedazy.
- Kazde porownanie dotyczy tych samych danych oraz tego samego okresu.

Pusty plik przygotuj w katalogu tymczasowym, nie przez nadpisanie eksportu z uzupelnienia projektu CSV.
Uzyj kopii kanonicznej tabeli bez wierszy i zachowaj jej schemat.
Dane do proby remisu tworz jako kopie: wybierz po jednym paid z DE i PL,
ustaw na kopii `amount_cents` na 100 i zapisz przez `write_outputs`.
Do proby bez paid wybierz z clean wiersze pending/cancelled.
Do obu zapisow przekaz odpowiedni raport `build_country_report` oraz pusta
tabele odrzutow z kolumnami `REJECT_COLUMNS`. Wszystkie pliki probne umiesc
w katalogach tymczasowych, oddzielnie od glownego eksportu.
Przy brakujacym pliku wykonaj tez `collect()`, jesli samo budowanie planu
jeszcze nie zglosilo bledu.

## Co oddac

- `commerce_pipeline/polars_report.py` z jedna publiczna funkcja raportowa.
- `compare_reports.py` z porownaniem i kontrola schematu oraz kod prob brzegowych.
- Wyniki uruchomienia: wersja Pythona i Polars, plan `explain()`,
  raport trzech krajow, `clean=7 paid=5 revenue_cents=41050` i `Raporty zgodne`.
- Wyniki asercji dla pustego pliku, braku paid i remisu oraz blad dla
  nieistniejacego pliku.

Odpowiedzia sa kod i wyniki jego uruchomienia; osobny opis pisemny nie jest wymagany.
