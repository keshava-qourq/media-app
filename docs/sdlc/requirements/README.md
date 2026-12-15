# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-001 · approved · source: requirements:technology-stack

The product owner approved a fixed stack: FastAPI backend, AWS cloud, PostgreSQL database and React frontend. The design must use exactly these and not substitute alternatives.

- Backend: FastAPI 0.115 (Python).
  - Only backend option on the platform.
  - Handles sign-up, log-in and log-out with session cookies and hashed passwords.
  - Checks that uploads are real JPG or PNG under 5 MB and makes thumbnails.
  - Enforces that users delete only their own photos and comments.
  - One small service is enough for under 1,000 users.
  - Earlier assumption of a TypeScript backend is changed: the backend language is Python because nothing required TypeScript on the server. The frontend may still use TypeScript.
- Cloud: AWS.
  - Only cloud option on the platform.
  - Runs in one region; S3 holds photos and avatars.
- Database: PostgreSQL 16.
  - Data is closely connected (follows, photos, likes, comments).
  - The feed is "photos from people I follow, newest first".
  - Also covers username lookup and session storage.
  - Makes deleting a user's data on request straightforward (GDPR-style assumption).
- Frontend: React 19.
  - Interactive screens: scrolling feed, profile grid, instant like, follow and comment buttons.
  - Platform default; can be written in TypeScript.
  - Responsive web only, no native apps (confirmed by the product owner).

**Related:** REQ-002, NFR-013, NFR-014

### REQ-002 · approved · source: requirements:services

One external service is approved: Amazon S3 for storing photos, thumbnails and avatars outside the database.

- Runtime need: File storage - Amazon S3 (type: saas).
- Environment variables: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET.
- Purpose: keeps the database small and photos loading quickly.
- API keys the app needs: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET.
- No values were provided. In documentation, secrets appear only as angle-bracket placeholders such as <your-api-key> or <your-secret-key>.

**Related:** REQ-001, NFR-006, NFR-014, NFR-016

### REQ-003 · approved · source: requirements:scope

Scope covers a small, free, email-and-password photo-sharing web app for signed-in users. Native apps, field-workforce offline use, outage notifications, meter data and regulatory reports are out of scope.

In scope:
- Email and password sign-up, log-in and log-out; no social log-in.
- User profile with avatar and bio; profile photo grid.
- Photo upload (JPG or PNG, up to 5 MB) with caption; thumbnails; delete your own photos.
- Follow and unfollow; find users by username.
- Home feed of followed users' photos, newest first; paged feed browsing.
- Likes and comments on photos; delete your own comments.
- Profiles and photos visible to signed-in users only.
- Photos stored in Amazon S3; type and size checked on the server.
- Free app with no payments.
- Minimal moderation: users delete only their own content.
- Responsive web only; single AWS region.
- Basic project documentation.

Out of scope (do not design or build):
- Native mobile apps.
- Field-workforce offline use.
- Outage notifications.
- Meter data and regulatory reports.
- Direct messages, stories, video, advanced search.
- Payments.

**Related:** NFR-008, NFR-010, NFR-013, NFR-014, NFR-015

### REQ-004 · approved · source: requirements:Sign-in & accounts

Visitors can sign up, log in and log out, and sessions expire after inactivity. Error messages are clear on sign-up and generic on log-in.

- Sign up: a visitor creates an account with an email, a unique username and a password.
  - Taken emails or usernames and faulty fields show clear messages and no account is made.
- Log in: a registered user logs in with email and password and lands on their home feed.
  - A wrong email or password gives a generic error.
- Log out and session expiry: logging out ends the session and returns the user to the log-in page.
  - Sessions also end after inactivity, and protected pages then ask for log-in.

**Related:** NFR-001, NFR-002, NFR-003, NFR-009, NFR-017

### REQ-005 · approved · source: requirements:Signed-in only access

Profiles, photo pages and photo images are shown only to signed-in users. Everyone else is sent to the log-in page.

- Signed-in-only viewing: profiles, photo pages and photo images are shown only to signed-in users.
- Anyone else is sent to the log-in page.

**Related:** NFR-004

### REQ-006 · approved · source: requirements:Home feed

The home feed lists followed users' photos newest first and loads in pages without duplicates or gaps.

- Home feed of followed users: shows photos from people the user follows, newest first, with username, caption, like count and comment count.
  - An empty feed suggests finding users to follow.
  - Deleted photos no longer appear.
