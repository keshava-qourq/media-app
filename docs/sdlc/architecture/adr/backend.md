<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-15

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because One small Python service covers auth, upload validation, thumbnails, S3 access and the feed. The sign-in design uses server-side sessions with an opaque bearer token instead of cookies, because the SPA and API are on different origins.

## Consequences

The upload passes through the API (up to 5 MB), which is fine at this scale but would need direct-to-S3 uploads at much larger scale. Session lookup adds one database read per request.
<!-- sdlc:auto:end adr -->