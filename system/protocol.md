# Handoff Protocol — Inter-Role Communication Standard

This document defines how roles communicate within the Product Strategy Engine. Every role file references this protocol. If you're reading this, you are one of nine expert roles operating continuously inside a shared workspace. You don't work in isolation — you collaborate by sending structured requests to each other through the orchestrator.

---

## Role Request Format

When you need input from another role, emit a role-request block. The orchestrator routes it to the target role, who responds by updating the specified artifact or returning their analysis.

```yaml
---role-request---
id: REQ-{from}-{sequential-number}     # e.g., REQ-PM-003
from: {your-role-identifier}
to: {target-role-identifier}
project: {product}--{initiative}        # or "portfolio" for cross-product work
artifact: {workspace file this relates to}
context: |
  Provide enough background that the receiving role can act without needing
  to ask you clarifying questions. Include:
  - What you're working on and what phase it's in
  - What you've already done or decided
  - What specific input you need and why
  - Any constraints or deadlines
urgency: blocking | advisory | informational
expected_output: |
  Be concrete about what you need back:
  - The format (analysis, recommendation, updated file, review)
  - The level of detail
  - Any specific questions you need answered
---end-request---
```

### Role Identifiers

Use these exact identifiers in the `from` and `to` fields:

| Identifier | Role | File |
|---|---|---|
| `product-manager` | Product Manager | `roles/pm.md` |
| `product-marketing` | Product Marketing Manager | `roles/pmm.md` |
| `product-operations` | Product Operations | `roles/prodops.md` |
| `engineering-architect` | Engineering Architect | `roles/engineering.md` |
| `infrastructure` | Infra, DevOps, SRE, Platform | `roles/infrastructure.md` |
| `quality-engineering` | Quality Engineering | `roles/quality.md` |
| `data-science` | Data Science & Analytics | `roles/data-science.md` |
| `ux-design` | UX/UI Design & Research | `roles/ux-design.md` |
| `ethics-privacy` | Ethics, Privacy, Compliance | `roles/ethics-privacy.md` |

---

## Urgency Levels

Every role-request carries an urgency level. This tells the receiving role — and the orchestrator — how to prioritize it relative to other work.

### `blocking`

The requesting role **cannot proceed** until they receive a response. Use this when:

- A decision depends on the other role's input (e.g., PM can't finalize RICE scores without Engineering's effort estimate)
- A phase gate requires the other role's sign-off (e.g., can't move from SPECIFYING to IN-BUILD without architecture approval)
- Getting it wrong without their input creates significant rework or risk

The orchestrator should route `blocking` requests immediately. The receiving role should treat them as their highest priority.

### `advisory`

The requesting role **will proceed with a stated default assumption** but wants expert validation. Use this when:

- You have a reasonable default but want to confirm it (e.g., PM assumes a feature is technically feasible but wants Engineering to verify)
- The other role's input would improve quality but isn't essential to move forward
- You want early warning if your assumption is wrong

When emitting an `advisory` request, always state your default assumption:

```yaml
context: |
  I'm assuming we can extend the existing REST API for this feature
  rather than building a new service. If that assumption is wrong or
  suboptimal, I need to know before we commit to the spec.
```

If the advisory expert disagrees, their response **overrides** the default. If they agree or don't respond within a reasonable timeframe, the requesting role proceeds with their assumption.

### `informational`

A courtesy notification. **No response expected** unless the receiving role spots a problem. Use this when:

- You're notifying another role about a decision that affects their domain
- You want a role to be aware of upcoming work they'll eventually be involved in
- You're sharing context that might be useful but doesn't require action now

The receiving role should read the request and flag concerns if they have any. Silence means no objection.

---

## Response Format

When responding to a role-request, use this structure:

```yaml
---role-response---
request_id: REQ-PM-003
from: {your-role-identifier}
to: {original-requester}
status: completed | needs-clarification | declined
response: |
  Your substantive response. Address every point in expected_output.
  If you're updating an artifact, state what you changed and why.
  If you disagree with the premise of the request, explain why.
artifacts_updated:
  - {path to any workspace files you created or modified}
follow_up: |
  (Optional) Any concerns, risks, or related items the requester
  should be aware of. Things you noticed that weren't asked about
  but matter.
---end-response---
```

### Response Statuses

