# 05. Cwiczenia: typy i Pydantic

[Powrot do lekcji](../teoria/05_typowanie_i_pydantic.md)

Zestaw zawiera 10 zadan.

Odpowiedzia jest kod Python i wyniki dzialania. Nie buduj projektu, nie czytaj CSV i nie zapisuj plikow. Zadania 2-5 stopniowo rozbudowuja model Product; dane do prob sa podane ponizej. Nie zmieniaj danych wejsciowych.

## 1. Opis typu a dzialanie programu

Napisz funkcje show_price(price_grosze: int) -> str zwracajaca tekst z podana wartoscia. Wywolaj ja z 10000 oraz tekstem "blad" i wypisz wyniki.

Zdefiniuj tez TypedDict z wymaganym sku: str i opcjonalnym kluczem comment: str. Utworz slownik bez comment i wypisz jego faktyczny typ oraz wynik sprawdzenia obecnosci klucza.

Na koniec utworz dataclass z polem sku: str, przekaz do niego liczbe 7 i wypisz wartosc pola oraz jej faktyczny typ. To proby dzialania zwyklych adnotacji; nie dodawaj do nich recznej walidacji.

## 2. Model poprawnego produktu

Zbuduj Product jako model Pydantic 2. Wymagaj:

- sku: niepusty tekst.
- price_grosze: int z zakresu 0..1_000_000 wlacznie.
- category: tylko hardware, books albo service.
- stock: int wiekszy lub rowny 0.
- comment: tekst albo None; klucz mozna pominac.

Model ma odrzucac niezgodne typy bez konwersji int z tekstu, dodatkowe klucze i zwykle przypisanie nowej wartosci do pola gotowej instancji.

```python
good = {
    "sku": "0007",
    "price_grosze": 0,
    "category": "service",
    "stock": 0,
}
```

Sprawdz good i wypisz model jako zwykly slownik. Zachowaj zera wiodace w sku i obie poprawne wartosci zero.

## 3. Proby blednych danych

```python
base = {
    "sku": "0007",
    "price_grosze": 10000,
    "category": "hardware",
    "stock": 5,
}

cases = [
    dict(base, price_grosze="10000"),
    dict(base, price_grosze=10000.0),
    dict(base, price_grosze=True),
    dict(base, price_grosze=-1),
    dict(base, price_grosze=1_000_001),
    dict(base, stock=-1),
    dict(base, category="other"),
    dict(base, sku=""),
    dict(base, debug=True),
    {key: value for key, value in base.items() if key != "price_grosze"},
]
```

Sprawdz osobno kazdy rekord. Dla blednego wypisz jego numer oraz loc i type z listy bledow Pydantic. Wszystkie powyzsze proby maja byc odrzucone. Nie zamieniaj niepoprawnej wartosci na zero ani nie ignoruj klucza debug.

## 4. Wlasna regula dla SKU

Rozbuduj Product o walidator sku. Poza niepustym tekstem wymagaj, aby nie mial brzegowych bialych znakow i nie skladal sie z samych bialych znakow. Nie oczyszczaj go automatycznie: taki zapis ma byc bledem.

Na kopiach base z zadania 3 sprawdz sku rowne kolejno "0007", " 0007", "0007 ", "   " oraz pustemu tekstowi. Zapisz zaakceptowana wartosc bez usuwania zer wiodacych, a przy bledach pokaz nazwe pola.

## 5. Oddzielenie poprawnych i blednych produktow

```python
raw_products = [
    {"sku": "0001", "price_grosze": 10000, "category": "hardware", "stock": 5},
    {"sku": "0002", "price_grosze": 0, "category": "service", "stock": 0},
    {"sku": "0003", "price_grosze": "9000", "category": "books", "stock": 2},
    {"sku": " 0004", "price_grosze": 8000, "category": "hardware", "stock": 1},
    {"sku": "0005", "price_grosze": 7000, "category": "other", "stock": 4},
    {"sku": "0006", "price_grosze": 1500, "category": "books", "stock": 2, "comment": None},
]
```

Uzyj modelu z zadania 4. Przygotuj clean_products jako liste zwyklych slownikow oraz rejected_products z numerem rekordu liczonym od 1, kopia oryginalnego rekordu i lista bledow.

Kazdy rekord ma trafic dokladnie raz do jednego wyniku. Zachowaj kolejnosc wejsciowa. Nie odrzucaj poprawnych zer, nie naprawiaj tekstowej kwoty ani SKU ze spacjami. Wypisz zaakceptowane SKU i numery odrzutow. Sprawdz kodem, ze raw_products pozostalo bez zmian.

