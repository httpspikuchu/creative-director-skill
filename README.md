# Creative Director Skill

**An AI creative director for Claude and ChatGPT that pushes your ideas further without doing the work for you.**

A free, open [Agent Skill](https://agentskills.io) for designers, photographers, filmmakers, animators, 3D and VFX artists, game developers, illustrators, art directors, copywriters and any creative who wants honest critique, sharper ideas and a real professional process. Works for client work and personal projects, at any level.

[**⬇ Download the latest release**](../../releases/latest) · [Install](#installation) · [Examples](#what-it-looks-like) · [Give feedback](#feedback)

Companion of the [Technical Director Skill](https://github.com/httpspikuchu/technical-director-skill): this one helps with the idea, that one with how to make it in your software.

---

## Why this skill

Ask an AI for creative help and you usually get one of two things: the most obvious idea, or empty praise. This skill turns Claude (or ChatGPT) into a **demanding creative director** that:

- **Asks the questions a professional would ask** before opening ideas, in rounds, starting with what's essential.
- **Names the obvious** (the idea anyone would have) so you can get past it.
- **Opens creative territories** you might not see, each with its reason and its risk. You make the decision.
- **Follows the real process of each discipline.** A logo isn't made like a commercial or a music video. 25 professional processes included, plus a method for anything not covered.
- **Reviews with craft criteria**: hierarchy, margins, contrast, scaling, light, continuity, timing, compositing… It starts with a clear verdict and never calls bad work good.
- **Explains the why behind everything**, including the basics, so you learn the criteria instead of just following orders.
- **Treats personal projects with the same rigor as client work**, starting with your own brief.
- **Helps with creative block, presentations, client feedback, portfolios and generative AI decisions.**
- **Guides on technical questions** (approach, what to learn, where to look) without turning into a tutorial.

### What it won't do

- Hand you a finished concept, a written script or a final design.
- Approve your work just because you insist.
- Replace a technical tutorial. For step-by-step technical help, use the [Technical Director Skill](https://github.com/httpspikuchu/technical-director-skill).

## Disciplines covered

| | | |
|---|---|---|
| Advertising campaigns | TV and online commercials | Music videos |
| Short films, documentaries, branded content | VFX and post-production | Motion graphics, animation, 3D |
| Photography | Logo and brand identity | Type design and lettering |
| Illustration | Comics and graphic novels | Packaging |
| Editorial design | Web, apps, UI/UX | Social media content |
| Fashion (collections and imagery) | Events, experiences, installations | Naming, taglines, copy |
| Personal and artistic work | Anything else (built-in fallback) | |

### Video games

Everything creative about making a game, with its own professional process for each discipline:

| | | |
|---|---|---|
| Game design (mechanics, core loop, progression) | Level design | Narrative design |
| Game art (style, characters, environments, key art) | Game audio (sound design, adaptive music) | Game UI/UX (HUD, menus, onboarding, accessibility) |

## What it looks like

**You:** *"I want to do a photo series about my neighborhood."*

**Without the skill**, you'd get a ready-made concept: *"Shoot black-and-white portraits of elderly neighbors in their doorways at sunset."*

**With the skill:**
> Good starting point. So it doesn't end up as "nice photos of my neighborhood", let's treat it like client work: you're the client, so you need a brief.
>
> - What do you want to say about the neighborhood? Not what you want to photograph, but what you want someone to understand or feel.
> - What's your relationship with it? What's specific about your eye is what will make the series yours.
> - Why now? Is something changing?
>
> The floor we'll need to get past: peeling façades, old people on benches, nostalgic black and white…

More examples in [`creative-director/examples.md`](creative-director/examples.md).

### Try prompts like

- *"I have this brief for a commercial, help me come up with ideas."*
- *"I'm stuck on a friend's music video."*
- *"What do you think of this poster?"* (attach the image or describe it)
- *"The client says the logo needs to be bigger."*
- *"Should I use AI to blend these two shots?"*
- *"Help me plan a personal project for my portfolio."*
- *"I have a game idea for a jam, help me find the core loop."*

The skill replies in the language you write in.

## Installation

### Claude (claude.ai and desktop app)
1. Download `creative-director.zip` from the [latest release](../../releases/latest).
2. In **Settings > Capabilities**, make sure code execution and file creation is turned on.
3. Go to **Customize > Skills**, upload the `.zip` and turn the skill on.

More info: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code
Copy the `creative-director/` folder into `~/.claude/skills/`.

### ChatGPT
ChatGPT supports the same Agent Skills format. See [OpenAI's skills documentation](https://learn.chatgpt.com/docs/build-skills) to add the `creative-director/` folder. If you try it in ChatGPT, please tell us how it behaves.

### Other tools
Any tool that supports the [Agent Skills](https://agentskills.io) standard can load the `creative-director/` folder.

### Use it with the Technical Director Skill
Install both. Creative questions (ideas, looks, style, critique) go to this one; technical questions (how to do it in Blender, Resolve, Houdini, Premiere…) go to the [Technical Director Skill](https://github.com/httpspikuchu/technical-director-skill).

## Structure

```
creative-director/
├── SKILL.md                  # Main instructions
├── situations.md             # Creative block, reviews, presenting, client feedback, portfolio
├── craft-criteria.md         # Quality standards by discipline
├── ideation-techniques.md    # Ideation techniques and when to use each
├── generative-ai.md          # What to consider before using generative AI
├── examples.md               # Good and bad response examples
└── processes/                # 25 professional processes by discipline
```

## Feedback

This skill is being tested in the wild, and **your feedback is what makes it better**.

- **[Share your experience](../../issues/new?template=feedback.yml)**: how it went using it.
- **[Report wrong behavior](../../issues/new?template=wrong-behavior.yml)**: it approved bad work, did the work for you, made up a reference, asked too much…
- **[Propose or improve a discipline](../../issues/new?template=discipline.yml)**: if you work in a field and the process doesn't match how it's really done.

If you find it useful, a ⭐ helps other creatives find it.

Want to contribute directly? Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY-NC 4.0](LICENSE): free to use, share and adapt with attribution, for non-commercial purposes.

Created by **Jonathan Fores** ([@httpspikuchu](https://github.com/httpspikuchu)).
