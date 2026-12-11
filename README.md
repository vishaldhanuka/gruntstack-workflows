# GruntStack workflows

Free AI workflows for running ads. I use these on my own Google Ads accounts, and you can use them too.

Each workflow has the same three parts:

1. **Instructions** (`SKILL.md`): a written guide the AI follows, step by step.
2. **Scripts** (`scripts/`): Python that pulls data, does the math and builds the files, so the numbers come out right every time.
3. **Examples** (`examples/`, where there is one): a real run so you can see what you get before you start.

The AI makes the judgment calls. The scripts do anything that has to be exact.

## Workflows

| Workflow | What it does | Download |
|---|---|---|
| [Responsive search ad writer](workflows/rsa-ad-writer/) | Writes 15 headlines and 4 descriptions per ad group from your landing page, checks them, and builds a Google Ads Editor file. | [rsa-ad-writer.zip](https://github.com/vishaldhanuka/gruntstack-workflows/releases/latest/download/rsa-ad-writer.zip) |
| [YouTube comment miner](workflows/youtube-comment-miner/) | Pulls the comments from your or a competitor's YouTube videos, ranks what people ask for and object to, and turns it into ad angles, FAQs or video topics. | [youtube-comment-miner.zip](https://github.com/vishaldhanuka/gruntstack-workflows/releases/latest/download/youtube-comment-miner.zip) |
| [YouTube outlier finder](workflows/youtube-outlier-finder/) | Finds videos that beat their channel's usual views, names the pattern behind them, and writes titles or ad hooks from it. | [youtube-outlier-finder.zip](https://github.com/vishaldhanuka/gruntstack-workflows/releases/latest/download/youtube-outlier-finder.zip) |

Each zip holds one workflow folder. Upload it to Claude.ai as a skill (Customize → Skills → + → Create skill → Upload a skill) or unzip it into `.claude/skills/` for Claude Code. The zips are rebuilt from `main` on every change.

More are on the way: https://gruntstack.com/workflows/. Free browser tools: https://gruntstack.com/tools/

## Found a problem?

Open an issue. Tell me which workflow, what you ran and what happened. I read every one.

## Want one set up for you?

I set these up for other businesses, on their accounts and with their data: https://gruntstack.com/work-with-me/ or email vishal@gruntstack.com.

Built by [Vishal Vaibhav Dhanuka](https://vizoomer.com). MIT licensed.
