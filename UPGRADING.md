# Upgrading an existing vault

A release that changes how vault files are written has a section here: a task
for an agent, run once from a session opened in the vault. Releases not listed
need nothing beyond updating the plugin.

## 0.5.0: the log holds raw material only

hq 0.5.0 drops decision entries. `log/` holds raw material, verbatim; a decision
lives in the working file, its reason in the commit message (`using-hq` → *`log/`
is raw material, not state*; `working-log`). Run once from a session opened in the
vault: *"Run the hq 0.5.0 upgrade from `UPGRADING.md` in the hq repo."* It asks the
operator nothing; the operator reviews the branch before merging it. On a vault
that has not had 0.4.0, run 0.4.0 first.

### What changes

Decided by content, not by type:

Raw material is a whole thing someone handed over: a transcript, meeting notes
someone wrote, an email thread, a chat export, a document, a sibling source file.
Quotes an agent picked into an entry are not raw material, the operator's own
words included.

1. **An entry with no raw material is deleted**, whatever its type. Git keeps it.
2. **An entry with raw material keeps only the material**, whatever its type,
   whole and unchanged; the summary, quotes, takeaways, action items and other
   agent prose around it go. The material lands under `## Raw Transcript` (a
   conversation) or `## Raw Content` (anything else).
3. **Types.** `type: meeting` for a conversation, `type: source` for anything
   else.
4. **The index.** `log/index.md` has two sections, *Meetings* and *Sources*, one
   line per remaining entry: date, who or what, what the material is.
5. **Links.** Anywhere in the vault, a link to a deleted entry becomes plain text.
6. **The vault's own instructions.** Any file that tells an agent to write into
   `log/` (`CLAUDE.md`, `.claude/` prompts, runbooks, channel files, initiatives)
   is rewritten: a step that writes a decision, review or observation entry puts
   the reason in the commit message instead; a step that files raw material stays,
   without any summary or action items on top.
7. **Descriptions of the log.** Any line in a working file that describes `log/`
   as decisions, reviews or observations (the README map, an index preamble,
   `CLAUDE.md`, a config comment or enum example) is rewritten to raw material. A
   plain-text mention of a deleted entry is removed.

Nothing else changes: outside `log/`, only the dead links, the instructions and
the descriptions above.

### Steps

1. **Branch.** Work in a git worktree on its own branch.
2. **Apply.** Agents on disjoint sets of entries, each in its own worktree off the
   branch, merged back into it. Each agent adds no prose. After the merge, one
   agent rebuilds `log/index.md`, fixes the dead links and rewrites the
   instructions and descriptions.
3. **Verify.** One agent with a fresh context gets this section, the branch diff,
   and read access to the checkout and its git history. It reports with file and
   line: raw material removed or altered, agent prose left in an entry, an edit
   outside `log/` beyond links and instructions, a broken link, an instruction
   that still writes a decision entry or prose into `log/`. The violations are
   fixed on the branch. One round.
4. **Hand back.** One message: entries deleted, entries kept, instructions
   changed. The commit message records the upgrade. The operator reviews the
   branch and merges.

## 0.4.0: current state only

hq 0.4.0 replaces "current state with rationale" with **current state only**
(`using-hq` → *Editing*; `docs/vault-design.md` → *Current state only*). A vault
written under the old rule carries reasons, history and agent prose in its working
files. This task cleans a vault once, by the rules below, without asking the
operator anything; the operator reviews the branch before merging it. New writes
follow the rule on their own.

Run it once from a session opened in the vault: *"Run the hq 0.4.0 upgrade from
`UPGRADING.md` in the hq repo."*

### Scope

Working files, as `using-hq` → *Editing* defines them, with what it keeps inside
them. Everything outside working files stays as it is; only dead links in it are
fixed (Steps → *Links*).

### What leaves a working file

1. **History.** Earlier versions, "was X, now Y", "supersedes", abandoned
   directions, "as of" / "since" date stamps, "Update" / "Changelog" sections.
