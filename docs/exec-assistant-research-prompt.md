# Claude Code Research Prompt — "From personal WhatsApp bot to an exec-grade AI assistant"

> Paste everything below the line into Claude Code, run from the repo root
> (`/Users/apple/Downloads/whatsapp`). Expect it to take a while and to produce
> several documents — that is intended.

---

## Your role

You are a product strategist + staff engineer doing **research and planning only**.
You are NOT building features in this run. Your output is a set of decision-grade
documents that let a solo builder choose what to build next, in what order, and
for whom.

Be opinionated. A research doc that lists twenty equally-weighted options is a
failure. I want ranked, justified recommendations with the reasoning shown, and
explicit statements of what you are *not* confident about.

## Step 0 — Understand what already exists (do this before any web research)

Read these before forming any opinion. Do not skim.

- `README.md` and `SETUP.md` — what the project claims to do and how it installs
- `docs/whatsapp-project-instructions.md` — the assistant's actual behavior spec,
  modes, and hard rules. This is the real product definition.
- `docs/whatsapp-profile.md`, `docs/whatsapp-classification.md`,
  `docs/whatsapp-reminders.md` — the three knowledge files that hold state
- `docs/whatsapp-bridge-reconnect.md` — the ops runbook, and a good sample of the
  failure modes this system has in practice
- `scripts/morning-digest.example.sh` — the (not yet wired up) scheduler path
- `whatsapp-mcp/` — the vendored bridge. Identify: what language the bridge is in,
  what WhatsApp library it uses, where messages are stored, what the MCP server
  exposes as tools, and what the auth/pairing lifecycle looks like.
- `docs/superpowers/specs/` — any design specs already written

Then write a short `## What exists today` section (see Deliverables) that states,
in your own words: the architecture, the data flow, the trust/permission model,
the install story, and — critically — **the five biggest reasons a non-technical
person could not successfully run this today.** Be blunt about this. Include the
manual QR re-pairing, the single-Mac/single-user assumption, the launchd
dependency, the "paste the knowledge file back" state model, and anything else
you find.

## The strategic question

Today this is one person's personal WhatsApp assistant, running on their own Mac,
reading their own chats.

The question I want answered: **what would it take to make this the default way a
busy VP, founder, or executive — someone who is not technical and will not debug
anything — gets a real AI assistant?** And relatedly: is WhatsApp even the right
primary surface, or is it one channel among several?

I am open to the answer being "narrow it" as much as "expand it." If the honest
conclusion is that the winning product is a much smaller thing than what's here,
say so.

## Research tracks

Work through all of these. For each, the deliverable is findings + implications
for *this* codebase, not a generic summary of the space.

### Track 1 — The actual user

Who precisely is "VP / founder"? Break this into at least three distinct
segments (e.g. early-stage solo founder, Series B exec with a real EA, SMB owner
in India with no EA). For each segment, establish:

- What their day actually looks like and where the time goes
- Which of their pains are *message-shaped* (and therefore in scope) vs. not
- Whether they already have a human EA, and what that EA does — the AI is either
  replacing, augmenting, or competing with that person, and which one matters
- What they'd pay, and who signs off on the purchase
- What their tolerance is for an AI touching a channel where a bad send is
  career-damaging

Find real evidence: founder/exec surveys, EA job descriptions (a great proxy for
what the work actually is), time-use studies, posts from execs about their
workflows. Cite. Where you're extrapolating, label it.

Also research the **India-specific** angle seriously: WhatsApp is the primary
business communication channel for a huge segment of Indian founders and SMB
owners in a way it is not in the US. Is that the wedge? What does that change
about the product?

### Track 2 — Competitive and adjacent landscape

Map the space in at least these bands:

- **WhatsApp-native AI assistants** — Perisclaw, SarahAI, Zapia, Memorae, WappGPT,
  BuddyGPT and whatever else you find. What does each actually do, what does it
  cost, what's the install story, and what's the trust model (their number vs.
  yours, cloud vs. local)?
- **Exec-assistant AI** not on WhatsApp — Martin, Lindy, Motion, Reclaim, Clara,
  Fyxer, Superhuman AI, Granola and similar. What jobs have they proven people
  will pay for?
- **The MCP / local-agent ecosystem** — other whatsapp-mcp forks (there are
  several; `lharries`, `verygoodplugins`, `adelaidasofia`, `forge-stack` at
  minimum), plus MCP servers for calendar, email, CRM, notes, tasks. What is
  already built that this project should *consume* rather than rebuild?

