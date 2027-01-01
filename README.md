# Contest Scout — Free AI Competition Radar

An open agentic website for the **Open Agentic Web Challenge** (Devpost, deadline
12 Jan 2027 00:00 Beijing time). Contest Scout tracks verified free AI
competitions, checks whether a visitor is eligible, and builds a dated entry
plan. It runs entirely in the browser: no server, no tracking, no entry fees.

**Live demo:** _to be filled after deployment_ · **Network URL:** `<site-base>/contest_scout`

## Run locally

```bash
cd open-agentic-web
python3 -m http.server 8080
# open http://127.0.0.1:8080/
node tests/logic.test.mjs   # 10 checks
```

Local demo mode needs no API key: a deterministic rule engine answers only
from the verified dataset and shows its agent trace. BYOK mode sends the
question plus contest data to the visitor's chosen OpenAI-compatible provider
with the visitor's own key (key stays in the browser; storage is opt-in and
deletable).

## How it follows the Open Agentic Web MVP spec

| Spec requirement | Where |
|---|---|
| Public `.json` agent-network description | `contest_scout.network.json` (+ `contest_scout.hocon`, JSON is a valid HOCON serialization) |
| Browser runtime | `runtime/runtime.js` — loads/validates the network, runs local mode or BYOK |
| User interaction interface | `index.html` + `app.js` — filters, cards, entry-plan builder, agent chat with trace |
| LLM/key configuration interface | “⚙ AI model settings” panel (provider URL, model, key, remember/delete) |
| Manifest | `agent-manifest.json` (network, front agent `contest_scout`, closed peer policy) |
| Peer-link map | `links.json` (no peers; closed by default) |
| Discovery | `.well-known/nsdeploy.json`, `.well-known/nsdeploy-agent.json`, `agent-mcp.json` |
| Site actions | `site-actions.js` — `list_contests`, `check_eligibility`, `build_checklist`, all read-only |
| Bridge for other agent sites | `bridge/action-bridge.html` — postMessage, read-only public data |

Agent network: front agent **contest_scout** delegates to **scout_agent**
(list/filter/rank), **eligibility_agent** (profile vs published rules) and
**planner_agent** (dated checklist). Agents may only use facts from
`website_*` tool results; the site cannot register, submit or pay for anyone.

> Note on provenance: the network/manifest shapes follow the public MVP spec
> and examples. The runtime and all site code here are original — no code was
> copied from the challenge repository, and its build scripts were not run.
> Before final submission, optionally re-validate with the official checker
> once deployed (see DEPLOY.md).

## Data

Five contests checked against official pages on 1 Jan 2027 (Chroma Awards S2,
Open Agentic Web Challenge, HKUST AI Film Festival, Guangyuyuan AI Short Video
Contest, EU–China AI Cinema). All are free to enter and none exclude China in
their published rules. Rules change — the UI links to official rules and tells
visitors to re-check before submitting.

---

## Devpost submission draft (English)

**Title:** Contest Scout — Free AI Competition Radar

**Tagline:** Agents that find free AI contests, check your eligibility, and plan your entry — on the open agentic web.

**What it does**
Creators waste hours hunting for competitions and still miss deadlines or
discover too late that their country is excluded. Contest Scout is an open
agentic website that tracks verified free AI competitions and answers three
questions: *What can I enter? Am I eligible? What do I do next, by when?*
Visitors filter by type, deadline, prize and student track; enter a profile
(country, age, student status) for an eligibility verdict per contest; and
generate a dated entry checklist they can copy or download. The chat front
agent delegates to scout, eligibility and planner specialists and shows its
trace. It works with no key at all (deterministic local mode, grounded only in
verified data) or with the visitor's own LLM key.

**How we built it**
A static site (HTML/CSS/vanilla JS, no build step) publishing its agent
network as data: `agent-manifest.json`, `contest_scout.network.json` (HOCON
profile), `links.json`, discovery files and a read-only action bridge, per the
Worldwide Agentic Web MVP spec. The browser runtime validates the network,
runs the local rule engine, or calls the visitor's OpenAI-compatible provider
with tool results as grounding context. Site actions (`list_contests`,
`check_eligibility`, `build_checklist`) are the only operations agents can
call, and all are read-only. Pure logic is shared between UI, runtime and Node
tests (10 checks).

**Challenges we ran into**
Grounding: an agent that invents a deadline or prize is worse than no agent,
so local mode is deterministic and BYOK mode receives tool results with
instructions to answer only from them. Trust: BYOK keys must never leak into
published files or peer requests — the key is sent only to the visitor's chosen
provider, storage is opt-in and deletable, and the peer policy is closed.
Scope: five deeply verified contests beat five hundred scraped ones.

**What's next**
Live contest ingestion with source citations and change alerts; more regions
and languages; peer linking so other agent sites can ask Contest Scout what's
open; calendar export for entry plans.

**Built with:** HTML, CSS, JavaScript, JSON/HOCON, Open Agentic Web MVP spec.

---

## Demo video script (under 2 minutes, entrant narrates on camera/voice)

Rule: the video must show the project running in a browser and the entrant
explaining it — **not AI-generated**. Record screen + your own voice; face
cam optional but recommended. Upload publicly to YouTube.

| Time | Screen | Say (English) |
|---|---|---|
| 0:00–0:15 | Homepage, contest cards | "Hi, I'm Lei. This is Contest Scout, an open agentic website that finds free AI competitions you can actually enter." |
| 0:15–0:35 | Click *Student track*, sort by prize | "It tracks verified free contests. I can filter for student tracks and rank by prize — Chroma Awards closes first, on January 8th." |
| 0:35–0:55 | Profile: China, age, student ✓; show verdicts | "With my profile — China, student — the eligibility agent checks each contest's published rules and tells me where I stand." |
| 0:55–1:15 | Click *Build entry plan* on Open Agentic Web; copy checklist | "The planner agent turns deliverables into a dated checklist. This site itself is my entry for the Open Agentic Web Challenge." |
| 1:15–1:40 | Chat: "Which contest has the biggest prize?" show trace; open ⚙ settings | "The front agent delegates to scout, eligibility and planner specialists — you can see the trace. It works with no key, or with your own LLM key, which never leaves your browser except to your provider." |
| 1:40–1:55 | Open `agent-manifest.json` / network JSON tab | "The whole agent network is published as data, so other agent websites can load Contest Scout and ask what's open. Thanks for watching!" |

Tips: record at 1080p, zoom browser to 110–125%, rehearse once, keep under
1:55, no copyrighted music, captions on.
