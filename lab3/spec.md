# Завдання 3: Sequence-діаграми UC-03

## Обраний use case

**UC-03: Оформити та оплатити замовлення**

Основний актор: **Клієнт (`Client`)**. Система не є актором. Платіжний шлюз використовується як зовнішня системна межа під час оплати.

Сценарії взято з [Gherkin-специфікації UC-03](/lab2/spec.md):

1. Успішне оформлення та оплата замовлення клієнтом.
2. Невдала оплата, повторна спроба протягом 15 хвилин та скасування після спливу терміну.
3. Недостатня кількість товару на складі під час оформлення.

## Учасники й відображення на модель даних

| Учасник на діаграмі | Роль / сутність моделі |
|---|---|
| `Клієнт (Client)` | Актор, пов'язаний із сутністю `Client.client_id` |
| `Web UI` | Граничний компонент користувача |
| `AuthService` | Реалізує перевірку авторизації та валідного `Client.client_id` |
| `CartService` | Тимчасова реалізація кошика до створення `Order`; окремої сутності в поточній ER-моделі немає |
| `OrderService` | Оркеструє UC-03 і записує дані до `Order` та `OrderItem` |
| `InventoryService` | Реалізує перевірку й резервування `Product.stock_quantity` |
| `OrderRepository` | Доступ до сутностей `Order` та `OrderItem` |
| `PaymentGateway` | Зовнішній сервіс оплати; окремої сутності `Payment` в поточній ER-моделі немає |
| `RetryScheduler` | Перевіряє 15-хвилинне вікно повторної оплати й повертає резерв |

## 1. Успішне оформлення та оплата

### Кроки сценарію

1. Клієнт підтверджує створення замовлення.
2. `Web UI` викликає `submitOrder(clientId, cartItems)`.
3. `AuthService.validateUser()` перевіряє валідний `client_id`.
4. `CartService.getItems()` повертає позиції кошика.
5. `OrderService` перевіряє, що кошик не порожній.
6. У циклі для кожного товару `InventoryService.checkAvailability(productId, quantity)` перевіряє `stock_quantity`.
7. За наявності достатнього залишку система резервує кількість і обчислює `total_amount = sum(quantity * unit_price)`.
8. `OrderRepository.createOrder()` створює `Order` із `order_date`, `status = "очікує оплати"` і зафіксованою сумою.
9. `OrderRepository.createOrderItems()` створює рядки `OrderItem` із `quantity` і `unit_price`.
10. Платіжний шлюз успішно обробляє платіж.
11. Система переводить `Order.status` у `"оплачено"` і списує зарезервовану кількість із `Product.stock_quantity`.

[Джерело Mermaid: successful-order.mmd](/docs/sequences/uc03-success.mmd)

[GitHub-рендер діаграми](/docs/sequences/uc03-success.svg)

```mermaid
sequenceDiagram
    actor Client as Клієнт (Client)
    participant UI as Web UI
    participant Auth as AuthService
    participant Cart as CartService
    participant Orders as OrderService
    participant Inventory as InventoryService
    participant Repo as OrderRepository
    participant Pay as PaymentGateway

    Client->>UI: submitOrder(clientId, cartItems)
    activate UI
    UI->>Auth: validateUser(clientId)
    activate Auth
    Auth-->>UI: validUser / client
    deactivate Auth

    UI->>Cart: getItems(clientId)
    activate Cart
    Cart-->>UI: cartItems[]
    deactivate Cart

    UI->>Orders: submitOrder(clientId, cartItems)
    activate Orders
    Orders->>Orders: validateCart(cartItems)

    loop Для кожної позиції кошика
        Orders->>Inventory: checkAvailability(productId, quantity)
        activate Inventory
        Inventory-->>Orders: stockQuantity >= quantity
        deactivate Inventory

        Orders->>Inventory: reserveStock(productId, quantity)
        activate Inventory
        Inventory-->>Orders: reserved
        deactivate Inventory
    end

    Orders->>Orders: calculateTotal(cartItems)
    Orders->>Repo: createOrder(clientId, orderDate, totalAmount)
    activate Repo
    Repo-->>Orders: orderId, status = "очікує оплати"
    deactivate Repo

    loop Для кожного товару замовлення
        Orders->>Repo: createOrderItem(orderId, productId, quantity, unitPrice)
        activate Repo
        Repo-->>Orders: orderItemCreated
        deactivate Repo
    end

    Orders->>Pay: charge(orderId, totalAmount)
    activate Pay
    Pay-->>Orders: paymentApproved
    deactivate Pay

    Orders->>Inventory: consumeReservedStock(orderId)
    activate Inventory
    Inventory-->>Orders: stockUpdated
    deactivate Inventory

    Orders->>Repo: updateOrderStatus(orderId, "оплачено")
    activate Repo
    Repo-->>Orders: statusUpdated
    deactivate Repo

    Orders-->>UI: orderConfirmed(orderId, "оплачено")
    deactivate Orders
    UI-->>Client: Показати підтвердження замовлення
    deactivate UI
```

