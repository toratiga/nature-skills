---
name: nature-polishing
description: Polish, restructure, or translate education research manuscript prose for journal submission, thesis chapters, CSSCI-style Chinese education papers, or APA/SSCI-style English education papers. Use when the user asks to polish education论文、教育学论文、教育研究、课程与教学论、教育技术、学习科学、教师教育、高等教育、教育政策、比较教育、教育心理、教育评价, or sections such as abstract, introduction, literature review, theoretical framework, methods, findings/results, discussion, conclusion, or title. Focus on conceptual clarity, research question alignment, theory-evidence fit, qualitative/quantitative/mixed-methods reporting, cautious causal language, and non-fabrication. Do not trigger for biomedical, chemistry, physics, engineering figure, citation-retrieval, PPT, or LaTeX layout-only tasks unless the user explicitly frames them as education research writing.
version: 7.0.0-education
author: Yuan1z skill, customized for education research polishing
---

# Education Research Academic Polishing — Router

This skill is split into two layers:

- A **static layer** under `static/` that holds reusable content fragments: core principles, education paper-type playbooks, per-section guidance, language-specific rules, and target-style guidance.
- A **dynamic layer** (this file plus `manifest.yaml`) that detects the request's axes and loads only the fragments needed for the current job.

Do not apply the polishing logic from memory or from this router alone. Always load fragments from disk as described below.

## Routing protocol

Follow these five steps every time the skill is invoked.

### 1. Load the manifest and the core layer

Read [manifest.yaml](manifest.yaml). It declares the axes (`paper_type`, `section`, `language`, `target_style`), the allowed values, and the file paths each value maps to.

Also read every file listed under `always_load`. These hold the default stance, failure-mode diagnosis, ethics, and output format that apply to every polish job.

### 2. Detect the axis values for this request

For each axis in the manifest, decide the value using the manifest's `detect:` hint and the user's input:

- `paper_type` — quantitative / qualitative / mixed-methods / review / conceptual. Default: quantitative unless the draft clearly indicates otherwise.
- `section` — abstract / intro / literature-review / theoretical-framework / methods / results / discussion / conclusion / title. May be multiple. Ask the user if it is ambiguous and matters for the polish.
- `language` — en or zh-to-en. Use zh-to-en for Chinese drafts, mixed Chinese-English notes, or Chinese-influenced English.
- `target_style` — apa-ssci / cssci / generic. Default: generic. Use `cssci` for Chinese education journals or Chinese thesis prose; use `apa-ssci` for English education, learning sciences, psychology, or social-science journal prose.

State the detected axis values in one short line to the user before proceeding, so they can correct you cheaply.

### 3. Load the matching fragments

For each axis value, read the file mapped in the manifest. Skip the `section` axis only if the user has supplied free-floating prose with no section context.

Do **not** read every fragment in `static/`. Load only what step 2 selected.

### 4. Polish using the loaded material

Apply the loaded fragments in this priority order, matching the `paper type -> section job -> research question alignment -> theory/evidence/boundary -> sentence polish` rule from `core/failure-modes.md`:

1. Paper-type playbook (architecture, writing order).
2. Section-specific job and failure modes.
3. Target-style framing and constraints.
4. Language-specific sentence and paragraph rules (apply last).
5. Core stance and ethics throughout.

If a paragraph's structural problem cannot be fixed without inventing content, flag it instead of papering over it.

### 5. Reach for references only when needed

The files under `references/` are deep references, not defaults. Open them on demand per the `references.on_demand` table in the manifest, for example when the user asks for literature-review synthesis, theoretical framework repair, method-reporting checks, education phrase alternatives, or CSSCI / Chinese-to-English education writing.

## Why this split

- The static layer is versioned and reviewable. Adding a new education subfield, target style, or paper type is one new file plus one manifest line.
- The dynamic layer keeps each invocation cheap: only the fragments relevant to this draft enter context.
- The router itself is short on purpose. Update fragments, not this file, when adding scope.
