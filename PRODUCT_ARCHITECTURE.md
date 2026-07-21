# MineReady product architecture

## Product definition

MineReady is an AI co-project manager for mineral projects. It provides continuous analytical support across technical, financial, legal, schedule, document and operational workstreams while routing decisions to accountable people.

It is **company-aligned** because it works toward the company’s approved objectives. It is **hypothesis-neutral** because it must expose weak assumptions, preserve dissent and test management alternatives rather than protect one expert opinion.

## Lifecycle control model

| Stage | MineReady function | Human gate | Required output |
|---|---|---|---|
| 1. Opportunity screen | Structures public evidence, country/mineral context, rights, risks and strategic fit | Owner or investment committee: reject, hold or advance | Screening memo, assumptions, red flags, initial exit routes |
| 2. Decision cases | Builds technical-economic alternatives and stress-tests each case | Management selects a case or records an override | Preferred case, management case, downside case, cost cap, stop rules |
| 3. Feasibility gate | Tests whether evidence and controls justify material spend | Accountable executives and relevant professionals approve scope | Approved basis, residual risk, funding gate, professional approvals |
| 4. Execution blueprint | Maps work packages, owners, dependencies, budget, schedule and evidence needs | Human co-project manager authorizes work within delegated limits | Integrated execution plan and decision calendar |
| 5. Live project control | Ingests events, compares actuals to approved limits and routes exceptions | Correct authority approves local or material response | Decision packet, action owner, monitoring trigger, updated forecast |
| 6. Recovery or exit | Tests stop, preserve, partner, transfer, divest or close alternatives | Leadership selects and authorizes exit or recovery | Exit decision, obligations, data package and retained lessons |

## Authority model

| Actor | May do | May not do |
|---|---|---|
| AI co-project manager | Structure evidence; compare hypotheses; stress-test options; recommend; route; monitor; maintain the ledger | Sign reports; approve field work; practice law; approve HSE; authorize material capital; act as the sole repository |
| Human co-project manager | Direct people and contractors; administer budget and schedule; execute approved decisions; escalate exceptions | Override delegated or professional limits without authorization |
| Qualified professionals | Perform and approve work within their professional scope | Convert unsupported owner or AI assumptions into verified facts |
| Company leadership / owner | Set objectives; choose among cases; authorize capital and material overrides; accept residual risk | Erase the evidence trail, dissent or known limitations from the controlled record |

## Decision Lab

Each material hypothesis should contain:

1. source evidence and quality;
2. explicit assumptions;
3. expected observations if true;
4. falsifiers or evidence thresholds;
5. technical and financial dependencies;
6. information value of the next action;
7. cost and schedule exposure;
8. stop, redirect and exit rules; and
9. the person authorized to decide.

A management override does not remove the AI recommendation. Both remain in the ledger, together with the rationale, limits, review date and monitoring trigger.

## Issue routing rule

**Solve at the lowest competent level; escalate at the first material boundary.**

Material boundaries are configurable and may include:

- technical interpretation or disclosure;
- safety or regulatory compliance;
- approved scope, capital or contingency;
- critical-path schedule;
- title, access or contractual rights;
- environmental or community obligations; and
- a decision-gate threshold.

## Minimum decision record

Every material decision should store:

- unique ID and timestamp;
- triggering event or question;
- evidence and provenance;
- assumptions and unresolved gaps;
- alternatives considered;
- stress-test results;
- AI recommendation and confidence basis;
- professional opinion and scope;
- management decision and rationale;
- authority and approval record;
- cost, schedule and risk limits;
- stop rule, redirect rule and exit route;
- residual risk and dissent;
- monitoring trigger; and
- later corrections and lessons.

## Current prototype versus production

| Current public prototype | Production direction |
|---|---|
| Static synthetic dataset | Secure PDF, DOCX, XLSX, GIS, laboratory and sensor ingestion |
| Deterministic consistency rules | Deterministic controls plus evidence-constrained Responses API workflows |
| Client-side session state | Company-owned persistent ledger and version history |
| Demonstration roles | Identity, delegated authority and professional approval controls |
| Synthetic decision scenarios | Configurable technical, financial, schedule and jurisdiction models |
| Manual demo routing | Live integrations with document, field, lab, budget and schedule systems |

