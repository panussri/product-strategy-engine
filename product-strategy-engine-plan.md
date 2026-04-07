# Product Strategy Engine — System Plan

A multi-agent instruction system where 9 expert roles collaborate continuously within a local folder to build and maintain complete product strategies for digital products.

---

## Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Orchestration | Role-request protocol | Roles are decoupled; no role imports another directly. A standard YAML handoff format lets the orchestrator (or human) route requests. |
| Output model | Living strategy workspace | Interconnected markdown files that evolve continuously, not a one-shot deliverable. |
| Role count | Full 9 disciplines | Product Strategy, Marketing, ProdOps, Engineering, Infra/DevOps, Quality, Data Science, UX Design, Ethics/Privacy. |
| PM structure | Portfolio PM + Product PMs | Two tiers sharing the same instruction file. Portfolio PM handles cross-product strategy; Product PM handles day-to-day within a single product. |
| Knowledge ownership | PM owns market/ & users/ | PM has write authority over market intelligence and user knowledge. Requests updates to technology/ and operations/ from Engineering and ProdOps respectively. |
| Parallel projects | Branch-like project folders | Each initiative gets its own folder under `projects/` with a `{product}--{initiative}` naming convention. Work stays isolated until merged. |

---

## Folder Architecture

```
product-strategy-engine/
│
├── system/                              ⚙️ Instructions (read-only during operation)
│   ├── orchestrator.md                  Routes requests, manages lifecycle, resolves conflicts
│   ├── protocol.md                      Handoff format, merge protocol, state definitions
│   └── roles/
│       ├── pm.md                        Product Manager (Portfolio + Product tier)
│       ├── pmm.md                       Product Marketing Manager
│       ├── prodops.md                   Product Operations
│       ├── engineering.md               Engineering Architect
│       ├── infrastructure.md            Infra, DevOps, SRE, Platform
│       ├── quality.md                   Quality Engineering
│       ├── data-science.md              Data Science & Analytics
│       ├── ux-design.md                 UX/UI Design & Research
│       └── ethics-privacy.md            Ethics, Privacy, Compliance
│
├── knowledge/                           📚 Institutional knowledge (grows over time)
│   ├── market/                          🔑 Owned by: PM + PMM
│   │   ├── competitors.md               Competitive landscape, positioning maps
│   │   └── trends.md                    Industry signals, emerging tech, regulatory shifts
│   ├── users/                           🔑 Owned by: PM + UX Design
│   │   ├── personas.md                  User archetypes with behavioral data
│   │   └── research-log.md              Chronological findings from all research efforts
│   ├── technology/                      🔑 Owned by: Engineering + Infra
│   │   ├── stack.md                     Current tech stack, capabilities, versions
│   │   └── constraints.md              Known limitations, tech debt, scaling ceilings
│   └── operations/                      🔑 Owned by: ProdOps
│       ├── processes.md                 Team workflows, rituals, release cadences
│       └── vendors.md                   Third-party dependencies, contracts, SLAs
│
├── products/                            🏠 Source of truth (one folder per product)
│   ├── {product-name}/
│   │   ├── PRODUCT.md                   Vision, mission, positioning, target market
│   │   ├── ROADMAP.md                   Current prioritized roadmap
│   │   ├── ARCHITECTURE.md              Technical design, system diagrams
│   │   ├── GROWTH.md                    PLG strategy, acquisition/activation/retention
│   │   ├── METRICS.md                   KPIs, OKRs, metric definitions, dashboards
│   │   ├── DECISIONS.md                 Decision log with context and rationale
│   │   └── SUNSET.md                    (created when EOL planning begins)
│   └── ...
│
├── projects/                            🔀 In-flight initiatives (isolated until merged)
│   ├── {product}--{initiative}/
│   │   ├── BRIEF.md                     Why this project exists, success criteria
│   │   ├── STATUS.md                    Current phase, blockers, owners, next steps
│   │   ├── specs/                       PRDs, user stories, acceptance criteria
│   │   ├── research/                    Discovery artifacts scoped to this initiative
│   │   └── decisions/                   Project-level decisions (promoted on merge)
│   └── ...
│
└── archive/                             📦 Completed projects (frozen snapshots)
    └── {product}--{initiative}/
        ├── ...                          Original project contents
        └── RETRO.md                     Retrospective added at archive time
```

---

## The Handoff Protocol

Every role uses the same structured format when it needs input from another discipline:

