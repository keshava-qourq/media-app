# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-001 Accounts and sign-in

Capacity: 30 points · Committed: 10

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 5 | backend-agent | — |
| US-002 | Story | Log in | 3 | backend-agent | US-001 |
| US-003 | Story | Log out | 2 | backend-agent | US-002 |

## Sprint 2: Sprint 2

EPIC-003 Photos

Capacity: 30 points · Committed: 14

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-007 | Story | Upload a photo with a caption | 8 | backend-agent | US-002 |
| ↳ US-007-T1 | Task | Add photos table migration | — | backend-agent | — |
| ↳ US-007-T2 | Task | Implement S3 storage client | — | integration-agent | — |
| ↳ US-007-T3 | Task | Implement POST /photos with server-side validation | — | backend-agent | — |
| ↳ US-007-T4 | Task | Build the upload form component | — | frontend-agent | — |
| US-009 | Story | Delete my own photo | 3 | backend-agent | US-007 |
| US-008 | Story | Photo thumbnails | 3 | backend-agent | US-007 |

## Sprint 3: Sprint 3

EPIC-002 Profiles + EPIC-004 Following and finding users

Capacity: 30 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | View a profile with photo grid | 5 | frontend-agent | US-007, US-008 |
| US-011 | Story | Follow and unfollow users | 5 | backend-agent | US-006 |
| US-010 | Story | Find users by username | 3 | backend-agent | US-002, US-006 |
| US-005 | Story | Edit my avatar and bio | 3 | backend-agent | US-002 |

## Sprint 4: Sprint 4

EPIC-005 Home feed + EPIC-006 Likes and comments

Capacity: 30 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-012 | Story | See photos from people I follow | 5 | backend-agent | US-011, US-007 |
| US-013 | Story | Browse the feed in pages | 3 | frontend-agent | US-012 |
| US-014 | Story | Like and unlike a photo | 3 | backend-agent | US-007 |
| US-015 | Story | Comment on a photo | 3 | backend-agent | US-007 |
| US-016 | Story | Delete my own comment | 2 | backend-agent | US-015 |

## Sprint 5: Sprint 5

EPIC-007 Access, privacy and product boundaries + EPIC-008 Basic project documentation

Capacity: 30 points · Committed: 9

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-020 | Story | Deployment in a single AWS region | 5 | devops-agent | US-007 |
| US-021 | Story | Setup and run guide | 2 | devops-agent | US-020 |
| US-022 | Story | Documented assumptions and data handling | 2 | devops-agent | US-021 |

## Sprint 6: Sprint 6

Non-functional requirements and validation

Capacity: 30 points · Committed: 11

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Session expiry and password protection | 3 | security-agent | US-002 |
| US-017 | Story | Content visible to signed-in users only | 3 | security-agent | US-002 |
| US-018 | Story | Responsive web experience | 3 | frontend-agent | US-012, US-014, US-015 |
| US-019 | Story | Users can delete only their own content, and there are no extras | 2 | qa-agent | US-009, US-016 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
