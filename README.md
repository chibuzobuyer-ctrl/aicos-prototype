# AICOS — AI Chief of Staff
### A prototype by Chibuzo Anyakora | AES Sr. AI Product Lead – Business Incubation

---

## What Is AICOS?

AICOS is an AI-powered Chief of Staff for senior leaders and their teams.

It is **not** a chatbot. It is **not** a task board. It is a virtual team member you talk to naturally — and it *does the work*: tracking priorities, surfacing what's at risk, prepping you for meetings, and breaking your OKRs into actionable roadmaps.

The core insight behind AICOS: the biggest cost of administrative overhead isn't the time spent on tasks — it's the **context-switching, dropped threads, and missed momentum** that happen when leaders are buried in coordination instead of leading.

AICOS fixes that by maintaining continuity, proactively flagging gaps, and — critically — being honest about what it doesn't know.

---

## Try the Prototype

**Live URL:** [Open AICOS Prototype](https://chibuzobuyer-ctrl.github.io/aicos-prototype/)

No login required. No data is stored. Everything runs in your browser session.

### How to Use It (Non-Technical Guide)

**Step 1 — Brief AICOS on your team**
In the left panel, paste any of the following:
- Your team's current OKRs or strategic priorities
- An upcoming meeting agenda
- A list of active projects and their owners
- Anything you'd tell a new Chief of Staff on their first day

Click **"⚡ Brief AICOS"** — it will read your context and generate a live Team Pulse summary.

**Step 2 — Start a conversation**
Talk to AICOS like a colleague. Some things to try:
- *"What's at risk on my team this week?"*
- *"Help me prep for my leadership sync tomorrow."*
- *"Take this OKR and build me a roadmap with owners and milestones."*
- *"Who on my team might need a check-in soon?"*

**Step 3 — Follow the proactive suggestions**
AICOS will surface follow-ups, flag blockers, and ask clarifying questions — not because you asked, but because that's what a good Chief of Staff does.

---

## Key Features Demonstrated in This Prototype

| Feature | What It Shows |
|---|---|
| **Team briefing intake** | AICOS ingests unstructured context — OKRs, meeting notes, priorities — and synthesizes it into a structured Team Pulse |
| **Conversational interface** | Natural dialogue, not form-filling. You speak; it responds and acts. |
| **Proactive risk surfacing** | AICOS doesn't wait to be asked. It flags what's falling through the cracks. |
| **OKR → Roadmap conversion** | Give it an objective; it returns a milestone plan with suggested owners and timelines |
| **Meeting prep assistance** | Pre-meeting briefings surfaced from your context — without reviewing email threads yourself |
| **Uncertainty transparency** | AICOS flags when it lacks context rather than filling gaps with assumptions — a critical design principle |
| **1:1 readiness** | Suggests talking points without intrusive recording or surveillance-style tracking |

---

## AI Tools Used and How

### Core AI: Claude (Anthropic)
- **Model:** `claude-sonnet-4-6`
- **Integration:** Direct API calls via the Anthropic Messages API (`/v1/messages`)
- **Role:** The reasoning engine behind AICOS. Claude interprets user input, maintains conversational context, synthesizes team briefings, generates roadmaps, and surfaces proactive insights.
- **Prompt design:** A structured system prompt defines AICOS's behavioral principles — proactive, contextual, honest about uncertainty, conversational but precise. All user interactions are passed as a conversation history to maintain continuity within the session.

### Supporting Tools
- **Cursor (AI-assisted IDE):** Used for code scaffolding and iteration on the prototype UI
- **Claude Projects:** Used to analyze interview transcripts, synthesize user needs, and inform the prototype's feature prioritization

### Design Principles Embedded in the AI Behavior
Three principles emerged directly from user interviews and are encoded into the AICOS prompt:

1. **Uncertainty transparency** (Alfredo's concern): AICOS explicitly acknowledges gaps in its knowledge and avoids reporting conclusions without context. If it wasn't "present" for something, it says so.
2. **Privacy-conscious 1:1 support** (Alex's concern): AICOS assists with 1:1 preparation through shared context and talking points — not recording or intrusive monitoring.
3. **Execution orchestration over tracking** (Claudia's priority): AICOS doesn't just log tasks — it offers to assign them, schedule follow-ups, and build the roadmap from the objective down.

---

## 2-Month MVP Roadmap

If given 2 months to build a full MVP, here is how I would sequence the work:

### Month 1 — Foundation and Core Value
**Weeks 1–2: Integrations**
- Microsoft 365 integration (Calendar, Teams, Loop) — this is where AES users live
- Jira read access for execution-layer visibility
- Secure OAuth flows with data-minimization by default

**Weeks 3–4: Memory and Continuity**
- Persistent session memory across conversations (not just within-session)
- Project and people graph — AICOS learns relationships between priorities and team members over time
- Action-item tracking with ownership and follow-up nudges

### Month 2 — Intelligence Layer and Adoption
**Weeks 5–6: Proactive Workflows**
- Weekly digest: auto-generated leadership brief every Monday morning
- Pre-meeting prep: AICOS surfaces relevant context 30 minutes before calendar events
- Blocker detection: flags items that haven't moved in X days

**Weeks 7–8: Feedback Loop and Refinement**
- In-product feedback mechanism: "Was this useful?" after each proactive insight
- User-controlled privacy settings: granular control over what AICOS can access
- Admin dashboard: adoption metrics, time-saved estimates, engagement patterns
- Onboarding flow with human-assisted setup (per Claudia's preference)

### Beyond MVP
- Voice interface for on-the-go briefings
- PowerPoint-native integration for monthly review prep (Alex's workflow)
- Competitive intelligence monitoring for VP-level users (Alfredo's need)
- Multi-team view for cross-functional alignment visibility

---

## What This Prototype Proves

This prototype demonstrates two things the homework asked for:

**1. Technical feasibility:** A conversational AI agent can ingest unstructured team context, maintain it across a session, reason over it proactively, and return structured outputs (roadmaps, risk flags, prep briefs) — all via a lightweight, browser-based interface with no backend infrastructure.

**2. User feedback surface:** The prototype is designed to generate real reactions. Every starter prompt maps to a pain point from the interviews. A non-technical business user can navigate it in under 60 seconds. The conversations it generates will surface what resonates, what's missing, and what the MVP needs to prioritize.

---

## Submission

**GitHub Repository:** `https://github.com/chibuzobuyer-ctrl/aicos-prototype`
**Tagged Commit:** `v1-submission`
**Submitted by:** Chibuzo Anyakora
**Role:** Sr. AI Product Lead – Business Incubation candidate

---

*Built with Claude (Anthropic) · Prototype v1 · For evaluation purposes only*
