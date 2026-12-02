# india-d2c-creative

Writes ad scripts and prompts for Indian D2C brands: festivals, trust signals, rupee prices, scripts that sound spoken.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/india-d2c-creative ~/.claude/skills/india-d2c-creative
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The skill is instructions and reference tables only.

- The brand's live product page (price, MRP, offer, sizes in stock, COD, returns, delivery dates), opened on the day you write.
- Optional: an image or video generation tool if you want the prompt templates, plus the real product photo to attach as a reference.

## First run

In Claude Code, say:

"Write a 20-second Hinglish Reels script for a Diwali kurta set. Here is the product page: [link]."

You should get a fact list taken from the page, one occasion and one buyer, the spoken script as a paragraph with its word count, a shot table with on-screen text, and the pre-send checklist. Every price and date in the script should match the fact list.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

- `references/`: longer reference material the skill reads when needed.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
