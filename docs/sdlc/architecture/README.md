# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:v1

Media-app is a small photo-sharing web app built on the approved stack. It is sized for fewer than 1,000 users, so one small API container and one small database are enough. The SPA and the API are served from different origins.

- Stack: React 19 SPA, one FastAPI 0.115 service, PostgreSQL 16, all on AWS in one region.
- Photos, thumbnails and avatars live in a private Amazon S3 bucket.
- The API issues short-lived signed image links only to signed-in users. Anonymous direct image requests return nothing.
- Sign-in uses server-side sessions with an opaque bearer token. This replaces the cookie sessions mentioned in the requirements, because the SPA and API are on different origins.
- The server validates uploads (a real JPG or PNG of 5 MB or less), creates thumbnails and enforces own-content-only deletion.
- The feed, profile grids and comments use cursor pagination, so pages have no duplicates or gaps.
- Like, comment, follower and following counts are computed from the real rows.
- Assumption for the product owner to confirm (not legal advice): the Energy & Utilities label is treated as incidental. No energy-sector regulation or integration is designed.
- Architecture status: approved, version 1.

**Related:** ARCH-002, ARCH-003, ARCH-004, ARCH-005, ARCH-006

### ARCH-002 · approved · source: architecture:component:web_app

Web app (SPA), built with React 19. It is the responsive UI for all user-facing features.

- Screens and features: sign-up, log-in, home feed with infinite scroll, profile and photo grid, upload, follow, like, comment and username search.
- Stores the session token and sends it as a Bearer header on every API call.
- Reads the API address from VITE_API_BASE_URL.

**Related:** ARCH-001, ARCH-003

### ARCH-003 · approved · source: architecture:component:api

API service, built with FastAPI 0.115. It is a single REST service that holds all business logic and access control.

- Handles sign-up, log-in, log-out and session validation.
- Handles profile and avatar, and photo upload with server-side type and size checks.
- Generates thumbnails.
- Provides follow, feed, like and comment endpoints, and the ownership checks on deletes.
- Issues short-lived signed S3 links for images only to authenticated callers.

**Related:** ARCH-001, ARCH-004, ARCH-005, ARCH-007

### ARCH-004 · approved · source: architecture:component:database

Relational database, PostgreSQL 16. It stores all application data with integrity constraints.

- Stores users, hashed sessions, photo metadata, follows, likes and comments.
- Cascading deletes remove a user's or photo's dependent data.
- Username lookup uses a case-insensitive index and ILIKE.

**Related:** ARCH-003, ARCH-006

### ARCH-005 · approved · source: architecture:component:photo_storage

Photo storage on Amazon S3. It is a private bucket with no public access.

- Holds original photos, thumbnails and avatars under per-user key prefixes.
- Objects are readable only through signed links issued by the API.

**Related:** ARCH-003, ARCH-015

### ARCH-006 · approved · source: architecture:entities

The data model has six entities: users, sessions, photos, follows, likes and comments.

- users: id, email, username, password_hash, bio, avatar_key, created_at
- sessions: id, user_id, token_hash, created_at, last_seen_at, expires_at, revoked_at
- photos: id, owner_id, caption, object_key, thumb_key, content_type, size_bytes, width, height, created_at
- follows: follower_id, followee_id, created_at
- likes: user_id, photo_id, created_at
- comments: id, photo_id, author_id, body, created_at
- Cascading deletes remove a user's or photo's dependent rows (see ARCH-004).

**Related:** ARCH-004

### ARCH-007 · approved · source: architecture:endpoints:auth-profile

Authentication and own-profile endpoints.

- POST /auth/signup: create an account and sign in. Rejects a taken email or username and invalid fields with per-field errors.
- POST /auth/login: log in with email and password. Failures return one generic message.
- POST /auth/logout: revoke the current session on the server.
- GET /me: return the signed-in user's profile.
- PATCH /me: update the bio.
- PUT /me/avatar: upload a JPG or PNG avatar up to 5 MB, checked on the server. The old avatar is kept if the upload is rejected.
- GET /health: liveness and database check for the load balancer.

