<p align="center"><img src="assets/social-preview.png" alt="fable-mode-for-opus: a five-gate loop that makes Opus, Sonnet or Haiku verify before they answer." width="100%"></p>

# fable-mode-for-opus

**A Claude Code skill that makes Opus, Sonnet or Haiku work through a five-gate loop (scope, evidence, attack, verify, report) before they answer a hard question.**

fable-mode-for-opus is a free Claude Code skill (formerly `five-gates`). It copies how a top model like Fable works through hard problems, written as a checklist any model can follow. It stops Claude from answering out of stale memory, building on files that do not exist, or presenting the first plausible answer as verified.

## Install (Claude Code)

Copy the file into your skills directory. Claude Code loads it by its description, so you can also call it by name.

```bash
# all projects
mkdir -p ~/.claude/skills/fable-mode-for-opus
cp SKILL.md ~/.claude/skills/fable-mode-for-opus/SKILL.md

# one project only
mkdir -p .claude/skills/fable-mode-for-opus
cp SKILL.md .claude/skills/fable-mode-for-opus/SKILL.md
```

On Windows PowerShell: `New-Item -ItemType Directory -Force $HOME\.claude\skills\fable-mode-for-opus`, then copy `SKILL.md` into it. Restart Claude Code, then run `/fable-mode-for-opus` or describe the situation in the skill's description.

## The gates

Gate 0 sets the effort; gates 1 to 5 are the loop.

| Gate | What it forces |
|---|---|
| 0 Dial | Name the task tier (trivial, standard, hard) and obey its budget |
| 1 Scope | Restate the task, write done-when, ask at most one bundled question |
| 2 Evidence | Separate "I recall" from "I just verified"; check every file the prompt only implies |
| 3 Attack | Write the strongest case against your own answer before you ship it |
| 4 Verify | Check each concern against something observable, not by arguing it away |
| 5 Report | Confidence matches evidence; list what was not verified |

The failure it guards against is confident wrongness: answering from stale memory, building on a file that does not exist, presenting the first plausible answer as checked.

## Example

> "Add the missing index to the orders table." Without the skill, Claude may write the migration for a column it assumed. With it, Gate 2 greps the schema first and finds the column is called `order_ref`, not `order_id`; Gate 3 asks what an index on a 40M-row table does to a live deploy; Gate 5 reports "migration written and run against the local copy, not tested under load".

## Notes

The loop only adds checks, it never removes a rule from your own project instructions. On trivial requests it shrinks to one line. It started as notes on how a strong model works through hard problems, written down as a checklist any model can follow.

## Why Sun Tzu?

> "Now the general who wins a battle makes many calculations in his temple ere the battle is fought. The general who loses a battle makes but few calculations beforehand."
> Sun Tzu, *The Art of War*, ch. I, "Laying Plans" (Lionel Giles translation, 1910)

The calculations come before the fight. Gates 1 to 3 are those calculations; the rest is checking that they held.

## FAQ

**How do I make Opus work like Fable in Claude Code?**
Install this skill and run `/fable-mode-for-opus` on a hard task. Claude walks five gates in order and shows its work at each one.

**Does it work on models other than Opus?**
Yes. It is a plain-text checklist, so Sonnet, Haiku and non-Claude models can follow it too.

**How do I stop Claude from answering from stale memory?**
Gate 2 separates "I recall this" from "I just verified this" and checks every file the prompt only implies.

**Does it slow down easy tasks?**
No. Gate 0 sets the effort first, and a trivial request shrinks to one line.

**Where do I save money on tokens?**
Pair it with [claude-code-model-routing](https://github.com/ai-suntzu/claude-code-model-routing), which sends each subtask to the cheapest model that still does the job.

## Topics

`claude-code`, `claude-skills`, `ai-agents`, `agent-skills`, `prompt-engineering`, `agentic-workflows`, `verification`, `sun-tzu`

## More from AI Suntzu

- [open-firecrawl](https://github.com/ai-suntzu/open-firecrawl): a self-hosted web scraper and search server, built so agents stop burning API credits.
- [agentic-crew](https://github.com/ai-suntzu/agentic-crew): the LLM Council with hands, tools and work zones: plan, build and review as separate steps.
- [claude-code-model-routing](https://github.com/ai-suntzu/claude-code-model-routing): send each Claude Code subtask to the cheapest model that clears it.
- [debug-ai](https://github.com/ai-suntzu/debug-ai): find out why a Claude output missed your intent, then fix it and verify.
- [conserve](https://github.com/ai-suntzu/conserve): one command to put Claude Code on a token budget.

## License

MIT. See [LICENSE](LICENSE).
