# Claude Skills for Ops

Example [Claude Skills](https://docs.claude.com) I use as patterns for operations and executive-assistant work. Each skill is a folder with a `SKILL.md` file: a name, a description that tells Claude when to use it, and step-by-step instructions.

These are generic versions of workflows I've automated. They contain no client or company data.

## Skills

| Skill | What it does |
|---|---|
| [inbox-triage](inbox-triage/SKILL.md) | Processes a batch of emails with the 4 D's and drafts an end-of-day summary |
| [sop-writer](sop-writer/SKILL.md) | Turns a screen-recording transcript or rough notes into a clean SOP |
| [speech-analytics-keywords](speech-analytics-keywords/SKILL.md) | Builds keyword lists for QA scorecard line items from call transcripts |

## How to use

1. Download the skill folder you want.
2. Add it to Claude as a skill (or place it in your skills directory).
3. Ask Claude for the task in plain language. The description tells Claude when to load the skill.

## Why skills

A skill turns a process I'd otherwise explain every time into something Claude follows the same way every time. It's the same idea as an SOP, written for an AI.
