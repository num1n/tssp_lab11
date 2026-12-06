# Lab 11 — Діаграма станів сутності «Замовлення»

Інтернет-магазин StyleHub. Сутність: Order.

## Діаграма станів
Створено мовою PlantUML (`diagrams/order_state.puml`), зображення — `images/order_state.png`.

![Order state machine](images/order_state.png)

## Стани
New, PendingPayment, Paid, Reserved, Packaged, Shipped, Delivered, Cancelled, Returned, Error

## Особливості
- guard-умови (cartNotEmpty, validPayment, stockAvailable, withinReturnPeriod та ін.)
- entry/exit-дії (таймер оплати, журналювання)
- зворотні переходи: повтор оплати, retry після помилки резервування


## Діаграма станів: заявка до служби підтримки
Файл `diagrams/ticket_state.puml`, зображення `images/ticket_state.png`.

![Ticket state machine](images/ticket_state.png)

Стани: Нова, У роботі, Вирішена, Закрита, Скасована.