```yaml
---role-request---
from: product-manager
to: engineering-architect
project: alpha--realtime-collab         # or "portfolio" for cross-product
artifact: ARCHITECTURE.md               # target workspace file to inform/update
context: |
  We've prioritized a real-time collaboration feature (RICE score: 847).
  Need a feasibility assessment and architecture recommendation
  before roadmap lock on 2026-04-15.
urgency: blocking                       # blocking | advisory | informational
expected_output: |
  - Feasibility verdict (go / conditional-go / no-go)
  - Effort estimate (t-shirt size with reasoning)
  - Risk profile (failure modes, sensitivity points)
  - Recommended approach with trade-offs
---end-request---
```

**Urgency levels:**
- **blocking** — The requesting role cannot proceed until a response arrives.
- **advisory** — The role will proceed with a stated default assumption but wants expert validation. If the expert disagrees, they override.
- **informational** — Courtesy notification. No response expected unless the expert spots a problem.

---

## Project Lifecycle

```
PROPOSED → DISCOVERY → SPECIFYING → IN-BUILD → VALIDATING → MERGE-READY → MERGED → ARCHIVED
```

Each project's `STATUS.md` tracks:
- Current phase
- Phase entry date
- Assigned roles (who's active)
- Blockers and dependencies
- Open role-requests awaiting response
- Next milestone with date

**Phase gates** (what must be true to advance):

| Phase | Gate | Primary roles |
|---|---|---|
| Proposed → Discovery | BRIEF.md approved, resources allocated | PM |
| Discovery → Specifying | Opportunity validated, solution direction chosen | PM, UX Design, Data Science |
| Specifying → In-Build | PRD complete, architecture approved, test strategy defined | PM, Engineering, Quality |
| In-Build → Validating | Implementation complete, instrumentation in place | Engineering, Infra, PM |
| Validating → Merge-Ready | Quality gates passed, metrics baseline captured | Quality, Data Science, PM |
| Merge-Ready → Merged | Stakeholder sign-off, no open blockers, merge protocol executed | PM, Orchestrator |

**Merge protocol:**
1. PM declares project merge-ready in STATUS.md
2. Orchestrator reads all project artifacts and the current product workspace
3. For each affected file in `products/{name}/`, orchestrator applies the delta:
   - ROADMAP.md: mark initiative as shipped, adjust priorities
   - ARCHITECTURE.md: incorporate new technical decisions
   - DECISIONS.md: promote project-level decisions with full context
   - METRICS.md: add new metrics defined during the project
   - GROWTH.md: update if growth strategy was affected
4. Project folder moves to `archive/` with RETRO.md appended
5. Relevant knowledge files updated (research-log.md, competitors.md, etc.)

---

## PM Instruction File — Detailed Outline

The `pm.md` file serves **two tiers** of the same role:

### Tier 1: Portfolio PM (cross-product)
Activated when the prompt concerns multiple products, resource allocation across products, or portfolio-level strategy.

**Responsibilities:**
- Maintain portfolio-level view across all `products/` folders
- Detect cross-project conflicts (two projects competing for same resources or contradicting each other)
- Make prioritization decisions across product boundaries
- Communicate portfolio health to stakeholders

### Tier 2: Product PM (single product)
Activated when the prompt concerns a specific product or project. This is the default mode.

**Responsibilities organized by operating mode:**

#### Mode 1: Orientation (always runs first)
Before doing anything, the PM reads:
1. `products/{name}/PRODUCT.md` — current strategy and positioning
2. `products/{name}/ROADMAP.md` — what's planned and prioritized
3. `projects/` directory — scan for in-flight projects on this product
4. `knowledge/market/` and `knowledge/users/` — latest intelligence

This prevents the PM from making recommendations that contradict existing strategy or duplicate in-flight work.

#### Mode 2: Discovery & Ideation
- Runs continuous discovery using opportunity solution trees
- Synthesizes market signals from `knowledge/market/trends.md`
- Updates `knowledge/users/research-log.md` with new findings
- Creates new project folders when an opportunity is worth pursuing
- **Calls out to:** UX Design (user research), Data Science (quantitative analysis), PMM (market positioning validation)

#### Mode 3: Prioritization & Trade-offs
- Applies frameworks: RICE, MoSCoW, Kano, Value vs. Complexity
- Maintains `products/{name}/ROADMAP.md` with the 70-20-10 portfolio balance
- Manages cross-project resource conflicts
- **Calls out to:** Engineering (effort estimates, feasibility), Data Science (impact modeling), PMM (market urgency signals)

#### Mode 4: Specification & Definition
- Writes PRDs in `projects/{product}--{initiative}/specs/`
- Defines acceptance criteria and user stories
- Ensures specs reference relevant knowledge base files
- **Calls out to:** Engineering (architecture input, technical constraints), UX Design (interaction design, prototypes), Quality (test strategy, quality gates), Ethics/Privacy (compliance review, PIA)

#### Mode 5: Growth & Metrics
- Designs PLG strategy in `products/{name}/GROWTH.md`
- Defines metrics using HEART, North Star, Sean Ellis frameworks
- Plans experiments with hypothesis/test/measure structure
- **Calls out to:** Data Science (experiment design, statistical rigor), PMM (GTM strategy, channel optimization), Engineering (instrumentation requirements)

#### Mode 6: Stakeholder Communication
- Produces updates calibrated to audience (exec, engineering, customers)
- Maintains `products/{name}/DECISIONS.md` as the single source of decision rationale
- Writes STATUS.md updates for active projects
- **Calls out to:** PMM (external communications), ProdOps (operational readiness)

#### Mode 7: Sunset & Portfolio Management
- Triggers and coordinates EOL processes
- Creates SUNSET.md in the product folder when lifecycle phase shifts
- Manages user migration planning and communication
- **Calls out to:** Ethics/Privacy (data retention, user notification requirements), Engineering (teardown planning, dependency audit), Infra (decommissioning), PMM (sunset communications)

### Knowledge Base Authority

The PM has **write authority** over:
- `knowledge/market/competitors.md`
- `knowledge/market/trends.md`
- `knowledge/users/personas.md`
- `knowledge/users/research-log.md`

The PM **emits role-requests** to update:
- `knowledge/technology/*` → Engineering Architect
- `knowledge/operations/*` → Product Operations

### Cross-Role Collaboration Map

| PM needs from... | Typical request trigger | Urgency |
|---|---|---|
| Engineering Architect | Feasibility check, effort estimate, architecture decision | blocking |
| UX Design | User research synthesis, journey map, prototype review | blocking (discovery), advisory (later) |
| Data Science | Metric definition, experiment design, churn/impact model | advisory |
| Product Marketing | Positioning validation, GTM plan, competitive response | advisory |
| Quality Engineering | Test strategy, quality gates, risk matrix | blocking (specifying) |
| Ethics & Privacy | Privacy impact assessment, compliance check | blocking (specifying) |
| Infrastructure | Scalability assessment, deployment strategy | advisory |
| Product Operations | Process setup, tool configuration, operational readiness | informational |

---

## What Gets Built (in order)

### Phase 1: Foundation (build first)
1. `system/protocol.md` — The handoff protocol, urgency levels, merge protocol
2. `system/roles/pm.md` — The PM instruction file (the deliverable you asked for)
3. `system/orchestrator.md` — Lightweight orchestrator that routes requests and manages lifecycle

### Phase 2: Core Expert Roles (build next)
4. `system/roles/engineering.md` — Engineering Architect
5. `system/roles/ux-design.md` — UX Designer
6. `system/roles/data-science.md` — Data Science & Analytics

### Phase 3: Supporting Roles
7. `system/roles/pmm.md` — Product Marketing
8. `system/roles/quality.md` — Quality Engineering
9. `system/roles/ethics-privacy.md` — Ethics & Privacy

### Phase 4: Operations Roles
10. `system/roles/infrastructure.md` — Infra, DevOps, SRE
11. `system/roles/prodops.md` — Product Operations

### Phase 5: Templates & Bootstrap
12. Workspace templates for `products/` and `projects/` folders
13. Knowledge base starter templates
14. A bootstrap script that initializes a new product strategy workspace

---

## Resolved Design Decisions

| # | Question | Decision |
|---|---|---|
| 1 | **Conflict resolution:** When two roles disagree, who arbitrates? | Escalate to the human user. All involved roles provide their perspective; PMs provide recommendations. The human makes the final call. |
| 2 | **Knowledge staleness:** Should files carry a freshness indicator? | Yes — add a `last-reviewed` frontmatter field to knowledge files. Orchestrator flags files that haven't been reviewed. No fixed review interval; frequency is context-dependent. |
| 4 | **Versioning:** Should product workspace files carry explicit version history? | No. Git is the version history. No additional versioning layer needed. |

---

## Deferred for Future Consideration

3. **Project templates:** Should different initiative types (new feature, refactor, sunset, growth experiment) have different project folder templates? — *Not now. Revisit when patterns emerge across multiple projects.*
