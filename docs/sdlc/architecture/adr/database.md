<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-15

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- DynamoDB

## Decision Outcome

Chosen option: PostgreSQL 16, because The data is relational (follows, ownership, likes, comments). The feed is one indexed query with keyset pagination, sessions and username search also live in it, and cascading deletes make removal on request simple.

## Consequences

Counts are computed with queries, which is accurate and cheap at under 1,000 users. A denormalised counter or cache would be needed only if the scale grows a lot.
<!-- sdlc:auto:end adr -->