# cAIdance — Spec-Driven Development for Claude Code

A seven-phase workflow that turns a prose description into a validated behavioral spec, a dependency-ordered task graph, and verified implementation — all driven by [Allium](https://github.com/juxt/allium) specifications.

Credit where credit its due
https://github.com/michaelwhitford for nucleus and mementum
https://github.com/juxt/allium for allium specs

## Why

LLMs are good at generating code. They are bad at maintaining coherence across files, respecting invariants they weren't told about, and knowing when they're done. cAIdance fixes this by making the spec the source of truth:

- **Spec before code.** Every feature starts as a behavioral specification — entities, rules, preconditions, outcomes. The spec is validated before any code is written.
- **Plan before implement.** The spec is decomposed into a dependency-ordered task graph. Each task knows which spec constructs it implements and what layer it targets.
- **Implement against spec.** Each task is executed with spec alignment: `requires:` → guards, `ensures:` → outcomes, `traces:` → fn calls. The spec drives the code, not the other way around.
- **Statecharts, not prose.** Each phase is an EDN statechart with explicit states, transitions, guards, and abort paths. Re-entry is safe. Progress is persisted on disk.

## The seven phases

```
caidance:init     → scaffold feature folder (prompt.md, spec.allium, tasks.edn)
caidance:elicit   → conversational spec exploration (optional, uses nucleus-allium :eliciting)
caidance:spec     → distill prompt.md into Allium v3 spec (uses nucleus-allium :distilling)
caidance:validate → structural check + project policy check
caidance:plan     → decompose spec into dependency-ordered tasks.edn
caidance:implement→ execute tasks one-by-one with spec alignment and verification
caidance:close    → update project state, capture learnings, suggest doc refresh
```

Each phase produces a file that the next phase consumes. Everything lives in `features/<feature-name>/`.

## Installation

### 0. Initialize CLAUDE.md/AGENTS.md with a VSM structure

cAIdance expects your project's `CLAUDE.md` (or `AGENTS.md`) to have at minimum:

- **S5 — Identity**: what the project IS, its core invariants and values
- **S3 — Control**: operational policies and constraints (e.g. "balance never goes negative", "denied requests are terminal")

The `caidance:validate` phase reads S3 to check your spec against project policy. Without it, validation still runs structural checks but skips policy alignment.

**Guided path:** Paste the contents of [`prompts/VSM.md`](prompts/VSM.md) into a conversation with Claude to collaboratively author a full five-layer VSM (S5→S1) for your project.

**Quick path:** If you already have a `CLAUDE.md`, ensure it has at least the two sections above. See this project's own [`CLAUDE.md`](CLAUDE.md) for a worked example of the full VSM structure.

### 1. Copy skills into your project

```
.claude/skills/
├── caidance/                      ← this directory
│   ├── SKILL.md
│   ├── feature-init/SKILL.md
│   ├── feature-elicit/SKILL.md
│   ├── feature-spec/SKILL.md
│   ├── feature-validate/SKILL.md
│   ├── feature-plan/SKILL.md
│   ├── feature-implement/SKILL.md
│   └── feature-close/SKILL.md
└── nucleus-allium/           ← required dependency
    └── SKILL.md
```

### 2. Required dependency: nucleus-allium

caidance uses [nucleus-allium](../nucleus-allium/SKILL.md) for spec generation (`caidance:spec`), conversational elicitation (`caidance:elicit`), and structural validation (`caidance:validate`). It must be installed alongside caidance in your `.claude/skills/` directory.

### 3. Optional: MCP tool integrations

caidance's implement phase auto-detects available MCP tools for richer workflows:

- **[clojure-mcp](https://github.com/sbenning/clojure-mcp)** — if detected, Clojure tasks use REPL-driven editing (`clojure_edit`, `clojure_eval`) instead of Write/Edit
- **[next-devtools](https://github.com/nicholasgriffintn/next-devtools-mcp)** — if detected, frontend tasks use browser verification (`browser_eval`) instead of manual checking

Without these tools, implement falls back to Write/Edit for all languages. No MCP tools are required.

## Allium — the spec language

caidance uses [Allium v3](https://github.com/juxt/allium/blob/main/references/language-reference.md) as its behavioral specification language. Allium captures:

- **Entities** with typed fields, lifecycle transitions, and state-dependent presence (`when` clauses)
- **Rules** with triggers (`when:`), preconditions (`requires:`), and outcomes (`ensures:`)
- **Traces** that reference existing functions the implementation must call
- **Surfaces** that declare UI/API boundaries with `exposes:` and `provides:`
- **Contracts** for reusable obligation patterns (`demands`/`fulfils`)
- **Config** for tunable parameters with defaults
- **Invariants** for system-wide properties

See the [Allium Language Reference](https://github.com/juxt/allium/blob/main/references/language-reference.md) for complete syntax.

## Worked example: Invitation feature

### 1. `caidance:init invitation`

Creates:
```
features/invitation/
├── prompt.md       (empty)
├── spec.allium     (empty)
└── tasks.edn       (empty)
```

### 2. Fill `prompt.md`

```markdown
# Invitation

Users can invite others to join the system by email. An invitation has an expiry
(7 days by default). The invitee receives an email with a unique token link.
Clicking the link before expiry creates their account. Expired invitations can
be resent (which generates a new token and resets the expiry). An invitation
can be revoked by the inviter at any time before it's accepted.
```

### 3. `caidance:spec invitation`

Produces `spec.allium`:

```allium
-- allium: 3

entity Invitation {
  email: String
  token: String
  inviter: User
  status: pending | accepted | revoked | expired
  expires_at: Timestamp
  accepted_at: Timestamp? when status = accepted

  transitions status {
    pending -> accepted
    pending -> revoked
    pending -> expired
    terminal: accepted, revoked, expired
  }

  invariant UniqueActiveToken {
    forall i1, i2 in Invitation:
      i1.token = i2.token and i1.status = pending and i2.status = pending
      => i1 = i2
  }
}

external entity User {
  email: String
  name: String
}

config {
  invitation_expiry: Duration = 7.days
  max_resends: Integer = 3
}

rule SendInvitation {
  when: InviteRequested(email, inviter)
  requires: not exists(Invitation where email = email and status = pending)
  ensures:
    Invitation.created(email: email, inviter: inviter, token: generate_token(), expires_at: now + invitation_expiry, status: pending)
    EmailSent(to: email, template: "invitation", token: invitation.token)
  traces: notifications/send-email!
  @guidance -- POST /api/invitations; 409 if active invitation exists for email
}

rule AcceptInvitation {
  when: TokenClicked(token)
  let invitation = Invitation where token = token and status = pending
  requires: invitation.expires_at > now
  ensures:
    invitation.status = accepted
    invitation.accepted_at = now
    User.created(email: invitation.email)
  traces: accounts/create-user!
  @guidance -- POST /api/invitations/accept; token in request body; 410 if expired
}

rule RevokeInvitation {
  when: RevokeRequested(invitation, actor)
  requires: invitation.status = pending
  requires: actor = invitation.inviter
  ensures: invitation.status = revoked
  @guidance -- DELETE /api/invitations/:id; 403 if actor != inviter
}

rule ExpireInvitations {
  when: ScheduledCheck()
  for invitation in Invitation where status = pending and expires_at <= now:
    ensures: invitation.status = expired
  @guidance -- background job, runs hourly
}

rule ResendInvitation {
  when: ResendRequested(invitation, actor)
  requires: invitation.status = expired
  requires: actor = invitation.inviter
  ensures:
    invitation.status = pending
    invitation.token = generate_token()
    invitation.expires_at = now + invitation_expiry
    EmailSent(to: invitation.email, template: "invitation", token: invitation.token)
  traces: notifications/send-email!
  @guidance -- POST /api/invitations/:id/resend; 400 if not expired
}

surface InvitationManagement {
  facing inviter: User
  context invitations: Invitation where inviter = inviter

  exposes: invitations with [email, status, expires_at]
  provides:
    SendInvitation(email) when true
    RevokeInvitation(invitation) when invitation.status = pending
    ResendInvitation(invitation) when invitation.status = expired

  @guidance -- /invitations page; table with actions column
}
```

### 4. `caidance:validate invitation`

Checks:
- Allium structural validity (all fields typed, transitions consistent, etc.)
- Project policy (reads CLAUDE.md for invariants — e.g., if your project says "denied is terminal", the check verifies no spec transitions violate that)

Output: `Spec is valid — you may now run caidance:plan`

### 5. `caidance:plan invitation`

Produces `tasks.edn`:

```edn
[{:id :create-invitation-migration
  :description "Create invitations table with status enum, token, email, inviter_id FK, expires_at, accepted_at"
  :deps []
  :status :pending
  :files-modified []
  :meta {:layer :migration
         :spec-ref "entity Invitation"}}

 {:id :invitation-schema
  :description "Define malli schemas for Invitation entity and API request/response shapes"
  :deps [:create-invitation-migration]
  :status :pending
  :files-modified []
  :meta {:layer :schema
         :spec-ref "entity Invitation"}}

 {:id :invitation-db
  :description "DB namespace: create!, find-by-token, update-status!, find-active-by-email, find-expired"
  :deps [:create-invitation-migration]
  :status :pending
  :files-modified []
  :meta {:layer :db
         :spec-ref "entity Invitation"}}

 {:id :send-invitation-domain
  :description "Pure validation + orchestration fn for SendInvitation rule"
  :deps [:invitation-db :invitation-schema]
  :status :pending
  :files-modified []
  :meta {:layer :domain
         :spec-ref "rule SendInvitation"
         :notes "traces: notifications/send-email! — call, don't re-implement"}}

 {:id :accept-invitation-domain
  :description "Pure validation + orchestration fn for AcceptInvitation rule"
  :deps [:invitation-db :invitation-schema]
  :status :pending
  :files-modified []
  :meta {:layer :domain
         :spec-ref "rule AcceptInvitation"
         :notes "traces: accounts/create-user! — call, don't re-implement"}}

 {:id :revoke-invitation-domain
  :description "Pure validation + orchestration fn for RevokeInvitation rule"
  :deps [:invitation-db]
  :status :pending
  :files-modified []
  :meta {:layer :domain
         :spec-ref "rule RevokeInvitation"}}

 {:id :expire-invitations-domain
  :description "Background job: find all pending+expired invitations, update status"
  :deps [:invitation-db]
  :status :pending
  :files-modified []
  :meta {:layer :domain
         :spec-ref "rule ExpireInvitations"}}

 {:id :resend-invitation-domain
  :description "Pure validation + orchestration fn for ResendInvitation rule; enforce max_resends config limit (default 3) as a requires guard"
  :deps [:invitation-db]
  :status :pending
  :files-modified []
  :meta {:layer :domain
         :spec-ref "rule ResendInvitation, config max_resends"
         :notes "traces: notifications/send-email!"}}

 {:id :invitation-handlers
  :description "REST handlers: POST /invitations, POST /accept, DELETE /:id, POST /:id/resend"
  :deps [:send-invitation-domain :accept-invitation-domain :revoke-invitation-domain :resend-invitation-domain]
  :status :pending
  :files-modified []
  :meta {:layer :backend
         :spec-ref "rules SendInvitation, AcceptInvitation, RevokeInvitation, ResendInvitation"}}

 {:id :invitation-frontend
  :description "Invitation management page: table with email, status, expires_at; action buttons per row"
  :deps [:invitation-handlers]
  :status :pending
  :files-modified []
  :meta {:layer :frontend
         :spec-ref "surface InvitationManagement"}}

 {:id :invitation-domain-tests
  :description "Pure unit tests for validate-send, validate-accept, validate-revoke, validate-resend"
  :deps [:send-invitation-domain :accept-invitation-domain :revoke-invitation-domain :resend-invitation-domain]
  :status :pending
  :files-modified []
  :meta {:layer :test
         :spec-ref "rules SendInvitation, AcceptInvitation, RevokeInvitation, ResendInvitation"
         :test-ns "myapp.domain.invitation-test"}}]
```

### 6. `caidance:implement invitation`

Executes tasks one by one in dependency order. For each task:
1. Reads the `:spec-ref` from spec.allium
2. Dispatches to the right toolchain based on `:layer` (Clojure REPL, frontend devtools, or generic Write/Edit)
3. Enforces spec alignment: `requires:` → guards, `ensures:` → outcomes, `traces:` → fn calls
4. Asks user confirmation before marking done
5. Persists `:files-modified` to tasks.edn

### 7. `caidance:close invitation`

- Verifies all tasks are done/skipped
- Updates project state tracking
- Proposes learnings from implementation surprises
- Suggests refreshing system docs if domain files changed

## Project-specific customization

caidance is project-agnostic by default. To customize it for your project:

### Policy validation (caidance:validate)
Add invariants to your project's `CLAUDE.md` in an S3/Control section. The validate phase reads these and checks the spec against them. Example:

```markdown
## S3 — Control
- Balance never goes negative
- Only direct manager may approve
- Denied requests are terminal — no reopening
```

### Design system (caidance:implement)
If your project has design docs (DESIGN.md, design tokens, screen mockups), the implement phase reads them before UI tasks. Just put them in a discoverable location and reference them in CLAUDE.md.

### State tracking (caidance:close)
Close looks for whatever state-tracking mechanism your project uses: CLAUDE.md status sections, state.md, CHANGELOG, etc. If nothing exists, it reports to the user directly.

### Persistence with mementum (caidance:close)

caidance's close phase is designed to work with [mementum](https://github.com/michaelwhitford/mementum) — a git-based memory and knowledge protocol for AI agents. If your project uses mementum, close integrates naturally:

- **state.md** — close updates the working memory bootloader with feature completion status, new files, and deferred items
- **memories/** — implementation surprises and hard-won patterns become memory files that future sessions can recall
- **knowledge/** — when enough memories accumulate on a topic (≥3), close proposes synthesizing them into a knowledge page
- **distill-vsm** — when domain/schema files change, close suggests refreshing the system VSM in `knowledge/`

Mementum is not required. Without it, close reports completion to the user and proposes learnings for whatever persistence mechanism the project uses (CLAUDE.md, CHANGELOG, docs, or just conversation).

The feedback loop matters: each feature you build through caidance leaves the project smarter for the next one. Specs capture intent, tasks capture structure, and mementum captures what was *surprising* — the part that isn't derivable from code alone.

## How it composes with other tools

caidance is one layer in a larger toolkit:

- **nucleus-allium** (required) — the Allium compiler that powers spec/elicit/validate
- **nucleus-compiler** — compiles prose into EDN statecharts; useful for authoring new caidance phases
- **mementum** — git-based memory/knowledge protocol; `caidance:close` feeds learnings back into project memory
- **distill-vsm / drift-vsm** — agents that produce and verify system knowledge; `caidance:close` can suggest running these after domain changes
- **/simplify** — code review skill; `caidance:implement` suggests running it after completion

None of these are required except nucleus-allium. caidance works standalone with just the Allium dependency.