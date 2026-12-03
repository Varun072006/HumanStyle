<div align="center">

# HumanStyle

**Help your AI assistant write clearly, like a careful person would.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Format: Markdown](https://img.shields.io/badge/Format-Markdown-lightgrey.svg)
![Works with: Claude, ChatGPT, Gemini and more](https://img.shields.io/badge/Works%20with-Claude%20%7C%20ChatGPT%20%7C%20Gemini%20%7C%20more-green.svg)

[Quick start](#quick-start) · [Examples](#see-the-difference) · [Installation](#installation) · [How to use it](#how-to-use-it) · [FAQ](#faq)

</div>

---

## What is HumanStyle?

AI assistants often write text that is long, vague, and full of the same phrases. HumanStyle is a set of writing instructions that asks them to do better: get to the point, use real details, and write for the person who will read it.

It is one text file, [SKILL.md](SKILL.md). You add it to your AI tool once. There is nothing to program.

> **New to "skills"?** A skill is a file of instructions that an AI assistant follows when doing a task. Claude supports skills directly. In other tools, you copy the text into the settings.

## See the difference

| Instead of this | HumanStyle aims for this |
| --- | --- |
| "In today's fast-paced digital landscape, it is crucial for businesses to leverage innovative solutions to streamline their operations." | "Our invoicing took three people two days every month. After switching to automated matching, it takes one person about three hours." |
| "I hope this email finds you well. I wanted to reach out to touch base regarding the project timeline." | "Hi Priya, the design review slipped to Thursday, so the handoff will land on the 14th, not the 11th." |
| Slide title: "Market Overview" | Slide title: "Three competitors hold 70% of the market; the mid-tier is open" |

These are illustrations with made-up details. Your results depend on the AI model you use and the information you give it.

## What you get

| Feature | What it means for you |
| --- | --- |
| **Reader-first writing** | The text fits who will read it and what they need to do. |
| **No filler** | Fewer stock openings, buzzwords, and repeated summaries. |
| **No made-up facts** | The assistant is told to mark missing information instead of inventing it. |
| **Your voice** | Share a sample of your writing and ask it to match the style. |
| **Format guidance** | Emails, articles, reports, academic writing, slides, documents, code, explanations, and image briefs. |
| **Final checklist** | The assistant reviews its work before handing it over. |

## Quick start

**The fastest way to try it, in any AI chat tool:**

1. Open [SKILL.md](SKILL.md).
2. Copy the [compact version](SKILL.md#compact-version-for-tight-instruction-limits) near the bottom.
3. Paste it at the start of a new chat, followed by your request.

To keep it switched on, follow the steps for your tool below.

## Installation

Click your tool to see the steps.

<details>
<summary><strong>Claude (website and desktop app)</strong></summary>

<br>

1. [Download the ZIP file](https://github.com/Varun072006/humanstyle/archive/refs/heads/main.zip) and unzip it.
2. Rename the folder to `humanstyle`.
3. Compress that folder into a new ZIP file.
4. In Claude, open **Customize > Skills** and upload the new ZIP.
5. Turn the skill on.

Menu names and plan requirements can change. If you can't find the option, check Anthropic's help pages on skills.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

<br>

You need [Git](https://git-scm.com/downloads) installed. Run the command for your computer.

macOS or Linux:

```bash
git clone https://github.com/Varun072006/humanstyle.git ~/.claude/skills/humanstyle
```

Windows (PowerShell):

```powershell
git clone https://github.com/Varun072006/humanstyle.git "$HOME\.claude\skills\humanstyle"
```

Then start a new session.

- **One project only:** clone into `.claude/skills/humanstyle` inside that project.
- **Update later:** run `git pull` inside the `humanstyle` folder.

</details>

<details>
<summary><strong>ChatGPT</strong></summary>

<br>

**Simple setup**

1. Go to **Settings > Personalization > Custom instructions**.
2. Paste the [compact version](SKILL.md#compact-version-for-tight-instruction-limits) and save.

**Custom GPT**

The full file is too long for the Instructions box.

1. Paste Sections 1, 2, 3, and 6 of [SKILL.md](SKILL.md) into **Instructions**.
2. Upload the whole file under **Knowledge**.

</details>

<details>
<summary><strong>Gemini</strong></summary>

<br>

1. Create a new Gem.
2. Copy everything in [SKILL.md](SKILL.md) from the `# HumanStyle` heading downward.
3. Paste it into the Gem's instructions and save.

</details>

<details>
<summary><strong>Copilot, Perplexity, and other tools</strong></summary>

<br>

Find the box called **custom instructions**, **system prompt**, or **space instructions**. Paste the compact version there, or the full file if it fits.

</details>

<details>
<summary><strong>Developers (API and custom apps)</strong></summary>

<br>

Put the body of `SKILL.md` in your system prompt. Use the compact version to save tokens.

</details>

## How to use it

Ask as you normally would. In Claude, the skill is designed to switch on by itself when you ask for writing or files that people will read. You can also name it:

| You want to | Try saying |
| --- | --- |
| Fix an email | "Use humanstyle to make this email sound less robotic." |
| Write an update | "Draft a one-page project update for my manager. Here are my notes: ..." |
| Polish a cover letter | "Polish this cover letter. Keep my voice and don't add anything I didn't say." |
| Improve slides | "Rewrite these slide titles so each one states the main point." |

In Claude Code, you can also type `/humanstyle`.

### Tips for better results

- **Name the reader.** "This is for a client who is not technical."
- **State the goal.** "I need them to approve the budget by Friday."
- **Give real details.** Names, numbers, dates, and decisions.
- **Share a sample** of your own writing if you want it to sound like you.
- **Say what you want.** Your instructions override the skill's style defaults.

## FAQ

**Do I need to know how to code?**
No. For Claude and ChatGPT, you only download, copy, and paste.

**Is it free?**
The skill is free under the MIT License. Your AI tool may have its own costs or plan limits.

**Will it get my text past AI detectors?**
No promise of that. HumanStyle is built to improve writing quality, not to hide AI use. It does not remove watermarks or content credentials, and it will not have the assistant claim that no AI was used when it was.

**Do I still need to say that I used AI?**
If your school, employer, publisher, or client requires it, yes.

**Can I trust the facts in the output?**
Check them. The skill tells the assistant not to invent information, but AI models can still make mistakes.

**Does it work in languages other than English?**
The guidance and word list are written for English.

**Can I change it?**
Yes. Edit `SKILL.md` to suit your own style.

## What's in this repository

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | The skill itself. This is the file your AI tool reads. |
| [README.md](README.md) | This guide. |
| [LICENSE](LICENSE) | Terms for using and sharing the project. |

## Contributing

Ideas and fixes are welcome. [Open an issue](https://github.com/Varun072006/humanstyle/issues) or send a pull request with:

- A before-and-after example where the skill helped or failed, including the tool and model you used.
- Guidance for a format that isn't covered yet.
- Updated installation steps when a platform changes.

Keep changes short, and remove private information from examples. Contributions aimed at evading AI detection or removing provenance marks are outside the scope of this project.

## License

Released under the [MIT License](LICENSE). You may use, change, and share it, as long as you keep the copyright and license notice.