**Related:** ARCH-003, ARCH-010

### ARCH-008 · approved · source: architecture:endpoints:users-follow

User search, profile view and follow endpoints.

- GET /users: search users by full or partial username only (case-insensitive).
- GET /users/{username}: profile with bio, avatar, follower and following counts, and whether the caller follows this user.
- GET /users/{username}/photos: newest-first grid of the user's thumbnails, cursor-paged.
- POST /users/{username}/follow: follow a user. Idempotent. Following yourself is refused.
- DELETE /users/{username}/follow: unfollow a user. Idempotent.

**Related:** ARCH-003, ARCH-006

### ARCH-009 · approved · source: architecture:endpoints:photos-feed

Photo upload, detail, delete and home feed endpoints.

- GET /feed: photos from followed users, newest first, cursor-paged.
- POST /photos: upload a JPG or PNG up to 5 MB with an optional caption. The server verifies the real file type and size and creates the thumbnail.
- GET /photos/{id}: full photo details with a short-lived signed link to the full-size image, caption, like count, comment count and liked_by_me.
- DELETE /photos/{id}: delete the caller's own photo with its thumbnail, likes and comments. Refused for other users' photos.

**Related:** ARCH-003, ARCH-011, ARCH-012, ARCH-013

### ARCH-010 · approved · source: architecture:endpoints:likes-comments

Like and comment endpoints.

- PUT /photos/{id}/like: like a photo. Counted once per user.
- DELETE /photos/{id}/like: remove the caller's like.
- GET /photos/{id}/comments: comments oldest first, cursor-paged.
- POST /photos/{id}/comments: add a comment. Empty or over 500 characters is rejected.
- DELETE /comments/{id}: delete the caller's own comment. Refused for others' comments.

**Related:** ARCH-003, ARCH-006

### ARCH-011 · approved · source: architecture:critical_path:auth

Critical path: sign-up, log-in and authenticated requests. Sessions are server-side and the client holds only an opaque token.

- Sign-up and log-in create a server-side session and return an opaque token.
- Every protected route resolves the token to a user through a dependency.
- Idle expiry, absolute expiry, log-out and account deletion all make the token invalid.
- Sessions are stored with a token hash (token_hash), not the raw token.
- Change from requirements: this replaces the cookie sessions mentioned there.

**Related:** ARCH-003, ARCH-006, ARCH-007

### ARCH-012 · approved · source: architecture:critical_path:upload

Critical path: photo upload with validation and thumbnail. Failure at any step leaves no partial data.

- The API receives the multipart upload and enforces the 5 MB limit while reading.
- It verifies that the bytes decode as a real JPG or PNG. Extension and client MIME type are ignored.
- It creates a thumbnail and stores both files in S3 under the owner's prefix, then inserts the row.
- Any failure leaves no photo row and no S3 objects.
- The same validator is used for avatars.

**Related:** ARCH-003, ARCH-005, ARCH-009

### ARCH-013 · approved · source: architecture:critical_path:feed

Critical path: home feed with cursor paging. Keyset pagination keeps pages free of repeats and gaps.

- Returns photos from followed users, newest first.
- Uses keyset pagination on (created_at, id), so older pages never repeat or skip items.
- Like and comment counts are aggregated from the real rows, together with whether the caller has liked each photo.
- Each item carries a short-lived signed thumbnail link.

**Related:** ARCH-003, ARCH-009

### ARCH-014 · approved · source: architecture:critical_path:deletion

Critical path: deleting your own photo, and operator account deletion. Both remove database rows and S3 objects.

- Photo delete: ownership is checked on the server (403 or 404 for other users). The row is removed with its likes and comments through cascading deletes. The S3 objects are then removed.
- Operator account deletion: removes the user's rows (sessions, photos, follows, likes and comments cascade) and everything under the user's S3 prefix.

