# Org Signal Scanner

A Claude skill that researches what's actually happening inside a target organization right now, so you can read the real timing behind a job posting or client opportunity before you apply or pitch.

A posting or a "let's talk" reply tells you almost nothing about why now. This skill has Claude dig into recent funding, leadership change, layoffs, launches, and press, then reads what that timing likely means and how it should shape the user's approach, all sourced and dated, with honest confidence levels throughout.

Output covers:

- **Recent developments** — dated, sourced findings from the last 6-12 months
- **Read on timing ("why now")** — reasoned, not just asserted
- **What this means for your approach** — practical, specific notes
- **Confidence notes** — anything speculative, labeled as such

Delivered inline in chat.

## How to use it

1. Download [SKILL.md](./SKILL.md) from this repo.
2. In Claude, go to **Customize > Skills**, click **+ Create skill > Upload a skill**, and upload the file (as a .skill/.zip package, or package it yourself — see [Anthropic's skill docs](https://support.claude.com/en/articles/12512198-creating-custom-skills)).
3. Name an organization and ask Claude what's going on there, or why they might be hiring/open to a pitch right now.

## Notes

- Requires web search / web fetch access in Claude.
- Pairs well with a job-posting-specific analysis (like a Role Strategy Analyzer skill) — this one covers the organization, that one covers the posting.
- No affiliation with or endorsement by Anthropic. Shared as-is; feel free to fork and adapt.
