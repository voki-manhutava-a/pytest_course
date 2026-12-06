# pytest_course

Учебный проект по автоматизации тестирования на **pytest**.
Тестируем учебное приложение **Cards** из книги Brian Okken, *Python Testing with pytest*, 2nd ed. (Pragmatic Bookshelf, 2022).

Cards — консольный менеджер задач (Typer + Rich + TinyDB) с API `cards.CardsDB` и моделью `cards.Card`.
Код приложения в `cards_proj/` взят из архива `bopytest2-code.zip` без изменений; все тесты в `tests/` написаны самостоятельно.

## Структура

```
pytest_course/
├── cards_proj/            # приложение Cards из кода книги
│   ├── pyproject.toml
│   └── src/cards/         # api.py, cli.py, db.py
├── tests/                 # автотесты
├── pytest.ini             # конфигурация pytest
└── requirements-dev.txt   # зависимости для тестов
```

## Установка (Windows, PowerShell)

Нужен Python 3.11.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -e ./cards_proj
pip install -r requirements-dev.txt
```

Проверка, что приложение работает:

```powershell
cards add "first card"
cards
```

## Запуск тестов

Из корня репозитория:

```powershell
pytest          # все тесты
pytest -v       # с именем и статусом каждого теста
```

## Темы курса

| # | Тема | Ветка | Главы книги 
|---|------|-------|-------------
| 1 | Установка и настройка | `topic/01-setup` | 1, 2, 8, 12, прил. A 
| 2 | Структура тестов | `topic/02-structure` | 2, 7, 8 
| 3 | Фикстуры | `topic/03-fixtures` | 3, 4 
| 4 | Ассерты | `topic/04-assert` | 2 
| 5 | Параметризация | `topic/05-parametrize` | 5, 16 
| 6 | Запуск и анализ результатов | `topic/06-run-and-report` | 1, 2, 6, 9, 13 
| 7 | Плагины и расширения | `topic/07-plugins` | 10, 14, 15 
