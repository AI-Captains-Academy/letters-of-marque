# ⚓ Letters of Marque

### The AI Captains Career Rig

Before a captain took a new vessel, they carried papers proving their commission. A job, a client, a product: different vessels, same captain. These are your papers... upgraded.

Nine crew. One captain. Evidence, always.

> **This is a template repository.** Click **Use this template** to create your own copy, and make it **private**. It holds your personal career data, and your papers are nobody's business but yours.
>
> Do not press **Fork**: a fork of a public repository is public.

---

## Why (the wall this rig routes around)

Between you and your next vessel sits a wall of AI gatekeepers. Applicant Tracking Systems filter most applications before a human ever reads them, and most people underestimate the cargo they're already carrying. Heartless? Usually. Final? No. Every roadblock is a navigation problem: read the system, find the channel, route around.

The catch is that navigating this well takes several distinct disciplines... skill excavation, keyword intelligence, ATS-compliant writing, storytelling, quality inspection, search strategy, interview coaching. Those rarely live in one person. They don't have to. You're the strategist. The crew does the labor.

This rig encodes each discipline as a dedicated crew member with its own playbook, wired into a gated voyage so that:

- **Every output is tailored** to you and a specific job description, never generic
- **Every claim is evidence-backed.** The operating rule is *evidence, always*: behaviors, not claims. Fabrication drops anchor on the spot
- **Nothing skips a port.** A resume can't be built before the skill manifest exists, and nothing leaves harbor without the Quartermaster's inspection

And it works in both directions. The job-search pipeline optimizes your *next* vessel, while `/amplify` puts a Ghost Captain to work on your *current* one: mapping your job to AI leverage whose measured wins feed straight back into your resume.

## Who (the crew)

Nine crew members, each with a defined role, a model tier, and a port it must make before the next leg begins.

| Crew | Role | Model | Makes Port At |
|------|------|-------|---------------|
| First Mate | Intake interview, profile creation | sonnet | Profile Complete |
| Manifest Officer | Skill manifest: hard, soft, latent, and transferable skills | sonnet | Skill Inventory Complete |
| Harbor Pilot | Job description analysis, 4-tier keyword extraction | sonnet | Keywords Extracted |
| Shipwright | Resume construction, ATS optimization | opus | Draft Ready for Review |
| Signal Officer | Professional summary, cover letter, LinkedIn About | opus | Narrative Complete |
| Quartermaster | Final inspection before anything leaves harbor | opus | Approved for Delivery |
| Navigator | Job search strategy, networking, salary guidance | opus | Strategy Delivered |
| Drillmaster | Interview prep, scored mock interviews, STAR coaching | opus | Interview Preparation Complete |
| Ghost Captain | AI leverage mapping for your current role | opus | Amplify Plan Delivered |

Every crew member names its model explicitly in frontmatter. Heavy-judgment roles (writing, inspection, strategy, coaching) run on Opus; conversational and extraction roles run fast on Sonnet. The Quartermaster runs on the same tier as the Shipwright, so the final gate is never weaker than the builder. The Navigator, Drillmaster, and Ghost Captain carry `WebSearch`/`WebFetch` for live research.

One more thing, and we believe it matters: **the crew is yours**. Every playbook in this repo is plain markdown you own and can rewrite. The model underneath is a rental, and rentals get swapped. Own your agents. Swap your models.

```mermaid
flowchart LR
    subgraph Muster
        FM[First Mate]
        MO[Manifest Officer]
    end
    subgraph Soundings
        HP[Harbor Pilot]
    end
    subgraph Shipyard
        SW[Shipwright]
        SO[Signal Officer]
        QM[Quartermaster]
    end
    subgraph Chartroom
        NAV[Navigator]
        DM[Drillmaster]
    end
    subgraph "Current Vessel"
        GC[Ghost Captain]
    end
    FM --> MO --> HP --> SW --> SO --> QM
    QM -->|revisions| SW
    QM -->|revisions| SO
    QM -->|approved| NAV --> DM
    FM -.-> GC
    GC -.->|measured wins| MO
```

## What (the rigging)

The rig is a collection of Claude Code primitives wired together:

- **Crew** (`.claude/agents/`): specialist sub-agent definitions with role playbooks, output templates, and handoff rules
- **Commands** (`.claude/commands/`): slash commands that run pre-flight prerequisite checks, then call the right crew member
- **Skills** (`.claude/skills/`): domain expertise modules (ATS rules, bullet formulas, negotiation scripts, AI leverage patterns) that the crew loads as needed; not invoked directly by you
- **Crew config** (`.claude/team-config.json`): a reference list of the roster, voyage order, and drop-anchor conditions; no command reads it