- Paged feed browsing: the feed loads in pages, with older photos added without duplicates or gaps.
  - The user is told when there is nothing more to load.

**Related:** NFR-011, NFR-012, NFR-017

### REQ-007 · approved · source: requirements:Photos & reactions

Signed-in users upload, view and delete their own photos, and like and comment on photos. Uploads are validated, thumbnails are generated, and ownership is enforced.

- Upload a photo: a signed-in user uploads a JPG or PNG up to 5 MB with an optional caption.
  - It then appears on their profile and in their followers' feeds.
  - Invalid files are rejected with a clear message.
- Photo thumbnails: a small thumbnail is made for each uploaded photo and used in grids.
  - If thumbnail creation fails, the upload is reported as failed and no partial photo appears.
- Delete own photo: owners delete their own photos after confirming.
  - This also removes the thumbnail, likes and comments.
  - Other people's photos offer no delete option and the server refuses such requests.
- Like and unlike: users can like and unlike a photo, and the like count updates. Each user is counted only once per photo.
- Comment on photos: users add non-empty comments within a length limit.
  - Comments are shown oldest first with username and time, and loaded in pages.
  - Empty or too-long comments are rejected with a message.
- Delete own comment: users delete their own comments after confirming, and the comment count drops.
  - Other people's comments cannot be deleted.

**Related:** NFR-005, NFR-006, NFR-012, NFR-017, NFR-018

### REQ-008 · approved · source: requirements:Profiles & people

Users manage their avatar and bio, view profiles with photo grids, find users by username, and follow or unfollow others.

- Edit avatar and bio: users set a JPG or PNG avatar within the size limit and a bio.
  - A rejected avatar keeps the previous one.
  - A default placeholder shows when none is set.
- View a profile and photo grid: shows username, avatar, bio, follower and following counts and a newest-first grid of thumbnails.
  - Clicking a thumbnail shows the full photo with caption, likes and comments.
  - An empty profile shows a message.
- Find users by username: search by full or partial username and see matching users with avatar and username, each linking to a profile.
  - A no-results message is shown when nothing matches.
  - Captions and bios are not searched.
- Follow and unfollow: from a profile, which adds or removes that person's photos from the feed.
  - Following yourself is not offered.

**Related:** NFR-006, NFR-012, NFR-017, NFR-018

### REQ-009 · approved · source: requirements:Product boundaries & setup

The app works on phone, tablet and desktop, limits moderation to own content, and ships with a short setup and handover guide.

- Works on phone and desktop: the web app adapts to phone, tablet and desktop screens so every main task can be done without a native app.
- Own-content moderation only: users delete only their own photos and comments.
  - There is no admin or report tool.
  - Payments, direct messages, stories, video, advanced search and native apps are not included.
- Setup and handover documentation: a short guide explains how to configure, run locally and deploy the app to one AWS region, using placeholders for secrets.
  - It also records the assumptions and how an account deletion request is handled.

**Related:** REQ-003, NFR-007, NFR-010, NFR-015, NFR-016

### NFR-001 · approved · source: requirements:NFR-001

Security: account passwords are stored only as salted hashes.

- Passwords are never stored in readable form.
- Inspecting stored account data must not reveal any password.

**Related:** REQ-004

### NFR-002 · approved · source: requirements:NFR-002

Security: sessions expire after inactivity, end on log-out and are rejected after account deletion.

- A session ends after a documented period of inactivity, when the user logs out, and is rejected once the account has been deleted.
- After any of these the user must log in again and no protected content is shown.

**Related:** REQ-004, REQ-005

### NFR-003 · approved · source: requirements:NFR-003

Security: failed log-in messages are generic.

- The message must not reveal whether the email or the password was wrong.

**Related:** REQ-004

### NFR-004 · approved · source: requirements:NFR-004

Privacy: content is visible to signed-in users only, including direct requests for photo files.

- Profiles, photo pages and photo image addresses return no content to anyone not signed in.
- Such visitors are sent to log in.
- This also applies to direct requests for photo files.

**Related:** REQ-005

### NFR-005 · approved · source: requirements:NFR-005

Security: users can change or delete only their own content, enforced by the server.

- The server must refuse any request to delete a photo or comment belonging to someone else, even if sent directly rather than through the app.
- No admin or report tool exists in this version.

**Related:** REQ-007

### NFR-006 · approved · source: requirements:NFR-006

Security: the server checks every photo and avatar upload for real type and size.