## 2. Невдала оплата та повторна спроба

### Кроки сценарію

1. Клієнт підтверджує оформлення замовлення.
2. Система перевіряє авторизацію і залишає резерв товару.
3. `PaymentGateway.charge()` повертає відмову або таймаут протягом `10 секунд`.
4. `Order.status` змінюється на `"очікує оплати"`, резерв утримується `15 хвилин`.
5. У циклі клієнт може повторювати оплату до завершення вікна.
6. Якщо оплата схвалена, стан змінюється на `"оплачено"` і резерв списується.
7. Якщо час сплив, планувальник переводить замовлення в `"скасовано"` і повертає кількість у `stock_quantity`.

[Джерело Mermaid: failed-payment.mmd](/docs/sequences/uc03-failed-payment.mmd)

[GitHub-рендер діаграми](/docs/sequences/uc03-failed-payment.svg)

```mermaid
sequenceDiagram
    actor Client as Клієнт (Client)
    participant UI as Web UI
    participant Orders as OrderService
    participant Inventory as InventoryService
    participant Repo as OrderRepository
    participant Pay as PaymentGateway
    participant Scheduler as RetryScheduler

    Client->>UI: submitOrder(clientId, cartItems)
    activate UI
    UI->>Orders: submitOrder(clientId, cartItems)
    activate Orders
    Orders->>Inventory: reserveStock(cartItems)
    activate Inventory
    Inventory-->>Orders: reserved / reservedUntil
    deactivate Inventory

    Orders->>Repo: createOrder(clientId, totalAmount, "очікує оплати")
    activate Repo
    Repo-->>Orders: orderId
    deactivate Repo

    Orders->>Pay: charge(orderId, totalAmount, timeout=10s)
    activate Pay
    Pay-->>Orders: paymentDeclined | timeout
    deactivate Pay

    Orders->>Repo: updateOrderStatus(orderId, "очікує оплати")
    activate Repo
    Repo-->>Orders: statusUpdated
    deactivate Repo
    Orders->>Scheduler: startPaymentRetryWindow(orderId, 15m)
    activate Scheduler
    Scheduler-->>Orders: retryWindowStarted
    deactivate Scheduler
    Orders-->>UI: paymentPending(orderId, 15m)
    deactivate Orders
    UI-->>Client: Показати повторну оплату
    deactivate UI

    loop До успішної оплати або спливу 15 хвилин
        Client->>UI: retryPayment(orderId)
        activate UI
        UI->>Orders: retryPayment(orderId)
        activate Orders

        alt Вікно 15 хвилин ще активне
            Orders->>Pay: charge(orderId, totalAmount)
            activate Pay
            Pay-->>Orders: paymentApproved | paymentDeclined
            deactivate Pay

            alt Оплата схвалена
                Orders->>Inventory: consumeReservedStock(orderId)
                activate Inventory
                Inventory-->>Orders: stockUpdated
                deactivate Inventory
                Orders->>Repo: updateOrderStatus(orderId, "оплачено")
                activate Repo
                Repo-->>Orders: statusUpdated
                deactivate Repo
                Orders-->>UI: orderPaid(orderId)
                UI-->>Client: Оплата успішна
            else Оплата відхилена
                Orders-->>UI: retryAvailable(orderId)
                UI-->>Client: Повторити протягом залишку вікна
            end
        else Вікно спливло
            Orders-->>UI: retryExpired(orderId)
            UI-->>Client: Вікно повторної оплати завершилось
        end

        deactivate Orders
        deactivate UI
    end

    opt 15 хвилин сплили без успішної оплати
        activate Scheduler
        Scheduler->>Orders: expirePaymentWindow(orderId)
        activate Orders
        Orders->>Repo: updateOrderStatus(orderId, "скасовано")
        activate Repo
        Repo-->>Orders: statusUpdated
        deactivate Repo
        Orders->>Inventory: releaseReservedStock(orderId)
        activate Inventory
        Inventory-->>Orders: stockQuantityRestored
        deactivate Inventory
        Orders-->>Scheduler: reservationReleased
        deactivate Orders
        deactivate Scheduler
    end
```

