<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-15

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- GCP
- Azure

## Decision Outcome

Chosen option: AWS, because One region hosts the SPA (S3 and CloudFront), the API on Fargate, RDS PostgreSQL 16 and the photo bucket, keeping everything in one documented region.

## Consequences

Single region means no regional failover, which the requirements accept.
<!-- sdlc:auto:end adr -->