- Each upload must be a real JPG or PNG (not just renamed) and no larger than 5 MB.
- Rejected files are not stored and the user sees a clear message.
- Target: JPG or PNG only; 5 MB maximum.

**Related:** REQ-002, REQ-007, REQ-008

### NFR-007 · approved · source: requirements:NFR-007

Privacy: a documented process lets the operator completely remove a user's data on request.

- The process removes the account, photos, thumbnails, likes and comments.
- Follows general data-protection practice (GDPR-style).
- This is not legal advice; the human should confirm which data-protection rules actually apply.

**Related:** REQ-009

### NFR-008 · approved · source: requirements:NFR-008

Accepted risk: energy-sector regulation is assumed not to apply, because the app holds no meter, billing, grid or outage data. Only general data-protection practice is followed.

- Compliance trace (for a human to confirm, not legal advice): critical-infrastructure security rules (NERC CIP, NIS2), IEC 62443, IEC 61850 and smart-metering rules are explicitly assumed NOT to apply.
- Reason given: no meter, billing, grid or outage data is held, and no integration with energy systems is needed (MDM, billing, GIS, SCADA).
- The planning input also calls the Energy & Utilities label incidental.
- Questions for the human to confirm:
  - Is this app purely a customer-facing social photo app, with no consumption, billing or grid-topology data now or later?
  - Is the Energy & Utilities label really incidental?
  - Are energy-regulator reports or market rules truly not needed? (Regulatory reports are listed as out of scope.)
  - Is general data-protection practice enough?
- Status of risk: accepted.

**Related:** REQ-003, NFR-007

### NFR-009 · approved · source: requirements:NFR-009

Accepted risk: no email verification or password reset in this version, since both need an email provider.

- Requirements say both are left out of this version.
- They can be added later if agreed separately.
- Wording differs slightly in the plan, which calls them "optional and not required" in this version. Both versions are recorded; the human should confirm which applies.

**Related:** REQ-004

### NFR-010 · approved · source: requirements:NFR-010

Accepted risk: no admin or reporting tool for moderation.

- Moderation is limited to users deleting their own photos and comments.

**Related:** REQ-009, NFR-005

### NFR-011 · approved · source: requirements:NFR-011

Performance: pages stay usable with about 1,000 users in normal use.

- Covers browsing, uploading and interacting.
- Typical page-load target is still to be agreed at design time (no figure provided).

**Related:** REQ-006, NFR-013

### NFR-012 · approved · source: requirements:NFR-012

Performance: grids show thumbnails and lists load in pages.

- Profile grids show small thumbnails rather than full-size originals.
- Feed, profile photos and comments load in pages with no duplicates or gaps.

**Related:** REQ-006, REQ-007, REQ-008

### NFR-013 · approved · source: requirements:NFR-013

Scalability: sized for under 1,000 users on one small service.

- A simple single-server setup is acceptable.
- No larger scale is planned for this version.
- Target: under 1,000 users.

**Related:** REQ-001, NFR-011

### NFR-014 · approved · source: requirements:NFR-014

Availability: app, database and S3 storage all run in one documented AWS region.

- No multi-region setup is needed.

**Related:** REQ-001, REQ-002

### NFR-015 · approved · source: requirements:NFR-015

Compatibility: all main tasks work in current phone, tablet and desktop browsers.

- Main tasks: sign up, upload, browse the feed, follow, like and comment.
- The layout adapts to screen width without horizontal scrolling.
- There are no native apps.

**Related:** REQ-009

### NFR-016 · approved · source: requirements:NFR-016

Maintainability: a short setup guide lets a new developer run locally and deploy to one region, with placeholder-only secrets.

- Any secret in the documentation appears only as an angle-bracket placeholder, never a real value.

**Related:** REQ-002, REQ-009

### NFR-017 · approved · source: requirements:NFR-017

Usability: clear form errors and helpful empty states.

- Form errors appear next to the faulty field.
- Rejected uploads and comments give a clear message.
- Empty feeds, profiles and search results show a helpful message instead of a blank screen.

**Related:** REQ-004, REQ-006, REQ-007, REQ-008

### NFR-018 · approved · source: requirements:NFR-018

Scalability: likes are counted once per user and all counts stay accurate.

- Repeated like requests from the same user count only once.
- Like, comment, follower and following counts always match the real data.

**Related:** REQ-007, REQ-008
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-15

