<!-- sdlc:auto:start adr -->
# ADR-0005: Use Amazon S3 for File storage

Status: Accepted  
Date: 2026-12-15

## Context and Problem Statement

Which File storage technology does the project use? Decided in architecture v1.

## Considered Options

- Amazon S3
- Storing images in PostgreSQL
- Amazon EFS

## Decision Outcome

Chosen option: Amazon S3, because Approved service for photos, thumbnails and avatars. It keeps the database small. The bucket is private and the API issues short-lived signed links only to signed-in users, which satisfies the signed-in-only rule for image addresses.

## Consequences

Signed links change on every response, so browsers cache images less well. Rows and objects are deleted in separate steps, so a failed S3 delete could leave an unreachable orphan, which the logs and operator script cover.
<!-- sdlc:auto:end adr -->