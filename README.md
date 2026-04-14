# skill-auditor

**Audit your SKILL.md prompt quality. Find issues. Get concrete fixes.**

A Claude Agent Skill that reviews other SKILL.md files for prompt engineering quality.
Across 1,000+ community skills, this is the first tool purpose-built to quality-check
the SKILL.md file itself — not what the skill produces, but how it's written.

---

## What it does

- Scores any SKILL.md across six dimensions (100 points total)
- Separates auto-fixable issues from judgment calls that only you can make
- Generates a structured report with original text and line-by-line replacement suggestions
- In Claude Code: scans your entire installed skill library in one pass and ranks them

## What it doesn't do

- Judge whether domain knowledge is factually correct
- Replace human judgment on business logic or client-specific conventions
- Guarantee that a fixed skill will perform perfectly in your specific context

---

## Installation

**Claude Code:**
```bash
git clone https://github.com/jihonghe68/skill-auditor ~/.claude/skills/skill-auditor
```

**claude.ai:**
Go to Settings → Skills → Upload, and upload the `skill-auditor` folder.

---

## Usage

After installation, just ask Claude naturally:

```
audit my hazop-analysis skill
```
```
scan all my skills and tell me which one needs the most work
```
```
auto-fix everything you can in my equipment-workorder skill
```
```
what score would a skill get if it only says "you are a helpful assistant"?
```

---

## Scoring Dimensions

| Dimension | Max | What's checked |
|-----------|-----|----------------|
| D1 Role definition completeness | 20 | Is the role specific and professionally credible? |
| D2 Trigger condition specificity | 20 | Are triggers concrete nouns or vague judgments? |
| D3 Anti-hallucination rule coverage | 20 | Are constraints and boundaries explicit? |
| D4 Output format constraint strength | 15 | Format template + concrete example together? |
| D5 Filler word density | 15 | Count of low-information placeholder phrases |
| D6 Instruction layering clarity | 10 | "How to think" vs "how to respond" separated? |

**Pass threshold: ≥ 70 / 100**
**High-stakes skills (safety / medical / legal / financial): D3 must also ≥ 12**

---

## Sample Report

```
## Skill Audit Report — equipment-workorder

### Score: 64 / 100  |  Result: Fail ❌

| Dimension | Score | Max | Status |
|-----------|-------|-----|--------|
| D1 Role definition completeness      | 15 | 20 | ⚠️ |
| D2 Trigger condition specificity     | 14 | 20 | ⚠️ |
| D3 Anti-hallucination rule coverage  |  0 | 20 | ❌ |
| D4 Output format constraint strength | 10 | 15 | ⚠️ |
| D5 Filler word density               | 11 | 15 | ⚠️ |
| D6 Instruction layering clarity      |  4 | 10 | ❌ |

### 🔧 Auto-Fixable Issues (4 found)

#### 1. D5 — "ensure quality" is a filler phrase
- **Location:** Line 47, output requirements section
- **Current:** `each invocation must ensure output quality`
- **Suggested:** `each invocation must produce: chat summary, WO_JSON block, and a .docx file`
- **Why:** "ensure quality" carries zero information; listing deliverables gives Claude
  an unambiguous execution target

...

### 🙋 Needs Your Judgment (2 found)

#### 1. D3 — No anti-hallucination rules (high priority)
- **Issue:** The skill has no rules for handling missing data or fabricated content
- **Why it can't be auto-fixed:** The specific constraints depend on your work order
  system — which fields are mandatory? What happens when a field is empty?
- **Direction:** See `references/scoring-guide.md` for a template. At minimum, add:
  (1) never fabricate equipment tag numbers, (2) fault descriptions must come
  from user input only
- **What to provide:** Which fields in your WO system are mandatory vs optional
```

---

## File Structure

```
skill-auditor/
├── SKILL.md                     # Main skill file (audit logic + report format)
├── README.md                    # This file
├── references/
│   ├── scoring-guide.md         # Full rubric with rationale and design principles
│   └── veto-words.md            # Complete filler word list (EN + ZH)
└── assets/
    └── example-report.md        # Full example audit report
```

---

## Design Background

Built from analysis of real-world SKILL.md files and four battle-tested prompt engineering principles:

**Principle 1 — Trigger specificity:**
Trigger words must be machine-decidable concrete nouns. Vague conditions ("when relevant") can't be reliably matched.

**Principle 2 — Safe default exit:**
When data is missing, mark it — don't guess. Especially critical for high-stakes domains.

**Principle 3 — Format constraint force:**
Rule + format template + example = strong constraint. Rule alone = Claude finds a workaround.

**Principle 4 — Layered instructions:**
"How to think" (system layer) and "how to respond" (output layer) should be independently editable sections.

**Prior art:**
- [hamelsmu/evals-skills](https://github.com/hamelsmu/evals-skills) — layered audit architecture
- [ckelsoe/prompt-architect](https://github.com/ckelsoe/claude-skill-prompt-architect) — five-dimension quality framework

This skill adds D3 (anti-hallucination) as a first-class dimension and introduces
a high-stakes threshold, filling a gap in existing community tools.

---

## Contributing

PRs welcome:
- Add entries to `references/veto-words.md`
- Add domain-specific rubric extensions (medical, legal, financial) to `references/`
- Submit real audit examples to `assets/examples/`

## License

MIT
