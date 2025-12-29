```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant Ctrl as OrderController
    participant Svc as OrderService
    participant PG as PaymentGateway (API)
    participant Repo as Order/Stock Repository
    participant DB as MySQL

    User->>Ctrl: POST /api/v1/orders (OrderRequest)
    activate Ctrl
    
    Ctrl->>Svc: placeOrder(dto)
    activate Svc
    Note over Svc: @Transactional 시작
    
    Svc->>Repo: findProductWithLock(id)
    Repo->>DB: SELECT ... FOR UPDATE (비관적 잠금)
    DB-->>Repo: Product Entity
    
    Svc->>Svc: checkStock & reserve(count)
    
    Svc->>PG: requestPayment(paymentInfo)
    activate PG
    PG-->>Svc: PaymentResponse (Success)
    deactivate PG
    
    Svc->>Repo: saveOrderAndPayment(order)
    Repo->>DB: INSERT orders, payments
    DB-->>Repo: Saved
    
    Note over Svc: @Transactional 커밋 (재고/주문/결제 일괄 확정)
    
    Svc-->>Ctrl: OrderResponse (orderId)
    deactivate Svc
    
    Ctrl-->>User: 201 Created
    deactivate Ctrl
```