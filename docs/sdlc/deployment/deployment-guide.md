# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| web-hosting | Amazon S3 (static site bucket) with CloudFront | Static React 19 build, built with VITE_API_BASE_URL set to the API hostname | Managed, CDN cached | dev |
| api-load-balancer | AWS Application Load Balancer | HTTPS listener on the API hostname (separate from the SPA hostname) | Managed | dev |
| api-service | Amazon ECS on AWS Fargate | FastAPI 0.115 container, one small task | 1 task, option to raise to 2 for availability | dev |
| database | Amazon RDS for PostgreSQL | PostgreSQL 16, small instance, storage encrypted, automated backups | Single instance, vertical scaling only | dev |
| photo-bucket | Amazon S3 (private bucket) | Block Public Access on, server-side encryption, access only through the API's credentials | Managed | dev |
| secrets | AWS Secrets Manager or SSM Parameter Store | Holds database connection and the S3 settings as placeholders in docs, real values only in the AWS account | Managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->