**Related:** ARCH-004, ARCH-005, ARCH-009

### ARCH-015 · approved · source: architecture:deployment_nodes

The deployment topology is all AWS in one region. The SPA and the API have separate hostnames.

- web-hosting: Amazon S3 (static site bucket) with CloudFront. Serves the static React 19 build, built with VITE_API_BASE_URL set to the API hostname.
- api-load-balancer: AWS Application Load Balancer with an HTTPS listener on the API hostname, separate from the SPA hostname.
- api-service: Amazon ECS on AWS Fargate. FastAPI 0.115 container, one small task.
- database: Amazon RDS for PostgreSQL 16, small instance, storage encrypted, automated backups.
- photo-bucket: Amazon S3 private bucket with Block Public Access on and server-side encryption. Access only through the API's credentials.
- secrets: AWS Secrets Manager or SSM Parameter Store. Holds the database connection and the S3 settings. Docs show placeholders only (e.g. <database-password>), and real values live only in the AWS account.

**Related:** ARCH-002, ARCH-003, ARCH-004, ARCH-005

### ARCH-016 · approved · source: architecture:tech_decision:frontend

Frontend: React 19. Alternatives considered: Next.js, Vue.

- Rationale: interactive screens (infinite-scroll feed, profile grid, instant like, follow and comment buttons) suit React.
- Written in TypeScript and built as a responsive static SPA served from its own origin.
- Reads VITE_API_BASE_URL and sends the Bearer token.

**Related:** ARCH-002

### ARCH-017 · approved · source: architecture:tech_decision:backend

Backend: FastAPI 0.115. Alternatives considered: Django, Flask.

- Rationale: one small Python service covers auth, upload validation, thumbnails, S3 access and the feed.
- Sign-in uses server-side sessions with an opaque bearer token instead of cookies, because the SPA and API are on different origins.

**Related:** ARCH-003, ARCH-011

### ARCH-018 · approved · source: architecture:tech_decision:database

Database: PostgreSQL 16. Alternatives considered: MySQL, DynamoDB.

- Rationale: the data is relational (follows, ownership, likes, comments).
- The feed is one indexed query with keyset pagination.
- Sessions and username search also live in it.
- Cascading deletes make removal on request simple.

**Related:** ARCH-004, ARCH-013

### ARCH-019 · approved · source: architecture:tech_decision:cloud

Cloud: AWS. Alternatives considered: GCP, Azure.

- Rationale: one region hosts the SPA (S3 and CloudFront), the API on Fargate, RDS PostgreSQL 16 and the photo bucket.
- This keeps everything in one documented region.

**Related:** ARCH-015

### ARCH-020 · approved · source: architecture:tech_decision:file_storage

File storage: Amazon S3. Alternatives considered: storing images in PostgreSQL, Amazon EFS.

- Approved service for photos, thumbnails and avatars.
- Keeps the database small.
- The bucket is private and the API issues short-lived signed links only to signed-in users. This satisfies the signed-in-only rule for image addresses.

**Related:** ARCH-005, ARCH-012
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_app | Web app (SPA) | React 19 | Responsive UI for sign-up, log-in, home feed with infinite scroll, profile and photo grid, upload, follow, like, comment and username search. Stores the session token and sends it as a Bearer header on every API call. Reads the API address from VITE_API_BASE_URL. | api |
| api | API service | FastAPI 0.115 | Single REST service. Handles sign-up, log-in and log-out, session validation, profile and avatar, photo upload with server-side type and size checks, thumbnail generation, follow, feed, like and comment endpoints, and the ownership checks on deletes. Issues short-lived signed S3 links for images only to authenticated callers. | database, photo_storage |
| database | Relational database | PostgreSQL 16 | Stores users, hashed sessions, photos metadata, follows, likes and comments with integrity constraints. Cascading deletes remove a user's or photo's dependent data. Username lookup is handled with a case-insensitive index and ILIKE. | — |
| photo_storage | Photo storage | Amazon S3 | Private bucket holding original photos, thumbnails and avatars under per-user key prefixes. It has no public access, and objects are readable only through signed links from the API. | — |

