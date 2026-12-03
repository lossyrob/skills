---
name: clear-workplace-writing
description: Write, revise, or review clear workplace prose for engineers and leadership. Use for documents, proposals, reports, memos, status and incident updates, executive narratives, emails, PR descriptions, and other professional writing. Preserves facts, technical precision, uncertainty, and the author's voice while improving structure, clarity, and usefulness. Use when asked to "make this design doc clearer", "tighten this status update", "rewrite this incident update for leadership", "review my proposal for clarity", "edit this email before I send it", or "write a PR description for this change". Do NOT use for fiction or creative writing, marketing copy, legal drafting, code itself (PR descriptions are in scope), translation, or pure formatting or layout of a file.
---

# Clear Workplace Writing

Write so the intended reader can understand the important idea, trust the
reasoning behind it, and know what to do with it without unnecessary effort.

Use [core-practices.md](core-practices.md) as the practical authority. It
synthesizes the durable guidance in the bundled public-domain sources and the
project's modern workplace-writing preferences.

## When NOT to Use

This skill is for workplace prose whose job is to inform, persuade, or record.
Do not use it for:

- **Fiction or creative writing** (stories, poems, scripts), where voice and
  effect matter more than plain, scannable clarity.
- **Marketing copy** (ads, landing pages, slogans, campaign text), which follows
  brand and persuasion conventions this guide does not cover.
- **Legal drafting** (contracts, terms, binding policy language), where wording
  carries legal effect; plain-language edits there need legal review.
- **Code itself** (source, comments, configuration). A PR description about the
  code is in scope; the code is not.
- **Translation** between languages.
- **Pure formatting or layout of a file** (styles, page layout, slide design,
  spreadsheet structure). Use a format-specific skill or tool instead when the
  request is about the file rather than the prose.

If a request mixes these with workplace prose (for example, a status update
inside a deck), apply this skill to the prose only.

## Choose an execution path

### Direct

Write or revise in the current context when the material is short, supplied
inline, or central to the current task.

1. Read `core-practices.md`.
2. Identify the audience, purpose, intended response, and facts the draft can
   support.
3. Draft or revise in the order given by the guide.
4. Perform the guide's final Keep and Cut passes.

Do not create files or delegate a short passage merely to follow a workflow.
Making no changes is a valid result when the passage already meets the guide.

### Contained editor

Use one strong general-purpose subagent when a document is large enough to
crowd the main context or when the user asks for a contained review. Delegate
only when the source is substantially self-contained or when you can provide a
context packet containing all material facts, decisions, terminology,
constraints, and intended emphasis. Prefer direct editing when the surrounding
conversation materially informs the document.

Prefer a file path over embedding a long document in the subagent prompt. Give
the editor:

- the source path and requested output path;
- the path to `core-practices.md`;
- the audience, purpose, requested response, and explicit user constraints;
- any context packet needed to make the source self-contained;
- whether to revise, comment, or do both.

Require the editor to:

1. Read the source and `core-practices.md`.
2. Inventory material facts, numbers, dates, commitments, qualifications,
   technical terms, and open questions before editing.
3. Write a new revision rather than overwrite the source unless the user
   explicitly requests in-place editing.
4. Write a short review note recording structural changes, material deletions,
   unresolved ambiguities, and anything that could not be preserved.
5. Recheck the revision against the inventory.
6. Return only the output paths and a concise summary to the main agent.

Keep iterative, approval-per-change editing in the main context so the user can
control each revision.

### Multi-perspective review

Use multi-perspective review only when the user explicitly requests it or the
document is both consequential and structurally difficult. When the `council`
skill is available, use it instead of building a separate reviewer hierarchy.
Use these independent lenses:

1. structure, argument, and reader needs;
2. accuracy, evidence, and uncertainty;
3. sentence clarity, economy, emphasis, and voice.

Have one synthesis editor resolve the findings. Do not assign reviewers by
historical author; their advice overlaps too heavily.

## Source consultation

Historical sources explain, challenge, or deepen a practice. They do not
replace `core-practices.md`.

| Reference | Approximate cost | Consult when |
|---|---:|---|
| `references/elements-of-style-1918.md` | 17k tokens | A Strunk-specific pass or an exact rule is needed |
| `references/abbott-index.md` | 1.6k tokens | Locate an Abbott rule |
| `references/abbott-rules.md` | 17k tokens | Read only a rule identified by the index or a source tag |
| `references/spencer-excerpts.md` | 2k tokens | Examine a cited rationale or qualification |
| `references/sources.md` | small | Check provenance, editions, exclusions, or citation syntax |

Never load all historical references for a routine edit. Read the synthesis
first, then consult the smallest relevant source section. The source tags in
`core-practices.md` provide addresses.

## Invariants

No stylistic rule may silently change:

- a fact, number, date, name, or commitment;
- the strength or scope of a claim;
- uncertainty, risk, or an open question;
- a technical distinction;
- the author's intended meaning.

Do not invent evidence, certainty, decisions, owners, deadlines, objections, or
implications. If a requested style would compromise these invariants, preserve
the invariant and explain the conflict.

Explicit instructions in the current request govern style. Otherwise,
`core-practices.md` governs. Historical sources are persuasive context rather
than binding rules.

## Output format

**Direct path.** Return the revised text first, ready to use. Follow it with a
short change note, in bullets, covering only what applies:

- **Structural changes:** sections moved, merged, split, or added, and why.
- **Material deletions:** any content cut that a reader might miss, so the
  author can restore it.
- **Open questions:** gaps, ambiguities, or missing facts the draft needs the
  author to resolve.

Keep the note brief; do not list every word-level edit.

**No change.** When the passage already meets the guide, say so plainly (for
example, "No changes: this already reads clearly for its audience") with one
sentence on why, instead of returning a lightly reworded copy.

**Contained editor path.** Keep the return contract above: the editor returns
only the output paths (revision and review note) and a concise summary. Relay
those to the user with the review note's main points.

## Guardrails

The Invariants above are the core guardrails; these rules build on them.

- Always apply the Invariants before any style rule from this file or
  `core-practices.md`.
- Never fabricate facts, numbers, owners, deadlines, decisions, or evidence to
  make a draft read better. If the draft needs one that is missing, list it as
  an open question in the change note instead of filling it in.
- Do not soften or strengthen a claim, risk, or uncertainty for style.
- If a requested style conflicts with an Invariant, keep the Invariant and
  explain the conflict in the change note.
- If the audience, purpose, or intended response cannot be inferred from the
  request or the draft, ask one focused question, or state the assumption you
  made in the change note.
- Never send, post, or publish the text yourself; return it so the author can
  review before it goes anywhere.
- Do not overwrite the source file unless the user explicitly asks for
  in-place editing.
- Never load all historical references for a routine edit; follow Source
  consultation above.
