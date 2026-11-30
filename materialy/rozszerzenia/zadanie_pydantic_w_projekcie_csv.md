# Uzupelnienie projektu CSV: zadanie z Pydantic

[Warsztat projektowy](pydantic_w_projekcie_csv.md)

## Kontekst i punkt wyjscia

Kontynuuj projekt CSV po czesci projektowej Pandas i uzupelnieniach [dat](daty_w_projekcie_csv.md), [Parquet](parquet_w_projekcie_csv.md) oraz [Polars](polars_w_projekcie_csv.md). Samodzielne lekcje 02-04 nie tworza tych modulow.
Surowe CSV pozostaja niezmienne. Kwoty sa w PLN,
a amount_cents przechowuje calkowita liczbe groszy.
Pydantic sprawdza kontrakt po normalizacji, laczeniu z klientami i parsowaniu dat.
Blad tego kontraktu zatrzymuje przebieg przed zapisem.

## Kolejnosc pracy

1. Zainstaluj Pydantic 2 w srodowisku projektu przez `python -m pip install "pydantic>=2,<3"`.
2. Uruchom male przyklady konsolowe z lekcji, w tym jednopolowy field_validator.
3. Utworz commerce_pipeline/models.py. Sprawdz dobry i bledny rekord, zanim zmienisz quality.
4. Zastap commerce_pipeline/quality.py pelna wersja z lekcji, zachowujac kontrole tabel z uzupelnienia projektu CSV.
5. Zastap commerce_pipeline/pipeline.py wersja z lekcji. Main.py pozostaje punktem wejscia z samymi wywolaniami funkcji.
6. Uruchom `python main.py`, a nastepnie `python -X utf8 compare_reports.py`.
7. Wykonaj proby pustej tabeli i uszkodzonego statusu z sekcji 12. Zapisz je jako uruchamialne testy lub punkt kontrolny z asercjami.

## Kontrakt modeli i tabel

- RawOrder to TypedDict opisujacy piec tekstowych pol CSV: order_id, customer_id, status, amount, ordered_at. Record_number jest metadana ingestii.
- OrderInput dziedziczy BaseModel i ustawia strict=True, extra="forbid" oraz frozen=True.
- Model sprawdza order_id, customer_id, status, amount_cents i ordered_at_utc.
- ID sa juz znormalizowanymi dodatnimi identyfikatorami z cyfr ASCII. Zera wiodace pozostaja czescia tekstu.
- Status nalezy do paid/pending/cancelled. Nieznane statusy, pusty tekst i None sa bledami.
- Kwota jest int z przedzialu 0..10**12 wlacznie. Tekst, float, bool i None sa bledami.
- Czas jest datetime ze strefa i offsetem zero. Model sprawdza wartosc bez przeliczania strefy.
- validate_order_record(raw: dict) -> dict zwraca sprawdzony slownik.
- validate_clean_orders(clean) -> pd.DataFrame sprawdza piec pol w kazdym rekordzie i zwraca kopie tabeli bez mutowania wejscia.
- Brak wymaganej kolumny powoduje ValueError takze w pustej tabeli.
- Quality wymaga wszystkich CLEAN_COLUMNS i dopuszcza dodatkowo tylko _raw_record.
- Quality porownuje oryginalne ordered_at po parse_utc z ordered_at_utc.
- Quality zachowuje kontrole numerow rekordow, duplikatow ID i zgodnosci raportu.
- Rejected ma dokladne REJECT_COLUMNS, bez brakow wartosci; piec oryginalnych pol CSV pozostaje tekstem. Rejection_reason jest niepustym tekstem.
- Kontrola modelu dziala po add_utc_dates, przed raportem i zapisem oraz w quality na granicy eksportu.
- Blad modelu przerywa przebieg. Wadliwe rekordy CSV nadal trafiaja do rejected na dotychczasowych etapach.
- Importy projektu korzystaja z modulow etapow 01-05; konfiguracja i obsluga argumentow terminala dochodza w 07.

## Male przyklady do uruchomienia

W oddzielnym pliku cwiczeniowym lub testach zachowaj ponizsze proby.
Przyklady konsolowe nie zmieniaja schematow CSV ani publicznego modelu zamowienia.

1. TypedDict z NotRequired[str] dla email: slownik bez tego klucza, a nastepnie z adresem tekstowym. Sprawdz obecnosc klucza operatorem in.
2. Funkcja z adnotacja int wywolana z tekstem oraz dataclass z polem str utworzona z liczba. Sprawdz faktyczne wyniki wykonania.
3. PaymentExample z Literal i Field oraz AmountExample z field_validator: sukces i oczekiwany ValidationError, z kontrola loc i type.

## Sprawdzenia do zapisania w kodzie

- Poprawny rekord, w tym kwoty 0 i 10**12 oraz ID z zerami wiodacymi.
- ID zero, puste, z otaczajacymi spacjami i z cyframi spoza ASCII: blad.
- Status refunded, chargeback, pusty, None i PAID: blad.
- Kwoty -1 i 10**12 + 1: blad zakresu.
- Kwota tekstowa, float, bool i None: blad typu.
- Brak pola i dodatkowy klucz: odpowiednio missing i extra_forbidden.
- Czas bez strefy i z offsetem +02:00: blad; czas z offsetem zero: sukces.
- Pusta tabela utworzona z clean.iloc[0:0]: sukces validate_clean_orders, odrebna kopia.
- Ta sama pusta tabela po usunieciu kolumny status: ValueError.
- Niezmiennosc wejscia po walidacji przez pd.testing.assert_frame_equal.
- Rozbieznosc ordered_at i ordered_at_utc: blad quality, mimo poprawnego typu obu pol.
- Dodatkowa kolumna debug: blad quality; prywatne _raw_record jest dozwolone.
- Rejected bez kolumny amount, z None lub z liczba zamiast oryginalnego tekstu amount: blad quality.
- Uszkodzony status na kopii clean: ValidationError, write_outputs niewywolane i identyczne skroty trzech istniejacych eksportow.
- Nadal 15 raw, 7 clean, 8 rejected, 5 paid i 41050 groszy przychodu.
- Raport nadal zawiera DE 3/29000, PL 1/12050, UNKNOWN 1/0.
- Ponowne porownanie Polars i Pandas konczy sie komunikatem Raporty zgodne.

## Co oddac

Oddaj models.py, zaktualizowane quality.py i pipeline.py oraz main.py.
Dolacz uruchamialne testy lub punkt kontrolny z asercjami i wynik ich uruchomienia.
Dla oczekiwanych ValidationError sprawdzaj loc i type z errors().
Dolacz wydruk wersji Pythona i Pydantic oraz wyniki main.py i compare_reports.py.
Odpowiedz sklada sie z kodu i wynikow prob; osobny opis pisemny nie jest wymagany.