**Capabilities in scope:** Email and password sign-up, log-in and log-out, User profile with avatar and bio, Profile photo grid, Photo upload (JPG or PNG, up to 5 MB) with caption, Photo thumbnails, Delete your own photos, Follow and unfollow other users, Find users by username, Home feed of followed users' photos, newest first, Paged feed browsing, Likes on photos, Comments on photos, Delete your own comments, Basic project documentation, Email and password accounts, no social log-in, Profiles and photos visible to signed-in users only, Photos stored in Amazon S3, Photo type and size checked on the server, Free app with no payments, Minimal moderation: users delete only their own content, Responsive web only, no native mobile apps, Single AWS region deployment, No direct messages, stories, video or advanced search

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | FastAPI is the only backend option on this platform, and it fits. It handles sign-up, log-in and log-out with session cookies and hashed passwords. It checks that each upload is a real JPG or PNG under 5 MB, makes thumbnails, and enforces that users can delete only their own photos and comments. At under 1,000 users, one small service is enough. This changes the earlier assumption of a TypeScript backend: the language is Python, because nothing you said required TypeScript on the server. The frontend can still use TypeScript. |
| cloud | AWS | AWS is the only cloud option on this platform. It lets you run the app in one region, which is all that under 1,000 users needs. Its S3 storage is a natural home for the photos and avatars. |
| database | PostgreSQL | Your data is closely connected: users follow users, photos belong to users, and likes and comments belong to photos. The home feed is simply "photos from people I follow, newest first", which PostgreSQL handles directly. It also covers username lookup and session storage. Deleting a user's data on request, which the GDPR-style assumption needs, is straightforward. It matches the assumed stack. |
| frontend | React | The app is a set of interactive screens: a feed that loads more photos as you scroll, a profile with a photo grid, and like, follow and comment buttons that should respond instantly. React suits this. It is also the platform default, and it can be written in TypeScript as the earlier assumption wanted. It will be responsive web only, as you confirmed, with no native apps. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Accounts and sign-in

Email and password accounts for an open public photo-sharing app. Anyone can sign up. No social log-in. ASSUMPTION: email verification and password reset are optional and not required in this version, because they would need an email provider; if wanted they must be agreed separately. ASSUMPTION: the Energy & Utilities label is incidental, so no energy-sector regulation or system integration applies; general data-protection practice is assumed (this is not legal advice).

### US-001: Sign up with email and password

**Priority:** critical

> As a visitor, I want to create an account with my email, a username and a password, so that I can share photos and follow friends.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am not signed in and I am on the sign-up page | I submit a valid email, an unused username and a password that meets the stated rules | an account is created and I am signed in |
| AC-002 | an account already exists with the email or username I enter | I submit the sign-up form | no account is created and I see a clear message that the email or username is taken |
| AC-003 | I leave a field empty or enter an invalid email | I submit the form | I see a message next to the faulty field and no account is created |

### US-002: Log in

**Priority:** critical

> As a registered user, I want to log in with my email and password, so that I can use my account.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have an account | I enter my correct email and password | I am signed in and taken to my home feed |
| AC-005 | I enter a wrong email or password | I submit the log-in form | I stay signed out and see a generic error that does not reveal which of the two was wrong |

### US-003: Log out

**Priority:** high

> As a signed-in user, I want to log out, so that nobody else can use my account on this device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I am signed in | I choose log out | my session ends and I am returned to the log-in page |
| AC-007 | I have logged out | I try to open a protected page or reuse the earlier session | I am asked to log in and no content is shown |

### US-004: Session expiry and password protection

**Priority:** high

> As a user, I want my session to expire and my password to be protected, so that my account stays safe.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I have been signed in and inactive beyond the documented session lifetime | I next try to use the app | I am asked to log in again |
| AC-009 | an account has been created | the stored account data is inspected | the password is stored only as a salted hash and never in readable form |
| AC-010 | my account has been deleted | any earlier session of mine is used | it is rejected |

## EPIC-002: Profiles

Each user has a profile with an avatar, a bio and a grid of their photos. Profiles are visible to signed-in users only (assumption).

### US-005: Edit my avatar and bio

**Priority:** medium

> As a signed-in user, I want to set an avatar and a bio on my profile, so that others can recognise me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | I am on my profile settings | I upload a JPG or PNG avatar within the size limit and save a bio | my profile shows the new avatar and bio |
| AC-012 | I choose a file that is not JPG or PNG or is over the size limit | I try to save | the avatar is rejected with a clear message and my previous avatar is kept |
| AC-013 | I have not set an avatar | my profile is viewed | a default placeholder avatar is shown |

