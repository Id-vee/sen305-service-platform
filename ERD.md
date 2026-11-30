
# SEN305 Service Desk — Entity Relationship Diagram

```mermaid
erDiagram
    CATEGORY ||--o{ SERVICE_REQUEST : "PROTECT"
    USER ||--o{ SERVICE_REQUEST : "requester - PROTECT"
    SERVICE_REQUEST ||--o| WORK_ORDER : "CASCADE"
    USER ||--o{ WORK_ORDER : "technician - PROTECT"
    SERVICE_REQUEST ||--o{ COMMENT : "CASCADE"
    USER ||--o{ COMMENT : "author - PROTECT"

    CATEGORY {
        int id PK
        string name
    }

    USER {
        int id PK
        string username
    }

    SERVICE_REQUEST {
        uuid id PK
        int category_id FK
        int requester_id FK
        string title
        int priority
        string status
        datetime due_at
        datetime resolved_at
    }

    WORK_ORDER {
        int id PK
        uuid service_request_id FK
        int technician_id FK
    }

    COMMENT {
        int id PK
        uuid service_request_id FK
        int author_id FK
        text body
    }
```