2. **Reasons.** "because…", "chosen over X because…", who decided and when,
   "(operator, YYYY-MM-DD)", "accepted by…", process notes on how a file was put
   together.
3. **Agent prose about people.** Portraits (who someone is, how they work, their
   patterns, what holds them back), agent summaries of a person's test results,
   and paraphrases presented as someone's words.
4. **Agent summaries beside their source.** An agent's summary of a transcript,
   lecture or report that sits next to that source in the vault. Knowledge that
   thinks with a source (a strategy note built on a library item) stays.
5. **Dead files.** Run reports nothing indexes or uses, triaged inbox items, empty
   plans that are not initiatives.
6. **Done to-dos** that `working-initiatives` prunes: stale checked items and
   finished lists.

### What stays

- Current facts, rules, operational pointers, live to-dos.
- People's own words, verbatim, and the artifacts they approved.
- An assessment that is the subject of a file, its reasoning included (a CRM
  grade rationale, a competitor's threat).
- Source documents someone else wrote, and raw instrument results.

Raw material that no current work uses moves to `log/` as a dated entry (per
`working-log`) instead of being deleted.

### How the migration settles a case

- **Cut strictly.** Under a topic, only the facts, the rule and verbatim quotes
  remain; an agent's paraphrase goes.
- **A quote used as a reason** goes with the reason.
- **An instruction keeps what it tells an agent to do.** From a rule, only its
  reason, attribution and the dates of the rule itself go; a step that tells an
  agent to write a date or a name stays, and so do the dates and names such a
  step already wrote.
- **A quote that differs from its source** is restored to the source wording when
  the source is written or approved text; when the source is a transcript with
  recognition errors, or is not in the vault, the quotation marks go.
- **Two places that contradict each other:** the newer text by git history wins
  (`git log -S`, `git blame`). This settles two statements of the same fact;
  when the two sides describe different concepts, or git cannot tell, both stay
  and the pair goes on the hand-back list.
- **Statuses, facts and business calls** are not the migration's: it changes no
  status, archives nothing, and updates no fact.

### Steps

1. **Branch.** Work in a git worktree on its own branch; the operator may be
   working on the main checkout at the same time.
2. **Audit, read-only.** Agents in parallel, one per group of modules, the largest
   files alone. Each returns, per file: KEEP, TRIM (the exact phrases to cut and
   the replacement wording where a sentence must be rewritten to stay
   grammatical), DELETE, or MOVE TO LOG, plus facts duplicated across files and
   the one place each should stay.
3. **Apply.** Agents on disjoint file sets, each in its own worktree off the
   migration branch (per `using-hq` → *Flow*), merged back into it. Each agent
   adds no prose, rewrites a sentence only to keep it grammatical and in the
   fewest words, and updates no fact.
4. **Links.** No wikilink in a working file points to a deleted file, and index
   rows for deleted files are removed. Outside working files (as `using-hq`
   defines them) a link to a deleted file becomes plain text. No working file links into `log/` except the README
   map's link to `log/index`. Module indexes and the README *What's
   Active* list match what remains.
5. **Verify.** One agent with a fresh context gets this task's text, the branch
   diff, the draft hand-back, and read access to the migration checkout and its
   git history; no audit notes, no reasoning from the agents that made the
   changes. It checks the branch against this whole task (*What leaves*, *What
   stays*, *How the migration settles a case*, the steps) and reports each
   violation with file and line:
   - something removed that nothing in this task removes (a fact, a rule, a
     verbatim quote, a live to-do);
   - something kept that is on that list;
   - prose an agent added;
   - a change outside working files other than a dead-link fix;
   - a contradiction settled between different concepts rather than two
     statements of the same fact;
   - a quote restored from a transcript with recognition errors;
   - a broken link, or a working file linking into `log/`;
   - a hand-back with anything beyond its three parts.

   The violations are fixed on the branch. One round.
6. **Record.** The commit message records what the migration did. The operator
   merges it.
7. **Hand back.** One message with exactly three parts: what changed, how each
   case was settled by the rules above, and the contradictions git could not
   settle. The operator reviews the branch and merges.
