# Uzupelnienie projektu CSV: argparse i konfiguracja

Ten warsztat zachowuje dotychczasowy kod projektu. Aktualna, samodzielna lekcja znajduje sie [tutaj](../../teoria/06_argparse_pipeline.md).

[Zadanie do wykonania](zadanie_argparse_w_projekcie_csv.md)

Wracamy do projektu CSV z koncowej czesci Pandas, rozbudowanego wedlug uzupelnien [dat](daty_w_projekcie_csv.md), [Parquet](parquet_w_projekcie_csv.md), [Polars](polars_w_projekcie_csv.md) i [Pydantic](pydantic_w_projekcie_csv.md). Lekcje 02-05 sa samodzielnymi materialami i nie tworza tych modulow.

Projekt potrafi przygotowac i sprawdzic dane. Teraz oddzielimy ustawienia konkretnego uruchomienia od kodu przetwarzania. Nie zmieniamy statusow, sposobu liczenia pieniedzy ani zasad odrzucania.

## 1. Jaki problem rozwiazujemy?

Do tej pory sciezki byly zapisane w pipeline.py. Aby przetworzyc dostawe z innego katalogu albo zrobic raport za sierpien, trzeba bylo edytowac kod. Latwo zapomniec przywrocic stara date albo uruchomic projekt na zlym pliku.

Chcemy uruchamiac ten sam program tak:

```powershell
python main.py --orders data/raw/orders.csv --customers data/raw/customers.csv --output-dir data/out
```

A raport za sierpien tak:

```powershell
python main.py --orders data/raw/orders.csv --customers data/raw/customers.csv --output-dir data/out --start 2024-08-01 --end 2024-08-31
```

Teksty po nazwie main.py sa argumentami programu. --orders jest nazwa opcji, a data/raw/orders.csv jej wartoscia. Zmieniaja ustawienia jednego uruchomienia, nie zawartosc funkcji transformujacych.

CLI to interfejs wiersza polecen. Taki program mozna uruchomic recznie, z harmonogramu lub z innego procesu. Nie potrzebujemy do tego serwera HTTP.

## 2. Co zostaje w ktorym pliku?

| Plik w projekcie | Odpowiedzialnosc |
| --- | --- |
| commerce_pipeline/config.py | Obiekt ustawien i sprawdzenie, czy ustawienia maja sens razem. |
| commerce_pipeline/cli.py | Zamiana argumentow terminala na ustawienia. |
| commerce_pipeline/pipeline.py | Kolejnosc znanych etapow przetwarzania. |
| commerce_pipeline/reporting.py | Czytelne podsumowanie wyniku. |
| main.py w katalogu glownym | Wejscie do programu, wywolania i kod zakonczenia. |

Pozostale moduly zostaja z poprzednich lekcji: ingestion, transformations, dates, storage, schemas, quality, models i polars_report. Nie przenosimy ich funkcji do main.py.

Wszystkie kolejne bloki oznaczone nazwa pliku sa pelna zawartoscia tego pliku. Jesli plik juz istnieje, zastepujemy jego dotychczasowa wersje pokazana wersja. Plik __init__.py w pakiecie pozostaje.

## 3. Jak dziala argparse na malym przykladzie?

argparse jest czescia biblioteki standardowej, wiec nie wykonujemy pip install argparse.

Ten przyklad jest samodzielnym cwiczeniem w konsoli Pythona, nie plikiem produkcyjnym:

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--orders", required=True)
args = parser.parse_args(["--orders", "data/raw/orders.csv"])
print(args.orders)
```

Wynik to data/raw/orders.csv.

ArgumentParser tworzy obiekt opisujacy dozwolone opcje. add_argument dodaje jedna opcje. required=True wymaga jej podania. parse_args rozpoznaje argumenty i oddaje Namespace, czyli obiekt, ktorego atrybuty przechowuja odczytane wartosci.

Tutaj przekazalismy liste wprost, zeby zobaczyc mechanizm. Wywolanie parse_args bez listy odczytuje argumenty rzeczywistego uruchomienia z terminala.

Nie tworzymy parsera ani nie odczytujemy argumentow przy imporcie modulu. Biblioteka lub test moze chciec zaimportowac funkcje bez uruchamiania programu.

### Pierwsze uruchomienie z terminala

Teraz przechodzimy z konsoli do naszego projektu. Na chwile zastap commerce_pipeline/cli.py ponizszym pelnym modulem. Jesli plik jeszcze nie istnieje, utworz go.

```python
import argparse


