# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### PLAN-EPIC-001 · approved · source: planning:EPIC-001

Email and password accounts for an open public photo-sharing app, with no social log-in.

- Goal: anyone can sign up, log in and log out; sessions expire and passwords are protected.
- Assumption: email verification and password reset are optional and not required in this version, since they need an email provider. If wanted, they must be agreed separately.
- Assumption: the Energy & Utilities label is incidental, so no energy-sector regulation or system integration applies. General data-protection practice is assumed (not legal advice).
- Status: approved.

**Related:** EPIC-001, US-001, US-002, US-003, US-004

### PLAN-EPIC-002 · approved · source: planning:EPIC-002

Each user has a profile with an avatar, a bio and a grid of their photos.

- Goal: let users present themselves and browse each other's photos.
- Assumption: profiles are visible to signed-in users only.
- Status: approved.

**Related:** EPIC-002, US-005, US-006

### PLAN-EPIC-003 · approved · source: planning:EPIC-003

Upload, display and delete photos, with photos stored in Amazon S3.

- Goal: users publish JPG or PNG photos with captions and can remove their own.
- Type and size are checked on the server, not only in the browser.
- Open point recorded in the plan: whether a caption should be mandatory (to be confirmed).
- Status: approved.

**Related:** EPIC-003, US-007, US-008, US-009

### PLAN-EPIC-004 · approved · source: planning:EPIC-004

Users follow and unfollow each other and find others by username.

- Goal: help users build their network.
- Username is the only search; no advanced search.
- Status: approved.

**Related:** EPIC-004, US-010, US-011

### PLAN-EPIC-005 · approved · source: planning:EPIC-005

The home feed shows photos from followed users, newest first, browsed in pages.

- Goal: keep users up to date with friends.
- Open design choice: pagination or infinite scroll, to be chosen at design time.
- Status: approved.

**Related:** EPIC-005, US-012, US-013

### PLAN-EPIC-006 · approved · source: planning:EPIC-006

Users react to photos with likes and comments and can delete their own comments.

- Goal: let friends interact around photos.
- No direct messages.
- Status: approved.

**Related:** EPIC-006, US-014, US-015, US-016

### PLAN-EPIC-007 · approved · source: planning:EPIC-007

Cross-cutting rules for access, privacy and product boundaries.

- Assumptions recorded in the plan:
  - Profiles and photos are visible to signed-in users only.
  - The app is free with no payments.
  - Moderation is minimal, with no admin or report tool in this version.
  - Web only, single AWS region, expected under 1,000 users, no hard deadline.
  - Energy-sector regulations (NERC CIP, NIS2, IEC 62443/61850, smart-metering rules) are assumed not to apply, and no MDM, billing, GIS or SCADA integration is needed.
  - GDPR-style deletion on request is assumed as general practice (not legal advice).
- Status: approved.

**Related:** EPIC-007, US-017, US-018, US-019, US-020

### PLAN-EPIC-008 · approved · source: planning:EPIC-008

Short documentation so the app can be set up, run and handed over.

- Goal: a new developer or operator can bring the app up without guessing, and expectations are clear.
- Credentials are never written out; placeholders such as <database-password> are used.
- Status: approved.

**Related:** EPIC-008, US-021, US-022
<!-- sdlc:auto:end narrative -->
