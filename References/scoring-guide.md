# Full Scoring Guide

Reference for users who want to understand the rubric in depth.
The quick reference tables in SKILL.md are sufficient for most audits.

---

## D1 — Role Definition Completeness (20 pts)

### Why role declarations matter

A role declaration tells Claude *whose perspective to think from*. Without one, Claude
defaults to generic assistant mode — technically competent but lacking the judgment
depth of a domain practitioner. A specific role activates Claude's relevant knowledge
and makes outputs closer to what a real expert in that field would produce.

### Three levels of role declaration

```
Level 1 — Identity only:
"You are a safety engineer."

Level 2 — Identity + domain:
"You are a process safety engineer specializing in chemical plant operations."

Level 3 — Identity + credentials + specific standards (full marks):
"You are a senior process safety engineer with 20+ years of experience,
 well-versed in IEC 61882, API RP 14C, and OSHA PSM standards."
```

### Auto-fix template

```
You are a [job title] specializing in [domain],
with expertise in [standard / tool / methodology].
(Replace bracketed fields with actual content before use.)
```

---

## D2 — Trigger Condition Specificity (20 pts)

### Why triggers must be concrete

Claude scans each skill's `description` field to decide whether to invoke it.
Vague trigger conditions ("when the user needs help") give Claude no reliable signal —
the skill gets missed or fires at the wrong time.

### Concrete vs vague — comparison table

| Vague (bad) | Concrete (good) |
|-------------|-----------------|
| When user has a safety-related need | Trigger on: HAZOP / P&ID / deviation analysis / node analysis |
| When the document needs improvement | Trigger on: .docx / Word document / report formatting |
| When analysis is needed | Trigger on: degradation mechanism / API-571 / corrosion analysis |

### Complete trigger condition structure

```
Trigger keywords (specific nouns): [term1] / [term2] / [term3]
Trigger scenarios (specific situations): when the user says "[example phrase]"
Boundary statement: trigger even when the user only says "[minimal trigger expression]"
```

---

## D3 — Anti-Hallucination Rule Coverage (20 pts)

### Why this is the most important dimension

Claude tends to produce a plausible-sounding answer rather than admit uncertainty.
For creative tasks this is usually harmless. For professional skills, a confident
wrong answer causes real-world damage — missed hazards, wrong diagnoses, bad legal advice.

Anti-hallucination rules give Claude a **safe default exit**:
when data is insufficient, mark it — don't guess; when uncertain, say so — don't project confidence.

### Five-tier anti-hallucination system (highest standard)

```
[Anti-Hallucination Rules — strictly enforced]

1. All conclusions must cite actual user-provided data.
   Reference specific values (e.g. "H₂S = 5,000 ppm, T = 120°C"), never generalize
   with "typically", "usually", or "in most cases."

2. When required data is missing, mark it — never guess.
   Use applicable = "?" and list what's needed in the needsData field.
   Never assume a missing value.

3. Uncertainty must be explicitly flagged.
   Use "[to verify]" or "[unconfirmed]" for uncertain conclusions.
   Never state uncertain content with confident phrasing.

4. Do not introduce external reference values without explicit labeling.
   If using industry benchmarks not provided by the user, always label them:
   "industry estimate — verify applicability to this system."

5. Never transfer conclusions across material/equipment classes.
   Analysis for material A cannot be directly applied to material B.
   Explicitly state whether applicability conditions are met.
```

### Minimum D3 score by risk level

| Skill type | Min D3 | Min rules needed |
|-----------|--------|-----------------|
| Creative / writing | 5 | 1 basic declaration |
| Information / analysis | 10 | 2–3 specific rules |
| Professional advice | 12 | 3–4 specific rules |
| Safety / medical / legal / financial | 15 | Full five-tier system |

---

## D4 — Output Format Constraint Strength (15 pts)

### Why the three-piece format constraint matters

A rule alone ("please include the basis for your recommendation") lets Claude write
a vague sentence that technically complies. Adding a format template closes the loophole —
Claude either follows the template or it doesn't. Adding a concrete example removes
all remaining ambiguity about what "correct" looks like.

All three pieces together make the constraint nearly impossible to misinterpret.

### Constraint strength levels

```
Strength ★ — text rule only:
"Provide inspection frequency recommendations with supporting rationale."

Strength ★★ — rule + format template:
"Format: 'Recommend inspection every [N] years (basis: [standard] §[clause])'"

Strength ★★★ — rule + template + concrete example:
"Format: 'Recommend inspection every [N] years (basis: [standard] §[clause])'
 Example: 'Recommend inspection every 3 years (basis: API-510 §6.4.2)'"

Strength ★★★★ — rule + template + example + counter-example:
"Format: ...
 Correct: 'Recommend inspection every 3 years (basis: API-510 §6.4.2)'
 Incorrect: 'Regular inspection is recommended' — not acceptable, missing frequency and basis"
```

---

## D6 — Instruction Layering Clarity (10 pts)

### Why layering matters

When the system layer (how to think) and the output layer (how to respond) are mixed together,
changing the output format risks accidentally altering judgment rules, and vice versa.
Keeping them separate means each layer can be iterated and tested independently,
using Eval test cases to validate changes in isolation.

### Reference structure for a cleanly layered skill

```markdown
## System Layer (how to think)

You are [role].

### Judgment Rules
- Rule 1: ...
- Rule 2: ...

### Anti-Hallucination Constraints
- Constraint 1: ...
- Constraint 2: ...

---

## Output Layer (how to respond)

### Output Format
[format template]

### Examples
[concrete example]

### Length Requirements
[word count / section count constraints]
```
