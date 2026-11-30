# Uzupelnienie projektu CSV: zadanie z eksportu

[Warsztat projektowy](parquet_w_projekcie_csv.md)

## Kontekst i przygotowanie

Analitycy fikcyjnego sklepu chca otrzymywac typowane tabele, takze gdy w danym
okresie nie ma poprawnych zamowien. Dzial operacyjny nadal potrzebuje odrzutow w CSV.
Kontynuuj projekt CSV z dzialajacym `dates.py` i raportem krajow. Warstwe czasu przygotuj wedlug [uzupelnienia projektu CSV](daty_w_projekcie_csv.md); samodzielna lekcja 02 nie wymaga budowania tego projektu.
Uzyj Python 3.12+ i zainstaluj `python -m pip install pyarrow`.
Zachowaj surowe CSV bez zmian. Proby bledow wykonuj na kopiach tabel w pamieci.
Wszystkie kwoty sa w PLN; techniczne `amount_cents` oznacza liczbe groszy.
Zacznij od dwoch malych eksperymentow w sekcji 3 lekcji: zapisu jednego zamowienia
oraz zapisu pustej tabeli z jawnym schematem. Uruchom oba kompletne bloki w konsoli `python`.
Nastepnie utworz `commerce_pipeline/quality.py` z `validate_outputs` i
`validate_selected_outputs`. Korzystaj z wersji dla etapu 03 podanej w lekcji:
kontroluje ona kolumny, dopuszczone statusy, kwoty, numery rekordow i raport paid.
Sprawdza tez zgodnosc daty zrodlowej z UTC, rozlacznosc clean i rejected,
pokrycie numerow raw oraz schemat, braki i tekstowe pola zrodlowe odrzutow.
Pierwszy walidator uruchom przed filtrem okresu, drugi wykorzystaj wewnatrz storage.
Polecenia uruchamiaj z katalogu zawierajacego `main.py` i katalog pakietu.

## Wymagania

1. Utworz `commerce_pipeline/storage.py` z `write_outputs(clean, rejected, report, output_dir)`
   oraz `read_clean(path)`. Sciezki przekazuj jako obiekty `Path`.
2. Zapisuj dokladnie `clean_orders.parquet`, `rejected_orders.csv`, `country_report.parquet`.
   Uzyj `data/out` dla pelnego eksportu; pliki z prob zapisuj do osobnych katalogow.
3. Jawnie okresl dziewieciokolumnowy schemat clean: record_number, order_id,
   customer_id, status, amount_cents, ordered_at, customer_name, country, ordered_at_utc.
4. Uzyj typow Arrow: tekst, int64 i timestamp o precyzji mikrosekund ze strefa UTC.
   Wszystkie pola clean i raportu maja byc `nullable=False`.
5. Jawnie okresl schemat raportu: country, paid_orders_count, paid_revenue_cents.
   Zachowaj zero przychodu dla UNKNOWN; nie traktuj zera jako braku wartosci.
6. Odrzuty zapisz z surowymi polami, record_number i rejection_reason, bez indeksu pandas.
   Nie utrac pustego tekstu ani doslownego tekstu `NaN` podczas kontrolnego odczytu CSV.
7. Sprawdz strukture, typy i braki przed publikacja. Nie naprawiaj bledow przez zamiane na zero,
   pominiecie kolumny ani usuniecie strefy. Nie zapisuj `_raw_record` do eksportu.
8. Najpierw przygotuj i zapisz wszystkie pliki w katalogu tymczasowym pod output_dir.
   Dopiero po udanym przygotowaniu podmieniaj pojedyncze pliki docelowe.
9. Zaktualizuj `commerce_pipeline/pipeline.py`, aby po sprawdzeniu dat i raportu wywolal zapis.
   Nie importuj modulow z lekcji 04-07. `main.py` ma tylko importowac `run_lesson`,
   wywolywac ja przez `main()` i zawierac straznik uruchomienia.
