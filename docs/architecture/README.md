# TicketBox architecture: booking and payments

Start with the [system overview](../../README.md#architecture-at-a-glance), then follow how a buyer gets through the waiting room, reserves inventory, and receives a ticket. The diagrams describe the implemented booking path. For the original design and wider system scope, see the [Phase 1 blueprint](../blueprint/README.md).

## 1. Booking and payment sequence

The reservation transaction commits **before** the API asks the payment provider for a checkout URL. A reservation reduces available inventory, but it does not issue a ticket.

![Successful checkout from purchase request to ticket confirmation](../artifacts/archify/checkout.svg)

The Archify view shows the success path. The expanded sequence below also shows admission, purchase retries, and failure branches.

<details>
<summary>Expanded Mermaid view</summary>

```mermaid
sequenceDiagram
    autonumber
    actor Buyer
    participant Web as Next.js web
    participant API as Spring Boot API
    participant Redis
    participant DB as PostgreSQL
    participant PSP as MoMo / VNPAY sandbox

    Buyer->>Web: Choose a ticket type and quantity
    opt Waiting room is active
        Web->>API: Enter queue and poll status
        API->>Redis: Queue position and batched admission
        API-->>Web: Admission token when admitted
    end
    Web->>API: Submit purchase with idempotency key
    alt Previous result exists
        API-->>Web: Return the existing order and payment URL
    else New purchase
        API->>DB: Claim key, decrement stock if enough, create PENDING order
        alt Not enough stock
            API-->>Web: 409 Conflict
        else Reservation committed
            API->>PSP: Create payment URL
            alt Checkout setup fails
                API->>DB: Mark FAILED and release reservation
                API-->>Web: Return checkout error
            else Checkout URL available
                API->>DB: Store purchase response for retries
                API-->>Web: Return order ID and payment URL
                Buyer->>PSP: Complete payment
                PSP->>API: Send signed payment callback
                alt Verified success while still pending
                    API->>DB: Mark PAID, issue tickets, enqueue confirmation
                    Web->>API: Read order status and tickets
                    API-->>Web: Confirmed order and signed QR tickets
                else Verified success after expiry
                    API->>DB: Mark REFUND_REQUIRED without issuing tickets
                end
            end
        end
    end
```

</details>

**What prevents overselling?** PostgreSQL decrements `ticket_types.remaining_quantity` only if the row has enough stock. With one ticket left and two buyers each requesting one, only one update can succeed; the other affects zero rows and returns a conflict. The Redis waiting room controls how many buyers enter checkout, not who gets the last ticket. A displayed availability count is not a reservation.

## 2. Order lifecycle

An expired reservation releases inventory. If a verified success arrives afterward, the system flags the payment for manual refund rather than reissuing a ticket from stock that may already be sold.

![Pending, paid, failed, expired, refund required, and refunded order states](../artifacts/archify/order-status.svg)

This diagram follows the standard checkout and late-payment path. The service also recognizes `PENDING_CONFIRMATION` and attempts provider reconciliation before expiring an order already in that state. An invalid callback does not change the order. A repeated success for an already paid order returns without issuing tickets again. `REFUNDED` records an organizer action; TicketBox does not move the money through a refund API.

## 3. Booking ERD

Selected columns and foreign keys from the Flyway migrations. Payment state is stored on `orders`; this is not the full database schema.

![Foreign keys and columns of the core TicketBox booking tables](../artifacts/archify/booking-erd.svg)

The Archify ERD shows the full columns of six core tables. The expanded ERD below also includes idempotency and the notification outbox.

<details>
<summary>Expanded Mermaid view</summary>

```mermaid
erDiagram
    users ||--o{ orders : places
    users ||--o{ tickets : holds
    concerts ||--o{ ticket_types : offers
    concerts ||--o{ orders : receives
    orders ||--o{ order_items : contains
    ticket_types ||--o{ order_items : requested_as
    orders ||--o{ tickets : issues
    ticket_types ||--o{ tickets : classifies
    orders o|--o{ idempotency_keys : supplies_result_for
    orders ||--o{ notification_outbox : queues

    orders {
        uuid id PK
        uuid user_id FK
        uuid concert_id FK
        varchar status
        varchar payment_provider
        text payment_ref
    }
    ticket_types {
        uuid id PK
        uuid concert_id FK
        integer remaining_quantity
        integer per_user_limit
        numeric price
    }
    order_items {
        uuid id PK
        uuid order_id FK
        uuid ticket_type_id FK
        integer quantity
    }
    tickets {
        uuid id PK
        uuid order_id FK
        uuid ticket_type_id FK
        uuid user_id FK
    }
    idempotency_keys {
        text key PK
        uuid order_id FK
        jsonb result
    }
    notification_outbox {
        uuid id PK
        uuid order_id FK
        varchar event_type
        varchar status
    }
```

</details>

An `order_items` row records the requested quantity. Individual `tickets` are issued after payment. The idempotency claim can exist before its order reference is populated; the outbox records purchase confirmation for asynchronous delivery.

[Editable Archify source files and exports](../artifacts/archify/README.md)

## Where to verify this in code

| Behavior | Source |
| --- | --- |
| Queue admission check, conditional inventory update, order creation, and checkout URL | [`TicketPurchaseService`](../../api/src/main/java/com/ticketbox/ticket/service/TicketPurchaseService.java) |
| Callback verification, paid order handling, and refund recording | [`PaymentOrderService`](../../api/src/main/java/com/ticketbox/payment/service/PaymentOrderService.java) |
| Scheduled expiration and release of reserved inventory | [`OrderExpiryService`](../../api/src/main/java/com/ticketbox/ticket/service/OrderExpiryService.java), [`OrderReleaseService`](../../api/src/main/java/com/ticketbox/ticket/service/OrderReleaseService.java) |
| Booking tables and constraints | [Flyway migrations](../../api/src/main/resources/db/migration/) |
| Last-ticket contention, purchase retry, callback rejection, and late-payment cases | [`TicketPurchaseIntegrationTest`](../../api/src/test/java/com/ticketbox/ticket/TicketPurchaseIntegrationTest.java) |
