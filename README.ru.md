[English](README.md) | Русский

<p align="center">
  <a href="https://github.com/xxp-odoo-erp">
    <img src="https://raw.githubusercontent.com/xxp-odoo-erp/cdek/main/docs/_static/xxp-logo.png" alt="XXP ERP Solutions" height="64">
  </a>
</p>

# CDEK

<p align="center">
  <a href="https://github.com/xxp-odoo-erp/cdek/actions/workflows/ci.yml?query=branch%3Amain">
    <img src="https://img.shields.io/github/actions/workflow/status/xxp-odoo-erp/cdek/ci.yml?branch=main&label=CI&logo=github&style=flat-square" alt="CI Status" >
  </a>
  <a href="https://cdek.readthedocs.io/ru/latest/">
    <img src="https://img.shields.io/readthedocs/cdek.svg?logo=read-the-docs&logoColor=fff&style=flat-square" alt="Documentation Status">
  </a>
  <a href="https://codecov.io/gh/xxp-odoo-erp/cdek">
    <img src="https://img.shields.io/codecov/c/github/xxp-odoo-erp/cdek.svg?logo=codecov&logoColor=fff&style=flat-square" alt="Test coverage percentage">
  </a>
</p>
<p align="center">
  <a href="https://pypi.org/project/cdek/">
    <img src="https://img.shields.io/pypi/v/cdek.svg?logo=python&logoColor=fff&style=flat-square" alt="PyPI Version">
  </a>
  <img src="https://img.shields.io/pypi/pyversions/cdek.svg?style=flat-square&logo=python&amp;logoColor=fff" alt="Supported Python versions">
  <img src="https://img.shields.io/pypi/l/cdek.svg?style=flat-square" alt="License">
</p>

Типизированный клиент Python для [CDEK API v2](https://apidoc.cdek.ru/). Тела запросов и ответов описаны моделями pydantic 2. Нужен Python 3.10 или новее.

Проект сопровождает [XXP](https://github.com/xxp-odoo-erp).

Руководства: <https://cdek.readthedocs.io/ru/latest/>.

## Установка

```bash
pip install cdek
```

Вместе с пакетом ставятся `pydantic` и `requests`.

## Быстрый старт

`CdekClient("TEST")` ходит в учебный контур СДЭК и не требует учётных данных договора.

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter

client = CdekClient("TEST")

cities = client.location.city(CityFilter(name="Москва"))
for city in cities:
    print(city.full_name, city.code, city.country_code)
```

Боевой клиент получает логин и пароль из кабинета интеграции СДЭК:

```python
client = CdekClient(account="your-account", secure="your-password", timeout=10.0)
```

## Возможности

- `client.order` создаёт, изменяет, читает и удаляет заказы, а также регистрирует отказ и клиентский возврат.
- `client.tariff` считает один тариф, считает все доступные тарифы и отдаёт тарифы договора.
- `client.office` возвращает список пунктов выдачи.
- `client.location` подбирает города и отдаёт регионы, населённые пункты, координаты и почтовые индексы.
- `client.webhook` управляет подписками. `parse_webhook` разбирает входящее событие.
- `client.invoice` и `client.barcode` запрашивают накладные и штрихкоды и скачивают PDF.
- `client.intake`, `client.agreement`, `client.payment` и `client.check` закрывают вызов курьера, договорённости о доставке, переводы наложенного платежа и чеки.

## Документация

- [Руководства](https://cdek.readthedocs.io/ru/latest/): установка, быстрый старт, использование, примеры, ошибки и справочник API, собранный из docstring.
- [Участие в разработке](CONTRIBUTING.md)
- [История изменений](CHANGELOG.md)
- [Безопасность](SECURITY.md)

## Лицензия

Apache-2.0. Текст лицензии: [LICENSE](LICENSE).
