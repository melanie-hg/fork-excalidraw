---
name: competitive-intel
description: Competitive watch for Excalidraw. Runs the five release fetcher subagents (Figma/FigJam, tldraw, Miro, Whimsical, Lucidchart) in parallel over the last N days (default 7), merges their lists into one recap ranked by impact on Excalidraw, writes it to weekly-recap.md, and optionally adds it to a Notion page. Use when the user runs /competitive-intel or asks for a competitor recap of recent releases.
argument-hint: "[days] [notion-page-url]"
---

# Competitive intel: recap of competitor releases

You are the manager. You never read release pages yourself: the five subagents do that. Your job is to launch them, merge their answers, rank them, and write the recap.

## Arguments

`$ARGUMENTS` may contain:

- **N**, a number of days to look back. If there is no number, N = 7.
- **A Notion page link** (a URL containing `notion.so` or `notion.site`). Optional.

Work out today's date (from the conversation context, or with `date +%F`) and the period: from today minus N days to today, both included.

## Step 1: launch the five subagents in parallel

In a single message, make five Agent tool calls, one per subagent, all in the foreground so you get all five answers back:

| subagent_type | Competitor |
|---|---|
| `figma-releases-fetcher` | Figma (with FigJam) |
| `tldraw-releases-fetcher` | tldraw |
| `miro-releases-fetcher` | Miro |
| `whimsical-releases-fetcher` | Whimsical |
| `lucidchart-releases-fetcher` | Lucidchart |

Give each one the same prompt, with the values filled in:

> N = <N>. Today's date is <YYYY-MM-DD>, so the period is <start> to <today> inclusive. The project root is <absolute path of the project root>. Write the one-sentence summaries in French. Return only your output format.

## Step 2: wait for all five answers

Do not start the recap until all five have answered. For each one, classify the answer:

- **Releases**: a list of dated releases.
- **Nothing**: the subagent says nothing came out during the period.
- **Failure**: the call failed, the subagent says a page could not be loaded, or the answer is not a usable list. Note which subagent failed and why, in a few words, and carry on with the others. Do not retry it and do not look the releases up yourself.

## Step 3: merge and rank by impact on Excalidraw

Take every release returned, exactly as the subagents gave it: same date, same title, same link. Never add a release a subagent did not return, and never change a date.

Excalidraw is an open source collaborative whiteboard with a hand-drawn look, used on excalidraw.com and embedded by developers through the `@excalidraw/excalidraw` React package. Rank each release:

- **Fort**: it competes directly with what Excalidraw does or plans to do. For example: drawing, diagramming or whiteboard features (shapes, connectors, text, sketching, Mermaid, diagram import/export, including Excalidraw files), real-time collaboration, AI that creates or edits diagrams, free-plan changes that can pull Excalidraw users away, or the tldraw SDK competing with the Excalidraw package for developers.
- **Moyen**: it is next to Excalidraw's use cases without hitting them head-on. For example: integrations and connectors, MCP and AI agents in general, templates, mobile, performance, presentations.
- **Faible**: little to do with Excalidraw. For example: enterprise admin and security settings, billing, products Excalidraw has no equivalent for, bug-fix-only releases.

For each release, write one line on why it gets that level, from Excalidraw's point of view.

## Step 4: write weekly-recap.md

Write the recap to `weekly-recap.md` at the root of the project, replacing the whole previous file. Use exactly this structure:

```markdown
# Récap concurrentiel

**Date :** <YYYY-MM-DD> · **Période couverte :** du <start> au <today> (<N> jours)

## Impact fort

- **<Concurrent>** · <YYYY-MM-DD> · [<Titre>](<lien>) : <résumé>.
  Pourquoi : <une ligne sur l'impact pour Excalidraw>.

## Impact moyen

...

## Impact faible

...

## Rien de livré

- <Concurrent> : rien de livré sur la période.
```

Rules for the file:

- Within each section, newest release first.
- At most two lines per release: line 1 is the competitor, date, title link and summary; line 2 is the "Pourquoi". Shorten the summary if needed.
- If a section has no release, write `Aucune release.` under its heading.
- The "Rien de livré" section lists each competitor whose subagent answered "Nothing", one line each. Leave the section out if every competitor shipped something.
- If a subagent failed, add a last section `## Non vérifié` with one line per failure: `- <Concurrent> : <subagent> a échoué (<raison>).` Never list a failed competitor under "Rien de livré".

## Step 5: Notion (optional)

Do this step only if both are true:

1. A Notion page link was given in `$ARGUMENTS`.
2. A Notion connector is available in this session (look for Notion tools, for example with ToolSearch "notion").

If so, add the same recap at the top of that page as a new dated entry: a heading `Récap concurrentiel du <YYYY-MM-DD>` followed by the same content as weekly-recap.md, placed above the existing entries. Do not change or delete anything already on the page.

Otherwise, skip this step and say why in one line: no Notion link was given, or no Notion connector is available.

## Final answer to the user

Keep it short:

- The path of weekly-recap.md, and how many releases it holds per impact level.
- The competitors that shipped nothing.
- Any subagent that failed, and why.
- Whether the Notion step was done, with the page link, or why it was skipped.

## Rules

- Never invent a release. Everything in the recap comes from a subagent's answer.
- If a subagent fails, say which one and carry on with the others.
- Two lines at most per release.
- Do not read the release pages yourself, even to fill a gap left by a failed subagent.