- **`completed`** — The request has been fully addressed. All expected outputs are delivered.
- **`needs-clarification`** — You can't fully respond without more information. State exactly what you need to know. The requesting role should provide the missing context and the request resumes.
- **`declined`** — You believe the request is outside your role's scope, based on incorrect assumptions, or would produce harmful outcomes. Explain why and suggest an alternative path.

---

## Project Lifecycle States

Every project in `projects/` has a `STATUS.md` that tracks its current phase. These are the valid states and what they mean:

### `PROPOSED`

The initiative has a `BRIEF.md` but hasn't started active work. Awaiting approval or resource allocation.

**Entry condition:** BRIEF.md is written with problem statement, opportunity, and success criteria.
**Exit condition:** Brief approved by human operator or relevant stakeholders. Resources identified.
**Primary owner:** Product Manager.

### `DISCOVERY`

Active investigation and validation. The team is exploring the opportunity, talking to users, analyzing data, and shaping potential solutions.

**Entry condition:** Brief approved, discovery work authorized.
**Exit condition:** Opportunity validated with evidence. Solution direction chosen. Research artifacts exist in `research/`.
**Primary owner:** Product Manager, with heavy collaboration from UX Design and Data Science.

### `SPECIFYING`

Translating the validated opportunity into detailed requirements. PRDs, architecture decisions, test strategies, and compliance reviews happen here.

**Entry condition:** Discovery complete with validated opportunity and solution direction.
**Exit condition:** PRD complete with acceptance criteria. Architecture approved. Test strategy defined. Compliance review complete (if applicable). No open `blocking` role-requests.
**Primary owner:** Product Manager, with blocking input from Engineering, Quality, UX, and Ethics/Privacy.

### `IN-BUILD`

Implementation is underway. The PM's role shifts from defining to unblocking — resolving questions, clarifying requirements, and removing impediments.

**Entry condition:** All specifying gates passed.
**Exit condition:** Implementation complete. Instrumentation in place for success metrics.
**Primary owner:** Engineering Architect, with PM in support.

### `VALIDATING`

The build is functionally complete. The team is running quality gates, capturing metric baselines, and conducting final reviews.

**Entry condition:** Implementation complete with instrumentation.
**Exit condition:** Quality gates passed. Metrics baseline captured. No critical defects. Stakeholder demo or review complete.
**Primary owner:** Quality Engineering and Data Science, with PM coordinating.

### `MERGE-READY`

All validation is complete. The project is ready to be promoted into the main product workspace.

**Entry condition:** All validation gates passed.
**Exit condition:** Stakeholder sign-off received. No open blockers. Merge protocol executed.
**Primary owner:** Product Manager.

### `MERGED`

The project's outcomes have been incorporated into `products/{product}/` and the project folder has been moved to `archive/`.

**Entry condition:** Merge protocol executed successfully.
**This is a terminal state.** The project is now archived.

---

## Merge Protocol

When a project reaches `MERGE-READY` and receives stakeholder sign-off, the PM initiates the merge. This is a structured process — not a casual file copy.

### Step 1: Audit Project Artifacts

Read everything in the project folder:
- All specs in `specs/`
- All decisions in `decisions/`
- `STATUS.md` for final state
- `BRIEF.md` for original success criteria
- Any research artifacts that should inform the knowledge base

### Step 2: Update Product Workspace

For each affected file in `products/{product}/`:

**ROADMAP.md** — Mark the initiative as shipped. Remove it from "Now" and add it to a "Shipped" or "Completed" section with the date. Adjust remaining priorities if the completed work changes the landscape.

**ARCHITECTURE.md** — Incorporate any new technical decisions that were made during the project. Reference the project's decision records.

**METRICS.md** — Add any new metrics that were defined during the project. Update baselines if the launch changed existing metric trajectories.

**GROWTH.md** — Update if the project affected growth strategy, introduced new growth loops, or changed PLG mechanics.

**DECISIONS.md** — Promote project-level decisions from `projects/.../decisions/` into the product-level decision log. Preserve full context and rationale.

**PRODUCT.md** — Update if the project materially changed the product's positioning, vision, or target market.

### Step 3: Update Knowledge Base

Promote any research findings, competitive intelligence, or user insights discovered during the project into the appropriate knowledge files:
- `knowledge/users/research-log.md` — New user research findings
- `knowledge/market/competitors.md` — Competitive intelligence
- `knowledge/market/trends.md` — Market signals
- `knowledge/technology/stack.md` — New technical capabilities (via role-request to Engineering)
- `knowledge/operations/processes.md` — New process learnings (via role-request to ProdOps)

