# Authentication Flow

```mermaid
---
title: Authentication ERD
---
    erDiagram

users {
        INT id PK 
        VARCHAR(255) first_name
        VARCHAR(255) last_name
        VARCHAR(255) email
        VARCHAR(255) phone
        VARCHAR(255) address
        VARCHAR(255) password
        INT role_id FK
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    roles{
        INT id PK 
        VARCHAR(255) role_name
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    verifications{
        INT id 
        BOOLEAN status 
        TIMESTAMP created_at 
        TIMESTAMP updated_at 
    }

    users only one to only one roles : has
    users only one to only one verifications : has
```