```mermaid
graph TD
  c_web_app["Web app (SPA)"]
  c_api["API service"]
  c_database["Relational database"]
  c_photo_storage["Photo storage"]
  c_web_app --> c_api
  c_api --> c_database
  c_api --> c_photo_storage
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign-up, log-in and authenticated requests

Sign-up and log-in create a server-side session and return an opaque token. Every protected route resolves the token to a user through a dependency. Idle and absolute expiry, log-out and account deletion all make the token invalid.

- **Components:** web_app, api, database
- **Modules:** app/auth/routes.py, app/auth/security.py, app/auth/deps.py, app/models/session.py
- **Key functions:** signup(email, username, password), login(email, password), hash_password(password), verify_password(password, hash), create_session(user_id), get_current_user(authorization_header), revoke_session(token_hash)

```mermaid
sequenceDiagram
  participant B as Browser SPA
  participant A as API
  participant D as PostgreSQL
  B->>A: POST /auth/login email and password
  A->>D: select user by lower(email)
  D-->>A: user row with password hash
  A->>A: verify Argon2 hash, same generic error for unknown email or wrong password
  A->>D: insert session with SHA-256 of random token, expires_at
  A-->>B: 200 token and user in body
  B->>A: GET /feed with Authorization Bearer token
  A->>D: find session by token hash, not revoked, not idle-expired
  D-->>A: session and user
  A->>D: update last_seen_at
  A-->>B: 200 feed page
  B->>A: POST /auth/logout
  A->>D: set revoked_at
  A-->>B: 204
```

### Photo upload with validation and thumbnail

The API receives the multipart upload, enforces the 5 MB limit while reading, verifies the bytes decode as a real JPG or PNG (extension and client MIME type are ignored), creates a thumbnail, stores both files in S3 under the owner's prefix, then inserts the row. Any failure leaves no photo row and no S3 objects. The same validator is used for avatars.

- **Components:** web_app, api, photo_storage, database
- **Modules:** app/photos/routes.py, app/photos/image_validation.py, app/photos/thumbnails.py, app/storage/s3.py
- **Key functions:** upload_photo(file, caption, current_user), read_limited(file, max_bytes), validate_image(bytes) -> format, width, height, make_thumbnail(bytes, max_side), put_object(key, bytes, content_type), delete_objects(keys)

```mermaid
sequenceDiagram
  participant B as Browser SPA
  participant A as API
  participant S as S3 bucket
  participant D as PostgreSQL
  B->>A: POST /photos multipart file and caption, Bearer token
  A->>A: authenticate, read at most 5 MB plus one byte
  alt over 5 MB
    A-->>B: 413 limit message, nothing stored
  end
  A->>A: decode with Pillow, accept only real JPEG or PNG
  alt not a real JPG or PNG
    A-->>B: 415 clear message, nothing stored
  end
  A->>A: generate thumbnail
  A->>S: put original and thumbnail under users/user_id/
  A->>D: insert photo row
  alt S3 or DB step fails
    A->>S: delete any objects already written
    A-->>B: 500 upload failed, no partial photo
  end
  A-->>B: 201 photo with signed image and thumbnail links
