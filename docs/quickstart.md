(quickstart)=

# Быстрый старт

Три сценария ниже ходят в учебный контур: `CdekClient("TEST")` подставляет учётные данные учебной среды и не требует договора.

Код города возвращает `location.city()`. Поле фильтра — `name`. В ответе название лежит в `full_name`.

## Клиент и подбор города

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter

client = CdekClient("TEST")

cities = client.location.city(CityFilter(name="Москва"))
for city in cities:
    print(city.full_name, city.code, city.country_code)
```

Боевой контур:

```python
client = CdekClient(account="your-account", secure="your-password", timeout=10.0)
```

`timeout` задаётся в секундах. Значение по умолчанию — `5.0`. Его можно сменить и после создания: `client.timeout = 30.0`.

## Расчёт по всем доступным тарифам

`TariffListRequest.set_city_codes()` и `set_package_weight()` заполняют адрес и одну упаковку. Вес передаётся в граммах. Срок доставки — `period_min` и `period_max`.

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter
from cdek.apps.tariff.requests import TariffListRequest

client = CdekClient("TEST")
origin = client.location.city(CityFilter(name="Москва"))[0]
destination = client.location.city(CityFilter(name="Санкт-Петербург"))[0]

request = TariffListRequest()
request.set_city_codes(origin.code, destination.code)
request.set_package_weight(2000)

for tariff in client.tariff.calc_list(request).get_codes():
    print(
        tariff.tariff_code,
        tariff.tariff_name,
        tariff.delivery_sum,
        tariff.period_min,
        tariff.period_max,
    )
```

## Заказ

`OrderRequest` требует `tariff_code` и `recipient`. У позиции товара обязательны `payment` и `weight`: модели с одним `name`, `ware_key`, `cost` и `amount` не проходят валидацию. `create()` возвращает `EntityResponse`; идентификатор сущности читается через `get_entry_uuid()`.

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter
from cdek.apps.models.contact import Contact
from cdek.apps.models.item import Item
from cdek.apps.models.location import OrderLocation
from cdek.apps.models.package import Package
from cdek.apps.order.requests import OrderRequest
from cdek.apps.tariff.requests import TariffListRequest

client = CdekClient("TEST")
origin = client.location.city(CityFilter(name="Москва"))[0]
destination = client.location.city(CityFilter(name="Санкт-Петербург"))[0]

quote = TariffListRequest()
quote.set_city_codes(origin.code, destination.code)
quote.set_package_weight(2000)
tariff_code = client.tariff.calc_list(quote).get_codes()[0].tariff_code

order = OrderRequest(
    number="TEST-ORDER-001",
    tariff_code=tariff_code,
    from_location=OrderLocation(code=origin.code, address="ул. Ленина, д. 1"),
    to_location=OrderLocation(code=destination.code, address="Невский проспект, д. 28"),
    sender=Contact(name="Отправитель", phones=[{"number": "+79991234567"}]),
    recipient=Contact(name="Получатель", phones=[{"number": "+79997654321"}]),
    packages=[
        Package(
            number="PACK-001",
            weight=2000,
            items=[
                Item(
                    name="Товар",
                    ware_key="SKU-001",
                    payment={"value": 0},
                    weight=500,
                    cost=1000,
                    amount=1,
                )
            ],
        )
    ],
)

print(client.order.create(order).get_entry_uuid())
```

## Дальше

- {doc}`usage` — справочник по областям API
- {doc}`examples` — несколько мест, дополнительные услуги и разбор webhook
- {ref}`API Reference <cdek>` — методы и модели из исходников
