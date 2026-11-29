(examples)=

# Примеры

Три сценария, которых нет в {doc}`quickstart` и {doc}`usage`: несколько мест в одном заказе, дополнительные услуги и разбор входящего вебхука. Общий каркас заказа и обязательные поля `Item` описаны в быстром старте.

Учебный клиент и коды городов:

```python
from cdek import CdekClient
from cdek.apps.location.filters import CityFilter
from cdek.apps.tariff.requests import TariffListRequest

client = CdekClient("TEST")
origin = client.location.city(CityFilter(name="Москва"))[0]
destination = client.location.city(CityFilter(name="Санкт-Петербург"))[0]

quote = TariffListRequest()
quote.set_city_codes(origin.code, destination.code)
quote.set_package_weight(4000)
tariff_code = client.tariff.calc_list(quote).get_codes()[0].tariff_code
```

Дальнейшие фрагменты используют `client`, `origin`, `destination` и `tariff_code`.

## Несколько мест

У каждой упаковки свой номер, вес в граммах и габариты в сантиметрах. У каждой позиции есть `payment` и `weight`.

```python
from cdek.apps.models.contact import Contact
from cdek.apps.models.item import Item
from cdek.apps.models.location import OrderLocation
from cdek.apps.models.package import Package
from cdek.apps.order.requests import OrderRequest

order = OrderRequest(
    number="MULTI-PACK-001",
    tariff_code=tariff_code,
    from_location=OrderLocation(code=origin.code, address="ул. Складская, 1"),
    to_location=OrderLocation(code=destination.code, address="Невский пр., 28"),
    sender=Contact(
        name="ООО Магазин",
        company="ООО Магазин",
        email="sender@example.com",
        phones=[{"number": "+79991234567"}],
    ),
    recipient=Contact(
        name="Иван Иванов",
        email="recipient@example.com",
        phones=[{"number": "+79997654321"}],
    ),
    packages=[
        Package(
            number="PACK-001",
            weight=1500,
            length=20,
            width=15,
            height=10,
            items=[
                Item(
                    name="Товар 1",
                    ware_key="SKU-001",
                    payment={"value": 0},
                    weight=400,
                    cost=500,
                    amount=1,
                )
            ],
        ),
        Package(
            number="PACK-002",
            weight=2500,
            length=30,
            width=20,
            height=15,
            items=[
                Item(
                    name="Товар 2",
                    ware_key="SKU-002",
                    payment={"value": 0},
                    weight=800,
                    cost=1000,
                    amount=2,
                )
            ],
        ),
    ],
)

print(client.order.create(order).get_entry_uuid())
```

## Дополнительные услуги

Коды услуг перечислены в `cdek.constants.SERVICE_CODES`. На заказе услуга — это `AdditionalService`: список записывается в `order.services` до `client.order.create()`. В калькуляторе по коду тарифа — `CalcAdditionalService`; параметр страхования передаётся строкой. Отдельной суммы услуг в ответе калькулятора нет: смотрите `result.services`, `delivery_sum` и `total_sum`.

```python
from cdek.apps.models.order import AdditionalService
from cdek.apps.models.package import CalcPackage
from cdek.apps.tariff.requests import (
    CalcAdditionalService,
    CalculatorLocation,
    TariffCodeRequest,
)

order.services = [
    AdditionalService(code="INSURANCE", parameter="1000"),
    AdditionalService(code="SMS"),
    AdditionalService(code="CALL"),
]

result = client.tariff.calc(
    TariffCodeRequest(
        tariff_code=tariff_code,
        from_location=CalculatorLocation(code=origin.code),
        to_location=CalculatorLocation(code=destination.code),
        packages=[CalcPackage(weight=2000)],
        services=[CalcAdditionalService(code="INSURANCE", parameter="1000")],
    )
)
print(result.delivery_sum, result.total_sum)
for service in result.services or []:
    print(service.code, service.total_sum)
```

## Входящий вебхук

`parse_webhook` принимает `dict`, строку или `bytes` и возвращает модель конкретного типа. Конверт `ORDER_STATUS` ниже совпадает с полями `OrderStatusAttributes`. Ветка `DELIV_AGREEMENT` показана для того же разбора: у этого события дата и окно доставки лежат в `date`, `time_from` и `time_to`.

```python
from cdek.apps.webhook import (
    DelivAgreementEvent,
    OrderStatusEvent,
    WebhookType,
    parse_webhook,
)

payload = {
    "type": "ORDER_STATUS",
    "date_time": "2023-11-28T07:44:45+0000",
    "uuid": "72753031-1820-4f99-9240-aab139f05ca5",
    "attributes": {
        "is_return": False,
        "is_reverse": False,
        "is_client_return": False,
        "cdek_number": "1100285492",
        "number": "17011574744791",
        "related_entities": [],
        "code": "RECEIVED_AT_SHIPMENT_WAREHOUSE",
        "status_code": "3",
        "status_date_time": "2023-11-28T07:44:45+0000",
        "city_name": "Новосибирск",
        "city_code": "270",
        "deleted": False,
    },
}

event = parse_webhook(payload)

match event.type:
    case WebhookType.ORDER_STATUS:
        assert isinstance(event, OrderStatusEvent)
        print(
            event.attributes.cdek_number,
            event.attributes.code,
            event.attributes.city_name,
        )
    case WebhookType.DELIV_AGREEMENT:
        assert isinstance(event, DelivAgreementEvent)
        print(
            event.attributes.delivery_uuid,
            event.attributes.date,
            event.attributes.time_from,
            event.attributes.time_to,
        )
    case _:
        print(event.type, event.uuid)
```
