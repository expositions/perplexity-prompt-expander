# Perplexity prompt expander

An agent skill that turns a quick question into the research prompt you would write if you took ten minutes for it. You paste that prompt into Perplexity's regular search, and it researches in several rounds instead of skimming the first hits.

It works with any agent that reads the open [Agent Skills](https://agentskills.io) format (Claude Code, claude.ai, Codex, Gemini CLI, Antigravity), or as plain instructions in any chat.

## How it works

The skill holds 11 modules, one file each in `references/`: short guidance for one recurring research need, such as recent dated sources, practitioner reports, primary sources, scientific evidence, standards and laws, sources in several languages, critique, or research in rounds. For each question the model picks the modules that fit and writes one prompt from them.

One rule holds it together: the prompt steers how to research, but never suggests the answer. No candidate answers, no closed lists of options.

## Example

You type a quick question:

> I want to buy an apple device to run AI models locally. Compare all configurations I can buy new today by price-performance for local AI.  e.g. price per intelligence and token output

![The quick question in Perplexity's input box](docs/before-short-question.png)

The skill turns it into a research brief of about 4,700 characters: scope, two measures for price-performance with how to compute them, which sources to use and how to date them, critique for every option, and a table with measured and estimated values marked. It picked the modules Recency, Practitioner sources, Primary sources, Critique and Structure. The full output is in [docs/example-mac.md](docs/example-mac.md).

<details>
<summary>The full prompt as sent to Perplexity</summary>

![The expanded prompt as sent to Perplexity](docs/sent-prompt.png)

</details>

Perplexity then researched in nine rounds (specs, prices, buy options, benchmarks) over 1 min 41 s before it answered:

![Perplexity's research steps and the start of its answer](docs/research-rounds.png)

## Install

Copy the folder `skills/perplexity-prompt-expander` to your tool's skills folder:

| Tool | Where |
|---|---|
| Claude Code | `~/.claude/skills/` (or `.claude/skills/` in a project) |
| Codex | `~/.agents/skills/` (or `.agents/skills/` in a project) |
| Gemini CLI | `gemini skills install https://github.com/expositions/perplexity-prompt-expander.git --path skills/perplexity-prompt-expander` |
| Antigravity | `~/.gemini/config/skills/` |
| claude.ai | zip the folder and upload it under Settings, Capabilities, Skills |

Any other chat model: paste `SKILL.md` as instructions and attach the files in `references/`.

Requirements: an account for the agent you use, and Perplexity to send the prompt to.

## Use it

Ask for a better Perplexity prompt and give your question, for example "expand for Perplexity: which Apple device is best for running AI locally?". With Claude in Chrome, it can also read the question from the Perplexity input field, after asking you. Say "plan" for a series of follow-up prompts or "alternatives" for two or three different framings; the default is one prompt. Copy the result into Perplexity and send it yourself.

## Make your own

Add a module: a Markdown file in `references/` with `title`, `summary` and `order` in its front matter and guidance in the same style, plus a row in the table in `SKILL.md`. `title` is the module's name, `summary` is the one line shown in the table, and `order` is its position in the module list (1 comes first). Remove the modules you don't need.

## Limits

Expanded prompts make the search work in several rounds, so answers take longer and use more tokens. Your questions go to the agent you use and to Perplexity, so don't put confidential information in them.

## Feedback

Issues and pull requests are welcome on GitHub. By contributing, you agree that your contribution is licensed under the MIT licence.

## Licence

MIT, see [LICENSE](LICENSE). The licence covers the files, not the project's name: if you publish a changed version, please give it a different name. Perplexity, Claude, Codex, Gemini and Antigravity are trademarks of their owners. This project is not affiliated with any of them.

The texts in this repository were partly written or edited with the help of large language models.
