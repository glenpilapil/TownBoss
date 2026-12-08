# GlenTown Current State

## ORCHESTRATION ENTRY POINT AND CURRENT-STATE RESOLUTION PROTOCOL

**GLENTOWN_CURRENT_STATE.md is the single operational entry point for determining current GlenTown state.** It does not replace domain authority documents; it directs the reader to them and records the current accepted refs, active workstreams, blockers, and validation freshness.

### Resolution Order

When resolving questions about current, latest, remaining, pending, already fixed, accepted, implemented, verified, or next action state:

1. **GLENTOWN_CURRENT_STATE** — this document; accepted refs and pointers only
2. **GLENTOWN_DECISIONS_AND_RULES** — binding product and implementation rules
3. **GLENTOWN_SUPERSESSION_REGISTER** — explicit overrides of older decisions
4. **Relevant authority/domain/app documents** — e.g., `GLENTOWN_WEB_WINDOWS_VISUAL_AUTHORITY.md`, app-specific authority
5. **Current implementation evidence** — concrete code refs at accepted checkpoints
6. **Validation/audit evidence tied to exact checkpoints** — physical/device/browser evidence bound to exact SHAs

Conversational or model memory is discovery context only, not project authority.

### Authority Pointers

- Product/decision authority: `GLENTOWN_DECISIONS_AND_RULES.md`, `GLENTOWN_SUPERSESSION_REGISTER.md`
- Implementation plan/dashboard: `GLENTOWN_IMPLEMENTATION_PLAN.md`
- Capability/status: `GLENTOWN_CAPABILITY_MATRIX.md`
- Blockers: `GLENTOWN_BLOCKER_REGISTER.md`
- Validation requirements: `GLENTOWN_VALIDATION_PROFILES.md`
- Pre-Beta synthetic-population/scenario gate: `GLENTOWN_SYNTHETIC_POPULATION_PRE_BETA_GATE.md`
- Web/Windows visual authority: `GLENTOWN_WEB_WINDOWS_VISUAL_AUTHORITY.md`
- Web/Windows Chat/Profile authority: `GLENTOWN_WEB_WINDOWS_CHAT_PROFILE_AUTHORITY.md`
- App visual audit ledger (persistent issue ledger): `plans/projects/glentown/apps/glentown-app/GLENTOWN_FLUTTER_APP_VISUAL_AUDIT_LEDGER.md`
- Current App/Web shared-baseline reconciliation: `GLENTOWN_APP_WEB_WAVE2_BASELINE_RECONCILIATION_2026-09-21.md`
- Mobile physical audit: GlenTown-App `dd1ecf6` (`docs/audits/PHYSICAL_REAUDIT_2026-09-14.md`)
- Memory: `GLENTOWN_MEMORY.md`
- TownBoss portfolio governance: `governance/*.md`, `plans/TOWNBOSS_MASTER_DEVELOPMENT_PLAN.md`
- CPS governance: `plans/projects/code-project-supervisor/*.md`

### Current Accepted Checkpoints

