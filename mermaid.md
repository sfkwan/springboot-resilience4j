```mermaid
erDiagram
CUSTOMER ||--o{ ORDER : places

    CUSTOMER {
        int customer_id PK
        string name
    }

    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
    }
```

# Tesing section
``` mermaid

   stateDiagram-v2
    state fork_state <<fork>>
      [*] --> fork_state
      fork_state --> State2
      fork_state --> State3

      state join_state <<join>> 
      State2 --> join_state
      State3 --> join_state
      join_state --> State4
      State4 --> [*]

```