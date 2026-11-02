# MyRAG — Decision Log

Why things are the way they are. CLAUDE.md says *what* was decided; this file keeps
the *reasoning*, the alternatives that were rejected, and the open questions.
Read it before changing any of these areas.

## Product goal
- The KB stores **lessons the user adopts**, not article summaries. Saving an entry
  means agreeing with it, so justification (data, studies, statistics) is not stored.
- The reader of the KB is an AI agent acting on the user's behalf, not a human.
  Priority 1: the idea is understandable to an LLM. Priority 2: short.

## Summarization
- **Purpose over hard limits.** Word caps (e.g. 300 words) were rejected: they cut rich
  articles and pad thin ones. The prompt explains the goal instead.
- **Ideas, not implementation.** No tool names, versions or code in core_idea,
  takeaways or limits. Tools go stale and can be searched; reasoning cannot.
- **Takeaways may end with a short "because ..."** only when an expert could not infer
  the reason. Without the mechanism an agent can follow the rule but cannot judge
  when it applies. Priority words from the source ("top cause", "first") are kept.
- **One LLM call, two outputs:** review_summary (shown at review, not saved) and the KB
  entry. A two-call flow (summary first, lessons only after approval) was rejected:
  more code, slower review, same result via reject. Giving the data a "home" in
  review_summary also keeps it out of the takeaways.
- **Two-pass generator/verifier** was rejected for v1 (2x cost, tends to over-trim).
  JSON field order puts core_idea last so it is written with the full entry in view.
  Logged in FUTURE_FEATURES in case single-pass proves consistently weak.
- **[model]: items never go into the saved entry.** Model critiques and exceptions go
  to "Model notes" in review_summary; the user adopts one by adding it as a takeaway.
  (Briefly reversed to "keep marked [model] items in Limits"; final decision: KB stays
  clean, the user's own positions only.)
- **Limits come only from the source.** Usually empty. An instruction to always say
  "what to do instead" made the model repeat takeaways, so it was removed.
- **Limits quote a few words of their takeaway**, never its position (positions break
  when takeaways are reordered at edit).
- **Lesson learned:** "one claim per point" and "merge overlapping points" conflict.
  Adding the merge test made entries longer. Stop tuning by adding rules; tune once,
  with data from real entries.

## Scores
- ai_score (source credibility, evidence, actionability, novelty) and my_score
  (agreement / value) are stored separately and never merged at save time. Weighting
  is decided later, at query time.
- my_score rates the **article**, not the quality of the summary. Summary quality
  feedback is a separate future feature.

## Topics and tags
- Closed topic list in topics.yaml. The model says which topic it chose; a new topic
  is only proposed and needs approval. --topic overrides classification.
- **Tool names are allowed in tags.** Tags are for finding entries ("playwright" helps
  an agent find relevant lessons); the no-tools rule is for content only.

## Storage and retrieval
- Local Markdown + Git, not Google Drive (OAuth/API friction for agents, poor search).
- One file per entry, folder per topic. One big file per topic was rejected.
- **One INDEX.md for the whole KB**, not one per topic: agent tasks cross topics; the
  topic column allows filtering. Split per topic or move to semantic search when the
  index reaches a few hundred lines.
- Retrieval pattern: agent reads INDEX.md first, opens only relevant entries.
  core_idea is the most important field because it is the index line.
- **KB is a separate folder and repo**, not a gitignored folder inside the project:
  `git clean -fdx` or re-cloning the project would delete it; the KB is the asset and
  must outlive the tool. Setup is made easy with kb_template/topics.example.yaml.
- Relative KB_PATH resolves against the project folder, not the working directory.
- The KB is validated at startup (exists, git repo, topics.yaml) before any fetch or
  LLM call. Found in the clean-clone test: a missing git repo used to crash after the
  LLM call, leaving a half-saved entry.

## Input
- URL fetch with trafilatura; fallback to manual paste (<300 chars or failure).
- **No automated LinkedIn login:** violates LinkedIn terms, risks the account,
  and stores a password. Manual paste instead.
- Duplicate check by normalized URL (https, no www, no trailing slash or fragment,
  tracking params removed). Original URL is stored; only normalized forms are compared.
  Same article on two sites, or content-based dedup: out of scope.

## Review UX
- Plain input() prompts, no TUI framework (UI is v2).
- Edit opens a Markdown draft in VS Code (`code --wait`); drafts live in drafts/
  inside the project so Claude Code can edit them without permission prompts.
- LLM-assisted edits ("shorten point 4"): use Claude Code on the open draft, in a
  separate Claude Code session from development. An in-tool [i]nstruct option is
  logged in FUTURE_FEATURES.
- Target: reviewing one entry takes under a minute (currently met).

## Working method
- One Claude Code session per milestone; CLAUDE.md is the cross-session memory.
- Model choice: Opus for the summarization prompt and schema changes; Sonnet for
  setup, fetch, review UI, save and docs.
- Commits include bug fixes with a "Fix:" line in the message.
- README acceptance test: clone into a new folder, follow only the README, run one link.

## Publishing
- Public repo, MIT license. USER_NAME in .env replaces the hard-coded name.
  Personal notes live in CLAUDE.local.md (gitignored). Branch: main.
- The KB repo stays private.
- Feature requests from others arrive as GitHub Issues and are logged in
  FUTURE_FEATURES; nothing is built during the usage phase.

## Open questions for the 2-week review
- Takeaways still feel long: too many takeaways, or each one too long?
- Does entry length actually bother agents in practice, given index-first retrieval?
- Which review edits repeat? (They drive the one-time prompt fix.)
- Is ai_score useful next to my_score, and how should they be weighted?
- Which FUTURE_FEATURES items are worth v2: semantic search/RAG, summary feedback loop,
  --relevance-check, [i]nstruct, UI, DB.
