#### STEP G: Per-chapter sub-agent delegation with manifest relay (mode B)

When **Context Optimization mode B** is active, **delegate each chapter to an isolated `chapter-investigator` sub-agent** and process only the path and a summary from the return value. The body is written directly to `drafts/NN-slug.md` by the sub-agent. The main agent does not hold the chapter body; it reads the file only when needed.

**G-1. Sub-agent prompt template:**

```text
You are the chapter-investigator handling Chapter 5: Data Model.

Target inventory_ids:
- INV-012 (Project)
- INV-013 (Issue)
- INV-014 (User)
- INV-015 (Role)

Corresponding real sources (Read these):
- app/models/project.rb
- app/models/issue.rb
- app/models/user.rb
- app/models/role.rb
- db/schema.rb (relevant portions)

Draft output path: .codex-rsg/drafts/05-data-model.md

Quality bar:
- Body ≥ 200 lines
- [REF: path:Lstart-Lend] ≥ 10
- fenced code blocks ≥ 3
- Mermaid diagrams ≥ 1 (ER diagram)
- ≥ 5 files under ## Sources Read

[mode B IMPORTANT] In the completion summary, include **only the path and a
summary** — do NOT paste the chapter body. Save the detail questions to
the trailing <!-- DETAIL_QUESTIONS --> comment in
drafts/05-data-model.md, and list only the top 5 in the return value.

NOTE: If goal.output_language == "ja", render the chapter body, headings,
prose, and detail-question text in Japanese. Keep code blocks, file
paths, JSON keys, [REF: ...] markers, and the literal heading
"## Sources Read" in English.
```

**G-2. Processing the sub-agent's return value (main agent's responsibility):**

The sub-agent returns 4 blocks; process them in order:

1. **Key findings** — surface in the conversation to share the chapter's summary.
2. **Detail questions raised** — append the top 5 entries to `questions.json`.
3. **Manifest line** — **append** one line to `.codex-rsg/state/manifest.md` (see G-3).
4. Then **proceed to the next chapter without reading the body**. Open `drafts/NN-slug.md` only when Phase 4 verification or cross-chapter consistency requires it.

**G-3. Manifest update:**

After every per-chapter subagent run completes, append a row to `.codex-rsg/state/manifest.md`. If the file does not exist, create it with the header:

```markdown
# codex-rsg Drafts Manifest

| NN | slug | path | inventory_ids | lines | key topic |
|----|------|------|----------------|------|----------------|
| 05 | data-model | .codex-rsg/drafts/05-data-model.md | INV-012,INV-013,INV-014,INV-015 | 234 | Project / Issue / User / Role relationships |
```

This manifest is the **single entry point** when the main agent needs a chapter-level overview in Phase 4 / 5 / 6. Because the chapter body never enters the conversation history, the main agent first reads the manifest and only then opens the specific chapter.

**G-4. Important constraints:**

- **Isolated context**: each Codex subagent run receives its own prompt and writes one chapter.
- **Prompt cache is NOT shared**: each sub-agent has an isolated LLM context, so token usage is 5–10× the main agent. **The sub-agent writes the chapter draft directly to the file** and does not return the body text. The main agent only reads the 4 return blocks.
- **Invoke once per chapter**. Bundling all chapters into one run defeats the purpose (isolated contexts disappear).
- **If the return value contains the chapter body**, re-run that chapter with a stricter prompt: "return value contains only the path and the summary — do NOT paste the body".

When chapter delegation is unavailable or not desired, the main agent performs STEP A-F itself per chapter.