### US-006: View a profile with photo grid

**Priority:** high

> As a signed-in user, I want to open a user's profile and see their avatar, bio and photo grid, so that I can see what they share.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | I am signed in | I open another user's profile | I see their username, avatar, bio and a grid of their photo thumbnails, newest first |
| AC-015 | a user has no photos | their profile is opened | an empty-state message is shown instead of a grid |
| AC-016 | I am on a profile grid | I click a thumbnail | I see the full photo with its caption, likes and comments |
| AC-017 | a profile has more photos than fit on one page | I scroll or use the page controls | further photos load without duplicates |

## EPIC-003: Photos

Upload, display and delete photos. Photos are stored in Amazon S3; type and size are checked on the server, not only in the browser.

### US-007: Upload a photo with a caption

**Priority:** critical

> As a signed-in user, I want to upload a JPG or PNG photo up to 5 MB with a caption, so that my followers can see it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | I am signed in | I upload a valid JPG or PNG of 5 MB or less with a caption | the photo is saved, appears on my profile grid and is shown in my followers' feeds |
| AC-019 | I upload a file larger than 5 MB | the server receives it | it is rejected with a message stating the limit and nothing is stored |
| AC-020 | I upload a file that is not a real JPG or PNG, including one renamed with an image extension | the server checks it | it is rejected with a clear message and nothing is stored |
| AC-021 | I add no caption | I submit | the upload succeeds with an empty caption (open point: caption could be made mandatory; to be confirmed) |

### US-008: Photo thumbnails

**Priority:** medium

> As a signed-in user, I want grids to show small thumbnails, so that pages load quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | a photo has been uploaded | it is accepted | a thumbnail is generated and stored alongside the original |
| AC-023 | I view a profile grid | the grid loads | thumbnails are shown rather than the full-size originals |
| AC-024 | thumbnail generation fails | the upload completes | the user is told the upload failed and no incomplete photo appears |

### US-009: Delete my own photo

**Priority:** high

> As a photo owner, I want to delete my photos, so that I control what stays published.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I am viewing one of my own photos | I confirm deletion | the photo, its thumbnail, likes and comments are removed and it disappears from my profile and all feeds |
| AC-026 | I am viewing someone else's photo | I look for a delete option | none is offered, and a direct delete request is refused by the server |

## EPIC-004: Following and finding users

Users follow and unfollow each other and find others by username. Username is the only search; no advanced search.

### US-010: Find users by username

**Priority:** high

> As a signed-in user, I want to search for users by username, so that I can find friends to follow.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | I am signed in | I enter a full or partial username | I see matching users with avatar and username, each linking to their profile |
| AC-028 | no username matches | I search | I see a no-results message |
| AC-029 | I search using caption or bio text | results are shown | nothing is matched on that text, because only username search is supported |

### US-011: Follow and unfollow users

**Priority:** critical

> As a signed-in user, I want to follow and unfollow other users, so that my feed shows the people I care about.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I am on another user's profile and not following them | I choose Follow | I follow them, the button changes to Unfollow and their photos start appearing in my feed |
| AC-031 | I am following a user | I choose Unfollow | I no longer follow them and their photos leave my feed |
| AC-032 | I am on my own profile | the page loads | I am not offered the option to follow myself |
| AC-033 | I view a profile | the page loads | follower and following counts are shown and match the actual relationships |

## EPIC-005: Home feed

The home feed shows photos from followed users, newest first, browsed in pages (pagination or infinite scroll, to be chosen at design time).

### US-012: See photos from people I follow

**Priority:** critical

> As a signed-in user, I want a home feed of photos from users I follow, newest first, so that I can keep up with my friends.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | I follow users who have uploaded photos | I open the home feed | I see their photos with username, caption, like count and comment count, ordered newest first |
| AC-035 | I follow nobody or they have no photos | I open the home feed | I see an empty-state message suggesting I find users to follow |
| AC-036 | a followed user deletes a photo | I next load the feed | that photo is not shown |

### US-013: Browse the feed in pages

**Priority:** high

> As a signed-in user, I want the feed to load in pages, so that it stays fast and I can see older photos.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | the feed has more photos than one page | I reach the end of the page or use the next-page control | the next older photos load with no duplicates or gaps |
| AC-038 | I have reached the oldest photo | I try to load more | I am told there is nothing more |

## EPIC-006: Likes and comments

Users react to photos with likes and comments and can delete their own comments. No direct messages.

### US-014: Like and unlike a photo

