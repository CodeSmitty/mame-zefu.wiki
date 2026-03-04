```mermaid
erDiagram
    USERS ||--o{ RECIPES : owns
    USERS ||--o{ CATEGORIES : owns
    RECIPES ||--o{ CATEGORIES_RECIPES : joined_by
    CATEGORIES ||--o{ CATEGORIES_RECIPES : joined_by
    ACTIVE_STORAGE_BLOBS ||--o{ ACTIVE_STORAGE_ATTACHMENTS : referenced_by
    ACTIVE_STORAGE_BLOBS ||--o{ ACTIVE_STORAGE_VARIANT_RECORDS : variant_of

    USERS {
        bigint id PK
    }

    RECIPES {
        bigint id PK
        bigint user_id FK
    }

    CATEGORIES {
        bigint id PK
        bigint user_id FK
    }

    CATEGORIES_RECIPES {
        bigint recipe_id FK
        bigint category_id FK
    }

    ACTIVE_STORAGE_BLOBS {
        bigint id PK
    }

    ACTIVE_STORAGE_ATTACHMENTS {
        bigint id PK
        bigint blob_id FK
        string record_type
        bigint record_id
    }

    ACTIVE_STORAGE_VARIANT_RECORDS {
        bigint id PK
        bigint blob_id FK
    }
```