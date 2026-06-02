# `nature-polishing` skill

An education-research writing skill for polishing, restructuring, and translating manuscript prose for Chinese CSSCI-style education papers and English APA/SSCI-style education journals.

## Source hierarchy

- `Main strategy`: education research argument alignment, from problem consciousness to research question, method, evidence, and bounded implications.
- `Paper-type support`: quantitative, qualitative, mixed-methods, literature review, and conceptual education papers.
- `Reference support`: education-focused phrase, literature review, theory, method, CSSCI, and Chinese-to-English repair patterns.

## What changed

- The Router now detects education paper type, section, language, and target style.
- Nature/Nature Communications article-pattern branches were removed.
- LaTeX layout/typesetting handling was removed from this skill.
- Education-specific sections were added for literature review and theoretical framework.
- The skill now distinguishes quantitative, qualitative, mixed-methods, review, and conceptual education papers.

## File structure

```text
nature-polishing/
├── SKILL.md
├── README.md
├── manifest.yaml
├── static/
└── references/
    ├── chinese-education-writing.md
    ├── education-argument.md
    ├── education-phrasebank.md
    ├── literature-and-theory.md
    └── methods-reporting.md
```

## When to use

- polishing an education research abstract, introduction, literature review, theoretical framework, methods, findings/results, discussion, conclusion, or title
- polishing quantitative, qualitative, mixed-methods, review, or conceptual education papers
- translating Chinese education research text into publishable English
- tightening Chinese CSSCI-style education prose
- tightening section logic before submission
- softening overclaims and fixing evidence-weighted language
- making prose read like strong education-journal writing without inventing content

## Design intent

The skill should:

- preserve facts, citation intent, and author responsibility
- foreground educational problem, research question, theory, method, evidence, and bounded implication
- improve rhetorical sequencing at paragraph and section level
- keep sentences short and readable
- avoid generic AI prose, policy slogans, and unsupported causal claims

## Reference map

- `education-argument.md`: education problem, research question, contribution, and implication alignment
- `literature-and-theory.md`: literature synthesis and theoretical framework repair
- `methods-reporting.md`: quantitative, qualitative, mixed-methods, and ethics reporting checks
- `education-phrasebank.md`: education-focused phrase patterns for gap, evidence, causality, implications, and limitations
- `chinese-education-writing.md`: CSSCI register and Chinese-to-English education terminology repair

## Notes

- The skill is designed for polishing and restructuring, not for fabricating education research content.
- The main strategic rules live in `SKILL.md`; the reference files should not overrule them.
- The reference files are intentionally selective. They are meant to guide choices, not to encourage boilerplate copying.
