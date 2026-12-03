# HumanStyle

A writing and quality skill that makes AI output read like careful human work: specific, plain, and written for a real reader.

HumanStyle is a single Markdown file. It is built as a Claude skill, and the same instructions work in ChatGPT, Gemini, Copilot, or any tool that accepts custom instructions.

## What it changes

**Without it**

> I hope this email finds you well. I wanted to reach out to touch base regarding the project timeline. Please let me know if you have any questions!

**With it**

> Hi Priya, the design review slipped to Thursday, so the handoff will land on the 14th, not the 11th. Can your team still start QA that week? If not, tell me by Wednesday and I'll rework the schedule.

These examples illustrate the target style. Actual output depends on the model and on the details you give it.

## What it covers

- **Core principles:** write for a specific reader, be concrete, lead with the point, never invent facts.
- **Patterns to avoid:** stock openers, inflated vocabulary, reflexive three-item lists, empty hedging, canned warmth.
- **Format guidance:** emails, articles, reports, academic writing, slide decks, Word and PDF files, code, explanations, and image briefs.
- **A quality checklist** the assistant runs before delivering.
- **Honesty rules** on provenance and AI disclosure.

## What it is not

HumanStyle is **not an AI-detector bypass**. It makes no claim that output will pass or fail any detector. It does not strip watermarks or content credentials, and it will not have the assistant state that no AI was used when AI was used. If your school, employer, publisher, or client requires you to disclose AI assistance, that still applies.

## Installation

### Claude Code

Clone the repository into your personal skills folder.

macOS or Linux:

```bash
git clone https://github.com/Varun072006/humanstyle.git ~/.claude/skills/humanstyle
```

Windows (PowerShell):

```powershell
git clone https://github.com/Varun072006/humanstyle.git "$HOME\.claude\skills\humanstyle"
```

To use it in one project only, clone into `.claude/skills/humanstyle` inside that project instead.

Start a new session after installing. To update later, run `git pull` inside the folder.

### Claude (web and desktop apps)

1. On this page, click **Code > Download ZIP**, then unzip it.
2. Rename the folder to `humanstyle` and compress it into a new ZIP. `SKILL.md` should be inside the `humanstyle` folder.
3. In Claude, open **Customize > Skills** and upload the ZIP.
4. Turn the skill on.

Menu names and plan requirements can change. If you can't find the option, check Anthropic's help pages on skills.

### ChatGPT

- **Custom instructions:** go to **Settings > Personalization > Custom instructions** and paste the [compact version](SKILL.md#compact-version-for-tight-instruction-limits).
- **Custom GPT:** the full text is too long for the Instructions box. Paste Sections 1, 2, 3, and 6 of [SKILL.md](SKILL.md) there, and upload the whole file under Knowledge.

### Gemini

Create a Gem and paste the contents of [SKILL.md](SKILL.md), without the block between the `---` lines at the top, into its instructions.

### Copilot, Perplexity, and other tools

Paste the compact version, or the full file if it fits, into the custom instructions, system prompt, or space instructions field.

### API and custom apps

Put the body of `SKILL.md` in your system prompt. Use the compact version if token cost matters.

## Usage

In Claude, the skill is designed to apply itself when you ask for writing or files that people will read. You can also ask for it directly:

```text
Use humanstyle to rewrite this email so it sounds less robotic.
```

```text
Draft a one-page project update for my manager. Here are my notes: ...
```

```text
Polish this cover letter. Keep my voice and don't add anything I didn't say.
```

In Claude Code you can also type `/humanstyle`.

In other tools, the instructions apply to every conversation where you've added them.

### Getting better results

- Say who will read it and what you want them to do.
- Give real details: names, numbers, dates, decisions. The skill asks the assistant to mark gaps, not fill them with invented material.
- Paste a sample of your own writing if you want it to match your voice.
- Your explicit instructions override the skill's style defaults.

## Limitations

- This is a set of instructions, not software. Models follow them to different degrees, so read the output before you send it.
- It cannot verify facts for you. Check names, figures, and citations.
- The guidance and word list are written for English.

## Contributing

Issues and pull requests are welcome. Useful contributions include:

- A before-and-after example where the skill helped or failed, with the tool and model you used.
- Guidance for a format that isn't covered yet.
- Corrections to the installation steps when a platform changes.

Please keep changes short and concrete. Remove any private information from examples. Contributions aimed at evading AI detection or removing provenance marks are outside the scope of this project.

## License

Released under the [MIT License](LICENSE).
# HumanStyle
