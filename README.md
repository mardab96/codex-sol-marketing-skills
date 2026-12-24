# 7 Marketing Skills for Codex

Full guide: [7 Marketing Skills for GPT-5.6 Sol](https://adlume.co/blog/marketing-skills-gpt-56-sol/) on the AdLume blog.

This pack uses the open Agent Skills standard that Codex supports. It contains seven focused marketing skills and one orchestrator.

Seven skills cover the work that eats a marketing week: content, tracking, attribution, reporting, ad waste, campaign briefs and budget. An eighth skill routes a broad request to the relevant skills and merges the results into one ranked readout.

Each skill is a self-contained `SKILL.md` following the Agent Skills standard, so it also runs in any other compatible tool. Every skill is data-first and human-in-the-loop: it reads what you give it, tells you when data is missing, stops at an approval-ready recommendation, and never touches your accounts.

## What is inside

| # | Skill | Folder | What it does |
|---|---|---|---|
| 1 | One Idea Into A Week Of Content | `idea-to-content-week` | Turns one angle into a full week of channel-mapped content drafts. |
| 2 | Tracking Signal Health Check | `tracking-signal-health-check` | Flags broken, duplicate or missing tracking before you trust a report. |
| 3 | Which Channels Actually Drive Revenue | `channel-revenue-reality-check` | Reads your spend and revenue table and surfaces the attribution traps. |
| 4 | Monthly Marketing Report Builder | `monthly-marketing-report-builder` | Turns the month's numbers into a board-ready report with a verdict. |
| 5 | Ad Budget Leak Finder | `ad-budget-leak-finder` | Finds the spend that returns nothing in a campaign or search-term export. |
| 6 | Goal Into A Campaign Brief | `goal-to-campaign-brief` | Turns a goal and constraints into an execution-ready campaign brief. |
| 7 | Where To Move Next Quarter's Budget | `budget-reallocation-planner` | Builds defensible reallocation scenarios with every assumption stated. |
| + | Parallel Marketing Sweep | `parallel-marketing-sweep` | Routes relevant work to parallel subagents when the Codex client runs a requested subagent workflow, then merges one ranked readout. |

## Install for Codex

Skills live in `~/.agents/skills` for personal use, or in `.agents/skills` at the root of a repo for project use.

```bash
git clone https://github.com/mardab96/codex-sol-marketing-skills.git
mkdir -p ~/.agents/skills
cd codex-sol-marketing-skills
cp -r ad-budget-leak-finder budget-reallocation-planner channel-revenue-reality-check \
  goal-to-campaign-brief idea-to-content-week monthly-marketing-report-builder \
  parallel-marketing-sweep tracking-signal-health-check references ~/.agents/skills/
# Installs 9 folders: the 7 skills, the parallel-marketing-sweep orchestrator,
# and the shared references/ folder the skills read.
```

Open Codex and name the skill you want with a `$`, for example `$ad-budget-leak-finder`, then describe the job. Since Codex CLI 0.176.0 the starting list shows skill names but not descriptions ([OpenAI docs](https://learn.chatgpt.com/docs/build-skills)), so a plain request can miss the right skill. `AGENTS.md` in this repo carries the durable guidance for how the pack behaves.

For a full pass, type `$parallel-marketing-sweep`. It requests one independent subagent per matched skill, then returns one reconciled readout. Codex runs that workflow only when the client and account support subagents. Parallel work can reduce elapsed time for independent tasks and uses more tokens; it does not guarantee a fixed duration.

## Also works elsewhere

These are plain `SKILL.md` files on the Agent Skills standard. They run in any tool that reads that standard; paste a `SKILL.md` into context if your environment does not auto-discover skills. A skill that cites a file under `references/` or `scripts/` works best installed as a folder, so those files resolve; if you paste only the `SKILL.md`, paste the cited file too.

## How to use

Describe the job and hand over the input.

> "Here is last month by channel: spend, conversions, revenue. Meta and Google both claim the sale. Where is the money really coming from?"

Which Channels Actually Drive Revenue blends the numbers, flags the double-count, and recommends the safest reallocation with a confidence level.

> "Here is our GTM export, the channel table, and the raw numbers for the board report. Give me the full picture before Monday."

When the available Codex client runs the requested subagent workflow, Parallel Marketing Sweep routes each input to its skill, merges the returned evidence and notes which skills it could not run for missing data.

## What these skills will not do

- They do not access your ad accounts, analytics or CRM. You paste the export; they read it.
- They do not change anything live. They diagnose and recommend; you decide and act.
- They do not invent numbers. Any threshold inside a skill is a starting heuristic, not a rule the platform published, and every skill says so.

If a skill sounds confident while your data is missing, that is a bug. The skills are built to say what they do not know.

## License

MIT. Use them, fork them, adapt them to your stack.
