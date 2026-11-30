# 05. Typy i Pydantic: jak sprawdzac dane

[Cwiczenia](../zadania/05_typowanie_i_pydantic.md)

Przyklady wykonujemy kolejno w jednym pliku lub konsoli. Wszystkie dane sa zapisane w kodzie; nie potrzebujemy projektu, CSV ani DataFrame.

Korzystamy z Pythona 3.12+ i Pydantic 2:

```powershell
python -m pip install "pydantic>=2,<3"
```

## 1. Problem: zapis : int wyglada jak kontrola, ale nia nie jest

**Rozwiazanie:** odrozniamy opis typu od instrukcji, ktora rzeczywiscie sprawdza wartosc.

```python
def show_amount(amount_grosze: int) -> str:
    return f"{amount_grosze} groszy"


print(show_amount(12050))
print(show_amount("blad"))
```

Wynik to 12050 groszy oraz blad groszy. Python nie odrzucil tekstu, mimo adnotacji int.

amount_grosze: int opisuje oczekiwany typ argumentu, a -> str typ wyniku. Takie opisy pomagaja czytac kod i pozwalaja edytorowi lub analizatorowi typow ostrzegac o pomylkach. Same nie dodaja sprawdzania wartosci przy wywolaniu funkcji.

Sprawdzanie podczas dzialania programu nazywamy walidacja runtime. Mozemy napisac je warunkami albo skorzystac z biblioteki.

## 2. Problem: zwykle dict nie opisuje, jakie klucze sa wymagane

**Rozwiazanie:** TypedDict opisuje ksztalt slownika dla narzedzi analizujacych kod.

```python
from typing import NotRequired, TypedDict


class ContactData(TypedDict):
    customer_id: int
    email: NotRequired[str]


contact: ContactData = {"customer_id": 7}
print(type(contact).__name__)
print("email" in contact)
```

Wynik to dict oraz False. ContactData opisuje wymagane customer_id i opcjonalny klucz email. NotRequired oznacza mozliwosc pominiecia klucza, a nie automatyczna zgode na wartosc None.

Obiekt nadal jest zwyklym slownikiem. TypedDict nie zatrzyma programu, jesli dane z API maja zly typ albo brak wymaganego klucza. Taka niezgodnosc moze zostac zgloszona przez edytor; sprawdzenie danych wejsciowych wymaga osobnego mechanizmu.

## 3. Problem: dataclass tez nie sprawdza typow automatycznie

**Rozwiazanie:** traktujemy dataclass jako wygodny sposob tworzenia obiektu z polami, nie jako walidator.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ReportLabel:
    name: str


label = ReportLabel(name=123)
print(label.name)
print(type(label.name).__name__)
```

Wynik to 123 i int. Dataclass utworzyla obiekt, mimo ze name opisalismy jako str.

Zapis @dataclass nad klasa uruchamia narzedzie, ktore dodaje m.in. gotowa metode inicjalizacji pol. frozen=True blokuje zwykle przypisanie nowej wartosci do pola gotowego obiektu. Nie sprawdza jednak typu podanego podczas tworzenia. Niezmiennosc i poprawnosc danych to dwie rozne rzeczy.

## 4. Problem: chcemy, aby bledny typ zostal wykryty podczas uruchomienia

**Rozwiazanie:** Pydantic odczytuje opis pol modelu i sprawdza przekazane dane.

Model to klasa opisujaca wymagane dane. BaseModel dostarcza mechanizm ich sprawdzania, dlatego nasza klasa po nim dziedziczy. Nie piszemy tutaj wlasnego __init__.

Najpierw wazna cecha domyslnego dzialania: Pydantic moze konwertowac dane.

```python
from pydantic import BaseModel


class ParsedAmount(BaseModel):
    amount_grosze: int


converted = ParsedAmount.model_validate({"amount_grosze": "12050"})
print(converted.amount_grosze)
print(type(converted.amount_grosze).__name__)
```

Wynik to 12050 i int. model_validate sprawdzil slownik i utworzyl model, zamieniajac tekst na liczbe.

To bywa przydatne, ale nie zawsze tego chcemy. Jesli otrzymujemy juz przygotowane dane i nie dopuszczamy konwersji, wlaczamy tryb strict:

```python
from pydantic import BaseModel, ConfigDict, ValidationError


