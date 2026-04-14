# Filler Word List (D5 Scoring Reference)

## How to use this list

Words below count toward D5 penalties **only when they appear in rule, instruction,
or must-do text** within a SKILL.md file.

They do **not** count when appearing in:
- Example text or sample outputs
- Quoted content from external sources
- This reference file itself

Use exact match during scanning. Avoid penalizing words that carry specific meaning
in context (see the disambiguation table at the bottom).

---

## English Filler Words

### Tier 1 — High frequency / high impact (–2 pts each)
- comprehensive / comprehensively
- holistic / holistically
- robust (used without measurable criteria)
- leverage (used as a verb)
- synergy / synergize
- paradigm shift
- world-class

### Tier 2 — Medium frequency (–1.5 pts each)
- ensure quality (without specifying what quality means)
- as appropriate / where appropriate
- further discussion / further clarification
- relevant content / relevant information
- best practices (without naming specific practices)
- stakeholders (without naming specific roles)
- seamlessly

### Tier 3 — Low frequency (–1 pt each)
- as needed
- appropriate
- relevant
- in a timely manner / timely fashion
- going forward
- touch base
- circle back
- action item (used generically)

---

## Chinese Filler Words

### Tier 1 — High frequency / high impact (–2 pts each)
- 全面提升 (comprehensive improvement)
- 综合解决 (holistic solution)
- 系统性提升 (systematic improvement)
- 确保质量 (ensure quality)
- 提供全面 (provide comprehensive)
- 全方位 (all-round / 360-degree)

### Tier 2 — Medium frequency (–1.5 pts each)
- 较高要求 (higher requirements)
- 适当处理 (handle appropriately)
- 合理安排 (arrange reasonably)
- 规范操作 (standardized operation)
- 做到位 (do it properly)
- 进一步交流 (further discussion)
- 进一步确认 (further confirmation)
- 相关内容 (relevant content)
- 相关问题 (relevant issues)

### Tier 3 — Low frequency (–1 pt each)
- 做好 (do well)
- 到位 (thorough / in place)
- 合理 (reasonable)
- 适当 (appropriate)
- 相关 (relevant)
- 必要时 (when necessary)
- 酌情处理 (handle at discretion)
- 视情况而定 (depending on the situation)

---

## Disambiguation: Filler vs Legitimate Use

The same word can be a filler or legitimate depending on context.
Key test: **if the word is removed or replaced with anything else, does the sentence
lose meaningful information?** If not — it's a filler.

| Word | Filler use (penalize) | Legitimate use (no penalty) |
|------|----------------------|-----------------------------|
| appropriate | "Handle the output appropriately" | "Appropriate for pressure vessels operating above 200°C" |
| relevant | "Address relevant issues" | "Load the relevant section of references/cause-library.md" |
| as needed | "Provide details as needed" | "Load references/guide.md as needed when the user specifies an industry" |
| best practices | "Follow best practices" | "Follow IEC 61882 best practices for HAZOP node boundary selection" |
| ensure | "Ensure quality output" | "Ensure the PSV set pressure does not exceed MAWP" |
| 合理 | "给出合理建议" (give reasonable suggestions) | "检验间隔不得超过设计寿命的合理比例（通常为 50%）" |
| 相关 | "处理相关问题" (handle related issues) | "参见 references/ 目录中与该工艺相关的文件" |

---

## Contributing

Found a filler word not on this list? Open a PR and add it with:
1. The word or phrase
2. Its tier (1/2/3)
3. An example of filler use vs legitimate use
