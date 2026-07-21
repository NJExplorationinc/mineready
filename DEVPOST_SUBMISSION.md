# Devpost submission draft

## Project

**MineReady — AI Co-Project Manager for Mineral Projects**

**Tagline:** Continuous project intelligence. Human authority at every gate.

**Category:** Work & Productivity  
**Entrant:** NJ&Exploration, Inc — Solo

## Inspiration

Mineral projects rarely suffer from a lack of documents. They suffer from what happens between them: a current rights register conflicts with a legacy map; the drilling plan and budget assume different programmes; expert interpretations remain implicit; field exceptions reach management late; and investor language outruns technical support.

While preparing Portneuf Gold, Codex repeatedly reviewed, analyzed and redrafted owner-provided technical, financial and legal materials. That work exposed a broader product opportunity. Instead of using AI only for isolated analysis, MineReady applies it as a continuous co-project manager across the project lifecycle—without transferring professional or management authority to the model.

## What it does

MineReady converts evidence and uncertainty into accountable action:

- **Opportunity screening:** structures public and source-provided evidence, assumptions, gaps, country risk and strategic fit before material capital is released.
- **MineReady DD:** audits technical, title, budget and investor-facing facts; ranks conflicts; shows evidence; proposes controls; and gates external disclosure.
- **Decision Lab:** converts competing expert opinions into predictions and falsifiers, tests structured scenarios and produces stop, constrained-test or staged-scale-up cases.
- **Execution blueprint:** maps approved work packages, owners, dependencies, budget limits, gates, stop rules and exit routes.
- **Live project control:** classifies field and departmental exceptions by project impact and routes them to the lowest competent authority.
- **Decision Ledger:** preserves assumptions, corrections, AI dissent, management overrides, approvals, residual risks and monitoring triggers.

The AI recommends, challenges, stress-tests and monitors. Qualified professionals perform and approve discipline-specific work. The human co-project manager manages people, money, contracts and execution. Company leadership owns every material decision.

## Working demo

The public prototype uses a synthetic Québec gold exploration project called **Aurora North**. It includes 38 documents, 27 current rights, nine target areas and eight risk-ranked findings. The demo exposes deliberate conflicts such as 27 versus 41 rights, 6+1 versus 6+2 drill scope, inconsistent budget wording and a missing QA/QC procedure.

Users can:

1. run an explainable consistency audit;
2. inspect and remediate evidence-linked findings;
3. run 100 structured decision scenarios;
4. stress-test a management override with a cost cap, review gate, stop rule and exit path;
5. route live QA/QC, survey and access issues; and
6. inspect a persistent decision and correction ledger.

Aurora North is synthetic and sanitized. It contains no confidential Portneuf identifiers, coordinates, maps, technical interpretations, investor data or value scenarios.

## How it was built

Codex was used across the complete build loop:

- reviewed and structured the underlying workflow;
- reconciled terminology, facts and control logic;
- designed the information architecture and interaction model;
- wrote the responsive HTML, CSS and JavaScript prototype;
- implemented deterministic high-risk controls and interactive state changes;
- tested JavaScript, rendered and visually inspected the presentation; and
- prepared the repository, demo script and submission materials.

The challenge stack is Codex plus GPT-5.6. The retained model-selector evidence shows ChatGPT Work with GPT-5.6 Sol selected and Effort Max. The current prototype is a client-side demonstration. A production build would combine deterministic controls with secure, evidence-constrained OpenAI Responses API workflows and human approval.

## Challenges

The hardest design problem was not generating more text. It was preventing language and decisions from outrunning evidence while still helping management act quickly. MineReady therefore treats provenance, assumptions, dissent, approval scope, stop rules and disclosure level as first-class project data.

The second challenge was balancing company alignment with analytical challenge. MineReady is not presented as an independent adviser. It works for the company but remains hypothesis-neutral: it makes the consequences of each alternative visible, preserves disagreement and monitors the approved case.

## Accomplishments

- Expanded a real due-diligence workflow into a lifecycle operating model.
- Built a working, interactive and sanitized public prototype.
- Connected document control, scenario decisions, issue routing and governance in one product story.
- Preserved human technical, legal, HSE and management authority by design.
- Created a reproducible public package without exposing confidential project data.

## What we learned

AI is most useful in complex projects when it does not pretend to eliminate uncertainty. It should make uncertainty operational: identify what is known, what is assumed, what would disprove a hypothesis, who has authority, what must stop and what should be monitored next.

Every correction becomes project intelligence.

## What is next

- Secure PDF, DOCX, XLSX, GIS and sensor ingestion.
- Page-level evidence citations and configurable jurisdiction rules.
- Responses API workflows constrained by controlled facts and exclusions.
- Role-based identity, professional approvals and materiality thresholds.
- Live laboratory, field, budget, schedule and document integrations.
- A company-owned, immutable decision and correction ledger.

## Built with

Codex · GPT-5.6 challenge workflow · HTML · CSS · JavaScript

## Links

- Live demo: https://njexplorationinc.github.io/mineready/
- Repository: https://github.com/NJExplorationinc/mineready
- Public YouTube demo: https://youtu.be/LfAd2HOCVB8

## Disclosure

All source project facts were supplied by the owner. Codex reviewed, analyzed and redrafted the supplied information and created the application and submission materials. Neither Codex nor OpenAI independently verified mineral title, geology, assays, resources, reserves, recovery, valuation, legal status, tax treatment or investor suitability. This prototype is not a technical report or investment advice.
