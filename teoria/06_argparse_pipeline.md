# 06. Argumenty terminala i konfiguracja programu

[Cwiczenia](../zadania/06_argparse_pipeline.md)

Pracujemy w osobnym, pustym katalogu, np. argparse_examples. Nie potrzebujemy projektu ani plikow z danymi. argparse i dataclasses sa czescia Pythona; nie instalujemy ich przez pip.

## 1. Problem: aby zmienic ustawienie, trzeba edytowac kod

Program ma wypisac imie podane przy uruchomieniu, a nie wpisane na stale w pliku.

**Rozwiazanie:** przekazujemy wartosc jako argument terminala.

Plik hello.py:

```python
# file: hello.py
import argparse


def main(argv=None) -> None:
    parser = argparse.ArgumentParser(allow_abbrev=False)
    parser.add_argument("--name", required=True, help="Name to display")
    args = parser.parse_args(argv)
    print(f"Hello, {args.name}")


if __name__ == "__main__":
    main()
```

Uruchom w terminalu, z katalogu zawierajacego plik:

```powershell
python hello.py --name Anna
python hello.py --name "Anna Kowalska"
python hello.py --help
```

Pierwsze dwa wyniki to Hello, Anna oraz Hello, Anna Kowalska. Cudzyslowy pozwalaja przekazac tekst ze spacja jako jedna wartosc. --help pokazuje dostepne opcje zamiast uruchamiac wlasciwe dzialanie.

ArgumentParser opisuje dozwolone argumenty. add_argument dodaje opcje, required=True wymaga podania wartosci, a parse_args odczytuje argumenty i zwraca obiekt Namespace. args.name jest atrybutem tego obiektu.

argv=None oznacza odczyt argumentow rzeczywistego uruchomienia. Z testu mozemy przekazac wlasna liste. allow_abbrev=False wymaga pelnych nazw opcji: --na nie zastapi --name.

Straznik __name__ pozwala zaimportowac plik bez odczytywania argumentow i wypisywania imienia. Polecenia python ... wpisujemy w terminalu, nie do pliku .py.

## 2. Problem: argumenty sa tekstem, a program potrzebuje liczb i wyboru trybu

**Rozwiazanie:** okreslamy konwersje, dopuszczone wartosci i wartosci domyslne.

Plik options.py:

```python
# file: options.py
import argparse


def read_options(argv=None):
    parser = argparse.ArgumentParser(allow_abbrev=False)
    parser.add_argument("--min-amount-grosze", type=int, default=0)
    parser.add_argument("--status", choices=["paid", "pending", "cancelled"], default="paid")
    parser.add_argument("--verbose", action="store_true")
    return parser.parse_args(argv)


if __name__ == "__main__":
    options = read_options()
    print(options.min_amount_grosze, options.status, options.verbose)
```

```powershell
python options.py
python options.py --min-amount-grosze 10000 --status pending --verbose
```

Wyniki: 0 paid False oraz 10000 pending True.

- type=int zamienia tekst argumentu na liczbe calkowita. Nie oznacza jeszcze kontroli, czy liczba jest nieujemna.
- default podaje wartosc przy braku opcji.
- choices dopuszcza tylko wymienione statusy, a nie dowolny tekst.
- action="store_true" tworzy flage: brak oznacza False, obecne --verbose oznacza True. Nie dopisujemy do niej tekstu True ani False.
- --min-amount-grosze w terminalu staje sie atrybutem min_amount_grosze w Pythonie.

## 3. Problem: sciezka z terminala nadal jest tylko napisem

**Rozwiazanie:** mozemy zamienic ja na Path, ale istnienie pliku to osobne sprawdzenie.

Samodzielny fragment w konsoli Pythona:

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser(allow_abbrev=False)
parser.add_argument("--input", type=Path, required=True)
args = parser.parse_args(["--input", "orders.csv"])

print(isinstance(args.input, Path))
print(args.input.name)
```

Wynik to True i orders.csv. Tutaj celowo przekazujemy liste do parse_args, zamiast odczytywac rzeczywisty terminal.

type=Path nie otwiera pliku ani nie sprawdza jego istnienia. Jesli program potrzebuje istniejacego pliku, musi dodatkowo sprawdzic np. args.input.is_file(). Nie zamieniamy brakujacego pliku na pusta, rzekomo poprawna dostawe.

## 4. Problem: ustawienia mieszaja sie z obliczeniami

**Rozwiazanie:** parser tworzy obiekt konfiguracji, a obliczenia dostaja gotowe ustawienia.

Plik report.py jest kompletnym, malym przykladem. Przetwarza cztery rekordy zapisane w kodzie; nie odczytuje zadnych plikow.

```python
# file: report.py
import argparse
from dataclasses import dataclass


@dataclass(frozen=True)
class ReportConfig:
    status: str
    min_amount_grosze: int = 0
    limit: int = 5

    def __post_init__(self) -> None:
        if self.status not in ("paid", "pending", "cancelled"):
            raise ValueError("Unsupported status")
        if type(self.min_amount_grosze) is not int or self.min_amount_grosze < 0:
            raise ValueError("Minimum amount must be a non-negative int")
        if type(self.limit) is not int or self.limit < 1:
            raise ValueError("Limit must be a positive int")


