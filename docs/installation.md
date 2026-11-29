(installation)=

# Установка

Пакет опубликован на [PyPI](https://pypi.org/project/cdek/).

## Требования

Нужен Python 3.10 или новее. Вместе с пакетом ставятся:

- `pydantic>=2.6,<3` — модели запросов и ответов
- `requests>=2.28` — HTTP

## Установка из PyPI

```bash
pip install cdek
```

## Установка из исходников

```bash
git clone https://github.com/xxp-odoo-erp/cdek.git
cd cdek
pip install -e .
```

Зависимости для разработки описаны группой `uv`, отдельного extra `dev` нет:

```bash
uv sync
```

Группа документации (Sphinx) подключается так:

```bash
uv sync --group docs
```

## Проверка

```bash
python -c "import cdek; print(cdek.__version__)"
```

Дальше — {doc}`quickstart`.
