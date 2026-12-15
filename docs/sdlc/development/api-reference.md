# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /comments/{id}
- DELETE /photos/{id}
- DELETE /photos/{id}/like
- DELETE /users/{username}/follow
- GET /feed
- GET /me
- GET /photos/{id}
- GET /photos/{id}/comments
- GET /users
- GET /users/{username}
- GET /users/{username}/photos
- PATCH /me
- POST /auth/logout
- POST /auth/signup
- POST /photos
- POST /photos/{id}/comments
- POST /users/{username}/follow
- PUT /me/avatar
- PUT /photos/{id}/like

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `cf48860`
<!-- sdlc:auto:end source -->
