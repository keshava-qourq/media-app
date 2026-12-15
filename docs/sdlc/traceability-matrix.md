# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with email and password | US-001 | 1 | POST /auth/signup, api, database, sessions, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Log in | US-002 | 1 | GET /me, POST /auth/login, api, sessions, users, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Log out | US-003 | 1 | POST /auth/logout, api, sessions, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Session expiry and password protection | US-004 | 6 | api, database, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | Edit my avatar and bio | US-005 | 3 | PATCH /me, PUT /me/avatar, api, photo_storage, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | View a profile with photo grid | US-006 | 3 | GET /photos/{id}, GET /users/{username}, GET /users/{username}/photos, api, follows, photos, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-007 | EPIC-003 | Upload a photo with a caption | US-007, US-007-T1, US-007-T2, US-007-T3, US-007-T4 | 2 | POST /photos, api, database, photo_storage, photos, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-008 | EPIC-003 | Photo thumbnails | US-008 | 2 | GET /users/{username}/photos, POST /photos, api, photo_storage, photos | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-009 | EPIC-003 | Delete my own photo | US-009 | 2 | DELETE /photos/{id}, api, comments, database, likes, photo_storage, photos, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-004 | Find users by username | US-010 | 3 | GET /users, api, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-004 | Follow and unfollow users | US-011 | 3 | DELETE /users/{username}/follow, POST /users/{username}/follow, api, database, follows, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-012 | EPIC-005 | See photos from people I follow | US-012 | 4 | GET /feed, api, comments, database, follows, likes, photos, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-013 | EPIC-005 | Browse the feed in pages | US-013 | 4 | GET /feed, api, photos, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-014 | EPIC-006 | Like and unlike a photo | US-014 | 4 | DELETE /photos/{id}/like, PUT /photos/{id}/like, api, database, likes, photos, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-006 | Comment on a photo | US-015 | 4 | GET /photos/{id}/comments, POST /photos/{id}/comments, api, comments, database, photos, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-006 | Delete my own comment | US-016 | 4 | DELETE /comments/{id}, api, comments, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-007 | Content visible to signed-in users only | US-017 | 6 | GET /photos/{id}, GET /users/{username}, api, photo_storage, photos, sessions, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-007 | Responsive web experience | US-018 | 6 | web_app | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-019 | EPIC-007 | Users can delete only their own content, and there are no extras | US-019 | 6 | DELETE /comments/{id}, DELETE /photos/{id}, api, comments, photos, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-020 | EPIC-007 | Deployment in a single AWS region | US-020 | 5 | GET /health, api, database, photo_storage, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-021 | EPIC-008 | Setup and run guide | US-021 | 5 | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-022 | EPIC-008 | Documented assumptions and data handling | US-022 | 5 | comments, likes, photos, users | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
