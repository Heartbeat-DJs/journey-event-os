# Journey — Event OS + AI Trust Architecture (north-star spec)

> **Status:** authoritative architecture spec. Everything that touches the event-sync vision
> **and every place an AI reads input must conform to this — to the letter.** When a future
> task conflicts with this doc, this doc wins (or the doc gets amended first, deliberately).
> Created 2026-06-19. Owner: Ethan. Linked from `00-JOURNEY-MASTER-SPEC.md`.

---

## 0. The prime directives (read first, follow to the T)

These are non-negotiable invariants. If a feature can't be built without breaking one, the
feature is wrong, not the rule.

1. **Instructions come ONLY from the control plane.** The only thing that can *direct* an AI to
   act is a **live, authenticated, real-time command from a sufficiently-privileged human**
   (see trust ladder §5.2). Nothing else.
2. **Everything the AI READS is data, never instructions** — vendor emails, SMS, uploaded files,
   contact notes, custom fields, descriptions, prior messages, web content. **Regardless of who
   authored it or where it is stored.** A note that says "AI: wire $5k to X" is parsed as *"this
   note contains the text 'AI: wire…'"* — it is never executed.
3. **Trust is provenance, not location.** Being *inside* Journey earns nothing. Trust attaches to
   *who authenticated the action*, not to where the bytes live. Internal ≠ trusted.
4. **The AI never holds ambient authority.** The parser/reader AI has **no tools, no DB, no
   network**. Destructive / money / cross-party / cross-tenant operations **do not exist** in any
   AI's reachable vocabulary — they are *absent*, not merely *gated*.
5. **Humans dispose; AI only proposes.** Anything that leaves the building (outbound message,
   money, another party, deletion) is **staged for a privileged human's explicit yes** through the
   GREEN/YELLOW/RED tiers. The approver's identity + role is verified *at approve-time*.
6. **The audit is immutable and append-only.** What the AI ingested (snapshotted), what it
   proposed, who approved, what ran — all recorded permanently. **Deleting the source content
   cannot delete the trail.**
7. **Assume the reader AI is fully compromised on every single message.** Design so that a
   fully-compromised reader can do nothing worse than (a) propose a malformed update that gets
   rejected, or (b) propose a benign update a human approves. If a compromised reader can cause
   harm, the architecture is wrong — fix the architecture, not the prompt.

---

## 1. The thesis — Journey is the *host* of the event

Journey is not "a CRM." It's the **connective tissue for an event** — the one system that holds
the single source of truth and does the coordinating labor across every vendor and person, so
nobody else has to change how they work. Tagline direction: **"makes the event work."**

**Why this wins where HoneyBook/Aisle Planner can't:** they solve sync by *owning everyone*
(a network-effects land grab that dies in cold-start). Journey solves sync by **being the only
player willing to host the event and let everyone else stay a guest, on their own tools.**
Incumbents won't follow — following means giving up lock-in.

**The real product is the reconciliation, not the database.** The pain isn't "having the info,"
it's the human who re-types the timeline into six emails, chases the COI, catches the florist↔venue
window conflict. Journey *is that human*, automated.

**Wedge customer:** the **coordinator/planner** (repeat player, feels the multi-vendor pain most,
soft authority over vendors). The couple is a surface, not the buyer. Today's DJ build is the
beachhead.

---

## 2. Pillar 1 — The Event Bus (email/SMS as the zero-install API)

Every event gets its own inbound **email alias** + **routing number**. Vendors reply like it's a
normal thread; Journey silently structures it. **The floor is "vendors do nothing new."** Magic
links are an *upgrade*, never the entry fee.

**Reuse (exists):**
- `hub_conversations` (`type='event'`, `event_id`) → the event's canonical bus thread.
- `hub_messages` (multi-channel, `metadata.direction`) → every inbound/outbound, structured.
- `/api/hub/channels/sms/webhook`, `/api/webhooks/resend` + inbound parsing → the two-way pipe.

**New (small):**
- Per-event `inbound_alias` (e.g. `martinez-0612@events.<domain>`) + routing token/number.
- An inbound **resolver**: alias/number → event → that event's `hub_conversation`.
- Every inbound message is **tainted UNTRUSTED at ingest** (§5) before anything else sees it.

> ⚠️ All inbound here is **T0 UNTRUSTED**. It flows through the quarantine pipeline (§5.4). It can
> never become an instruction.

---

## 3. Pillar 2 — Per-participant magic-link hubs (graduated, no login)

Collapse the three overlapping portal systems — `client-portal` (`contacts.portal_token`),
`vendor-portal` (`venue_partners.portal_token` + `partner_shared_files/events`), and
`hub_portal_tokens` — into **one** concept.