- **GlenTown-App reconciled shared baseline candidate:** `8e17b297b7a3b2e5b0a35eafebcefe9409f37759` (`reconcile/web-wave2-governance-20260921`)
- **Web recovery implementation checkpoint:** `f5267d9ae12dd1e08a457e1c85639544ba8dc3ad`; Web feature completeness and final responsive/browser acceptance remain pending.
- **TownBoss canonical checkpoint:** `ede731578ce63fbdd9db6945014ac00259870627` (origin/main)
- **GlenTown-App accepted post-Samsung recovery:** `4010f1fcf19b58eaafe828e0b4abeac72421e7fb`
- **GlenTown-Flutter accepted shared baseline:** `ad54364452958870ae3aa25286605b5ea5f98a70`
- **GlenTown-API accepted recovery:** `738e8ac124854e7ef95f4a8472424c941da32b91`
- **API full-suite checkpoint:** `738e8ac` (1,336 tests / 4,633 assertions / 0 failures, canonical `phpunit.xml` paths)
- **Home recovery:** `ff6d2e2` → `4010f1f` (369 tests, analyze clean, diff check pass)
- **Explore recovery:** `3edfb0c` (33 focused Explore tests, 9 cross-route tests, 369 full tests)
- **Create recovery:** `aa07d25` (9 focused tests, 370 full tests)
- **Chat recovery:** `f9702ed` (53 focused tests, 370 full tests)
- **You/Profile recovery:** `820d0cf` (4 focused tests, 370 full tests)
- **D1.7 cross-screen/accessibility:** `f5e4085` (20 focused tests, 370 full tests)
- **Samsung physical re-audit worksheet:** GlenTown-App `dd1ecf6` (75-check session; no physical result claimed)
- **GlenTown-Flutter accepted shared baseline:** `ad54364452958870ae3aa25286605b5ea5f98a70`
  - Changed-Dart-files gate passed.
  - 5 changed Dart files checked.
  - 0 required formatting.
  - ANALYZE: 0 errors, 0 warnings, 0 infos.
  - TESTS: 483 total / 483 passed / 0 failed.
  - WEB RELEASE BUILD: PASS.
  - ANDROID APK RELEASE BUILD: PASS.
  - WEB BROWSER ACCEPTANCE: PARTIAL — headless Chrome 153 release-build pass at `ad543644`; branded GlenTown loaded, SPA /explore deep-link and refresh retained, Back/Forward between /explore and /create, Explore taxonomy exact, real-mode unavailable truthful, no fabricated cards, no horizontal overflow at 599/600/899/900/1199/1200/1440, floating nav through 1199, full desktop shell at >=1200. Environment-dependent items DEFERRED: production API connectivity, production CORS, production server auth/session, server-backed uploads, real cart/notification behavior. Web Maps OPEN: Android key approved for temporary Web reuse; current build used GLENTOWN_MAPS_KEY_PLACEHOLDER; actual key must not be committed; production domain/referrer restrictions pending; Maps JavaScript API runtime verification pending.
  - ANDROID PHYSICAL ACCEPTANCE: NOT RUN.
  - Responsive desktop threshold corrected to >=1200.
  - Manifest cleanup verified.
  - Scoped changed-Dart CI format gate.
  - `.gitattributes` Dart LF policy.
  - Android R8 correction for uCrop optional OkHttp references.

### Active Workstreams

- D1.2–D1.7 App-side recovery: COMPLETE / AWAITING CONSOLIDATED SAMSUNG PHYSICAL RE-AUDIT
- Android implementation: READY TO RESUME after App + TownBoss baseline convergence.
- Web/Windows feature/completeness work: ACTIVE; the responsive micro-correction loop is intentionally parked until major Web elements are implemented.
- Final responsive/adaptive Web QA: DEFERRED; F-W2-005 remains open at 1199px, F-W2-008 requires fresh SHA-bound visual verification, and real-API visual sanity requires fresh valid evidence.
- API/data/demo/domain blockers: OPEN (see Blocker Register)
- Fresh API current-HEAD full-suite verification: OPEN
- Fresh App current-HEAD release validation: OPEN

### Current Validation Freshness

- API recovery validation: BOUND TO `738e8ac`; not inherited by later SHAs
- App recovery validations: BOUND TO respective checkpoints; not inherited by later SHAs
- Physical/browser acceptance: NOT_RUN for current HEAD; separate requirement
- Automated tests/builds: DO NOT ESTABLISH BROWSER/DEVICE VISUAL ACCEPTANCE
- API-off device audit: PENDING_VALIDATION; Samsung API-off scenarios and hardcoded/demo/cache/empty/connection-state coverage defined but not executed (formerly GT-MOBILE-OFF-001, reclassified from visual ledger to validation tracking)

### Unresolved Blockers

See `GLENTOWN_BLOCKER_REGISTER.md` for current authoritative blocker list.
Active blockers include: CONNECTED_SEARCH, MAP_LISTINGS, DESTINATION_HERO_MEDIA, DISCOVERY_RICHNESS, COMMUNITY_MEDIA, POPULATED_DEMO_USER, MESSAGE_REQUESTS_INBOX, YOU_PROFILE_INFORMATION_ARCHITECTURE, ACCOUNT_VERIFICATION, PROVINCE_READY.

### Latest Visual-Audit Ledger

