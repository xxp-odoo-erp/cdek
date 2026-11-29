(usage)=

# Использование

После {doc}`installation` клиент создаётся так:

```python
from cdek import CdekClient

client = CdekClient("TEST")
client = CdekClient(account="your-account", secure="your-password", timeout=10.0)
```

`"TEST"` переключает базовый URL на учебный контур `https://api.edu.cdek.ru/v2/` и подставляет учебные учётные данные. Любая другая строка `account` идёт в боевой контур `https://api.cdek.ru/v2/`. `timeout` — общий таймаут HTTP в секундах, по умолчанию `5.0`. Атрибут `client.timeout` можно изменить позже.

Полный заказ с одной упаковкой разобран в {doc}`quickstart`. Ниже — остальные вызовы по областям. Код города берите из `location.city()`: числовые коды СДЭК и коды КЛАДР относятся к разным справочникам.

## Заказы

Создание, чтение, изменение и удаление живут в `client.order`.

### Создание

`OrderRequest` требует `tariff_code` и `recipient`. У `Item` обязательны `payment` и `weight` (граммы), помимо `name`, `ware_key`, `cost` и `amount`. `create()` возвращает `EntityResponse`.

```python
response = client.order.create(order)
order_uuid = response.get_entry_uuid()
```

Состав `order` — в {doc}`quickstart`. Несколько упаковок и дополнительные услуги — в {doc}`examples`.

### Чтение

```python
by_uuid = client.order.get_by_uuid(order_uuid)
by_track = client.order.get_by_cdek_number("1100285492")
by_shop_number = client.order.get_by_im_number("TEST-ORDER-001")
```

Ответ — `OrderEntityResponse`. Статусы лежат в `entity.statuses`. У статуса есть машинный `code` и локализованное `name`. Сравнивать доставку удобнее по `code`.

```python
status = by_uuid.entity.statuses[0]
print(status.code, status.name)
```

### Изменение и удаление

`OrderUpdateRequest` тоже требует `recipient`: поле унаследовано как обязательное.

```python
from cdek.apps.models.contact import Contact
from cdek.apps.order.requests import OrderUpdateRequest

client.order.update(
    OrderUpdateRequest(
        uuid=order_uuid,
        recipient=Contact(name="Новое имя", phones=[{"number": "+79999999999"}]),
    )
)
client.order.delete(order_uuid)
```

`delete()` отменяет заказ, который ещё не ушёл в доставку. Для уже сданного заказа есть два других вызова.

### Отказ и клиентский возврат

```python
client.order.refusal(order_uuid)
client.order.client_return(order_uuid, tariff_code)
```

`refusal(uuid)` регистрирует отказ от получения. Для заказа в статусе «создан», который не планируется к отгрузке, нужен `delete()`: отказ по такому заказу попадает в акт оказанных услуг. `client_return(uuid, tariff_code)` регистрирует клиентский возврат на указанном тарифе.

## Тарифы

### Все доступные тарифы для посылки

Вес упаковки — в граммах. Список лежит в `tariff_codes`. Пустой ответ `get_codes()` превращает в `[]`. Срок — `period_min` и `period_max`.

```python
from cdek.apps.tariff.requests import TariffListRequest

request = TariffListRequest()
request.set_city_codes(origin.code, destination.code)
request.set_package_weight(2000)

for tariff in client.tariff.calc_list(request).get_codes():
    print(
        tariff.tariff_code,
        tariff.delivery_sum,
        tariff.period_min,
        tariff.period_max,
    )
```

`origin` и `destination` — элементы ответа `location.city()`. См. {doc}`quickstart`.

### Один тариф

Итог — `delivery_sum` и `total_sum`, срок — `period_min` и `period_max`. Стоимость каждой дополнительной услуги приходит списком `services` (`code`, `sum`, `total_sum`).

```python
from cdek.apps.models.package import CalcPackage
from cdek.apps.tariff.requests import (
    CalcAdditionalService,
    CalculatorLocation,
    TariffCodeRequest,
)

result = client.tariff.calc(
    TariffCodeRequest(
        tariff_code=tariff_code,
        from_location=CalculatorLocation(code=origin.code),
        to_location=CalculatorLocation(code=destination.code),
        packages=[CalcPackage(weight=2000)],
        services=[CalcAdditionalService(code="INSURANCE", parameter="1000")],
    )
)
print(result.delivery_sum, result.total_sum, result.period_min, result.period_max)
for service in result.services or []:
    print(service.code, service.sum, service.total_sum)
```

### Тарифы договора

`tariff.all()` возвращает `TariffAvailableResponse`. Список читается из `tariff_codes` или через `get_codes()`. Код тарифа лежит в `delivery_modes`.

```python
available = client.tariff.all()
for tariff in available.get_codes():
    codes = [
        mode.tariff_code
        for mode in tariff.delivery_modes or []
        if mode.tariff_code is not None
    ]
    print(tariff.tariff_name, codes)
```

## Пункты выдачи

`office.get()` возвращает словарь с ключами `result` и `headers`. Адрес и город лежат в `location`, код пункта — в `code`, режим работы — в `work_time`.

```python
from cdek.apps.office.filters import OfficeFilter

found = client.office.get(OfficeFilter(city_code=origin.code, type="PVZ"))
for office in found["result"]:
    print(office.code, office.location.city, office.location.address, office.work_time)
```

`type` принимает `"PVZ"`, `"POSTAMAT"` или `"ALL"` (значение по умолчанию). Заголовки ответа, имена которых начинаются с `X-`, лежат в `found["headers"]`.

## Локации

### Подбор по названию

Фильтр подсказок — `CityFilter(name=...)`. Элемент ответа содержит `full_name`, `code` и `country_code`.