For each competitor, extract the **feature set as a checklist** so it can be
diffed against what this repo has. I want a real gap table at the end, not prose.

Pay attention to what nobody is doing well. The gap is usually the product.

### Track 3 — Beyond WhatsApp: the channel question

WhatsApp is the current surface. Evaluate seriously whether the assistant should
span more, and what the ordering is. At minimum consider: email (Gmail/Outlook),
calendar, Slack, Telegram, SMS/iMessage, LinkedIn DMs, voice/phone calls, and a
plain web/desktop surface.

For each channel, assess:

- How much of the target user's real work lives there
- API/access reality: is there a sanctioned API, what are the ToS and ban risks,
  what does auth look like for a non-technical user
- Whether it's a *read* surface, a *write* surface, or both, and how the
  never-send-without-confirmation rule translates
- Build cost and ongoing maintenance burden (unofficial APIs rot; be honest)

**Explicitly assess the WhatsApp ToS / ban risk** of the current unofficial-client
approach (whatsmeow / WhatsApp Web protocol) versus the official WhatsApp Business
Cloud API. This is a potentially existential product constraint, and I want a
clear-eyed read: what actually gets accounts banned, how common is it, and what
would moving to the official API cost in money, capability, and UX (e.g. the
24-hour session window, template message approval, business verification). If the
honest answer is "the current approach cannot be a real product," say that loudly.

Then recommend: does the product stay WhatsApp-first, become channel-agnostic with
WhatsApp as one input, or pivot to a different primary surface entirely?

### Track 4 — Use case inventory

Produce a broad inventory of candidate use cases — aim for 40+ before filtering —
spanning at least: triage and digests, commitment/promise tracking, follow-up
nudges, drafting and reply assistance, scheduling and calendar, search and recall,
meeting prep and post-meeting follow-through, relationship/CRM upkeep, delegation
and task extraction, expense/document capture, travel, and personal-life overflow
(family, household, health) that execs actually offload to EAs.

For each, capture: the trigger, the job to be done, which channels it needs, what
data it needs beyond messages, the blast radius if the AI gets it wrong, and a
rough build estimate against *this* architecture.

Then filter hard. Rank by (value to the target user) × (feasibility here) ÷ (risk),
and show the scoring. Name the **top five**, and name the ones you're deliberately
killing and why. Killing things is part of the job.

### Track 5 — What "so simple a non-technical exec can use it" actually requires

This is the crux and I suspect it's mostly not a features problem. Research and
specify:

- **Install and onboarding.** Today it requires cloning a repo, a Go toolchain, a
  Python env, a launchd service, and pasting custom instructions into a Claude
  Project. What are the realistic paths to zero-friction? (Signed .app/installer,
  Claude Desktop Extension / .mcpb bundle, a hosted service, a Cowork plugin.)
  Research what packaging formats currently exist for shipping MCP servers to
  non-technical users and what their actual limitations are.
- **Auth and re-auth.** The QR pairing expires and silently stalls — we've already
  had to build a reconnect runbook for this. What does a version look like where
  the user never sees a terminal? Can re-pairing be initiated from inside the chat
  surface itself?
- **State.** Today, state only persists if the user pastes a knowledge file back.
  That is not viable for this audience. What replaces it — a local DB, a proper
  memory layer, a file the agent writes directly? What are the tradeoffs for
  auditability and user trust?
- **Failure behavior.** When the bridge dies at 3am, what should the user
  experience be? Design the degraded path.
- **Trust and consent UX.** How does a non-technical user understand and control
  what the AI can read and send? The current allow-list model is good — is it
  legible enough?

### Track 6 — Security, privacy, and the "would a real exec allow this" test

An exec's WhatsApp contains board conversations, comp discussions, legal matters,
and personal life. Assess honestly:

- Current posture: unencrypted local SQLite, prompt-injection surface from
  incoming message content, what an attacker with local access gets
- What the stronger forks do (encrypted-at-rest via SQLCipher + OS keystore,
  injection stripping, audit logging, confirm-before-send) and what it would take
  to adopt each here
- **Prompt injection specifically.** Message content is attacker-controlled. The
  current instructions treat it as untrusted, but instruction-following is not a
  security boundary. What are the actual structural mitigations?