```

### Home feed with cursor paging

Returns photos from followed users, newest first, using keyset pagination on (created_at, id) so older pages never repeat or skip items. Like and comment counts are aggregated from the real rows, together with whether the caller has liked each photo. Each item carries a short-lived signed thumbnail link.

- **Components:** web_app, api, database, photo_storage
- **Modules:** app/feed/routes.py, app/feed/queries.py, app/storage/s3.py
- **Key functions:** get_feed(current_user, cursor, limit), encode_cursor(created_at, id), decode_cursor(cursor), presign_get(key, expires_seconds)

```mermaid
sequenceDiagram
  participant B as Browser SPA
  participant A as API
  participant D as PostgreSQL
  B->>A: GET /feed?limit=20&cursor=c1
  A->>D: photos of followed users where (created_at, id) is before the cursor, order by created_at desc, id desc, limit 21
  D-->>A: rows with owner, like count, comment count, liked_by_me
  A->>A: build signed thumbnail links, set next_cursor if a 21st row exists
  A-->>B: items and next_cursor or null
  B->>B: append items, show end-of-feed message when next_cursor is null
```

### Delete own photo and account deletion process

Deleting a photo checks ownership on the server (403 or 404 for other users), removes the row with its likes and comments through cascading deletes, then removes the S3 objects. Operator account deletion removes the user's rows (sessions, photos, follows, likes, comments cascade) and everything under the user's S3 prefix.

- **Components:** api, database, photo_storage
- **Modules:** app/photos/routes.py, app/ops/delete_user.py, app/storage/s3.py
- **Key functions:** delete_photo(photo_id, current_user), delete_user_data(user_id), delete_prefix(prefix)

```mermaid
sequenceDiagram
  participant B as Browser SPA
  participant A as API
  participant D as PostgreSQL
  participant S as S3 bucket
  B->>A: DELETE /photos/id, Bearer token
  A->>D: select owner_id of photo
  alt photo owned by someone else
    A-->>B: 403 refused
  end
  A->>D: delete photo row, likes and comments cascade
  A->>S: delete original and thumbnail
  A-->>B: 204
  Note over A,S: Operator script delete_user_data removes user rows then the S3 prefix users/user_id/
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| web-hosting | Amazon S3 (static site bucket) with CloudFront | Static React 19 build, built with VITE_API_BASE_URL set to the API hostname | Managed, CDN cached | dev |
| api-load-balancer | AWS Application Load Balancer | HTTPS listener on the API hostname (separate from the SPA hostname) | Managed | dev |
| api-service | Amazon ECS on AWS Fargate | FastAPI 0.115 container, one small task | 1 task, option to raise to 2 for availability | dev |
| database | Amazon RDS for PostgreSQL | PostgreSQL 16, small instance, storage encrypted, automated backups | Single instance, vertical scaling only | dev |
| photo-bucket | Amazon S3 (private bucket) | Block Public Access on, server-side encryption, access only through the API's credentials | Managed | dev |
| secrets | AWS Secrets Manager or SSM Parameter Store | Holds database connection and the S3 settings as placeholders in docs, real values only in the AWS account | Managed | dev |

| Source | Target | Protocol |
|---|---|---|
| api-load-balancer | api-service | HTTP (private subnet) |
| api-service | database | PostgreSQL over TLS |
| api-service | photo-bucket | HTTPS (S3 API) |
| api-service | secrets | HTTPS |

```mermaid
graph LR
  n_web_hosting["web-hosting<br/>Amazon S3 (static site bucket) with CloudFront"]
  n_api_load_balancer["api-load-balancer<br/>AWS Application Load Balancer"]
  n_api_service["api-service<br/>Amazon ECS on AWS Fargate"]
  n_database["database<br/>Amazon RDS for PostgreSQL"]
  n_photo_bucket["photo-bucket<br/>Amazon S3 (private bucket)"]
  n_secrets["secrets<br/>AWS Secrets Manager or SSM Parameter Store"]
  n_api_load_balancer -->|"HTTP (private subnet)"| n_api_service
  n_api_service -->|"PostgreSQL over TLS"| n_database
  n_api_service -->|"HTTPS (S3 API)"| n_photo_bucket
  n_api_service -->|"HTTPS"| n_secrets
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
| File storage | Amazon S3 | [ADR-0005](adr/file-storage.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