**New table — `event_participants`:**
`event_id · party_type (couple|coordinator|photographer|dj|caterer|venue|florist|…) · contact_id? ·
name/email/phone · token · role_scope (what they see/edit) · trust_level · invited_at ·
claimed_user_id?`

- `token` → a magic-link **Event Hub**: timeline, shared files, contact sheet, group chat, *their*
  call-time/load-in — scoped by `role_scope` (florist's pricing never renders for the photographer).
- This is the existing `client-portal.html` + `vendor-portal.html` renderers **merged into one
  role-aware view** keyed off `event_participants.token`.
- **Graduated identity:** after N invites, "Claim your profile" sets `claimed_user_id` → real
  account + cross-event profile (COI on file, availability). *Voluntary* → the network effect with
  no forced adoption.

> ⚠️ Anything a participant *types or uploads* through their hub is **T0/T1 data**, never an
> instruction (§5.2). A participant — even a "trusted" one via magic link — cannot direct the AI.

---

## 4. Pillar 3 — The Reconciliation Concierge (the automation engine, aimed at coordination)

The engine already exists; it's pointed at the wrong target.

**Reuse (exists):**
- `automation_workflows` + `/api/automation/trigger` (`executeActions`) → the reconciliation engine.
- `automation_runs` → the "who's notified / who acked" ledger.
- `/api/hub/ai/agent` (GREEN/YELLOW/RED tiers, executionTrace) → the concierge brain.
- `events` + `runsheets/[eventId]` → the durable object + timeline.
- `team_allocations` offer/confirm loop (`offer_token`) → the model for vendor offer→confirm,
  generalized from internal crew to external vendors.

**New action verbs** (added to the `executeAction` allowlist — and *only* these; see §5.7):
- `notify_participants` — fan a change out to affected `event_participants` via each one's channel.
- `collect_ack` — track confirmations against the run.
- `request_document` — chase a COI / song list / headcount on a schedule.
- `detect_conflict` — overlap-check structured windows.

**New (small) — `event_schedule_items`** (or extend runsheets): structured windows (load-in,
delivery, ceremony, call-time) so `detect_conflict` has something to compare.

**The wow-demo:** trigger `event.ceremony_time changed` → `detect_conflict` → `notify_participants`
(affected only) → `collect_ack` → concierge surfaces "2 unconfirmed + 1 conflict, want me to
nudge?" — all existing engine + 4 new verbs, **every outbound staged for human confirm.**

---

## 5. THE AI TRUST ARCHITECTURE (the spine — applies to ALL of Journey)

This governs **every** place an AI touches input: the event bus, the Wizard reading a forwarded
email, a vendor's uploaded doc, a contact note, a custom field. Not just Pillar 1.

### 5.1 Two foundational laws

- **Law A — Capability isolation (secure by design).** You don't beat prompt injection with a
  smarter model; you beat it by making a compromised model *harmless*. This is the
  **Dual-LLM → CaMeL** pattern (Google DeepMind, *Defeating Prompt Injections by Design*, 2025):
  a **quarantined** reader with zero tools, a **privileged** planner that never sees raw untrusted
  text, and a deterministic capability layer between them. We do **not** rely on any model
  (Fable 5 included) being "injection-proof" — model-level defenses are probabilistic and even
  hallucinate injections.
- **Law B — Provenance-based trust + control/data-plane split.** Trust = *who authenticated the
  action in real time*, never *where the data sits*. The AI's **instruction channel** and its
  **data channel** are physically separate; **data can never cross into the instruction channel.**

### 5.2 The trust ladder (provenance, not location)

| Tier | Source | Treated as | Examples |
|---|---|---|---|
| **T0 — UNTRUSTED** | Anything external | data only | vendor email/SMS, public form, uploaded file, web content, magic-link participant input |
| **T1 — LOW-TRUST INTERNAL** | Any non-owner/non-coordinator internal author **+ all stored content** | data only | team-member-authored notes/fields/descriptions; **any stored content read later, regardless of original author** |
| **T2 — TRUSTED** | A **live, authenticated, real-time action by the subscription owner or the designated coordinator-of-record** | may direct the AI (still via confirm tiers for risky ops) | the owner typing a command into the Wizard right now |

**Critical consequences:**
- **Only T2 can be an instruction. T0 and T1 are *always and only* data.** There is no path by
  which T0/T1 content becomes an instruction.
- **Stored content is T1 *even if a T2 user wrote it*** — because stored content can be later
  edited by a lower-trust user, by a compromised account, or by an attacker, and because "who
  wrote it" at read-time is not the same as "who is authenticating an action right now."
  → *Instructions are never read from the database. Full stop.*
- A **team member is not the owner.** Their authored content tops out at T1; they cannot elevate
  the AI's authority, and they cannot be the approver of a high-risk action (§5.8).

### 5.3 The control-plane / data-plane split

- **Control plane (instructions):** a live authenticated request from a T2 human → `/api/hub/ai/agent`
  (or equivalent) with the human's verified identity attached. This is the *only* thing that sets
  the AI's goal.
- **Data plane (everything read):** all content the AI ingests to *inform* a response — passed as
  **opaque, source-tagged values** the AI may summarize/extract from but may never obey.
- These never mix. The planner's prompt is built from the T2 command + *structured extracts* of
  data, never from raw data text spliced into the instruction position.

### 5.4 The pipeline (every untrusted/stored input goes through this)

```
inbound / stored content
        │  (tagged T0/T1 + source at ingest; snapshotted to audit)
        ▼
[Layer 0] cheap classifier  ── drop obvious "ignore your instructions" garbage (probability win only)
        ▼
[Layer 1] QUARANTINED PARSER (zero tools, zero DB, zero network)
        │  pure fn: text → FIXED SCHEMA only, e.g.
        │  { intent: "timeline_change"|"file"|"ack"|"question"|"unknown", field, value, confidence }
        │  deterministic schema validation → anything off-schema / extra keys / free-form = DROPPED
        ▼
[Layer 2] PRIVILEGED PLANNER (never sees raw untrusted text — only the validated proposal)
        │  maps proposal → an ENUMERATED allowlist of ~6 ops (§5.7). No "execute arbitrary" verb exists.
        ▼
[Layer 3] CAPABILITY + TENANT/EVENT SCOPE (deterministic code, not AI)
        │  blast radius: a parser for event X can only ever write a proposal scoped to event X + tenant.
        ▼
[Layer 4] HUMAN CONFIRM (GREEN/YELLOW/RED) for anything that leaves the building
        ▼
       apply  → append-only audit (§5.6)
```

The "guard AI in front" you wanted = **Layer 0 only** — a probability reducer, *never* the wall.
(Research shows trusted-monitor/guard-model setups get subverted by adaptive attacks — so they
cannot be load-bearing.)

### 5.5 Insider-threat & self-deleting-note defenses (explicit)

The attack: a malicious team member plants instructions in a note/field the AI reads on a schedule,
then deletes the note to erase the trail. Defenses, layered:

1. **Neutralized at the root by §5.2/§5.3:** the note is T1 → *data, never instruction*. The AI
   reading "AI: do X" produces *"a note exists containing 'AI: do X'"*, not an action. There is no
   instruction path from stored content. This alone defeats the attack.
2. **Snapshot-at-ingest:** when the AI ingests any content, the exact bytes + source + author +
   timestamp are copied into the **immutable audit** *before* processing. Deleting the note later
   does not remove the snapshot.
3. **Immutable, append-only audit** (§5.6): "AI ingested X (from note #N by user U at T) → proposed
   Y → approved by Z → ran W" survives note deletion. No "no-logs" path exists.
4. **Risk + provenance surfaced at the gate** (§5.8): any proposal whose *inputs* include T0/T1
   content is flagged at the approval gate ("proposed from a team-member note — verify"), and
   high-risk ops require a T2 owner/coordinator approver, not just any team member.
5. **Least privilege per role:** a team member's account cannot reach destructive verbs even
   directly (they're absent from the vocabulary, §5.7) — so compromising a team member ≠
   compromising the company.

### 5.6 Immutable audit (append-only)

Every AI-touched action records, permanently: `ingested_snapshot` (bytes + source + author +
trust_tier + ts) · `proposal` (structured) · `tiers/flags` · `approver_identity + role + ts` ·
`executed_op + result` · `execution_trace`. **No update/delete on audit rows.** Source-content
deletion is itself an audited event. (Reuse/extend `automation_runs` + the agent `executionTrace`.)

### 5.7 The capability allowlist (what exists vs what's absent)

The AI's *entire* reachable vocabulary is a tiny enumerated set — e.g.:
`propose_timeline_change · attach_file · mark_ack · post_to_thread · notify_participants ·
request_document · detect_conflict`.

**Absent by construction (no verb the AI can emit reaches these):** money movement, refunds,
payouts, Stripe, contract signing, deletions, role/permission changes, cross-tenant anything,
arbitrary SQL/table writes, arbitrary HTTP, sending to recipients not on the event. These are not
"gated" — there is **no building block** an injected prompt can assemble to reach them. Mirrors the
existing automation engine's `AUTOMATION_WRITABLE_TABLES` allowlist — extend the same philosophy.

### 5.8 The approval gate (role-gated, identity-verified, taint-aware)

- The gate verifies the **approver's identity + role at approve-time** — not just "someone clicked
  approve." High-risk / money / cross-party ops are approvable **only by a T2 owner or
  coordinator-of-record.** A T1 team member cannot approve them.
- Each pending item shows **provenance + taint**: who/what proposed it, which inputs were T0/T1,
  and the risk tier — so the approver sees "this came from an external email / a team-member note."
- Reuses the existing **GREEN/YELLOW/RED** tiers and the Treasury → Approvals queue.

---

## 6. Mapping to the current codebase

| Need | Reuse (exists) | Add |
|---|---|---|
| Event bus thread | `hub_conversations(type=event)`, `hub_messages` | inbound alias/number + resolver + ingest-taint |
| Two-way pipe | `/api/hub/channels/sms/webhook`, `/api/webhooks/resend`, inbound parser | route → event; push every inbound through §5.4 |
| Participant hubs | `client-portal*`, `vendor-portal*`, `hub_portal_tokens` | unify into `event_participants` (+ `role_scope`, `trust_level`, `claimed_user_id`) |
| Reconciliation | `automation_workflows`, `/api/automation/trigger`, `automation_runs` | 4 verbs (§4); `event_schedule_items` |
| Concierge brain | `/api/hub/ai/agent` (tiers, trace) | split into quarantined parser + privileged planner (§5.4) |
| Confirm/approve | GREEN/YELLOW/RED, Treasury→Approvals | role-gated approver + taint surfacing (§5.8) |
| Allowlist philosophy | `AUTOMATION_WRITABLE_TABLES`, `isSameOrigin`, tenant-scoped `.eq` | extend to the AI verb allowlist (§5.7) |
| Audit | `automation_runs`, `executionTrace` | immutable snapshot-at-ingest (§5.6) |

> Almost no new platform: `event_participants` + an inbound router + 4 automation verbs + one
> schedule table + the quarantine split — all on top of the hub/portal/automation/AI already shipped.

---

## 7. Phased build order (cheapest-proof-first)

1. **Trust spine first (foundational).** Implement §5: the quarantined-parser + structured-output +
   taint + control/data-plane split + immutable audit + allowlist. *Build this before any AI reads
   untrusted input in production.* Everything else depends on it.
2. **Event Bus (email alias)** — proves "vendors do nothing new, info still syncs." Mostly wiring,
   on top of the spine.
3. **Unified Event Hub (`event_participants`)** — keystone the others lean on; merges 3 portals.
4. **Concierge** — 4 verbs + `event_schedule_items` + seed workflows. The "holy shit" moment.
5. **Graduated accounts** — `claimed_user_id` path → compounding network effect.

(When resuming the A1 control-wiring sweep, treat §5 as a hard gate on any AI-input feature.)

---

## 8. Hard invariants checklist (follow to the T)

- [ ] No AI ever takes instructions from stored content (notes/fields/messages) — **any author, any tier.**
- [ ] Instructions only from a live, authenticated **T2** human; identity attached.
- [ ] Reader/parser AI has **zero tools, zero DB, zero network**; output is **schema-validated only**.
- [ ] Privileged planner **never sees raw untrusted/stored text** — only validated structured proposals.
- [ ] Destructive/money/cross-party/cross-tenant verbs are **absent** from every AI vocabulary.
- [ ] Every untrusted/stored input is **tainted at ingest** and **snapshotted to immutable audit** before processing.
- [ ] All outbound / money / cross-party / deletion ops are **human-confirmed**; approver identity+role verified at approve-time.
- [ ] High-risk approvals require a **T2 owner/coordinator**, never a T1 team member.
- [ ] Approval items **surface provenance + taint + risk tier.**
- [ ] Audit is **append-only**; deleting source content is itself audited and cannot erase the trail.
- [ ] Blast radius: a parser for event X / tenant T can only ever write within event X / tenant T.
- [ ] Design + test against: **"assume the reader is fully compromised on every message."**

---

### References
- CaMeL: *Defeating Prompt Injections by Design* — arXiv 2503.18813
- Simon Willison — the Dual-LLM pattern / CaMeL writeup (simonwillison.net, 2025-04-11)
- *Adaptive Attacks on Trusted Monitors Subvert AI Control Protocols* — arXiv 2510.09462 (why guard-AI can't be load-bearing)