def read_options(argv=None):
    parser = argparse.ArgumentParser()
    parser.add_argument("--orders", required=True)
    return parser.parse_args(argv)


def show_options(options) -> None:
    print(options.orders)
```

Zastap main.py tym punktem wejscia:

```python
from commerce_pipeline.cli import read_options, show_options


def main() -> None:
    options = read_options()
    show_options(options)


if __name__ == "__main__":
    main()
```

Uruchom z katalogu projektu:

```powershell
python main.py --orders data/raw/orders.csv
python main.py --help
```

Pierwsze polecenie wypisuje data/raw/orders.csv. Nie czyta jeszcze CSV: sprawdzamy tylko, czy wartosc z terminala trafila do programu. Drugie pokazuje pomoc. Uruchomienie bez --orders powinno zglosic brak wymaganego argumentu.

Mamy dzialajacy pierwszy krok. W dalszej czesci zastapimy oba pliki pelnymi wersjami, ktore zamiast wyswietlac sciezke przekaza ustawienia do pipeline'u.

## 4. Konfiguracja to nazwany zestaw ustawien

Tworzymy commerce_pipeline/config.py. Korzystamy ze znanego dataclass. frozen=True ma chronic ustawienia przed przypadkowym przypisaniem nowej wartosci po utworzeniu obiektu.

Najpierw zapisz w commerce_pipeline/config.py sam obiekt ustawien:

```python
from dataclasses import dataclass
from datetime import date
from pathlib import Path


@dataclass(frozen=True)
class PipelineConfig:
    orders_path: Path
    customers_path: Path
    output_dir: Path
    start: date | None = None
    end: date | None = None
```

W konsoli Pythona projektu sprawdz odczyt jednego pola:

```python
from pathlib import Path

from commerce_pipeline.config import PipelineConfig


config = PipelineConfig(
    orders_path=Path("data/raw/orders.csv"),
    customers_path=Path("data/raw/customers.csv"),
    output_dir=Path("data/out"),
)
print(config.orders_path)
print(config.start is None)
```

Wyniki to sciezka data/raw/orders.csv i True. Utworzony obiekt zbiera ustawienia, ale ta pierwsza wersja nie sprawdza jeszcze ich poprawnosci.

Opcje --start i --end oznaczaja pierwszy i ostatni dzien raportu wedlug UTC. Oba dni naleza do okresu: --end 2024-08-31 obejmuje caly 31 sierpnia UTC. Mozna podac tylko jedna granice. Bez obu wybieramy wszystkie poprawne zamowienia.

### Dokladamy kontrole konfiguracji

Dataclass nie sprawdza sam typow ani istnienia plikow. __post_init__ to metoda uruchamiana po przypisaniu pol przez wygenerowane __init__. Umiescimy w niej sprawdzenia wspolne dla terminala i testow.

Path.parents to kolekcja katalogow nadrzednych. Dla data/raw/orders.csv sa to m.in. data/raw i data. Katalog wynikowy data/out jest obok danych wejsciowych i jest dozwolony; data/raw albo data zawieraja wejscie, wiec je odrzucamy. Odrzucamy tez probe utworzenia katalogu wewnatrz sciezki pliku, np. orders.csv/child.

getattr(config, "orders_path") odczytuje to samo pole co config.orders_path. W petli pozwoli nam sprawdzic trzy pola sciezek bez kopiowania tej samej kontroli.

frozen=True blokuje zwykle przypisanie do pola. W trakcie inicjalizacji uzyjemy object.__setattr__, aby zapisac bezwzgledna wersje sciezki otrzymana z resolve(). To szczegolny krok inicjalizacji; poza nim konfiguracji nie zmieniamy.

Zastap teraz caly commerce_pipeline/config.py ponizsza wersja. Zachowuje te same piec pol i dodaje sprawdzenia:

```python
from dataclasses import dataclass
from datetime import date
from pathlib import Path


