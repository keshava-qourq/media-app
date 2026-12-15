# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | varchar(254) | False | — | False |
| username | varchar(30) | False | — | False |
| password_hash | varchar(255) | False | — | False |
| bio | varchar(300) | False | — | True |
| avatar_key | varchar(255) | False | — | True |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | char(64) | False | — | False |
| created_at | timestamptz | False | — | False |
| last_seen_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### photos

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| owner_id | uuid | False | users.id | False |
| caption | varchar(500) | False | — | False |
| object_key | varchar(255) | False | — | False |
| thumb_key | varchar(255) | False | — | False |
| content_type | varchar(20) | False | — | False |
| size_bytes | integer | False | — | False |
| width | integer | False | — | False |
| height | integer | False | — | False |
| created_at | timestamptz | False | — | False |

### follows

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| follower_id | uuid | True | users.id | False |
| followee_id | uuid | True | users.id | False |
| created_at | timestamptz | False | — | False |

### likes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| user_id | uuid | True | users.id | False |
| photo_id | uuid | True | photos.id | False |
| created_at | timestamptz | False | — | False |

### comments

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| photo_id | uuid | False | photos.id | False |
| author_id | uuid | False | users.id | False |
| body | varchar(500) | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | photos | one-to-many |
| users | follows | one-to-many |
| users | likes | one-to-many |
| photos | likes | one-to-many |
| users | comments | one-to-many |
| photos | comments | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    varchar_254_ email
    varchar_30_ username
    varchar_255_ password_hash
    varchar_300_ bio
    varchar_255_ avatar_key
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    char_64_ token_hash
    timestamptz created_at
    timestamptz last_seen_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  photos {
    uuid id PK
    uuid owner_id FK
    varchar_500_ caption
    varchar_255_ object_key
    varchar_255_ thumb_key
    varchar_20_ content_type
    integer size_bytes
    integer width
    integer height
    timestamptz created_at
  }
  follows {
    uuid follower_id PK,FK
    uuid followee_id PK,FK
    timestamptz created_at
  }
  likes {
    uuid user_id PK,FK
    uuid photo_id PK,FK
    timestamptz created_at
  }
  comments {
    uuid id PK
    uuid photo_id FK
    uuid author_id FK
    varchar_500_ body
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ photos : "one-to-many"
  users ||--o{ follows : "one-to-many"
  users ||--o{ likes : "one-to-many"
  photos ||--o{ likes : "one-to-many"
  users ||--o{ comments : "one-to-many"
  photos ||--o{ comments : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