**Priority:** high

> As a signed-in user, I want to like and unlike photos, so that I can show appreciation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | I have not liked a photo | I choose Like | the like count rises by one and the photo shows as liked by me |
| AC-040 | I have already liked a photo | I choose Unlike | my like is removed and the count falls by one |
| AC-041 | I try to like the same photo more than once | the requests reach the server | I am still counted only once |

### US-015: Comment on a photo

**Priority:** high

> As a signed-in user, I want to comment on photos, so that I can talk with friends about them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-042 | I am viewing a photo | I submit a non-empty comment within the length limit | it appears under the photo with my username and time, oldest first |
| AC-043 | I submit an empty or over-length comment | I submit | it is rejected with a clear message |
| AC-044 | a photo has many comments | I view it | comments are loaded in pages |

### US-016: Delete my own comment

**Priority:** medium

> As a commenter, I want to delete my own comments, so that I can remove what I no longer want shown.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | I wrote a comment | I choose to delete it and confirm | it is removed and the comment count falls by one |
| AC-046 | a comment was written by someone else | I view it | I am offered no delete option and a direct delete request is refused by the server |

## EPIC-007: Access, privacy and product boundaries

Cross-cutting rules. ASSUMPTIONS: profiles and photos are visible to signed-in users only; the app is free with no payments; moderation is minimal, with no admin or report tool in this version; web only, single AWS region, expected under 1,000 users, no hard deadline. Energy-sector regulations (NERC CIP, NIS2, IEC 62443/61850, smart-metering rules) are assumed not to apply and no energy-system integration (MDM, billing, GIS, SCADA) is needed. GDPR-style deletion on request is assumed as general practice; this is not legal advice.

### US-017: Content visible to signed-in users only

**Priority:** high

> As a user, I want profiles and photos to be viewable only by signed-in users, so that my content is not exposed to anonymous visitors.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | I am not signed in | I request a profile, a photo page or a photo image address | I am sent to log in and no profile or photo content is returned |
| AC-048 | I am signed in | I open any user's profile or photo | it is displayed |

### US-018: Responsive web experience

**Priority:** medium

> As a user, I want the app to work in a browser on phone, tablet and desktop, so that I need no native app.

| ID | Given | When | Then |
|---|---|---|---|
| AC-049 | I use a current mobile or desktop browser | I sign up, upload, browse the feed, follow, like and comment | all these tasks can be completed and the layout adapts to the screen width without horizontal scrolling |

### US-019: Users can delete only their own content, and there are no extras

**Priority:** medium

> As a product owner, I want moderation limited to users deleting their own photos and comments, and no payments or out-of-scope features, so that the first version stays small.

| ID | Given | When | Then |
|---|---|---|---|
| AC-050 | the app is released | any user uses it | they can delete only their own photos and comments, and no admin or report tool exists |
| AC-051 | the app is released | a user looks for payments, direct messages, stories, video, advanced search or native apps | none exist |

### US-020: Deployment in a single AWS region

**Priority:** medium

> As a operator, I want the app to run in one AWS region with photos in Amazon S3, so that hosting is simple for under 1,000 users.

| ID | Given | When | Then |
|---|---|---|---|
| AC-052 | the app is deployed | the deployment is inspected | the app, its database and the S3 photo storage are all in one documented AWS region |
| AC-053 | about 1,000 users use the app | they browse, upload and interact in normal use | pages remain usable, with typical page loads under a target agreed at design time |

## EPIC-008: Basic project documentation

Short documentation so the app can be set up, run and handed over. Credentials are never written out; placeholders such as <database-password> are used.

### US-021: Setup and run guide

**Priority:** medium

> As a developer or operator, I want a short guide to configure, run and deploy the app, so that I can bring it up without guessing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-054 | a new developer has the repository and an AWS account | they follow the guide | they can run the app locally and deploy it to a single region, and any secrets in the guide appear only as angle-bracket placeholders |

### US-022: Documented assumptions and data handling

**Priority:** low

> As a product owner, I want the documentation to record the assumptions and how a deletion request is handled, so that expectations are clear.

| ID | Given | When | Then |
|---|---|---|---|
| AC-055 | the documentation is read | I look for assumptions | it states that energy-sector rules and integrations do not apply, that email verification and password reset are not included, and that this is not legal advice |
| AC-056 | a user asks for their account and photos to be deleted | the operator follows the documented process | the account, photos, thumbnails, likes and comments are removed |
<!-- sdlc:auto:end epics -->
