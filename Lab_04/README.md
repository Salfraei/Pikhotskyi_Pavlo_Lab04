# Experiment Manager — Lab 04

## Description

**Професійний Python. Лабораторна робота №4, варіант №15.**
Об'єктно-орієнтована система обліку результатів наукових експериментів:
`Experiment`, `Measurement`, `Researcher`, `ExperimentResult`, `ExperimentSeries`.
Проєкт продовжує ЛР №1–3 і зберігає їхні модулі у `src/student_manager/`.

Реалізовано інкапсуляцію, перевірку значень, `@property`, композицію й
наслідування з `super()`, `dataclass(frozen=True, slots=True)`, ABC, Protocol,
`TypeVar`, generic repository, `TypedDict`, DI, стратегії аналізу, CSV-експорт.

## Requirements

Windows 10/11; **Python 3.12** (або Python 3.11+); VS Code + PowerShell.
Зовнішня база даних і мережеві сервіси для запуску не потрібні.

## Installation

Усі команди виконувати **всередині `Lab_04/`**, де лежить `pyproject.toml`:

```powershell
cd "D:\Labs\prof PY\Pikhotskyi_Pavlo_Lab04\Lab_04"
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Після активації середовища альтернативна команда: `python -m student_manager.lab04.main`.

Не потрібно запускати `.venv\Scripts\Activate.ps1`: використовується
прямий шлях до інтерпретатора в `.venv`.

## Run

Демонстрація предметної моделі:

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab04.main
```

Пошук, фільтрація, експорт:

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab04.main --researcher "Іваненко" --min-result 20 --max-result 25 --export results/lab04_report.csv
```

Автоматичні тести **після встановлення пакета**:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Статична перевірка **саме коду ЛР №4** (без навмисно помилкових прикладів):

```powershell
.\.venv\Scripts\python.exe -m mypy --strict src/student_manager/lab04
```

Навмисні помилки типізації та виправлений варіант:

```powershell
.\.venv\Scripts\python.exe -m mypy --strict typecheck_examples/broken_types.py
.\.venv\Scripts\python.exe -m mypy --strict typecheck_examples/fixed_types.py
```

Для наскрізної демонстрації попередніх робіт:

```powershell
.\.venv\Scripts\python.exe -m student_manager.main
.\.venv\Scripts\python.exe -m student_manager.lab02.main --mode demo
.\.venv\Scripts\python.exe -m student_manager.lab03.main --mode demo
```

## Project structure

```text
Lab_04/
├── .gitignore
├── .gitattributes
├── README.md
├── pyproject.toml
├── src/student_manager/
│   ├── main.py, models.py, services.py, ...
│   ├── lab02/  (попередні функції)
│   ├── lab03/  (потоковий конвеєр)
│   └── lab04/
│       ├── models.py
│       ├── value_objects.py
│       ├── protocols.py
│       ├── repositories.py
│       ├── analytics.py
│       ├── services.py
│       ├── exporters.py
│       ├── dto.py
│       ├── design_experiments.py
│       └── main.py
├── tests/
├── typecheck_examples/
├── data/
├── results/
└── report/Pikhotskyi_Pavlo_Lab04_V15.pdf
```

У корені GitHub репозиторію очікується **лише каталог `Lab_04/`**.
Звіт має лежати за точним шляхом `Lab_04/report/Pikhotskyi_Pavlo_Lab04_V15.pdf`.

## Author

Студент: **Піхоцький Павло**  
Група: **ФеП-31**  
Викладач: **Свелеба Сергій Андрійович**  
variant: **15**