@dataclass(frozen=True)
class PipelineConfig:
    orders_path: Path
    customers_path: Path
    output_dir: Path
    start: date | None = None
    end: date | None = None

    def __post_init__(self) -> None:
        for name in ("orders_path", "customers_path", "output_dir"):
            value = getattr(self, name)
            if not isinstance(value, Path):
                raise ValueError(f"{name} must be a Path")
            object.__setattr__(self, name, value.resolve())
        for name in ("start", "end"):
            value = getattr(self, name)
            if value is not None and type(value) is not date:
                raise ValueError(f"{name} must be a calendar date")
        if self.start is not None and self.end is not None and self.start > self.end:
            raise ValueError("start must not be after end")
        inputs = (self.orders_path, self.customers_path)
        if any(not path.is_file() for path in inputs):
            raise ValueError("both input paths must be existing files")
        if inputs[0].samefile(inputs[1]):
            raise ValueError("orders and customers must be distinct files")
        if self.output_dir.exists() and not self.output_dir.is_dir():
            raise ValueError("output_dir must be a directory")
        for path in inputs:
            if path == self.output_dir or self.output_dir in path.parents or path in self.output_dir.parents:
                raise ValueError("output_dir must not contain an input file")
            for name in ("clean_orders.parquet", "rejected_orders.csv", "country_report.parquet"):
                target = self.output_dir / name
                if target.resolve() == path or (target.exists() and target.samefile(path)):
                    raise ValueError("an output must not overwrite an input")
```

orders_path i customers_path wskazuja dwa pliki wejsciowe, output_dir katalog wynikowy. start i end sa datami lub None. None oznacza brak ograniczenia z tej strony, a nie dzisiejszy dzien.

### Przejscie przez sprawdzanie ustawien

Petla po trzech nazwach sciezek pobiera kazda wartosc przez getattr(self, name). To odczyt atrybutu, gdy jego nazwa znajduje sie w zmiennej. Dla name rownego orders_path odpowiada self.orders_path.

resolve tworzy bezwzgledna, uporzadkowana sciezke i rozwiazuje dowiazania symboliczne. Samo resolve nie dowodzi istnienia pliku, dlatego pozniej jest is_file.

object.__setattr__ jest tutaj technicznym wyjatkiem uzytym wewnatrz inicjalizacji zamrozonego obiektu: zapisuje znormalizowana sciezke. Po inicjalizacji zwykly kod nie powinien zmieniac konfiguracji. Nie jest to funkcja do uzywania zamiast zwyklego przypisania w kazdej klasie.

Dla start i end dopuszczamy date albo None. datetime dziedziczy po date, ale tutaj wymagamy samego dnia bez godziny, wiec uzywamy type(value) is date. start pozniejszy niz end oznacza blad konfiguracji.

is_file wymaga istniejacego pliku, a nie katalogu o nazwie orders.csv. samefile sprawdza, czy dwie sciezki nie wskazuja faktycznie tego samego pliku.

Sprawdzamy tez kolizje wyjscia. Nie pozwalamy zapisac wynikow w katalogu zawierajacym nasze pliki wejsciowe ani nadpisac ich przez docelowe nazwy wynikow. Te kontrole zmniejszaja ryzyko pomylki; nie sa mechanizmem uprawnien systemowych ani gwarancja wobec rownoleglego zmieniania plikow przez inny proces.

## 5. Teksty z terminala zamieniamy na Path i date

Tworzymy commerce_pipeline/cli.py:

```python
import argparse
from datetime import date
from pathlib import Path

from .config import PipelineConfig


def _iso_date(value: str) -> date:
    try:
        result = date.fromisoformat(value)
        if result.isoformat() != value:
            raise ValueError("use YYYY-MM-DD")
        return result
    except ValueError as exc:
        raise argparse.ArgumentTypeError("expected ISO date YYYY-MM-DD") from exc


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Validate local commerce CSV and export Parquet")
    parser.add_argument("--orders", type=Path, required=True)
    parser.add_argument("--customers", type=Path, required=True)
    parser.add_argument("--output-dir", type=Path, required=True)
    parser.add_argument("--start", type=_iso_date)
    parser.add_argument("--end", type=_iso_date)
    return parser