def read_config(argv=None) -> ReportConfig:
    parser = argparse.ArgumentParser(allow_abbrev=False)
    parser.add_argument("--status", choices=["paid", "pending", "cancelled"], default="paid")
    parser.add_argument("--min-amount-grosze", type=int, default=0)
    parser.add_argument("--limit", type=int, default=5)
    args = parser.parse_args(argv)
    try:
        return ReportConfig(args.status, args.min_amount_grosze, args.limit)
    except ValueError as error:
        parser.error(str(error))


def select_orders(orders: list[dict], config: ReportConfig) -> list[dict]:
    selected = [
        order for order in orders
        if order["status"] == config.status
        and order["amount_grosze"] >= config.min_amount_grosze
    ]
    return selected[:config.limit]


def main(argv=None) -> int:
    config = read_config(argv)
    orders = [
        {"order_id": 1, "status": "paid", "amount_grosze": 12050},
        {"order_id": 2, "status": "pending", "amount_grosze": 8000},
        {"order_id": 3, "status": "paid", "amount_grosze": 0},
        {"order_id": 4, "status": "paid", "amount_grosze": 25000},
    ]
    selected = select_orders(orders, config)
    print([order["order_id"] for order in selected])
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

ReportConfig zbiera ustawienia pod nazwami. frozen=True blokuje zwykle przypisanie do pol po utworzeniu obiektu.

__post_init__ wykonuje sie po przypisaniu pol przez wygenerowane __init__. Dataclass sama nie waliduje typow, dlatego zapisujemy warunki: minimum to nieujemny int, limit dodatni int, a status nalezy do listy dozwolonych. type(...) is int odrzuca tez bool. Kontrole dzialaja rowniez przy tworzeniu konfiguracji bez terminala.

read_config odczytuje teksty, zamienia liczby i tworzy konfiguracje. parser.error pokazuje problem jako blad argumentow. select_orders nie zna argparse: wybiera rekordy wedlug otrzymanych ustawien i zachowuje kolejnosc. [:config.limit] oznacza pierwsze pasujace rekordy, a nie najdrozsze.

Dane przykladu maja juz poprawne statusy i nieujemne calkowite grosze. Tu cwiczymy konfiguracje, nie czyszczenie rekordow. main laczy te kroki; zwrocone 0 oznacza poprawne zakonczenie skryptu.

## 5. Problem: chcemy sprawdzic dzialanie bez zgadywania

**Rozwiazanie:** uruchamiamy konkretne warianty i porownujemy wyniki.

```powershell
python report.py
python report.py --min-amount-grosze 10000
python report.py --min-amount-grosze 10000 --limit 1
python report.py --status pending
```

Wyniki kolejno: [1, 3, 4], [1, 4], [1], [2]. Paid o kwocie zero pozostaje przy domyslnym minimum 0.

Konfiguracje mozna tez sprawdzic z konsoli w tym samym katalogu:

```python
from report import ReportConfig, read_config, select_orders

config = read_config(["--status", "paid", "--limit", "1"])
print(config.limit)
print(select_orders([], config))
```

Wyniki to 1 i []. Import nie uruchamia raportu. Funkcje mozna wywolac z innego kodu bez udawania terminala.

## 6. Problem: bledna opcja nie moze uruchomic programu z przypadkowymi ustawieniami

**Rozwiazanie:** nie ignorujemy nieznanych opcji ani blednych wartosci.

```powershell
python hello.py
python report.py --status refunded
python report.py --limit 0
python report.py --min-amount-grosze -1
python report.py --limit abc
python report.py --unknown test
```

Kazde polecenie ma zglosic blad i zakonczyc proces kodem 2. Nie powinno wypisac listy wybranych ID. --help konczy sie kodem 0; poprawne wykonanie report.py rowniez daje 0.

Kod zakonczenia mozemy sprawdzic rowniez z Pythona, uruchamiajac osobny proces:

```python
import subprocess
import sys

completed = subprocess.run(
    [sys.executable, "report.py", "--limit", "0"],
    capture_output=True,
    text=True,
    check=False,
)
print(completed.returncode)
print(completed.stdout == "")
```

Wynik to 2 i True. sys.executable wybiera ten sam interpreter, a subprocess.run uruchamia skrypt. capture_output przechwytuje stdout i stderr, text=True daje tekst, a check=False pozwala samemu ocenic oczekiwany kod 2. Liste argumentow przekazujemy bez shell=True.

| Ustawienie | Co sprawdza? |
| --- | --- |
| required=True | Czy wymagana opcja zostala podana. |
| type=int lub type=Path | Jak odczytac tekst argumentu. |
| choices | Czy wartosc nalezy do jawnej listy. |
| Warunki konfiguracji | Czy ustawienia spelniaja reguly, np. limit > 0. |

Dla skryptu uruchamianego automatycznie blad powinien byc widoczny. Nie ukrywamy go przez except: pass ani przez zwrocenie kodu sukcesu.

## Dokumentacja

- [Python: argparse](https://docs.python.org/3.12/library/argparse.html)
- [Python: dataclasses](https://docs.python.org/3.12/library/dataclasses.html)
- [Python: Path](https://docs.python.org/3.12/library/pathlib.html)

