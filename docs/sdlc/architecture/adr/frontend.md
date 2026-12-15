<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-15

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Next.js
- Vue

## Decision Outcome

Chosen option: React 19, because Interactive screens (infinite-scroll feed, profile grid, instant like, follow and comment buttons) suit React. It is written in TypeScript and built as a responsive static SPA served from its own origin, reading VITE_API_BASE_URL and sending the Bearer token.

## Consequences

A client-rendered SPA needs a router and a token-handling layer. The token is kept in browser storage, which is exposed to script injection, so the SPA must never render user text as HTML. Cookies are not possible across the two origins.
<!-- sdlc:auto:end adr -->