10. Odczytaj wyniki ponownie. Porownaj wartosci, liczby wierszy, nazwy, typy,
    strefe UTC i zakaz null. Pokaz odczyt tylko `order_id` i `amount_cents`.

## Kryteria odbioru

Po `python main.py` pelny eksport ma 7 clean, 8 rejected i 3 wiersze raportu.
W clean platne zamowienia maja lacznie 41050 groszy i liczbe 5.
Raport: DE 3/29000, PL 1/12050, UNKNOWN 1/0, w tej kolejnosci.
Odczyt `1001` ma dac 12050 groszy oraz `2024-08-01T08:00:00+00:00`.
Nie moze powstac kolumna `__index_level_0__`, a `amount` nie nalezy do clean.
Raport obejmuje tylko paid, nie pending ani cancelled.

Wykonaj rowniez eksport do innego, nowego katalogu po wybraniu pustego okresu.
Clean i raport maja zero wierszy, ale identyczne schematy jak w pelnym eksporcie.
Odrzuty nadal maja 8 rekordow, bo wybor okresu nie zmienia ich klasyfikacji.
Osobno wykonaj probe pustej dostawy z sekcji 9: raw, clean i rejected maja zero wierszy,
a raport jest wyliczony z pustego clean. Wywolaj pelny walidator i zapis.
Oba Parquet maja zachowac schematy, a CSV ma zawierac sam poprawny naglowek.
To osobna proba warstwy walidacji i zapisu, nie wynik filtrowania pelnej dostawy.

## Proby bezpieczenstwa i diagnoza

- Uruchom kompletny blok z sekcji 10: brak kolumny, dodatkowa kolumna, null w kwocie,
  kwota typu float64 i raport DE zmieniony o grosz maja wywolac `ValueError`.
- Porownaj `read_bytes()` wszystkich trzech plikow przed i po kazdej nieudanej probie.
- Dodaj osobne proby statusu `refunded` i pustego statusu. Oba maja zostac odrzucone;
  poprawne `paid`, `pending` i `cancelled` pozostaja dozwolone.
- Sprawdz czas bez strefy oraz zmiane `ordered_at` na inna poprawna date ze strefa
  bez zmiany `ordered_at_utc`. Obie proby maja zostac odrzucone.
- Usun UNKNOWN z kopii raportu: walidator ma odrzucic wynik mimo sumy 41050 groszy.
- Sprawdz pelny walidator po usunieciu kolumny odrzutow, wstawieniu null w odrzutach,
  zmianie surowej kwoty z tekstu na liczbe oraz zmianie numerow na pokrywajace sie
  z clean lub niepokrywajace wszystkich raw. Kazda proba ma wywolac `ValueError`.
- Nie kieruj output_dir do data/raw i nie uzywaj nazw plikow zrodlowych jako wyjscia.
- Sprawdz blad odczytu nieistniejacego Parquet; nie zamieniaj go na pusta tabele.
- W osobnym katalogu testowym uzyj `unittest.mock.patch`, aby drugie wywolanie
  `commerce_pipeline.storage.os.replace` zglosilo `PermissionError`.
  Pierwsze wywolanie ma wykonac rzeczywista podmiane.
  Najpierw zapisz poprawny zestaw, a potem sprobuj zapisac zmieniony, nadal poprawny zestaw
  (np. zmien `customer_name` oraz kwote jednego zamowienia paid i przelicz raport).
  Test ma potwierdzic nowy clean oraz niezmienione bajty starych odrzutow i raportu.
  Poza tym katalogiem nie wykonuj symulacji awarii.

## Material do oddania

Oddaj `quality.py`, `storage.py`, aktualne `pipeline.py`, `main.py` oraz zapis kontroli wartosci i schematow.
Dolacz kod prob lub testow oraz ich wyniki: pelny eksport, pusty okres, pusta dostawa,
odrzucenie blednych danych, brak zmian po walidacji i blad drugiej podmiany.
Odpowiedzia sa kod i wyniki uruchomien; osobny opis pisemny nie jest wymagany.