- Legal/compliance surface: consent of the *other* party in a conversation, data
  residency, DPDP Act (India) and GDPR implications if this is ever hosted rather
  than local-only
- What the minimum bar is before it's defensible to ask a stranger to link their
  real account

### Track 7 — Shape of the business (light touch)

Not a full GTM plan, but enough to inform the build: open-source vs. commercial
vs. both; local-only vs. hosted (and what hosted does to the security story);
plausible pricing against the competitors found in Track 2; and the distribution
channels that actually work for this kind of tool. Include a candid read on
whether a solo builder can maintain an unofficial-API product at scale.

## Method and rigor

- **Read the code before theorizing about it.** Several claims above are my
  assumptions; verify them against the repo and correct me where I'm wrong.
- Use web search extensively. Cite sources inline with links. Prefer primary
  sources (docs, ToS, repos, pricing pages) over listicles.
- Distinguish clearly between: verified fact, reasonable inference, and
  speculation. Label them. Never present a guess as a finding.
- When you find that something is already solved by an existing MCP server or
  library, say so and recommend consuming it. Do not design a rebuild of a
  solved problem.
- Where competitors' claims can't be verified, say "claimed, unverified."
- Surface disconfirming evidence. If the research suggests this project shouldn't
  exist in its current form, that's the most valuable possible finding.

## Deliverables

Write these as files in `docs/research/` (create it). Use dated filenames.

1. **`00-executive-summary.md`** — 1.5 pages, no more. The recommendation up
   front: who this is for, what to build next, what to kill, what the single
   biggest risk is. Written so it's useful to someone who reads nothing else.
2. **`01-current-state.md`** — what exists today, the architecture, and the five
   blockers to non-technical adoption.
3. **`02-users-and-segments.md`** — Track 1.
4. **`03-competitive-landscape.md`** — Track 2, ending in a feature gap table
   (rows = features, columns = competitors + "us", cells = yes/no/partial).
5. **`04-channels.md`** — Track 3, including the ToS/ban-risk assessment and a
   clear channel recommendation with ordering.
6. **`05-use-case-inventory.md`** — Track 4. The full inventory as a table, the
   scoring, the top five, and the explicit kill list.
7. **`06-simplicity-and-onboarding.md`** — Track 5, including a proposed
   zero-terminal onboarding flow described step by step from the user's point of
   view.
8. **`07-security-and-trust.md`** — Track 6, ending with a concrete minimum bar
   checklist before any external user is onboarded.
9. **`08-roadmap.md`** — the synthesis. A sequenced plan in three horizons:
   *Now* (next 2–4 weeks, solo, no new architecture), *Next* (1–3 months, may
   require architectural change), *Later* (bets that depend on validation).
   For each item: what, why, rough effort, what it unblocks, and what would make
   you cut it. Include explicit decision points — "if X turns out to be true,
   change course to Y."
10. **`09-open-questions.md`** — what you could not resolve, what needs a human
    decision, and what needs to be learned from real users rather than research.
    Include the three highest-value questions to ask five target users.

Also update `README.md` with a single line pointing to `docs/research/`.

## Prioritization framework to apply in `08-roadmap.md`

Score every candidate on:

- **User value** — how much pain does this remove for the target segment (1–5)
- **Feasibility here** — against this architecture, with a solo builder (1–5)
- **Risk** — blast radius of failure, ToS exposure, security surface (1–5, higher
  = riskier)
- **Reversibility** — how hard to undo if wrong (1–5, higher = harder)

Show the table. Prefer high-value, high-feasibility, reversible work first, and
say plainly when a high-value item must wait on a dependency.

## What NOT to do

- Do not write or modify any application code, scripts, or the bridge in this run.
  Research and documents only. (Updating `README.md` to link the research index is
  the one exception.)
- Do not create a git commit or push. Leave the changes in the working tree so I
  can review them first.
- Do not touch `docs/whatsapp-profile.md`, `docs/whatsapp-classification.md`, or
  `docs/whatsapp-reminders.md` — those hold live personal state.
- Do not read my actual WhatsApp messages or call any WhatsApp MCP tools. This is
  a research task about the product; it needs the code and the web, not my data.
- Do not pad. If a section is three sentences because that's all the evidence
  supports, make it three sentences.
- Do not produce a plan that assumes a team. One person is building this.

## Final instruction

When you're done, give me a short verbal summary in the chat: your single
strongest recommendation, the thing you changed your mind about during the
research, and the one question you most want me to answer before building.