- Flutter App (persistent issue ledger): `plans/projects/glentown/apps/glentown-app/GLENTOWN_FLUTTER_APP_VISUAL_AUDIT_LEDGER.md`
- Mobile/App: Samsung physical re-audit worksheet at GlenTown-App `dd1ecf6` (`docs/audits/PHYSICAL_REAUDIT_2026-09-14.md`); 75-check session READY; no physical result claimed

### Supersession Pointer

`GLENTOWN_SUPERSESSION_REGISTER.md` records explicit overrides. Later explicit supersession overrides older decisions. Historical evidence remains as evidence but does not become current authority after supersession.

---

**Status:** ACTIVE DEVELOPMENT / BETA READINESS RECOVERY
**Authoritative dashboard:** `GLENTOWN_IMPLEMENTATION_PLAN.md`

**Current Home authority:** Android Home live-QA has reached an ACCEPTED VISUAL BASELINE (FROZEN) at GlenTown-App checkpoint `73f72010d546658f08731aece5150b6ea8b77c4f`. A future explicit reopening is approved for one bounded color/image refinement pass (Welcome card background, alert style, Explore card backgrounds, Around You card gutters, and collapsed floating navigation). Deferred functional followups (GPS fallback, missing Personal Tools destinations, All Tools hub, API media, onboarding) remain explicitly unresolved.

Phase 0 governance/planning foundations are substantially established. Phase 1 App-side recovery is complete: Home/floating-navigation, Explore, Create, Chat, You/Profile, and D1.7 cross-screen/accessibility recovery have recorded automated evidence. The consolidated 75-check Samsung physical re-audit worksheet is ready at GlenTown-App `dd1ecf6`; physical verification remains pending and has not been claimed. The next mobile gate remains execution/reconciliation of that re-audit.

Home recovery evidence ends at `ff6d2e2` (369 Flutter tests, analyze clean, diff check pass). Explore recovery at `3edfb0c` records 33 focused Explore tests, 9 cross-route tests, 369 full tests, analyze clean and diff check pass. These are historical recovery checkpoints, not current release verification. Fresh API current-HEAD full suite/database verification and App current-HEAD release validation remain open.

The current API recovery checkpoint completed the canonical `phpunit.xml` suite at `738e8ac`: 1,336 tests / 4,633 assertions / 0 failures. The host wrapper cut off monolithic silent PHPUnit output, so the same configured test paths were run in bounded complete batches with terminal Laravel JSON summaries; no tests were excluded. Focused post-recovery contracts passed 26 tests / 116 assertions; Pint, changed-PHP syntax, and `git diff --check` passed. Physical verification remains pending, and an orchestrator independent source review is required before any physical-audit decision.

Create evidence is GlenTown-App `aa07d25`; Chat evidence is `f9702ed`; You/Profile evidence is `820d0cf`. D1.7 evidence is `f5e40858b6ea1d16c2b8d5a7fcd4da5af051c654`: 20 focused tests and 370 full Flutter tests passed, full analyze reported no issues, and diff check passed. CROSS-A2-02 and CROSS-A2-04 are source-test verified; CROSS-A2-03 is ready for physical recheck. Existing API/data/demo/domain blockers remain authoritative. Full mobile physical audit is pending; Beta is not release ready.

The historical Create recovery checkpoint included a blanket citizen `Post a Job` restriction. That remains evidence of the earlier implementation, but current product authority supersedes it: GlenTown now supports both household/personal hiring and business/organization hiring with separate eligibility/compliance flows. App/API behavior must be reconciled before release.

## Pre-Beta Synthetic Population / Scenario Validation — planned

Public Beta promotion now requires the canonical `GLENTOWN_SYNTHETIC_POPULATION_PRE_BETA_GATE.md` after prerequisite functional/runtime/physical/browser/critical-journey/geography/security evidence is mature enough to simulate a credible candidate. MiroFish + OASIS is the initial candidate stack, subject to audit and benchmarking rather than permanent architectural commitment.

Puerto Princesa is the first calibration environment, not the simulation scope ceiling. Planned progression is Puerto Princesa calibration, then Palawan/multi-Town scenarios, then broader weighted Philippine simulations where useful and computationally justified. Synthetic results are explicitly non-human evidence: they may identify risks and generate experiments, but they cannot establish real usability, demand, conversion, retention, trust, or product-market fit. Material findings must be dispositioned before gate PASS, and real Beta telemetry/research must later recalibrate or invalidate the simulation assumptions.

