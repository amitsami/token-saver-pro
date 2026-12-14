<div align="center">

<img src="assets/banner.png" alt="Token Saver Pro — Smarter AI · Less waste" width="460" />

<br />

# Token Saver Pro

**A discipline file for AI agents. Same quality output, a small part of the context.**

<sub>by <b>Amit Sami</b></sub>

<br />

[![Type](https://img.shields.io/badge/type-agent%20skill-6E56CF?style=flat-square)](#what-it-is)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20ChatGPT%20%C2%B7%20Cursor%20%C2%B7%20Codex%20%C2%B7%20Gemini-1F6FEB?style=flat-square)](#install)
[![Platform](https://img.shields.io/badge/platforms-macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-8957E5?style=flat-square)](#terminal-install)
[![License](https://img.shields.io/badge/license-MIT-2EA043?style=flat-square)](LICENSE)
[![Format](https://img.shields.io/badge/format-plain%20Markdown-000000?style=flat-square)](#repository-layout)

<br />

[![Download ZIP](https://img.shields.io/badge/⬇%20download-token--saver--pro.zip-6E56CF?style=for-the-badge)](https://github.com/amitsami/token-saver-pro/releases/latest)
[![Skill file](https://img.shields.io/badge/⬇%20skill%20file-token--saver--pro--SKILL.md-1F6FEB?style=for-the-badge)](https://github.com/amitsami/token-saver-pro/blob/main/token-saver-pro-SKILL.md)

</div>

---

## Table of contents

1. [Why this exists](#why-this-exists)
2. [What it is](#what-it-is)
3. [Where the tokens go](#where-the-tokens-go)
4. [Token savings by task type](#token-savings-by-task-type)
5. [What it does not change](#what-it-does-not-change)
6. [Download](#download)
7. [Install](#install)
   - [Terminal install (macOS / Linux)](#terminal-install-macos--linux)
   - [Terminal install (Windows PowerShell)](#terminal-install-windows-powershell)
   - [Terminal install (Windows CMD)](#terminal-install-windows-cmd)
   - [Manual install per app](#manual-install-per-app)
8. [Use](#use)
9. [Worked example](#worked-example)
10. [Measure it yourself](#measure-it-yourself)
11. [Publish this on GitHub](#publish-this-on-github)
12. [Repository layout](#repository-layout)
13. [FAQ](#faq)
14. [Contributing](#contributing)
15. [License](#license)

---

## Why this exists

An AI agent reads a lot. Every line it loads is paid for again on the next turn, and again on the turn after that. In a normal coding session most of what gets loaded is not needed to answer the question:

- a whole 2,000-line file to change 3 lines;
- five web pages to answer one fact;
- a screenshot per step instead of one at the end;
- a full test suite after a one-line fix;
- a long explanation of what the agent is about to do, before it does it.

None of that makes the answer better. It makes the session slower, more expensive, and — past a point — less accurate, because important details get buried under noise.

**Token Saver Pro** is a short rulebook that removes this waste. It is not a prompt trick and it is not a summariser. It changes how the agent works: it locates before it reads, it batches before it calls, and it verifies before it claims.

---

## What it is

One Markdown file, [`token-saver-pro-SKILL.md`](token-saver-pro-SKILL.md), under 5 KB. Ten numbered rules plus a reference table of common wastes and their fix.

It works in two ways:

1. **As a skill** — in apps that support skills (Claude, this app, and other agents with a skills folder), the file loads when a task is about context, cost or speed.
2. **As standing instructions** — pasted into custom instructions, `AGENTS.md`, or a Cursor rule, the agent applies it to every task.

| Rule | What it enforces |
| :--- | :--- |
| **1. Read only what the task needs** | Search first. Then read 40–120 lines around the match. Never a whole file. |
| **2. Search narrow** | A function name, an error string, a unique class — not `function` or `import`. |
| **3. Batch** | Every independent lookup, read and check in one response. |
| **4. Never repeat work** | No re-reading your own edits. No re-running a check that passed. |
| **5. Web** | The search excerpt first. The page only when the excerpt cannot answer. |
| **6. Screenshots and images** | Text, markup and DOM first. One cropped image, described in two lines. |
| **7. Documents and media** | Keyword and page ranges for PDFs, transcripts before video, few frames not all. |
| **8. Keep output small** | No full logs, no recursive dumps, exit codes kept. |
| **9. Keep quality high** | Read before editing. Smallest check. Never guess to save a read. |
| **10. Write less** | Result first. No plan essay. No narration of each step. |

---

## Where the tokens go

Four causes, in order of cost:

| # | Cause | Typical share of waste | Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Unneeded reading** — whole files, whole pages, whole PDFs | largest | Locate, then read a window |
| 2 | **Round trips** — one tool call per message | large, multiplicative | Batch all calls in one response |
| 3 | **Repeated work** — re-reading edits, re-running passed checks | medium | Trust the result of the edit |
| 4 | **Long output** — narration, logs, restated plans | small per turn, large over a session | Report the result only |

Round trips are a multiplier, not an addition. Every response re-sends the whole conversation, so one turn with six calls costs far less than six turns with one call each. This is why the batch rule is the single largest saving in the file.

---

## Token savings by task type

The table below shows typical runs of the same task, with and without the skill. Figures are approximate context sizes for the whole task, not one turn. Your numbers will differ with the repository, the model and the tools.

| Task type | Without the skill | With the skill | What changed |
| :--- | ---: | ---: | :--- |
| **Code — small change in a large repo** (add a loading state to a button) | ~120k | ~18k | one search instead of folder browsing; 60-line window instead of three whole components |
| **Code — bug fix from a stack trace** | ~90k | ~15k | search the exact error string; open only the failing function |
| **Code — refactor one module** | ~200k | ~45k | call graph from symbols, not from reading every caller in full |
| **Codebase questions** ("where is auth handled?") | ~60k | ~8k | name and symbol search, then two short reads |
| **Reading a website** (docs page, API reference) | ~30k | ~4k | search excerpt answers most questions; page fetched only when needed |
| **Screenshot review of a UI** | ~25k | ~6k | one image after the work is done, cropped to the area that changed |
| **Image work** (describe, compare, fix a render) | ~20k | ~5k | one look, a written note reused instead of the image again |
| **PDF / Word / Excel** | ~80k | ~12k | keyword search and page ranges; only the needed sheets converted |
| **Video / audio** | ~150k | ~20k | transcript and timestamps instead of frames or the whole file |
| **Long email or chat thread** | ~40k | ~6k | filter by sender and subject; quote only the relevant part |
| **Debugging a failing test suite** | ~100k | ~20k | one focused test, once, instead of the suite after every edit |
| **Research with many sources** | ~70k | ~12k | one source per fact; no five-page confirmation loop |

**How to read this.** These are estimates from typical sessions, not a benchmark. The honest claim is simple: the skill removes reading, round trips and repetition, and those three are most of the bill. Measure your own runs with the method in [Measure it yourself](#measure-it-yourself).

---

## What it does not change

Token Saver Pro makes one trade, and it makes it explicitly:

| It cuts | It never cuts |
| :--- | :--- |
| Lines read that the answer does not need | Reading enough to be correct |
| Calls that could have been batched | Checks that prove the change works |
| Repeated reads and repeated checks | Exact names, paths and formats you asked for |
| Narration and restated plans | Saying what was verified and what was not |

Rule 9 exists for this reason: **the cheapest read is still cheaper than a wrong edit.** When the agent is unsure, the file tells it to spend the tokens and read.

---

## Download

| What you need | How to get it |
| :--- | :--- |
| **Everything in one file** | [**token-saver-pro.zip**](https://github.com/amitsami/token-saver-pro/releases/latest) — latest release, one click |
| **The skill file only** | [token-saver-pro-SKILL.md](https://github.com/amitsami/token-saver-pro/blob/main/token-saver-pro-SKILL.md) → **Download raw file** button, top right |
| **Direct raw link** | [`token-saver-pro-SKILL.md`](https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md) — opens as plain text, then Save, or run the `curl` command below |
| **The whole repository** | [Download ZIP](https://github.com/amitsami/token-saver-pro/archive/refs/heads/main.zip) — branch `main` as a zip |

One command, no token, no login:

```bash
curl -fsSL https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md \
  -o token-saver-pro-SKILL.md
```

<br />

## Install

Pick one. The terminal install is the fastest; the manual install has no dependencies at all.

### Terminal install (macOS / Linux)

Requires `curl`, which ships with macOS and most Linux systems.

**Option A — install as a skill for Claude Code:**

```bash
mkdir -p ~/.claude/skills/token-saver-pro
curl -fsSL https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md \
  -o ~/.claude/skills/token-saver-pro/SKILL.md
```

**Option B — install as project rules for Cursor:**

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md \
  -o .cursor/rules/token-saver-pro.mdc
```

**Option C — install for a whole repository (`AGENTS.md`, Codex, Cline, and others):**

```bash
curl -fsSL https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md \
  >> AGENTS.md
```

**Option D — clone the repository:**

```bash
git clone https://github.com/amitsami/token-saver-pro.git
```

Check that the file landed:

```bash
ls -l ~/.claude/skills/token-saver-pro/SKILL.md
```

### Terminal install (Windows PowerShell)

**Option A — skill for Claude Code:**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\token-saver-pro" | Out-Null
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md" `
  -OutFile "$HOME\.claude\skills\token-saver-pro\SKILL.md"
```

**Option B — project rules for Cursor:**

```powershell
New-Item -ItemType Directory -Force ".cursor\rules" | Out-Null
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md" `
  -OutFile ".cursor\rules\token-saver-pro.mdc"
```

**Option C — append to `AGENTS.md`:**

```powershell
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md" |
  Out-File -Append -Encoding utf8 AGENTS.md
```

**Option D — clone:**

```powershell
git clone https://github.com/amitsami/token-saver-pro.git
```

Check that the file landed:

```powershell
Get-Item "$HOME\.claude\skills\token-saver-pro\SKILL.md"
```

### Terminal install (Windows CMD)

`curl` is included in Windows 10 and later.

```cmd
mkdir "%USERPROFILE%\.claude\skills\token-saver-pro"
curl -fsSL -o "%USERPROFILE%\.claude\skills\token-saver-pro\SKILL.md" https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md
```

Append to a repository's `AGENTS.md`:

```cmd
curl -fsSL https://raw.githubusercontent.com/amitsami/token-saver-pro/main/token-saver-pro-SKILL.md >> AGENTS.md
```

Check that the file landed:

```cmd
dir "%USERPROFILE%\.claude\skills\token-saver-pro"
```

> **Note on the URLs.** They point at `amitsami/token-saver-pro`. Change the owner and repository name in the URL to your own after you publish the repo.

### Manual install per app

| App | Where it goes | Step |
| :--- | :--- | :--- |
| **Claude** | Settings → Profile → Personal preferences | Paste the file contents |
| **Claude Code** | `~/.claude/skills/token-saver-pro/SKILL.md` | Use the terminal install, or copy the file there |
| **ChatGPT** | Settings → Personalization → Custom instructions | Paste the file contents |
| **Cursor** | `.cursor/rules/token-saver-pro.mdc` | Copy the file into the project |
| **Codex / Cline / other agents** | `AGENTS.md` at the repository root | Append the file contents |
| **Any chat app** | The conversation itself | Attach the file and write: *"Follow this file for the whole task."* |

Keep the `name` and `description` fields if your app reads skill frontmatter. Without them the rest of the file still works.

---

## Use

Nothing to run and no settings to toggle. After install the rules apply on their own. When you want them applied to one specific task:

```text
Use the token saver pro rules for this task.
```

When you want a report on what was saved:

```text
Do this task, then tell me which rule saved the most context and why.
```

Works well with: large repositories, long documents, screenshots, research with many sources, and long PDFs.

---

## Worked example

Request:

```text
Add a loading state to the checkout button.
```

| Step | Without the skill | With the skill |
| :--- | :--- | :--- |
| Locate | List folders, open several files, ask which component | One search for the button label |
| Read | Whole component and its stylesheet | 60 lines around the match |
| Edit | Edit, then read the file back to confirm | Edit, trust the result |
| Verify | Full test suite, then run it again | One focused test, once |
| Report | Step-by-step narration of each action | Result and what was verified |

Same commit. Same quality. A fraction of the context.

---

## Measure it yourself

Do not take the table above on trust. Two runs, one comparison:

1. Pick a real task you have already done — a bug fix is ideal.
2. Run it again **without** the skill. Note the token count or the cost shown by your app.
3. Run the same task, same starting point, **with** the skill. Note the count.
4. Compare. Also check the diff: the result should be the same or better, not shorter.

If the second run is worse, open an issue with both numbers. That is the most useful bug report this project can get.

---

## Publish this on GitHub

Two ways. Both take about two minutes.

### Way 1 — without the terminal (easiest)

1. Go to [github.com/new](https://github.com/new).
2. Repository name: `token-saver-pro`. Set it to **Public**. Do **not** tick "Add a README".
3. Click **Create repository**.
4. On the empty repo page click **uploading an existing file**.
5. Unzip `token-saver-pro.zip` on your computer.
6. Drag in `README.md`, `token-saver-pro-SKILL.md`, `LICENSE`, and the `assets` folder. Keep the same names and the same folder structure — the banner path `assets/banner.png` must stay exact, or the image will not show.
7. Commit message: `Initial commit`. Click **Commit changes**.
8. Wait a few seconds and open the repo page. The banner, the badges and the tables should render.

### Way 2 — with the terminal (Git)

```bash
# 1. Create the repo on github.com first, then:
cd token-saver-pro

git init
git add README.md token-saver-pro-SKILL.md LICENSE assets
git commit -m "Initial commit: Token Saver Pro agent skill"
git branch -M main
git remote add origin https://github.com/amitsami/token-saver-pro.git
git push -u origin main
```

Replace `amitsami` with your GitHub username.

### After publishing

- **Description:** `An agent skill that cuts context waste on code, web, docs, images and media — same quality output.`
- **Topics:** `ai`, `llm`, `agents`, `prompt-engineering`, `context-window`, `token-optimization`, `claude`, `chatgpt`, `cursor`, `codex`, `developer-tools`, `markdown`
- **About → Website:** leave empty unless you have a page.
- **Releases:** click **Releases → Draft a new release**, tag `v1.0.0`, and attach `token-saver-pro.zip` so people can download it in one click.
- **Pin** the repo on your profile so it shows first.

---

## Repository layout

```text
.
├── README.md                    # this file
├── token-saver-pro-SKILL.md     # the skill — the only file an agent needs
├── LICENSE                      # MIT
└── assets/
    └── banner.png               # cover image and README banner
```

Sizes: the skill is under 5 KB of plain text. No dependencies, no build step, no network access at runtime.

---

## FAQ

**Does it make answers worse?** It is written so that it cannot. Rule 9 forbids skipping a read to save tokens, and rule 10 forbids polishing work that is already done. If you see a weaker answer with the skill installed, that is a bug — open an issue.

**Which models work?** Any model that follows a list of rules: Claude, ChatGPT, Gemini, Cursor, Codex, local models. Small models follow it less strictly.

**Does it need a plugin or an API key?** No. It is a text file.

**Will it reduce my bill by a fixed amount?** No. Savings depend on the task. A one-line fix in a small file saves little; a change inside a large unfamiliar repository saves a lot.

**Can I edit the rules?** Yes. Keep the structure and keep rule 9. Deleting the quality rules turns the file into a token-cutting trick, which is exactly what this project is not.

**Does it work for non-coding tasks?** Yes — sections 5, 6 and 7 cover web pages, screenshots, images, PDFs, Word, Excel, video, audio and long threads.

---

## Contributing

Useful contributions, in order:

1. **Measurements.** Before and after token counts for a real task, plus what the agent did differently.
2. **New waste patterns.** A rule that caught something the file misses.
3. **Translations.** Keep the numbered structure so the rules stay comparable.

Please keep the file short. Length is a cost, and the file that saves tokens should not itself be expensive to load.

---

## License

MIT © 2026 [Amit Sami](https://github.com/amitsami). See [LICENSE](LICENSE).

<div align="center">
<br />
<sub>Built for agents that respect the context window.</sub>
</div>