def parse_args(argv=None) -> PipelineConfig:
    parser = build_parser()
    args = parser.parse_args(argv)
    try:
        return PipelineConfig(
            orders_path=args.orders,
            customers_path=args.customers,
            output_dir=args.output_dir,
            start=args.start,
            end=args.end,
        )
    except (ValueError, OSError) as exc:
        parser.error(str(exc))
```

Import from .config oznacza modul config z tego samego pakietu commerce_pipeline. Kropka odnosi sie do pakietu, a nie aktualnego katalogu terminala. Tego modulu nie uruchamiamy bezposrednio jako python commerce_pipeline/cli.py; uruchamiamy glowny main.py.

### Funkcja _iso_date

Terminal przekazuje tekst. date.fromisoformat zamienia poprawny zapis daty na obiekt date, np. date(2024, 8, 1).

Porownanie result.isoformat() != value pilnuje naszego formatu YYYY-MM-DD. Nie przyjmujemy innych zapisow, nawet jesli dana wersja Pythona umialaby je odczytac. Nie zgadujemy, czy 01/08/2024 oznacza sierpien czy styczen.

ArgumentTypeError pozwala argparse wyswietlic blad argumentu wraz ze sposobem uzycia. Poczatkowe podkreslenie w nazwie funkcji jest konwencja: pomocnik jest przeznaczony do uzytku wewnatrz modulu.

### Funkcja build_parser

type=Path przekazuje odczytany tekst do konstruktora Path. Ta konwersja nie otwiera pliku i nie sprawdza jego istnienia. Od tego jest PipelineConfig.

type=_iso_date przekazuje tekst do naszej funkcji. Bez tej opcji otrzymalibysmy string, a nie date.

--output-dir ma myslnik w terminalu, ale atrybut Namespace nazywa sie output_dir z podkresleniem. To normalne zachowanie argparse.

required=True dotyczy trzech sciezek. Dla --start i --end bez podania otrzymamy None. Nie dodajemy ukrytej zastepczej sciezki, jesli kursant pomyli nazwe pliku.

### Funkcja parse_args

Najpierw parser zamienia argumenty na obiekt args. Potem tworzymy PipelineConfig. Konwersja wartosci i sprawdzenie calego zestawu ustawien sa oddzielnymi odpowiedzialnosciami.

parser.error wyswietla komunikat do stderr i konczy obsluge argumentow kodem 2. W main przechwycimy ten SystemExit, aby funkcja main mogla zwrocic kod takze w tescie.

argv=None oznacza rzeczywiste argumenty terminala. W tescie mozemy przekazac liste, tak jak w malym przykladzie. Nie czytamy konfiguracji z dodatkowego .env w tej lekcji: sciezki i okres maja jedno jawne zrodlo. Hasel nie przekazywalibysmy argumentami, ktore moga zostac zapisane w historii terminala.

## 6. Pipeline sklada znane etapy

Plik commerce_pipeline/pipeline.py:

```python
import pandas as pd

from .config import PipelineConfig
from .dates import add_utc_dates, select_period
from .ingestion import read_customers, read_orders
from .models import validate_clean_orders
from .quality import validate_outputs, validate_selected_outputs
from .storage import write_outputs
from .transformations import build_country_report, enrich_orders, normalize_customers, normalize_orders


def run_pipeline(config: PipelineConfig) -> dict:
    raw = read_orders(config.orders_path)
    customer_raw = read_customers(config.customers_path)
    normalized, invalid = normalize_orders(raw)
    customers = normalize_customers(customer_raw)
    enriched, orphans = enrich_orders(normalized, customers)
    dated, bad_dates = add_utc_dates(enriched)
    clean = validate_clean_orders(dated)
    rejected = pd.concat([invalid, orphans, bad_dates], ignore_index=True).sort_values(
        "record_number", ignore_index=True
    )
    full_report = build_country_report(clean)
    validate_outputs(raw, clean, rejected, full_report)
    selected = select_period(clean, config.start, config.end)
    report = build_country_report(selected)
    validate_selected_outputs(selected, report)
    write_outputs(selected, rejected, report, config.output_dir)
    return {
        "raw_count": len(raw), "clean_count": len(clean), "rejected_count": len(rejected),
        "selected_count": len(selected), "out_of_period_count": len(clean) - len(selected),
        "paid_count": sum(int(value) for value in report["paid_orders_count"]),
        "paid_revenue_cents": sum(int(value) for value in report["paid_revenue_cents"]),
    }