| Command | What It Does |
|---------|-------------|
| `/consult` | Start here: the First Mate's intake interview, saves your profile |
| `/skill-inventory` | Full skill manifest: hard, soft, latent, and transferable skills |
| `/analyze-job` | The Harbor Pilot reads a job posting: 4-tier ATS keywords, gap analysis |
| `/build-resume [job-slug]` | Tailored resume + cover letter + LinkedIn About, Quartermaster-gated |
| `/review-resume` | Honest inspection of your existing resume with example rewrites |
| `/career-strategy` | Search channels, target companies, networking, 30-day plan |
| `/interview-prep [job-slug]` | Prep plan, STAR story bank, scored mock drills, research brief |
| `/amplify` | The Ghost Captain maps your current job to AI leverage: quick wins, quarter plays, measured impact |

| Skill | Used By | Purpose |
|-------|---------|---------|
| `ats-optimization` | Shipwright, Quartermaster | ATS formatting rules, keyword placement, anti-patterns |
| `resume-patterns` | Shipwright, Signal Officer, Quartermaster | Bullet formulas, summary patterns, section templates, length rules |
| `skill-translation` | Manifest Officer | Latent and transferable skill identification frameworks |
| `career-strategy-patterns` | Navigator, Drillmaster | Search tactics, outreach templates, negotiation scripts |
| `interview-frameworks` | Drillmaster, Navigator | Question banks, STAR story bank template, research protocol |
| `linkedin-optimization` | Signal Officer, Navigator | Recruiter search ranking, profile optimization |
| `amplify-patterns` | Ghost Captain | Task taxonomy, automate/augment rubric, measurement, governance |

Each fact lives in exactly one skill. The crew references the skill files rather than embedding copies, so updates land in one place and never drift.

## How (the voyage)

Each slash command runs pre-flight checks against the files earlier legs produced. If a prerequisite is missing, the command drops anchor and routes you to the correct prior step: that's the gating mechanism. `/amplify` is the exception. It runs standalone at any time, though it reads your profile when it exists.

Each analyzed job gets its own `vessels/{slug}/` directory (slug = `{company}-{title}`, kebab-case). `/analyze-job` creates it; every downstream artifact for that vessel lands inside it.

Commands can save files without asking you first: seven of the eight pre-approve `Write` and `Edit` in their `allowed-tools` line. `/review-resume` pre-approves reading only.

```mermaid
flowchart TD
    A["/consult"] -->|"profile/profile.md"| B["/skill-inventory"]
    B -->|"profile/skills.md"| C["/analyze-job"]
    JD[Job posting] --> C

    subgraph JT["vessels/{slug}/  (one directory per vessel)"]
        K["job-description.txt<br/>keywords.md"]
        O["resume.md<br/>cover-letter.md<br/>qa-report.md"]
        P["interview-prep.md"]
    end

    C --> K
    K --> D["/build-resume"]
    D --> O
    D -->|"profile/linkedin-about.md"| E["/career-strategy"]
    E -->|"profile/job-search-strategy.md"| F["/interview-prep"]
    K -.-> F
    F --> P
    R["/review-resume"] -.->|existing resume feedback| D

    A -.-> M["/amplify"]
    M -->|"profile/amplify-plan.md"| W[Measured AI wins]
    W -.->|new skills + resume bullets| B

    D -. missing profile .-> A
    D -. missing skills .-> B
    D -. missing keywords .-> C
```

`/build-resume` itself is a three-phase pipeline with a Quartermaster revision loop:

```mermaid
sequenceDiagram
    participant U as The Captain (you)
    participant SW as Shipwright
    participant SO as Signal Officer
    participant QM as Quartermaster
    U->>SW: /build-resume job-slug
    SW->>SW: Load profile + skills + vessels/{slug}/keywords.md
    SW->>SO: Draft Ready for Review (vessels/{slug}/resume.md)
    SO->>SO: Polish summary, write cover-letter.md + profile/linkedin-about.md
    SO->>QM: Narrative Complete
    QM->>QM: ATS, keyword coverage, ethics, consistency checks
    alt Revision required
        QM->>SW: Route back with vessels/{slug}/qa-report.md
        SW->>QM: Revised draft
    end
    QM->>U: Approved for Delivery
```

Every file the rig produces:

