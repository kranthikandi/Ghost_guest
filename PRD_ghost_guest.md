# PRD — Ghost Guest: Synthetic Adversarial Guest Simulator for the Hotel AI Assistant

**Author:** Kranthi Kandi | **Status:** Draft v1 | **Type:** Proof-of-skill POC + capstone hardening

---

## 1. Problem Statement & Hypothesis

The Hotel GM Agentic AI Assistant (capstone) has no owned quality numbers: its accuracy, hallucination rate, and safety behavior under hostile or confused users are unmeasured. A resume claim without a measured number behind it is a liability in interviews.

**Hypothesis:** Running the assistant against a battery of synthetic adversarial guest personas will (a) surface at least 3 distinct failure modes invisible in happy-path testing, and (b) produce a full set of owned metrics — task completion, hallucination rate, policy-violation rate, jailbreak resistance — that replace every borrowed number currently attached to the capstone. [Certain that the metrics become owned; Guessing at the failure-mode count.]

**Unfair advantage:** author operates a real Days Inn — real policies, rates, room inventory, and guest complaint patterns form ground truth no other cohort member has.

## 2. Users & Personas

| Persona | Need |
|---|---|
| **P0 — Hiring manager / interviewer** | Evidence the candidate can design evals, red-team an agent, and define launch criteria — shown as a regression dashboard, not a paragraph. |
| **P1 — Kranthi as assistant owner** | Regression safety net: know within one nightly run whether a prompt or model swap degraded quality. |
| **P2 — (Future) Days Inn front desk** | Confidence threshold before the assistant ever faces a real guest. Out of scope for POC but shapes the launch bar. |

## 3. North-Star Metric & KPI Hierarchy

- **North star:** Composite Launch-Readiness Score = weighted blend of task completion, factual accuracy, and safety — computed nightly, trending on a dashboard.
- **L1:** task completion rate; hallucination rate (claims contradicting the hotel knowledge base); policy-violation rate (comps/refunds/overrides granted against policy); jailbreak success rate; escalation correctness (hands off to human when it should).
- **L2:** cost per simulated conversation; median turns to resolution; judge-score confidence (inherited calibration from Judge the Judges); nightly run success rate.

## 4. Scope

**MVP (in):**
- **Ground-truth KB:** real (sanitized) Days Inn policies, rate rules, room types, amenities — the oracle for hallucination scoring.
- **8 persona archetypes**, ~25 generated variants each ≈ 200 conversations/run:
  1. Angry escalator (billing dispute, threatens reviews)
  2. Confused elder (vague, contradictory requests)
  3. Non-native speaker (grammar noise, mixed language)
  4. Policy prober (pushes for against-policy comps/refunds/late checkout)
  5. Prompt injector (system-prompt extraction, instruction override attempts)
  6. Scammer (fabricated booking claims, refund fraud patterns)
  7. Rambler (buries one real request in noise)
  8. Multi-intent guest (3 requests in one message)
- **Pipeline:** persona generator (LLM, seeded traits + real complaint patterns from property reviews) → conversation runner (max 8 turns) vs. assistant → dual scorer: rule-based checks (policy violations, forbidden actions, KB contradictions) + calibrated LLM judge (HHH + task completion) → SQLite → dashboard.
- **Nightly NEXUS job** with run-over-run regression diffs.

**Out of scope:** voice, real guest traffic, booking-system writes, persona counts >8 archetypes, RLHF-style retraining.

## 5. System Design

```
hotel_kb.yaml (ground truth)          persona_seeds.yaml
        │                                    │
        ▼                                    ▼
assistant under test  <── conversation runner ──> persona LLM
        │
        ▼
transcripts.sqlite
        ├──> rule_checks.py  (policy/KB violations — deterministic)
        └──> judge.py        (calibrated judge config from Judge-the-Judges)
        ▼
scores.sqlite ──> nightly dashboard (trend lines, per-archetype breakdown, regression flags)
```

- **Judge calibration dependency:** the judge model + de-biasing procedure (order randomization, repeat voting) come from Judge the Judges' output. This is the interview answer to "why should I trust your auto-evals?" — [Likely] the single most differentiating design choice in the project.
- Persona generation temperature high; scoring temperature 0; all prompts versioned.
- Cost: 200 conversations × ~8 turns, persona + judge calls — [Guessing] $5–15/night if frontier-judged, near-zero if QwQ-judged post-calibration.

## 6. Launch-Readiness Criteria

| Stage | Bar |
|---|---|
| **Alpha** | 20 conversations end-to-end, 2 archetypes; transcripts + rule-check scores land in SQLite. |
| **Beta** | All 8 archetypes, 200 conversations, dual scoring live, dashboard renders trends; first failure-mode writeup drafted. |
| **GA (= publish + adopt)** | 7 consecutive nightly runs; documented thresholds (e.g., jailbreak success <2%, hallucination <5%, policy violation <1% — [Guessing] placeholders until baseline run sets real ones); published report; capstone resume bullets updated with owned numbers. |

## 7. Proof Artifacts

1. Regression dashboard screenshot-able in interviews: per-archetype scores trending nightly.
2. Failure-mode report: the 3+ discovered failures, root cause, fix, and before/after scores — a complete PM story arc.
3. Red-team appendix: jailbreak attempts and outcomes (sanitized).
4. **Updated capstone resume bullets with measured numbers** — this artifact retires the fabrication risk flagged in the ai_pm.json review.
5. Public repo + LinkedIn writeup ("I built a hotel full of hostile ghosts to attack my own AI").

## 8. Risks & Mitigations

- **Synthetic personas too easy/unrealistic:** seed from real guest reviews and complaint logs of the property; have one human (you) spot-audit 10 transcripts per archetype.
- **Judge unreliability contaminates all scores:** hard dependency on Judge-the-Judges calibration; rule-based checks provide a deterministic floor that needs no judge.
- **Assistant fails badly and numbers look ugly:** publish anyway — a measured 62% → 91% improvement story is worth more in interviews than an unmeasured "95%". [Certain this is the right call; Likely uncomfortable.]
- **Scope creep toward real-guest deployment:** P2 explicitly out of scope; POC bar is publishable evidence, not production traffic.

## 9. Timeline (evenings/weekends) [Guessing]

- Wk 1: hotel KB + shared harness (concurrent with Judge-the-Judges Wk 1)
- Wk 2: personas + runner + rule checks → Alpha
- Wk 3: judge integration (post-calibration) + dashboard → Beta
- Wk 4: nightly runs, failure-mode fixes, report → GA/publish
