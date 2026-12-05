# Microsoft Azure AI-103 - Practice Tests

A zero-dependency, single-page practice-test app for the **Microsoft Azure AI Apps and Agents (AI-103)** exam.

No build step, no npm, no framework.

## Running it

Open `index.html` in any browser (double-clicking the file is enough), or serve the folder:

```
python -m http.server 8000
```

An internet connection is needed the first time, because the questions are downloaded from GitHub.

**GitHub Pages:** `https://blazej-stanisz.github.io/AI-103-Practice-Tests/` needs either a public repository
or a plan that allows Pages on private repositories. This repository is private, so Pages is not enabled yet;
make it public and switch Pages on in *Settings - Pages* to publish that URL.

---

## Features

- **520 questions, fetched live** from the upstream repository, so the bank follows the source automatically.
- **Module picker** - the bank is built from ten separate module files; pick the modules you are studying (or all of them) before starting.
- **Configurable test** - number of questions (default **5**) and pass rate (default **90 %**).
- **Immediate feedback** - after each answer the correct options are highlighted and the choice is locked.
- **Explanations** - where the source file provides them, the correct answer comes with an explanation in the result review.
- **Result screen** - score ring, pass/fail verdict, statistics and a review of every question.
- **Three themes** - Dark (default), Sepia, Light; stored in `localStorage`.
- **Offline-friendly** - the downloaded module files are cached in `localStorage`, so a network hiccup does not stop you.
- **Randomised twice** - both question order and option order are shuffled (Fisher-Yates).

---

## Data source & credits

**All exam questions used by this app come from the
[himanshu231204/Microsoft-Azure-AI-103](https://github.com/himanshu231204/Microsoft-Azure-AI-103)
repository. Huge thanks to its author for creating and sharing this material with the community!**

This repository **does not contain, copy or redistribute any of those questions**. They are downloaded
directly from the upstream repository in your browser, at runtime, every time the app loads. This project only
provides the user interface.

The upstream `modules/` directory holds 40 submodules, but only **10 of them ship a `practice-questions.md`**
file today (all of `01-genai/`, and `02-agents/01` + `02-agents/02`). Those ten files are the question source;
nothing is hardcoded, so a module that gains a question file upstream shows up here on the next load:

```
modules/01-genai/01-plan-and-prepare/practice-questions.md          50 questions
modules/01-genai/02-choose-deploy-models/practice-questions.md      50 questions
modules/01-genai/03-develop-ai-app-foundry-sdk/practice-questions.md 50 questions
modules/01-genai/04-prompt-flow/practice-questions.md               60 questions
modules/01-genai/05-rag-solution/practice-questions.md              60 questions
modules/01-genai/06-fine-tune-language-model/practice-questions.md  50 questions
modules/01-genai/07-responsible-generative-ai/practice-questions.md 50 questions
modules/01-genai/08-evaluate-genai-performance/practice-questions.md 50 questions
modules/02-agents/01-develop-agents-foundry-vscode/practice-questions.md 50 questions
modules/02-agents/02-integrate-custom-tools/practice-questions.md   50 questions
```

---

## How the questions are parsed

The ten module files were generated independently, so they do not share one layout. `index.html` handles all
variants it has met so far, and ignores everything else (titles, section headings, score guides, footers):

| Part | Formats handled |
|------|-----------------|
| Question head | `**12.** text` and `**12. text**` |
| Options | `- A) text`, `- A. text`, `A) text` (letters must run in order, so prose cannot be mistaken for an option) |
| Answers | `\| 12 \| **B** \| explanation \|`, `\| 1 \| B \| 11 \| C \| ... \|` (four pairs per row), and `<details><summary>Answer</summary>**B** - why</details>` |

A question without a usable answer key is dropped, because it could never be scored.

**Note on the source data:** the answer keys are unevenly distributed (some modules answer almost everything
"B", others almost everything "A"), and only 6 of the 10 files carry explanations. Options are shuffled before
every question is shown, so the key bias never leaks as a positional hint, but a key that is wrong upstream
will be scored as wrong here. The app is a mirror of the source, not a correction of it.

---

## Source Repository Usage Notice

The authors of the original repository from which this application retrieves its questions have **not stated
any restriction prohibiting the remote retrieval of questions from their public repository by external
applications**.

This application does not host or redistribute a local copy of the question set. Instead, the questions are
retrieved remotely from the original repository at runtime.

The original repository remains the property of its respective authors. This application is an independent
project and is not affiliated with, endorsed by, or officially associated with the authors of the original
repository.

**Source repository:**
https://github.com/himanshu231204/Microsoft-Azure-AI-103

> **Note:** The absence of an explicit prohibition should not be interpreted as an explicit license or
> authorization to reproduce, redistribute, or otherwise use the original content beyond the described remote
> retrieval.