## 3. Недостатня кількість товару

### Кроки сценарію

1. Клієнт підтверджує оформлення кошика, де товар має `quantity = 2`.
2. Система перевіряє поточний `Product.stock_quantity`.
3. Якщо доступний залишок дорівнює `1`, система не резервує товар і не викликає платіж.
4. Система повертає повідомлення про доступний залишок і блокує оформлення.
5. `Order` і `OrderItem` для оплаченого замовлення не створюються.

[Джерело Mermaid: insufficient-stock.mmd](/docs/sequences/uc03-insufficient-stock.mmd)

[GitHub-рендер діаграми](/docs/sequences/uc03-insufficient-stock.svg)

```mermaid
sequenceDiagram
    actor Client as Клієнт (Client)
    participant UI as Web UI
    participant Orders as OrderService
    participant Inventory as InventoryService
    participant Repo as OrderRepository

    Client->>UI: submitOrder(clientId, cartItems)
    activate UI
    UI->>Orders: submitOrder(clientId, cartItems)
    activate Orders

    loop Для кожної позиції кошика
        Orders->>Inventory: checkAvailability(productId, quantity)
        activate Inventory
        Inventory-->>Orders: availableQuantity
        deactivate Inventory

        alt stock_quantity >= quantity
            Orders->>Inventory: reserveStock(productId, quantity)
            activate Inventory
            Inventory-->>Orders: reserved
            deactivate Inventory
        else stock_quantity < quantity
            Orders->>Orders: rejectCheckout(productId, availableQuantity)
        end
    end

    opt Знайдено недостатній залишок
        Orders-->>UI: insufficientStock(productId, availableQuantity=1)
    end

    UI-->>Client: Показати «Наявно 1 шт.», блокувати оформлення
    deactivate Orders
    deactivate UI

    Note over Repo: createOrder та createOrderItems не викликаються
```

## Аудит узгодженості сценаріїв із даними

1. Успішний сценарій створює `Order` і відповідні `OrderItem`, тому обидві сутності й усі ключі/атрибути узгоджені із ER-моделлю.
2. Перевірка і списання залишку працюють із `Product.stock_quantity`; операції не змінюють структуру `Category` або `Client`.
3. Повторна оплата та 15-хвилинний резерв розширюють поточну модель, яка окремо не зберігає строк резерву чи історію спроб.

### Топ-3 розбіжності

1. **Відсутній `reserved_until` у `Order`.** Для автоматичного скасування і перевірки вікна повторної оплати потрібен час завершення резерву. Поточна сутність `Order` має лише `order_date`, `status` і `total_amount`.
2. **Немає сутності `Payment`.** Сценарій має відмову, таймаут і повторні спроби, але ER-модель не зберігає жодної історії платежів. Для мінімальної моделі розширити `Order` або додати `Payment(order_id, attempt_number, status, timestamp, amount)`.
3. **Немає окремої сутності кошика.** `CartService` тимчасово тримає вибрані товари до створення замовлення, але в поточній ER-моделі немає сутності кошика чи його рядків. Після підтвердження дані переносяться до `OrderItem`.