Current status: **NOT_STARTED / PLANNED PRE-BETA GATE**. This is not an active Phase-1 blocker and does not alter the immediate Android/Web recovery sequence.

## Web/Windows visual-audit stream — active

Web/Windows is a distinct audit/implementation stream from Samsung/mobile recovery. Approved desktop visual and interaction decisions are canonicalized in `GLENTOWN_WEB_WINDOWS_VISUAL_AUTHORITY.md` and `GLENTOWN_DECISIONS_AND_RULES.md`.

Current approved direction includes: persistent left sidebar + topbar shell; four primary navigation authorities Home/Explore/Create/Chat with visible desktop submenus; exact Explore primary taxonomy Products/Foods/Services/Tourism/Jobs/Events/Properties/Suppliers/Directory; precise Web/Windows geographic type labels; location-contextual full Map; topbar order Location context | Map | Universal Search | Notifications | Calendar | Cart; no Web/Windows mobile onboarding or Auth Landing; landscape desktop auth imagery; clean non-hash Web paths; branded customer-safe error states; deliberate hover/focus/cursor/keyboard behavior; and latest-avatar propagation on desktop identity surfaces.

A cross-screen desktop grid rule is approved: whenever a contextual right rail is present, it uses the same standard width and gutter across Home, Explore, Create, Chat, owner You/Profile, public Profile and future desktop surfaces that adopt this pattern. The main workspace uses the remaining bounded width. Pages do not add filler merely to occupy the rail.

Home visual direction is strongly approved at the framing level: **Navigation | Resident/Town Operating Surface | Community**. The resident column uses a taller practical landscape Town hero, planner/orchestration actions, and contextual resident modules. Duplicate Explore-category cards on Home are removed. Quick Community Composer stays with the Community feed in a dedicated bounded column. Community tabs are For You/Following/Local/Events/Announcements/Looking For/Alerts/Polls. Ordinary posts remain vertically composed and preserve source/intended media ratios rather than being forced into landscape rectangles.

The top-level Explore destination has a strongly approved desktop visual baseline and remains a real page rather than a category redirect. Its flow is **location → discovery → authoritative categories → curated content → geographic exploration**, with location-aware hero, nine category entry cards, Featured in [location], and Explore by Location. Places, Professionals, Editor's Pick and other established suggestion concepts retain their existing roles; this work does not change the primary Explore taxonomy.

The top-level Create destination has an approved/acceptable desktop baseline. Its hero keeps the large landscape image and left-side Create hierarchy; the right contextual card is smaller, right-aligned and more translucent, with the generated quote removed. Product/Service/Food/Job entry cards remain visually active when the intended behavior is to continue into setup or compliance guidance. Product defaults to Pre-Loved for citizens with progressive commercial formalization; Services and Food allow legitimate individual livelihood entry with progressive compliance guidance; Jobs supports household/personal and business/organization hiring.

Chat is structurally approved, with only minor spacing, gap and corner-radius polish open at the concept level. Its internal navigation includes **Chats, Contacts and Chatrooms**. Conversations may expose contextual Book, Order, Reserve, Request Quote, Add to Cart and similar actions, while the relevant GlenTown domain remains authoritative for transaction state. Structured transaction/status cards may return to the conversation. A future optional organization feature may enable Glen AI to answer inquiries using organization-approved knowledge and permitted native actions, with clear AI disclosure, organization controls and human handoff.

The owner You/Profile desktop concept is strongly approved subject to the shared grid. Tabs are **Overview, Timeline, Activity, Details, Posts, Saved, Followers, Following**. Timeline is chronological personal history; Activity represents cross-GlenTown actions/interactions; Posts contains owned/published Community posts; Details contains profile/about information. Owner mode may expose Your Orders, Your Calendar, Your Places, Job Seeker Profile, App & Account Settings, Trust & Verification, Achieve/goals and other capability-truthful personal tools.

Public Profile uses the **same profile architecture and size structure** as owner You/Profile. Its cover/header is bounded to the standard main-column width rather than spanning across the right rail, and the standard contextual rail begins at the top alongside it. Visitor mode substitutes appropriate public actions such as Follow, Message and reporting/overflow actions for owner-management actions, subject to visibility and capability rules. The two modes are one profile architecture with viewer-context differences, not separate visual systems.