```

run_pipeline nie pyta o argumenty terminala i nie drukuje pomocy. Dostaje juz gotowa konfiguracje, wiec mozna wywolac go takze z testu lub innego programu.

normalize_orders sprawdza pojedyncze dane i duplikaty. normalize_customers sprawdza slownik klientow. enrich_orders rozdziela pasujace zamowienia i te bez klienta. add_utc_dates oddziela bledne daty. validate_clean_orders pilnuje kontraktu z uzupelnienia Pydantic dla projektu CSV.

pd.concat laczy tabele odrzucen pionowo, czyli dodaje wiersze, a nie kolumny przez klucz. ignore_index=True tworzy nowy indeks. Potem sortujemy odrzucenia wedlug record_number, zachowujac numer pochodzenia mimo kolejnych etapow.

full_report i validate_outputs dotycza calej poprawnej dostawy. Dopiero potem select_period wybiera zakres. Dzieki temu poprawne dane spoza miesiaca nie znikaja z rozliczenia.

build_country_report wywolujemy ponownie dla wybranego okresu. validate_selected_outputs porownuje ten raport z selected. Nie porownuje selected + rejected do wszystkich raw, bo brakuje tam celowo pominietych poprawnych wierszy.

write_outputs jest na koncu. Blad wczesniejszego etapu nie powinien publikowac nowego raportu. Zapis plikow wykorzystuje mechanizm z uzupelnienia projektu CSV; nie staje sie przez to transakcja obejmujaca wszystkie pliki jednoczesnie.

W slowniku wyniku clean_count oznacza wszystkie poprawne rekordy, selected_count tylko wybrany okres. paid_count i paid_revenue_cents dotycza okresu. Sumujemy przez Python int, a nie konwertujemy kwot na float.

## 7. Wyswietlanie to osobna odpowiedzialnosc

Plik commerce_pipeline/reporting.py:

```python
def print_summary(result) -> None:
    units, cents = divmod(result["paid_revenue_cents"], 100)
    print(
        f"raw={result['raw_count']} clean={result['clean_count']} "
        f"rejected={result['rejected_count']} selected={result['selected_count']} "
        f"out_of_period={result['out_of_period_count']} paid={result['paid_count']} "
        f"paid_revenue={units}.{cents:02d}"
    )
```

divmod dzieli calkowita kwote przez 100, zwracajac czesc calkowita i reszte. Dla 41050 otrzymujemy 410 i 50. Dla 5 otrzymujemy 0 i 5.

Zapis cents:02d wyswietla liczbe calkowita z co najmniej dwiema cyframi i uzupelnia zerem z lewej strony. Kwota 5 groszy bedzie pokazana jako 0.05. To formatowanie wyniku, nie zmiana typu przechowywanej kwoty.

## 8. Main pozostaje cienkim wejsciem

Zastepujemy glowny main.py:

```python
import sys

from commerce_pipeline.cli import parse_args
from commerce_pipeline.pipeline import run_pipeline
from commerce_pipeline.reporting import print_summary


