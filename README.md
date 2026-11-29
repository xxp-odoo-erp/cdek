English | [Русский](README.ru.md)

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

Typed Python client for the [CDEK API v2](https://apidoc.cdek.ru/). Request and response bodies are pydantic 2 models. Python 3.10 or newer.

Maintained by [XXP](https://github.com/xxp-odoo-erp).

Guides are published in Russian: <https://cdek.readthedocs.io/ru/latest/>.

## Installation

```bash
pip install cdek
```

Runtime dependencies are `pydantic` and `requests`.

## Quickstart

`CdekClient("TEST")` uses the CDEK education environment and does not need contract credentials.

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter

client = CdekClient("TEST")

cities = client.location.city(CityFilter(name="Москва"))
for city in cities:
    print(city.full_name, city.code, city.country_code)
```

A production client takes the account and password from the CDEK integration cabinet:

```python
client = CdekClient(account="your-account", secure="your-password", timeout=10.0)
```

## Capabilities

- `client.order` creates, updates, fetches, and deletes orders, and registers a refusal or a client return.
- `client.tariff` quotes one tariff, quotes every available tariff, and lists the tariffs on the contract.
- `client.office` lists delivery points.
- `client.location` suggests cities and returns regions, localities, coordinates, and postal codes.
- `client.webhook` manages subscriptions. `parse_webhook` parses an inbound event.
- `client.invoice` and `client.barcode` request waybills and barcodes and download the PDF.
- `client.intake`, `client.agreement`, `client.payment`, and `client.check` cover courier intakes, delivery agreements, cash-on-delivery transfers, and receipts.

## Documentation

- [Guides](https://cdek.readthedocs.io/ru/latest/) (Russian): installation, quickstart, usage, examples, errors, and the API reference generated from docstrings.
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Security](SECURITY.md)

## License

Apache-2.0. See [LICENSE](LICENSE).