class StrictAmount(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    amount_grosze: int


try:
    StrictAmount.model_validate({"amount_grosze": "12050"})
except ValidationError:
    print("Oczekiwano liczby calkowitej, nie tekstu")
```

strict=True dla tego pola wymaga int: tekst "12050", float 12050.0 oraz bool True nie przejda. extra="forbid" odrzuca dodatkowe klucze, np. literowke amount_groszee, zamiast je pomijac.

Tryb strict nie znaczy, ze nigdy i dla zadnego typu nie nastapi zadna konwersja. Tutaj pokazujemy jego dzialanie dla int oraz walidacje slownikow Pythona.

## 5. Problem: poprawny typ nie wystarcza do poprawnego zamowienia

Liczba -1 jest int, a tekst refunded jest str. Nadal moga byc niedozwolone w naszych danych.

**Rozwiazanie:** poza typem okreslamy dozwolone wartosci i zakres.

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class Order(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)

    order_id: str = Field(min_length=1)
    status: Literal["paid", "pending", "cancelled"]
    amount_grosze: int = Field(ge=0, le=1_000_000_000)
    country: str | None = None


order = Order.model_validate({
    "order_id": "001001",
    "status": "paid",
    "amount_grosze": 0,
})

print(order.order_id)
print(order.model_dump())
```

Wynik:

```text
001001
{'order_id': '001001', 'status': 'paid', 'amount_grosze': 0, 'country': None}
```

- order_id jest wymaganym tekstem o dlugosci co najmniej 1. Zera wiodace pozostaja czescia ID.
- Literal wylicza dozwolone statusy. Nowy status, np. refunded, nie przejdzie bez zmiany regul.
- ge=0 oznacza kwote wieksza lub rowna zero, a le ogranicza ja od gory.
- country: str | None dopuszcza tekst albo None. Dopiero = None pozwala pominac ten klucz.
- Brak order_id, status lub amount_grosze jest bledem, bo te pola nie maja wartosci domyslnych. Field z ograniczeniami nie nadaje tutaj wartosci domyslnej.
- frozen=True blokuje zwykla zmiane pol gotowego modelu.
- model_dump zwraca zwykly slownik ze sprawdzonymi danymi.

Kwoty sa calkowitymi groszami, nie zlotymi. Zero jest poprawna wartoscia. country rowne pustemu tekstowi nadal spelnia typ str, a ID ze spacjami moze spelnic min_length: jesli chcemy tego zabronic, potrzebujemy dodatkowych regul.

## 6. Problem: chcemy wiedziec, ktore pola sa bledne

**Rozwiazanie:** przechwytujemy ValidationError i odczytujemy liste bledow.

```python
from pydantic import ValidationError

bad = {
    "order_id": "001002",
    "status": "refunded",
    "amount_grosze": "0",
    "debug": True,
}

try:
    Order.model_validate(bad)
except ValidationError as error:
    for issue in error.errors():
        print(issue["loc"], issue["type"])
```

Wynik:

```text
('status',) literal_error
('amount_grosze',) int_type
('debug',) extra_forbidden
```

loc wskazuje pole, a type rodzaj bledu. ('status',) jest jednoelementowa tupla opisujaca lokalizacje. errors() zwraca liste, bo jeden rekord moze miec kilka bledow.

Nie przechwytujemy kazdego wyjatku przez except: pass. ValidationError oznacza niezgodnosc danych z modelem; literowka w kodzie czy blad odczytu pliku to inne problemy. Zapisanie informacji o bledzie jest lepsze niz udawanie, ze rekord przeszedl kontrole.

## 7. Problem: nasza regula nie miesci sie w samym opisie typu

Nazwa klienta zlozona z samych spacji jest str, ale nie jest sensowna nazwa.

**Rozwiazanie:** dodajemy metode, ktora sprawdzi wlasny warunek.

```python
from pydantic import BaseModel, ConfigDict, ValidationError, field_validator


class Customer(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    name: str

    @field_validator("name")
    @classmethod
    def name_not_blank(cls, value: str) -> str:
        if not value.strip():
            raise ValueError("Nazwa nie moze byc pusta")
        return value


print(Customer.model_validate({"name": "Anna"}).name)

try:
    Customer.model_validate({"name": "   "})
except ValidationError as error:
    print(error.errors()[0]["loc"])
```

Wynik to Anna i ('name',).

Zapis z @ nad metoda nazywamy dekoratorem: tutaj rejestruje metode jako czesc sprawdzania danych. @field_validator("name") wskazuje pole. @classmethod sprawia, ze metoda otrzymuje klase jako cls, a nie konkretny obiekt jako self. Pydantic sam ja wywola.

Domyslnie ten walidator dziala po sprawdzeniu typu, wiec value jest juz tekstem. strip usuwa skrajne biale znaki, a warunek wykrywa pusty wynik. ValueError zostaje przez Pydantic dolaczony do ValidationError z nazwa pola.

return value zwraca zaakceptowana wartosc. Bez return metoda oddalaby None. Nie zmieniamy tutaj tekstu: " Anna " przejdzie z zachowaniem spacji, bo sprawdzamy tylko, czy nazwa nie jest pusta po oczyszczeniu.

## 8. Problem: jeden wadliwy rekord nie powinien zgubic pozostalych

**Rozwiazanie:** sprawdzamy rekordy osobno i zachowujemy informacje o odrzutach.

```python
raw_orders = [
    {"order_id": "001", "status": "paid", "amount_grosze": 12050},
    {"order_id": "002", "status": "paid", "amount_grosze": "0"},
    {"order_id": "003", "status": "pending", "amount_grosze": 0, "country": None},
    {"order_id": "004", "status": "refunded", "amount_grosze": 8000},
]

clean_orders = []
rejected_orders = []

for number, raw in enumerate(raw_orders, start=1):
    try:
        checked = Order.model_validate(raw)
    except ValidationError as error:
        rejected_orders.append({
            "record_number": number,
            "raw": raw.copy(),
            "errors": error.errors(),
        })
    else:
        clean_orders.append(checked.model_dump())

print([row["order_id"] for row in clean_orders])
print([row["record_number"] for row in rejected_orders])
```

Wynik to ['001', '003'] oraz [2, 4]. Tekstowa kwota "0" odpada, ale liczba 0 w pending jest poprawna. Walidacja poprawnosci zamowienia nie jest filtrem wybierajacym tylko paid.

model_validate tworzy sprawdzony obiekt; model_dump zamienia go na slownik. enumerate nadaje numer rekordu, a galaz else wykonuje sie tylko przy braku bledu. W odrzutach zachowujemy oryginalne wartosci i opis problemu. Wejscia nie zmieniamy.

Taki podzial jest decyzja tego cwiczenia. W innym programie blad moze wymagac zatrzymania calego zadania. Sam model nie rozstrzyga tej decyzji, nie wykrywa tez automatycznie powtorzonych ID ani nie sprawdza istnienia klienta w bazie.

## Ktore narzedzie do czego?

| Potrzeba | Narzedzie |
| --- | --- |
| Opis argumentu i wyniku funkcji | Adnotacje typow |
| Opis wymaganych kluczy slownika dla analizatora | TypedDict |
| Wygodny obiekt z polami | Dataclass |
| Sprawdzenie danych przy tworzeniu modelu | Pydantic BaseModel |
| Dozwolone wartosci i proste zakresy | Literal oraz Field, egzekwowane przez Pydantic |
| Wlasny warunek dotyczacy pola | field_validator |

Pydantic sprawdza rekord zgodnie z zapisanymi regulami. Nie zastapi poprawnej logiki obliczen, kontroli calej tabeli ani testow.

## Dokumentacja

- [Python: TypedDict](https://docs.python.org/3.12/library/typing.html#typing.TypedDict)
- [Python: dataclasses](https://docs.python.org/3.12/library/dataclasses.html)
- [Pydantic: modele](https://docs.pydantic.dev/latest/concepts/models/)
- [Pydantic: strict mode](https://docs.pydantic.dev/latest/concepts/strict_mode/)
- [Pydantic: pola](https://docs.pydantic.dev/latest/concepts/fields/)
- [Pydantic: walidatory](https://docs.pydantic.dev/latest/concepts/validators/)



