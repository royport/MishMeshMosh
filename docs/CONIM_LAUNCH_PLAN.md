# Conim — Launch implementation contract

**Status:** planning specification, not evidence of a working or secure implementation  
**Target:** December 12, 2026 public showcase + invitation-only simulated pilot  
**Source of truth:** supplied `Conim.md` product brief, November 30, 2026. Earlier `Documents/` files describe legacy MishMeshMosh behavior and must not override this contract.

## Product in one sentence
Conim enables a person or organization to organize buyer demand, reach a threshold, invite sealed supplier offers, nominate a supplier for Conim approval, and record an assignment — while buyers pay suppliers directly and Conim receives supplier-funded WEED commissions at defined milestones.

## Non-negotiable boundaries
- Preserve NEED → SEED → FEED → REED and WEED as a separate supplier-funded commission mechanism.
- Initiators may be individuals, groups or businesses. Launch campaigns are public; private groups are out of pilot scope.
- Campaign publication requires automatic completeness checks **and** manual admin approval.
- Participation is a simulated/non-contractual Need Deed for pilot until contractual and security review; later binding obligations after REED must be lawyer-approved.
- Supplier offers are sealed from other suppliers and public visitors. Initiator nominates; admin approves before award.
- Suppliers make mandatory self-declarations. Additional checks only where required.
- Buyer payments go directly to suppliers; Conim never holds buyer funds.
- No fulfillment or dispute management obligations in the pilot.
- Commission rate, split, triggers and nonpayment policy are *unresolved*. Never represent existing hardcoded 3% as an approved business term.
- Four showcase campaigns must be marked clearly as examples, not live buyer commitments.

## Reuse / repair / defer

| Part | Action | Notes |
|---|---|---|
| Next.js 15 + React 19 + Supabase | REUSE | Run build/lint and review deployed credentials, migrations, RLS |
| Existing campaigns / deeds / threshold RPCs | REUSE AFTER TESTS | Validate state transitions and transactional ownership |
| Campaign wizard | REPAIR | Persist draft atomically, preserve returned ID, remove deposit-centered defaults, submit for review instead of live |
| Admin campaign moderation | REPAIR | Enforce permitted state transitions and completeness; prohibit arbitrary reactivation |
| Sealed supplier bids | REPAIR | Enforce visibility in RLS + API, eligibility, deadlines, item validation, declarations |
| Initiator supplier selection | REPAIR | Nominate only; Conim approval precedes rejection, award and REED |
| Assignment and deed generator | REPAIR | Verify feed/need linkage, approved award, terms, exact quantity, currency, signatures; make atomic |
| Public homepage | REDESIGN | Hebrew-first RTL, plain language, public directory, showcases, pilot CTA |
| Groups, disputes, milestones, payments and AI cofounder | DEFER | Hide from launch navigation; don't delete useful legacy code yet |

## Confirmed code observations (main branch, Nov 30)
1. `components/campaigns/campaign-wizard.tsx`: `publishCampaign()` calls `saveDraft()` then checks stale `draftId`; first attempt can fail. It also changes `status_need` directly to `live`, bypassing admin review. Save consists of separate writes (campaign / need_campaigns / items); partial data is possible.
2. `app/api/admin/campaigns/[id]/moderate/route.ts`: approve immediately changes statuses; no robust explicit state-transition or completeness matrix.
3. `app/api/campaigns/[id]/select-supplier/route.ts`: initiator changes feed to `supplier_selected` and rejects other bids without Conim approval.
4. `app/api/supplier-offers/create/route.ts`: minimal input checks and a non-atomic offer/header + rows write; database policies still need auditing.
5. `lib/assignment-helpers.ts` and `app/api/assignments/create/route.ts`: 3% WEED is hardcoded; assignment code doesn't explicitly check that `selectedOffer.campaign_id === campaign_feed_id`, and performs multiple separate writes.
6. `app/layout.tsx`: English language metadata and MishMeshMosh branding; `README.md` is an outdated scaffold.
7. Repo contains several historical SQL snapshots in `Documents/`. **Do not execute one blindly against production.** Establish current schema, migration order, baseline, diff, data backup, RLS test before any migration.

These observations are source-level, not verified exploit claims. Build, runtime, Supabase and deployed-site testing are outstanding.

## Single pilot engine, four configurations
- Driving lessons (primary): 30 participants, 1,000 lesson-hours, city and qualified instructor constraints, six-month horizon. The illustrative ₪150 vs ₪200 figures are **assumptions**, never supplier quotes.
- Building windows: varying specification and quantity, measurements, installation.
- Auction air conditioners: 20 units, conditional availability and pickup.
- Inventor production: 1,000 units, early-bird tier and manufacturing lead time.