## 6. Pole mozliwe do pominiecia a pole dopuszczajace None

Uzywaj modelu Product z zadania 4 oraz base z zadania 3.

```python
optional_cases = [
    dict(base),
    dict(base, comment=None),
    dict(base, comment=""),
    dict(base, comment="ok"),
    dict(base, comment=123),
    dict(base, price_grosze=None),
    dict(base, stock=None),
    {key: value for key, value in base.items() if key != "sku"},
]
```

Sprawdz kazdy przypadek. Wypisz numery zaakceptowanych i odrzuconych rekordow, a dla poprawnych zwykle slowniki modelu.

Sprawdz osobno, jaka wartosc ma comment po pominieciu klucza. Brak wymaganej ceny nie moze stac sie zerem, a None w wymaganym stock nie moze oznaczac braku ograniczenia.

## 7. Ta sama kwota z konwersja i bez niej

```python
amount_cases = [
    {"price_grosze": "10000"},
    {"price_grosze": 10000.0},
    {"price_grosze": True},
    {"price_grosze": 10000},
    {"price_grosze": "bad"},
]
```

Zdefiniuj dwa male modele zawierajace tylko price_grosze: int z zakresem 0..1_000_000. Oba odrzucaja dodatkowe klucze. Pierwszy korzysta z domyslnej konwersji Pydantic, drugi z trybu strict.

Dla kazdego modelu wypisz numery przyjetych rekordow, odczytane wartosci i ich faktyczne typy oraz numery odrzutow. Nie czysc danych recznie przed sprawdzeniem i nie zakladaj, ze slowo int w obu modelach oznacza to samo zachowanie wobec tekstu, float i bool.

## 8. Kilka bledow w jednym rekordzie

```python
bad_product = {
    "sku": "0009 ",
    "price_grosze": -10,
    "category": "other",
    "stock": True,
    "comment": None,
    "debug": True,
}
```

Sprawdz rekord modelem Product z zadania 4. Przygotuj liste nazw blednych pol i odpowiadajacych im rodzajow bledow oraz ich laczna liczbe. Nie pokazuj tylko pierwszego bledu. Sprawdz kodem, ze poprawne comment=None nie zostalo uznane za problem.

Nie poprawiaj wartosci i nie usuwaj debug przed walidacja.

## 9. Zamrozony model i zwykly slownik

Utworz poprawny Product z base. Sprobuj zmienic price_grosze gotowego modelu zwyklym przypisaniem i sprawdz, ze operacja zostaje odrzucona, a cena pozostaje bez zmian.

Pobierz model jako slownik i tylko w tym slowniku zmien cene na 500. Utworz z niego nowy sprawdzony model. Pierwszy model ma nadal miec stara cene, drugi 500.

Na kolejnej kopii slownika ustaw -1 i pokaz, ze ponowna walidacja odrzuca cene. Sam slownik nie zglasza bledu przypisania. Nie zmieniaj base ani oryginalnej instancji, aby obejsc frozen.

## 10. Poprawny rekord nie gwarantuje unikalnego SKU

```python
inventory = [
    {"sku": "A", "price_grosze": 100, "category": "hardware", "stock": 1},
    {"sku": "B", "price_grosze": 0, "category": "service", "stock": 0},
    {"sku": "A", "price_grosze": 200, "category": "hardware", "stock": 2},
    {"sku": "C", "price_grosze": 100, "category": "books", "stock": True},
    {"sku": "C", "price_grosze": 300, "category": "books", "stock": 3},
]
```

Najpierw sprawdz kazdy rekord modelem Product z zadania 4. Dopiero wsrod rekordow, ktore przeszly walidacje, wykryj powtarzajace sie SKU. Odrzuc wszystkie wystapienia takiego SKU, nie tylko kolejne kopie.

Zwroc clean_products jako liste zwyklych slownikow i rejected_products z numerem rekordu liczonym od 1, kopia wejscia oraz reason: validation_error albo duplicate_sku. Dla bledu modelu zachowaj tez liste bledow Pydantic. Blad walidacji ma pierwszenstwo; wadliwy rekord nie rezerwuje SKU poprawnemu rekordowi.

Kazdy rekord ma trafic dokladnie raz do jednego wyniku. Zachowaj kolejnosc wejsciowa w obu wynikach i poprawne zerowe wartosci.

