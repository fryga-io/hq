---
name: working-log
description: "Use when filing raw material into an hq vault's log/ — a meeting transcript, a recording's text, meeting notes someone wrote, a pasted email thread, chat export or document, or raw material moved out of a working file; or when a task needs what someone actually said or wrote. Use whenever you touch log/."
---

# Working the log

The **log** holds raw material, verbatim, one file per item at
`log/YYYY-MM-DD-<slug>.md`: what someone actually said or wrote. It holds no
decisions and no agent prose, and it never says what is true now (**per using-hq**
→ *`log/` is raw material, not state*). Frontmatter: **see the spec** → *Log Entry*.

## What goes in

- **`meeting`** — a transcript or recording text of a conversation, or meeting
  notes someone wrote.
- **`source`** — any other raw material: an email thread, a chat export, a
  document someone handed over, raw material moved out of a working file.

The body is the material itself, verbatim and whole. Nothing is summarized,
condensed, or cleaned up, and nothing of the agent's is added: no summary, no
"key takeaways", no action items, no reading of what it means. Quotes an agent
picks out of a conversation are not raw material; the whole conversation is.

## File it first

Raw material handed over goes into `log/` before you answer anything about it,
even when the ask is only "pull out the action items" and even when facts are
missing. Then do the ask: action items become to-dos in their initiative, a new
fact goes into the working file that holds it. Answering in chat and offering to
file it later is the failure: the prose survives, the material does not.

## An entry is immutable

An entry is what was said or written that day; it is never edited. A dead link
in it may become plain text.

## Decisions do not go here

A decision is written into the working file agents act from (**per using-hq** →
*End of work*). Its reason goes into the commit message. Why something is so is
answered from `git log` on that file, and from the raw material in `log/` when the
reason was said in a meeting.

## Indexing

A new entry gets a line in `log/index.md` under *Meetings* or *Sources*, newest
first: date, who or what, one plain line on what the material is.

`log/weekly/` is **output-only and not indexed** — `/weekly` writes rollups there
(**see the spec** → `log/weekly/`).

## Common mistakes

- **Writing a decision entry** — the decision goes into the working file, the
  reason into the commit message.
- **Summarizing instead of filing** — the material goes in verbatim and whole.
- **Adding a summary or action items on top of the material** — action items go
  to the initiative; a summary next to its source is not kept.
- **Linking from a working file into the log** — nothing links in.
- **Editing an old entry** — entries are immutable.

## Related

- **`using-hq`** — *`log/` is raw material, not state*, index hygiene, editing scope.
- **`docs/vault-design.md`** → *Log Entry*, `log/weekly/`.