```python
from cdek.apps.location.filters import CityFilter

for city in client.location.city(CityFilter(name="Мос")):
    print(city.full_name, city.code, city.country_code)
```

### Регионы

Код региона — `region_code`.

```python
for region in client.location.regions():
    print(region.region, region.region_code)
```

### Список городов

`location.cities()` возвращает другой тип: у элемента есть `city`, `region`, `country` и `code`. `CityListFilter.city` должен совпасть с названием целиком. `region_code` — код региона СДЭК из `location.regions()`. Код КЛАДР передаётся в `kladr_region_code`.

```python
from cdek.apps.location.filters import CityListFilter

for city in client.location.cities(CityListFilter(city="Новосибирск")):
    print(city.city, city.code, city.region, city.country)
```

### Координаты и индексы

`location.coordinates()` возвращает город: в элементе есть `city` и `code`.

```python
from cdek.apps.location.filters import CoordinatesFilter, ZipFilter

for place in client.location.coordinates(
    CoordinatesFilter(latitude=55.7558, longitude=37.6173)
):
    print(place.city, place.code)

for entry in client.location.zip(ZipFilter(city_code=origin.code)):
    print(entry.code, entry.postal_code)
```

## Валюты

`client.currency` хранит локальное соответствие символьного кода и числового кода СДЭК. `get()` принимает строку и возвращает `int`. `all()` возвращает `list[int]`. Неизвестный код поднимает `CdekRequestException`.

```python
client.currency.get("RUB")  # 1
client.currency.all()
```

## Вебхуки

Подписка создаётся парой `type` и `url`. Идентификатор новой подписки — `get_entry_uuid()`.

```python
from cdek.apps.webhook import WebhookRequest, WebhookType

created = client.webhook.set(
    WebhookRequest(url="https://example.com/webhook", type=WebhookType.ORDER_STATUS)
)
print(created.get_entry_uuid())

for webhook in client.webhook.all():
    print(webhook.type, webhook.url, webhook.uuid)

client.webhook.delete(str(created.get_entry_uuid()))
```

СДЭК присылает POST с конвертом `{type, date_time, uuid, attributes}`. Тело (`dict`, `str` или `bytes`) разбирает `parse_webhook`. Поддерживаемые типы: `ORDER_STATUS`, `ORDER_MODIFIED`, `PRINT_FORM`, `DOWNLOAD_PHOTO`, `PREALERT_CLOSED`, `ACCOMPANYING_WAYBILL`, `OFFICE_AVAILABILITY`, `DELIV_PROBLEM`, `DELIV_AGREEMENT`, `COURIER_INFO`, `RECEIPT`.

```python
from cdek.apps.webhook import (
    OrderStatusEvent,
    PrintFormEvent,
    WebhookType,
    parse_webhook,
)

event = parse_webhook(payload)

if event.type == WebhookType.ORDER_STATUS:
    assert isinstance(event, OrderStatusEvent)
    print(event.attributes.cdek_number, event.attributes.code)
elif event.type == WebhookType.PRINT_FORM:
    assert isinstance(event, PrintFormEvent)
    print(event.attributes.type, event.attributes.url)
```

Готовый JSON конверта — в {doc}`examples`.

## Накладные и штрихкоды

`set()` регистрирует печатную форму и возвращает её UUID. `get()` читает сущность (`statuses`, `url`). `get_pdf()` возвращает `bytes` этого UUID, когда СДЭК уже подготовил файл. О готовности также сообщает вебхук `PRINT_FORM`.

```python
from cdek.apps.form.requests import PrintBarcodeRequest, PrintInvoiceRequest

invoice = client.invoice.set(PrintInvoiceRequest(orders=[{"order_uuid": order_uuid}]))
invoice_uuid = invoice.get_entry_uuid()
client.invoice.get(invoice_uuid)
pdf = client.invoice.get_pdf(invoice_uuid)

barcode = client.barcode.set(PrintBarcodeRequest(orders=[{"order_uuid": order_uuid}]))
barcode_uuid = barcode.get_entry_uuid()
client.barcode.get_pdf(barcode_uuid)
```

`PrintBarcodeRequest.format` задаёт формат листа: `"A4"`, `"A5"`, `"A6"` или `"A7"`.

## Прочие области

Отдельных сценариев здесь нет: сигнатуры и модели описаны в {ref}`API Reference <cdek>`.

- `client.intake` — заявка на вызов курьера: `get_call_dates`, `create`, `get`, `update`, `delete`.
- `client.agreement` — договорённость о доставке: `get_interval_number`, `get_interval_uuid`, `get_intervals_before_create_order`, `create`, `get`.
- `client.payment` — перевод наложенного платежа: `get(date)`, `get_registries(date)`. Аргумент — `datetime.date`.
- `client.check` — чек: `get(CheckFilter)`.

## Токен

`set_memory()` принимает словарь и функцию, которую клиент вызывает, когда получает новую пару токен/срок. Пока срок не вышел, повторная авторизация не выполняется.

```python
memory: dict = {}

def save_token(data: dict) -> None:
    memory.update(data)

client.set_memory(memory, save_token)
```

## Ошибки и константы

Иерархия: `CdekException`, из неё `CdekAuthException` и `CdekRequestException`. У ошибки запроса есть `status_code` и `response`. Подробные ветки — в {doc}`errors`.

```python
from cdek.exceptions import CdekAuthException, CdekException, CdekRequestException

try:
    client.order.get_by_uuid(order_uuid)
except CdekAuthException as exc:
    print(exc)
except CdekRequestException as exc:
    print(exc.status_code, exc.response)
except CdekException as exc:
    print(exc)
```

Справочники, которыми библиотека подписывает коды API:

```python
from cdek import constants

constants.DELIVERY_METHODS
constants.SERVICE_CODES
constants.ERRORS
```
