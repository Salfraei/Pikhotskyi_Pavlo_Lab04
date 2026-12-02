# Статична перевірка типів: ЛР №4

Для Windows Python 3.12 після `pip install -e ".[dev]"`:

```powershell
.\.venv\Scripts\python.exe -m mypy --strict src/student_manager/lab04
.\.venv\Scripts\python.exe -m mypy --strict typecheck_examples/broken_types.py
.\.venv\Scripts\python.exe -m mypy --strict typecheck_examples/fixed_types.py
```

У `broken_types.py` навмисно показано 3 статичні несумісності:
`str` замість `int` в `ExperimentPayload`, `str` замість `Researcher`
у конструкторі `Experiment`, `Researcher` замість `Experiment` у generic repository.
У `fixed_types.py` ці значення замінено на типізовані об'єкти.

Ці приклади НЕ входять до тестового чи основного запуску застосунку.
Результат запуску `mypy` слід перевірити в середовищі, де пакет доступний;
запуск Python unit tests сам по собі не є статичною перевіркою типів.
