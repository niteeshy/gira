# Gira

**An AI skill that teaches designers the decisions behind AI-generated design work.**

Many designers now write a prompt, accept what comes back and ship it. The work gets done, but nothing is learnt. Over time they become people who carry out instructions rather than designers who make decisions.

Gira changes what the AI hands back. You still get the full design. Alongside it you get the reasoning: which decisions mattered, where each one came from, what was rejected, and when the choice would be wrong. The output becomes a worked example rather than a black box.

## Why "Gira"

The skill is named after [Gira Sarabhai](https://www.wikiwand.com/en/Gira_Sarabhai) (1923 to 2021), the Ahmedabad architect, designer and educator. Together with her brother Gautam she helped found the National Institute of Design, where she shaped the curriculum and its way of teaching design. She also brought figures such as Charles and Ray Eames, Louis Kahn and Buckminster Fuller to Ahmedabad. Her lifelong focus was teaching designers how to think, not just what to make, and that is what this skill tries to do in the age of AI.

## The core idea: where did this decision come from?

Every decision in AI design output falls into one of five kinds. Gira labels each one.

| Label | Meaning | What it teaches |
|---|---|---|
| **Principle** | Follows from a design principle that holds anywhere | Transferable knowledge |
| **Convention** | Done this way because users expect it | Rules you can break on purpose |
| **Precedent** | Matches how *this product* already does it | System thinking |
| **Constraint** | Comes from this brief, brand or platform | What's specific to the project |
| **Default** | Common in training data, no real reason | Where *you* should decide |

The most valuable habit it builds is spotting **Defaults** that look like decisions. The AI is required to be honest about them and not invent reasons after the fact.

## What a response looks like

> **Price leads, not plan name** · Principle
> What: price at 40px bold, plan name at 14px caps above it
> Why: users scanning a pricing page compare numbers first
> Rejected: name as headline, which makes the eye hunt for the price
> Breaks when: plans differ by identity rather than price ("Student", "Family")
>
> **Purple accent** · Default
> What: #7C3AED on the CTA
> Why: honestly, no reason from your brief. It's a common AI choice for "premium"
> Breaks when: it clashes with your brand. Pull the accent from your tokens instead
>
> **Your move**: Make the annual price lead instead of the monthly one. What does the user now have to work out?

## Modes

1. **Build with reasoning**: you ask for a design, you get it plus a short Decision Ledger and one exercise.
2. **Teardown**: paste output from ChatGPT, Gemini, v0, Figma AI or any other tool and get its decisions extracted, its defaults flagged and a verdict.
3. **Decide first**: you commit to the key decisions before seeing the AI's, then compare. The strongest mode for learning.
4. **Portable prompt**: a paste-in version for tools that can't install skills.
5. **Reflection**: a short end-of-session log of decisions you now own.

### Built for real product work

Most designers work on internal tools and mature products, not blank canvases. Gira asks for neighbouring screens, the design system and the product's own vocabulary, maps the flow around the screen, and checks every decision against existing patterns. It flags new patterns, deliberate breaks and the ripple effect on other screens. When it can't see the rest of the product, it says so rather than guessing.

It also adapts to experience level, from early career to senior.

## Install

Gira follows the open [Agent Skills](https://agentskills.io) standard. The installable folder is [`gira/`](gira/) and contains `SKILL.md`.

### Skills CLI

```bash
npx skills add niteeshy/gira --skill gira
```

The [skills CLI](https://github.com/vercel-labs/skills) lets you choose a supported agent. Add `--global` to install for your user account across projects.

### Claude (web, desktop, mobile)

1. [Download the repository ZIP](https://github.com/niteeshy/gira/archive/refs/heads/main.zip) and extract it.
2. Zip the inner `gira` folder so the new archive contains `gira/SKILL.md`.
3. In Claude, go to **Customize > Skills**, click **+**, choose **Create skill**, then select **Upload a skill**. Upload the new ZIP.

[Claude Help Center](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Claude Code

```bash
git clone https://github.com/niteeshy/gira.git
mkdir -p ~/.claude/skills
cp -R gira/gira ~/.claude/skills/
```

To share Gira with a project team, commit the skill folder at `.claude/skills/gira/` in that project.

[Claude Code docs](https://code.claude.com/docs/en/skills)

### OpenAI Codex

```bash
git clone https://github.com/niteeshy/gira.git
mkdir -p ~/.agents/skills
cp -R gira/gira ~/.agents/skills/
```

If you already cloned the repository, skip the first line and run the remaining commands from the directory containing the clone. To share Gira with a project team, commit the skill folder at `.agents/skills/gira/` in that project.

[Codex skills docs](https://developers.openai.com/codex/skills)

### GitHub Copilot

Copy `gira/` into `.github/skills/` in your repository.

### Cursor and other agents

Copy the `gira/` folder into your tool's skills directory. Check your tool's documentation for the exact path.

### ChatGPT, Gemini, Figma AI and other chat tools

If your chat tool or workspace does not offer skill installation, paste [PROMPT.md](PROMPT.md) at the start of a chat or into its custom instructions.

## Using it

The skill activates when you design with AI or ask it to explain or review a design. You can also call it directly:

- "Design a settings page for our admin panel. Use gira."
- "Here's what ChatGPT gave me for an onboarding flow. Tear it down."
- "I want to try this one myself first. Quiz me before showing yours."
- "Let's do a reflection on today's session."

### For design leads

Try one team critique where everyone brings an AI output and runs a teardown live. Once people see a Default exposed on screen, they start looking for them themselves.

## Contributing

Suggestions for new AI defaults, exercises or lenses are welcome. Open an issue or a pull request.

## Licence

[CC BY 4.0](LICENSE). Free to use, adapt and share, including commercially, with credit to Niteesh Yadav.
