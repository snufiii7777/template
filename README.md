# python-template

мой шаблон на новых проектов uv ruff mypy precommit

##  создание

1. на github нажимаю use this template и сreate a new repository
2. git clone git@github.com:USERNAME/REPO.git
3. cd в папку
4. uv sync
5. uv run pre-commit install (делать в каждом новом клоне)

## как проверять памятка

- uv run ruff check 
- uv run ruff format --check 
- uv run mypy src
- uv run pre-commit run --all-files