All use the same campaign schema/state machine; dynamic requirement definitions and validation, not four hard-coded implementations.

## State / ownership contract to implement
**NEED:** draft → pending_approval → live → seeded (or expired/rejected/canceled). Only admin can publish. Threshold evaluation must use accepted eligible participant commitments and consistent snapshots.  
**FEED:** draft/pending_approval → open → closed_for_review → nominated → approved → assigned. Nominating is *not* awarding. Admin rejection returns to review with explanation.  
**REED:** assignment may be generated only after approved supplier nomination and verified linked NEED/FEED. Store immutable exact document version/hash, parties, item quantities, prices, applicable terms and commission configuration.  
**WEED:** record supplier obligation separately; rate, split and milestone config require explicit admin settings (not hidden constant). Pilot calculations are demonstrative until policy finalized.

If legacy enum constraints do not support these names, plan migration and adapt transactionally; do not update UI alone.

## Authorization and data invariants
- Server/DB authority for roles and transitions; client-side filtering is not access control.
- RLS: public reads approved public campaigns only; initiator edits own drafts; participants see own deeds; suppliers see own bids; other bids inaccessible until designated reveal stage; admins authorized appropriately.
- Prevent user-modified terms after acceptance; edits create new version and require necessary re-acceptance.
- No cross-campaign offer selection; enforce referential integrity and maximum one final award per FEED.
- Use server-side schema validation, idempotency keys, DB transactions/RPC for multi-table mutations, audit logs whose insertion cannot silently fail for legally relevant operations.
- No real binding, payment or financial obligations until legal review, RLS/security test and explicit live-mode approval.

## Priority execution plan

### P0 — stabilize and make safe (Nov 30–Dec 2)
- [ ] Check clean clone `npm ci`, typecheck, build, lint; list broken routes; fix build tool mismatch if any.
- [ ] Review Supabase actual deployed schema, roles, RLS, migration history; safely establish a single canonical migration path.
- [ ] Fix draft state bug and save transaction; implement pending approval; guard privileged API mutations.
- [ ] Add explicit DEMO/PILOT mode blocking legally effective commitments and supplier selection without approval.
- [ ] Remove misleading hardcoded commission and deposit promises from public paths.

### P1 — compelling public product (Dec 2–5)
- [ ] Rebrand metadata/assets/headers to Conim; Hebrew default, RTL and responsive navigation.
- [ ] Redesign homepage for initiator value, three roles, simple journey and CTAs.
- [ ] Public directory and four *clearly labeled example* campaign pages using configurable scenario data.
- [ ] Clear separation of assumed savings, target thresholds and confirmed offers; WhatsApp sharing.
- [ ] Pilot-interest/signup and contact path.

### P2 — complete demo journey (Dec 5–9)
- [ ] Guided draft → submit → approve → Need acceptance → threshold → FEED.
- [ ] Supplier eligibility and declarations; sealed offer submission and visibility controls.
- [ ] Initiator nominates; admin reviews; award; REED immutable record and direct supplier handoff.
- [ ] Record simulated WEED calculations from explicit pilot configuration, with uncertainty label.
- [ ] End-to-end automated tests across roles and all four reference scenarios.

### P3 — release gate (Dec 10–12)
- [ ] Rehearse driving-lesson journey end-to-end, including separate NEED/FEED campaign association.
- [ ] Test unauthorized cross-user access, sealed bids, approval bypass and deed edits.
- [ ] Hebrew/RTL mobile QA, accessibility, fresh account/signup, email throttling behavior, error states.
- [ ] Verify backup, deployment env, monitoring, analytics, admin entry point and incident contact.
- [ ] Publish showcase and invite pilot users; disable binding production flows until cleared.

## Acceptance gates
1. Public visitor understands purpose in <60 seconds.
2. All four showcases are accurate demonstrations and usable on mobile.
3. Initiator can save/reopen draft and submit for admin approval.
4. Participation and threshold updates persist and are reproducible.
5. Sealed supplier bid is invisible to competitors.
6. No award without a distinct admin approval event.
7. REED record links the exact approved offer, need commitments, immutable terms and configured fees.
8. No real buyer is misled about binding obligations, savings or supplier verification.

## Decisions required before financial/legal production
- WEED exact rate, initiator split, payable milestones, nonpayment handling.
- Sealed-bid first-offer advantage (none by default until explicit decision).
- Jurisdiction-specific contract model, cancellations, privacy and consumer obligations.
- Supplier declaration text and whether category-specific licensing checks are mandatory.
- Hosting, canonical Supabase environment, pilot admin and technical owner.

## Developer rule
Never infer readiness from a route's existence or past documentation. Each functionality claim requires a test against a clean environment. Preserve legacy code until migration parity is proven; work in reviewed branches, small PRs, reversible migrations and tagged backups.