def main(argv=None) -> int:
    try:
        config = parse_args(argv)
    except SystemExit as exc:
        return int(exc.code)
    try:
        result = run_pipeline(config)
        print_summary(result)
    except (ValueError, OSError, OverflowError) as exc:
        print(f"Pipeline failed: {exc}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

main wywoluje trzy rzeczy: odczyt konfiguracji, pipeline i prezentacje. Nie ma tu petli po zamowieniach, konwersji dat ani agregacji.

SystemExit jest sposobem zakonczenia dzialania parsera: dotyczy zarowno --help z kodem 0, jak i blednych argumentow z kodem 2. Przechwycenie i zwrocenie kodu pozwala sprawdzac main w testach bez przerywania procesu pytest.

Drugi blok try dotyczy przewidywanych bledow przetwarzania. file=sys.stderr wysyla komunikat do strumienia bledow, a nie zwyklego wyniku. Nie przechwytujemy wszystkich mozliwych wyjatkow i nie udajemy sukcesu po nieoczekiwanym bledzie programisty.

raise SystemExit(main()) przekazuje kod zwrocony przez funkcje do systemu operacyjnego. Sam zapis main() wywolalby funkcje, ale zignorowal jej return 1.

Warunek __name__ == "__main__" uruchamia funkcje tylko przy bezposrednim uruchomieniu tego pliku. Import main nie odczytuje argumentow i nie przetwarza danych.

## 9. Uruchomienia kontrolne

Z katalogu glownego projektu:

```powershell
python main.py --help
python main.py --orders data/raw/orders.csv --customers data/raw/customers.csv --output-dir data/out
```

Pierwsze polecenie pokazuje pomoc i konczy sie kodem 0. Drugie powinno wypisac:

```text
raw=15 clean=7 rejected=8 selected=7 out_of_period=0 paid=5 paid_revenue=410.50
```

Nastepnie:

```powershell
python main.py --orders data/raw/orders.csv --customers data/raw/customers.csv --output-dir data/out --start 2024-08-01 --end 2024-08-31
```

Oczekiwane podsumowanie:

```text
raw=15 clean=7 rejected=8 selected=5 out_of_period=2 paid=3 paid_revenue=200.50
```

Wyniki z drugiego uruchomienia zastapia pliki wynikowe z pierwszego. Jezeli chcemy zachowac oba raporty, wskazujemy inne katalogi, np. data/out/all i data/out/2024-08. Nie dopisujemy starego raportu do nowego.

## 10. Bledne argumenty nie uruchamiaja przetwarzania

```powershell
python main.py
python main.py --orders missing.csv --customers data/raw/customers.csv --output-dir data/out
python main.py --orders data/raw/orders.csv --customers data/raw/customers.csv --output-dir data/out --start 2024-09-01 --end 2024-08-01
```

Kazde z tych polecen ma zakonczyc sie kodem 2. Pierwsze nie ma wymaganych opcji, drugie wskazuje brakujacy plik, trzecie ma odwrotny zakres.

Dla pliku istniejacego, ale z blednym naglowkiem, konfiguracja jest poprawna, a bledna jest dostawa: kod 1. Nie zamieniamy jej w pusta tabele z komunikatem „sukces”.

W PowerShell kod ostatniego programu odczytujemy przez:

```powershell
$LASTEXITCODE
```

W terminalu macOS lub Linux:

```bash
echo $?
```

Te polecenia wykonujemy od razu po badanym uruchomieniu, bo nastepny program moze nadpisac ostatni kod.

## 11. Katalog roboczy a lokalizacja skryptu

Sciezka wzgledna data/raw/orders.csv odnosi sie do biezacego katalogu terminala. W tej wersji jest to swiadomy wybor CLI: osoba uruchamiajaca wskazuje pliki wzgledem swojego katalogu albo podaje sciezki bezwzgledne.

Path(__file__).resolve().parent opisuje polozenie pliku z kodem, a Path.cwd() katalog roboczy procesu. Nie sa tym samym. Tutaj nie zamieniamy bez pytania argumentow na sciezki wzgledem skryptu.

Sciezke zawierajaca spacje ujmujemy w cudzyslow:

```powershell
python main.py --orders "C:/dane sklepu/orders.csv" --customers "C:/dane sklepu/customers.csv" --output-dir "C:/raporty sklepu"
```

To przyklad skladni; wskazane pliki musza istniec na naszym komputerze.

## 12. Co przekazujemy kolejnemu etapowi?

Mamy jedno miejsce sprawdzania ustawien, import bez skutkow ubocznych i kody zakonczenia przydatne dla automatyzacji. Lekcja 07 sprawdzi te zachowania testami, zamiast polegac na recznym ogladaniu terminala.

Argumenty terminala trafiaja do konfiguracji, konfiguracja steruje pipeline'em, a main.py przekazuje systemowi kod zakonczenia. W nastepnej lekcji sprawdzimy ten przeplyw automatycznymi testami.

## Dokumentacja

- [argparse: opcje i konwersja argumentow](https://docs.python.org/3/library/argparse.html).
- [Dataclass i __post_init__](https://docs.python.org/3/library/dataclasses.html).
- [Path, resolve i samefile](https://docs.python.org/3/library/pathlib.html).