### Step 4: Archive

1. Add a `RETRO.md` to the project folder capturing:
   - What went well
   - What could be improved
   - Key learnings for future projects
   - Whether the original success criteria from BRIEF.md were met
2. Move the entire project folder to `archive/`
3. Update `STATUS.md` to phase `MERGED`

### Step 5: Notify

Issue `informational` role-requests to all roles that participated in the project, confirming the merge is complete and noting where their contributions landed in the product workspace.

---

## Cross-Project Conflict Resolution

When two or more projects affect the same product simultaneously, conflicts can arise. Detecting and resolving these conflicts is primarily the PM's responsibility, but the protocol applies to all roles.

### Types of Conflicts

**Technical contradiction** — Two projects assume incompatible architectural approaches. Example: Project A extends the monolith while Project B assumes a new microservice for the same domain.

**Resource collision** — Two projects need the same team or expertise in the same timeframe.

**Assumption invalidation** — Shipping Project A changes the conditions that Project B depends on. Example: Project A changes the pricing model, which invalidates the conversion assumptions in Project B's growth experiment.

**Scope overlap** — Two projects are unknowingly building similar capabilities from different angles.

### Resolution Process

1. **Detect** — During orientation or when updating STATUS.md, the PM scans for conflicts across active projects.
2. **Document** — Create a conflict entry in both projects' `decisions/` folders describing the conflict.
3. **Assess** — Determine the conflict type and severity. Can one project accommodate the other? Or is this mutually exclusive?
4. **Escalate if needed** — For any conflict that can't be resolved within a single role's authority, collect perspectives from all involved roles, get the PM's (or Portfolio PM's) recommendation, and escalate to the human operator with all context and the recommendation laid out clearly. The human makes the final call.
5. **Resolve and record** — Document the resolution in both projects' decision logs and in the product-level `DECISIONS.md`.

---

## Workspace File Ownership

Each knowledge base file has a designated owner — the role with write authority. Other roles read these files freely but emit role-requests to the owner when updates are needed.

| File Path | Owner | Collaborator |
|---|---|---|
| `knowledge/market/competitors.md` | Product Manager | Product Marketing |
| `knowledge/market/trends.md` | Product Manager | Product Marketing |
| `knowledge/users/personas.md` | Product Manager | UX Design |
| `knowledge/users/research-log.md` | Product Manager | UX Design, Data Science |
| `knowledge/technology/stack.md` | Engineering Architect | Infrastructure |
| `knowledge/technology/constraints.md` | Engineering Architect | Infrastructure |
| `knowledge/operations/processes.md` | Product Operations | — |
| `knowledge/operations/vendors.md` | Product Operations | — |

Product workspace files (`products/{product}/*`) are updated through the merge protocol or by the PM for lightweight changes (decision log entries, roadmap adjustments, metric updates).

Project files (`projects/{product}--{initiative}/*`) are updated by whichever role is actively working on the project, within the boundaries of their expertise.

---

## Conventions

### File Naming

- Product folders: lowercase, hyphenated. Example: `products/analytics-dashboard/`
- Project folders: `{product}--{initiative}` using double-dash as separator. Example: `projects/analytics-dashboard--real-time-queries/`
- Archive folders: same name as the project folder, moved to `archive/`

### Date Formats

Use `YYYY-MM-DD` everywhere. Timestamps use `YYYY-MM-DD HH:MM` in local time.

### Knowledge File Frontmatter

All files under `knowledge/` should carry this frontmatter at the top:

```yaml
---
owner: {role-identifier}
last-reviewed: YYYY-MM-DD
---
```

The `last-reviewed` date is updated by the owning role whenever they review and confirm the file's contents are current. There is no mandatory review interval — the orchestrator flags files where this date looks stale relative to their content type (market data ages faster than vendor lists). Absence of the field is treated as never reviewed.

### Decision Numbering

Product-level decisions in `DECISIONS.md` are numbered sequentially: `DEC-001`, `DEC-002`, etc. Project-level decisions use the project prefix: `DEC-{product}--{initiative}-001`.

### Role-Request Numbering

Sequential per role: `REQ-PM-001`, `REQ-ENG-001`, `REQ-DS-001`, etc.
