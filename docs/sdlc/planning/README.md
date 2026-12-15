# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### PLAN-EPIC-001 · approved · source: planning:EPIC-001

Email and password accounts for an open public photo-sharing app. Anyone can sign up, and there is no social log-in.

- Goal: sign up, log in, log out, session expiry and password protection.
- Assumption: email verification and password reset are optional and not required in this version, because they would need an email provider. If wanted, they must be agreed separately.
- Assumption: the Energy & Utilities label is incidental. No energy-sector regulation or system integration applies, and general data-protection practice is assumed (not legal advice).
- Planned in Sprint 1.

**Related:** US-001, US-002, US-003, US-004

### PLAN-EPIC-002 · approved · source: planning:EPIC-002

Each user has a profile with an avatar, a bio and a grid of their photos.

- Assumption: profiles are visible to signed-in users only.
- Planned in Sprint 3, together with EPIC-004.

**Related:** US-005, US-006

### PLAN-EPIC-003 · approved · source: planning:EPIC-003

Upload, display and delete photos.

- Photos are stored in Amazon S3.
- Type and size are checked on the server, not only in the browser.
- Planned in Sprint 2.
- The plan breaks US-007 into four tasks: migration, S3 client, POST /photos with server-side validation, and upload form.

**Related:** US-007, US-008, US-009

### PLAN-EPIC-004 · approved · source: planning:EPIC-004

Users follow and unfollow each other and find others by username.

- Username is the only search. No advanced search.
- Planned in Sprint 3, together with EPIC-002.

**Related:** US-010, US-011

### PLAN-EPIC-005 · approved · source: planning:EPIC-005

The home feed shows photos from followed users, newest first, browsed in pages.

- Open point: pagination or infinite scroll, to be chosen at design time.
- Planned in Sprint 4, together with EPIC-006.

**Related:** US-012, US-013

### PLAN-EPIC-006 · approved · source: planning:EPIC-006

Users react to photos with likes and comments and can delete their own comments.

- No direct messages.
- Planned in Sprint 4, together with EPIC-005.

**Related:** US-014, US-015, US-016

### PLAN-EPIC-007 · approved · source: planning:EPIC-007

Cross-cutting rules on access, privacy and product boundaries.

- Assumption: profiles and photos are visible to signed-in users only.
- Assumption: the app is free, with no payments.
- Assumption: moderation is minimal, with no admin or report tool in this version.
- Assumption: web only, single AWS region, expected under 1,000 users, no hard deadline.
- Assumption: energy-sector regulations (NERC CIP, NIS2, IEC 62443/61850, smart-metering rules) do not apply, and no energy-system integration (MDM, billing, GIS, SCADA) is needed.
- Assumption: GDPR-style deletion on request is general practice (not legal advice).
- Planned in Sprint 5, together with EPIC-008.

**Related:** US-017, US-018, US-019, US-020

### PLAN-EPIC-008 · approved · source: planning:EPIC-008

Short documentation so the app can be set up, run and handed over.

- Credentials are never written out. Placeholders such as <database-password> are used.
- Planned in Sprint 5, together with EPIC-007.

**Related:** US-021, US-022

### PLAN-SPRINT-1 · approved · source: plan:SPRINT-1

Sprint 1 targets EPIC-001 Accounts and sign-in. Capacity is 30 points.

- Plan: approved, version 1.
- Goal: EPIC-001 Accounts and sign-in.
- Capacity: 30.
- Derived from the epic's stories (not stated per sprint in the plan): 13 points (US-001 5, US-002 3, US-003 2, US-004 3).
- Roles in the plan: backend-agent for US-001 to US-003, security-agent for US-004.

**Related:** EPIC-001, US-001, US-002, US-003, US-004

### PLAN-SPRINT-2 · approved · source: plan:SPRINT-2

Sprint 2 targets EPIC-003 Photos. Capacity is 30 points.

- Goal: EPIC-003 Photos.
- Capacity: 30.
- Derived from the epic's stories: 14 points (US-007 8, US-008 3, US-009 3).
- US-007 has four tasks without points: US-007-T1 (backend-agent), T2 (integration-agent), T3 (backend-agent), T4 (frontend-agent).

**Related:** EPIC-003, US-007, US-008, US-009

### PLAN-SPRINT-3 · approved · source: plan:SPRINT-3

Sprint 3 targets EPIC-002 Profiles and EPIC-004 Following and finding users. Capacity is 30 points.

- Goal: EPIC-002 Profiles + EPIC-004 Following and finding users.
- Capacity: 30.
- Derived from the epics' stories: 16 points (US-005 3, US-006 5, US-010 3, US-011 5).

**Related:** EPIC-002, EPIC-004, US-005, US-006, US-010, US-011

### PLAN-SPRINT-4 · approved · source: plan:SPRINT-4

Sprint 4 targets EPIC-005 Home feed and EPIC-006 Likes and comments. Capacity is 30 points.

- Goal: EPIC-005 Home feed + EPIC-006 Likes and comments.
- Capacity: 30.
- Derived from the epics' stories: 16 points (US-012 5, US-013 3, US-014 3, US-015 3, US-016 2).
- Open design choice carried over from EPIC-005: pagination or infinite scroll.

**Related:** EPIC-005, EPIC-006, US-012, US-013, US-014, US-015, US-016

### PLAN-SPRINT-5 · approved · source: plan:SPRINT-5

Sprint 5 targets EPIC-007 Access, privacy and product boundaries and EPIC-008 Basic project documentation. Capacity is 30 points.

- Goal: EPIC-007 Access, privacy and product boundaries + EPIC-008 Basic project documentation.
- Capacity: 30.
- Derived from the epics' stories: 17 points (US-017 3, US-018 3, US-019 2, US-020 5, US-021 2, US-022 2).
- Roles in the plan: security-agent (US-017), frontend-agent (US-018), qa-agent (US-019), devops-agent (US-020 to US-022).

**Related:** EPIC-007, EPIC-008, US-017, US-018, US-019, US-020, US-021, US-022

### PLAN-SPRINT-6 · approved · source: plan:SPRINT-6

Sprint 6 is goaled on non-functional requirements and validation. Capacity is 30 points.

- Goal: Non-functional requirements and validation.
- Capacity: 30.
- The plan input names no epic, story or task for this sprint, so no items are linked.
<!-- sdlc:auto:end narrative -->