These approvals are **design/product authority only**. They do not constitute implementation, automated verification, browser verification, Windows verification or physical PASS evidence. Future implementation must be reviewed against the canonical written authority before operator visual recheck.


## 2026-12-07 ? Canonical infrastructure checkpoint

- App canonical: `main` `d81981c27273a1071bf1b972f20c8df5100bd314`; API canonical: `master` `17648769a5a065a89558711116ad2d2cead3ce72`; hosted CI passed.
- Local Docker topology: canonical API on host loopback :8000; Dev PostgreSQL `glentown` on `127.0.0.1:5433`, external volume `glentown-api_pgsql_data`; isolated QA `glentown_fixture_test` on `127.0.0.1:55432`; TownRealty PostgreSQL/Redis retained separately. Dev and QA both show 172 migrations. Dev fresh backup SHA-256 `2009210AFAAF4ADBF590BA09F338F46193137CC3BEBD1DBA6F1F1F8CED60D576`; API health and DB-backed service categories returned HTTP 200.
- Docker inventory after approved cleanup: 4 containers, 9 volumes, 16 images, 5 networks. Historical archives are checksum-valid and isolated restores passed. Windows host free-space did not measurably increase; VHDX compaction was not performed.
- No production deployment, Android installation/removal, Live Direct QA, or UI acceptance. ADB device unavailable. Next bounded action: reconcile and review the non-destructive Git retirement manifest, then later resume physical acceptance after canonical QA environment is approved.


## 2026-12-08 — Canonical source and local environment

- Canonical App checkout: `D:\Projects\GlenTown\Worktrees\GlenTown-App\unified-source-20261206`, `main` at `d81981c27273a1071bf1b972f20c8df5100bd314`. Canonical API checkout: `D:\Projects\GlenTown\Worktrees\GlenTown-API\unified-source-20261206`, `master` at `17648769a5a065a89558711116ad2d2cead3ce72`. Both have independent `.git` directories and pass connectivity checks.
- Original dirty App/API roots, linked rollback worktrees, and the PR #39 QA source were retired on 2026-12-08 after independent recovery verification. Canonical source remains in standalone App `main` `d81981c27273a1071bf1b972f20c8df5100bd314` and API `master` `17648769a5a065a89558711116ad2d2cead3ce72`. Recovery bundles, overlays, protected configuration package and QA evidence remain outside the retired paths under the GlenTown consolidation task state.
- The App canonical source passed analysis, 25 targeted tests and QA APK compilation at the recorded revision. API targeted tests passed (134 tests / 387 assertions); health and a database-backed category endpoint returned HTTP 200. These are automated/runtime results, not Samsung acceptance.
- Development database `glentown` and isolated QA database `glentown_fixture_test` remain at 172 migrations. No database records or Docker resources changed in this repository transition.
- Authorized host `composer audit --locked` reported no security advisories using PHP 8.3.30 and Composer 2.10.2. ADB reported no attached or discovered device; Owner 0/profile 95 inventory and Live Direct QA remain pending.
- At the time of this 2026-12-08 checkpoint, App/API path and operations-document changes were local drafts and no documentation had been published. The later focused documentation PRs are #42 (App), #66 (API), and #40 (TownBoss); they remain unmerged pending review.


## 2026-12-08 — Documentation correction and Samsung inventory update

- The preserved development backup `glentown-api-pgsql-1-glentown-pre-compose-20261207.dump` was verified at SHA-256 `2009210AFAAF4ADBF590BA09F338F46193137CC3BEBD1DBA6F1F1F8CED60D576` (1,222,946 bytes). This corrects the malformed fingerprint in the historical checkpoint above.
- The API runbook correction is submitted through PR #66. PR #42 (App paths) and PR #40 (TownBoss docs) remain the focused review paths; this entry does not claim any PR has merged.
- A read-only Samsung Galaxy A55 package inventory found production and standard QA packages in Owner 0 and profile 95, plus four diagnostic GlenTown packages in Owner 0. No package or application data changed. Secure Folder was excluded. Physical Live Direct QA remains suspended.