| File | Contents |
|------|----------|
| `profile/amplify-plan.md` | Task inventory, AI plays, measurement log, guardrails |
| `profile/job-search-strategy.md` | Channels, company tiers, 30-day plan |
| `profile/linkedin-about.md` | LinkedIn About section (one profile, updated per target role) |
| `profile/profile.md` | Your career goals, background, target roles |
| `profile/skills.md` | Full skill manifest with gap analysis |
| `vessels/{slug}/cover-letter.md` | Targeted cover letter |
| `vessels/{slug}/interview-prep.md` | Prep plan, STAR bank, mock scores, action items |
| `vessels/{slug}/job-description.txt` | The raw job posting |
| `vessels/{slug}/keywords.md` | Tier 1–4 keywords, gap analysis, title recommendation |
| `vessels/{slug}/qa-report.md` | Quartermaster review with APPROVED/REVISION status |
| `vessels/{slug}/resume.md` | ATS-optimized tailored resume |

The rig writes Markdown. Convert `resume.md` to .docx before you apply.

## When (which command, which moment)

| Situation | Start Here |
|-----------|-----------|
| Just created your copy of this template | `/consult`: everything begins with a profile |
| You have a resume and want honest feedback | `/review-resume`: inspection first, rebuild after |
| Found a job posting worth boarding | `/analyze-job`: keywords before any writing |
| Ready to apply to a specific role | `/build-resume`: requires profile + skills + keywords |
| Application is out, search feels scattered | `/career-strategy`: channels, targets, weekly plan |
| Interview scheduled | `/interview-prep`: works with ≤3 days (triage), 1 week, or 2+ weeks |
| Happy on your current vessel, want more leverage | `/amplify`: the Ghost Captain's AI leverage plan |
| 30 days after starting your Amplify Plan | `/amplify` again: measure wins, expand plays |

Repeat `/analyze-job` + `/build-resume` for each vessel you target. Your profile and skill manifest are reused.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup)
- [Git](https://git-scm.com/downloads)
- A GitHub account, for the template step

## Getting Started

1. Click **Use this template** on GitHub → create a **private** repository (it will hold your personal career data)
2. Clone your copy and open it in Claude Code:

   ```bash
   git clone https://github.com/<you>/<your-repo>.git
   cd <your-repo>
   claude
   ```

3. If you have a current resume, save it as `profile/existing-resume.md`. `/build-resume` and `/review-resume` look for it there
4. Inside Claude Code, type `/consult` and let the First Mate take it from there
5. Follow the recommended next step each command gives you

```
/consult → /skill-inventory → /analyze-job → /build-resume → /career-strategy → /interview-prep
                └──────────────── /amplify (current vessel, any time) ────────────────┘
```

## Drop-Anchor Rules

Any crew member will drop anchor and halt the voyage if:

- **Career goals are undefined**: return to `/consult`
- **No target job description**: required before `/analyze-job` can run
- **Skill manifest incomplete**: `/skill-inventory` must complete before `/build-resume`
- **Fabricated credentials detected**: work stops immediately
- **An Amplify play would put confidential data into unsanctioned AI tools**: halted and redesigned

## Repository Structure

```
.claude/
├── agents/               # The crew: specialist agent definitions
├── commands/             # Slash command workflows
├── skills/               # Domain expertise modules
├── team-config.json      # Crew roster and voyage config
profile/                  # Your profile, skill manifest, strategies, amplify plan
vessels/                  # One {slug}/ directory per job target: description, keywords,
                          # resume, cover letter, QA report, interview prep
patterns_library/         # Empty; yours to fill with resume patterns and templates
CLAUDE.md                 # The flag, voyage rules, drop-anchor conditions
```

## The Flag It Sails Under

This rig is built on a few beliefs we hold at [AI Captains](https://aicaptains.academy/manifesto). Beliefs, not guarantees:

- **We're strategists. AI is the implementer.** You direct the crew. The crew does the labor.
- **Your pre-AI life is your unfair advantage.** The manifest below deck is fuller than you think. Your experience didn't expire. It got leverage.
- **Every roadblock is a navigation problem.** ATS walls included. Read the system, find the channel, route around.
- **A job, a client, a product: different vessels, same captain.** They can eliminate your position. They can't take your rank.

## Ethics

- No fabricated accomplishments, credentials, employers, or dates
- Your career data stays in your private repository
- Embellished content is flagged, not silently accepted
- Every recommendation is grounded in your actual experience and the job's real requirements
- Amplify plays respect your company's AI policy and never expose confidential data

## Lineage

This rig is a fork of the [Career Architect Harness](https://github.com/10Legs/career-architect-harness) by **Ron DeMeritt**, a captain in the AI Captains crew who built it to navigate the recruiting wall himself (it worked). The gated pipeline, the evidence-first ethic, and the nine-role design are his. The flag, the crew names, and the voice are AI Captains. Fair winds, Ron.
