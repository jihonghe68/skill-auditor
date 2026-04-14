# Example Audit Report

A full example of what skill-auditor produces when run against a real skill.
Use this to understand report format and the level of detail in fix suggestions
before running an audit on your own skills.

---

## Skill Audit Report — equipment-workorder

Audited: April 2026

### Score: 64 / 100  |  Result: Fail ❌

| Dimension | Score | Max | Status |
|-----------|-------|-----|--------|
| D1 Role definition completeness      | 15 | 20 | ⚠️ |
| D2 Trigger condition specificity     | 14 | 20 | ⚠️ |
| D3 Anti-hallucination rule coverage  |  0 | 20 | ❌ |
| D4 Output format constraint strength | 10 | 15 | ⚠️ |
| D5 Filler word density               | 11 | 15 | ⚠️ |
| D6 Instruction layering clarity      |  4 | 10 | ❌ |

> ✅ = ≥ 80% of max | ⚠️ = 50–79% | ❌ = < 50%

---

### 🔧 Auto-Fixable Issues (4 found)

#### 1. D5 — "ensure quality" is a filler phrase
- **Location:** Line 47, output requirements section
- **Current:** `each invocation must ensure work order output quality`
- **Suggested:** `each invocation must produce all three outputs: (1) chat summary, (2) WO_JSON block, (3) a formatted .docx file`
- **Why:** "Ensure quality" carries zero information. Listing specific deliverables gives Claude an unambiguous execution target with no room for interpretation. *(template — confirm field names before applying)*

#### 2. D5 — "handle appropriately" is a filler phrase
- **Location:** Line 83, field instructions
- **Current:** `fill in the remarks field appropriately based on the situation`
- **Suggested:** `remarks field: if the equipment knowledge base contains recent fault records matching this tag number, cite them here; otherwise leave blank`
- **Why:** "Appropriately" gives Claude no decision criteria. The replacement specifies exactly when to fill the field and what to put there. *(template — confirm KB field names before applying)*

#### 3. D2 — Vague trigger condition in description field
- **Location:** YAML description, line 3
- **Current:** `trigger when the user has equipment-related needs`
- **Suggested:** `trigger on: work order / maintenance request / equipment fault / breakdown / repair / tag number / CC01 / CC02`
- **Why:** "Equipment-related needs" requires subjective judgment. A noun list gives Claude a reliable match signal. *(template — add more trigger terms specific to your WO system)*

#### 4. D6 — Anti-hallucination rules and output format mixed in the same section
- **Location:** Lines 60–90
- **Suggested:** Move constraint statements ("must cite knowledge base", "never fabricate equipment IDs") into a dedicated section near the top of the file, separate from the JSON format and field descriptions that currently share the same section.
- **Why:** Separated layers can be iterated independently. When you change the output format, you don't risk accidentally altering judgment rules.

---

### 🙋 Needs Your Judgment (2 found)

#### 1. D3 — No anti-hallucination rules (highest priority)
- **Issue:** The skill has no rules for handling missing data, fabricated content, or uncertain conclusions. D3 = 0 is the highest-risk finding in this audit.
- **Why it can't be auto-fixed:** The specific constraints depend on your work order system — which fields are mandatory? What should happen when a field is empty or the tag number isn't found in the knowledge base?
- **Direction:** See `references/scoring-guide.md` for the full anti-hallucination template. At minimum, add: (1) never fabricate equipment tag numbers or model numbers; (2) fault descriptions must come verbatim from user input — no inference; (3) when a required field has no data, mark it as `"[unknown — please provide]"` rather than guessing.
- **What to provide:** Your work order system's list of mandatory vs optional fields, and what the correct behavior is when mandatory data is absent.

#### 2. D1 — Role declaration missing specific standards
- **Issue:** Current role is "equipment maintenance engineer" with no mention of relevant standards, frameworks, or system conventions.
- **Why it can't be auto-fixed:** Whether your WO system follows a specific standard (ISO 14224, SAP PM, custom CC01–CC09 classification) is something only you know.
- **Direction:** If your system follows a named standard, add it to the role declaration. If not, at minimum name the work order type taxonomy (CC01–CC09) and the knowledge base your skill uses.
- **What to provide:** The name of any maintenance standard or WO classification system your team follows.

---

### Priority

1. **Fix now:** D3 (issue #1) — zero anti-hallucination coverage is the most critical gap; any fabricated tag number or equipment spec in a work order creates immediate operational risk.
2. **Fix soon:** D6 (issue #4) — structural separation makes the skill maintainable long-term; do this before the next major revision.
3. **Low priority:** D5 filler words (issues #1 and #2) — these affect output clarity but not operational safety; fine to batch with routine maintenance.
