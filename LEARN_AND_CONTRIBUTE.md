# 🎓 Hive (Aden) — Learn & Contribute Guide (Zero to Job-Ready)

**For:** Beginners who want to contribute and land the Aden contract ($25–$55/hr).

This guide explains the project like you’re new to coding, what each part does, how to learn step by step, and how to contribute so you can get the job.

---

## Part 1: What Is This Project? (Explain Like I’m 5)

### The Big Picture

**Aden/Hive** is a platform to build **AI agents** that:

1. **You describe in plain English** — e.g. “Build an agent that answers support tickets.”
2. **The system designs the workflow** — it creates a “graph” of steps (nodes) and how they connect.
3. **Agents run and can fix themselves** — when something fails, the system can update the agent and redeploy.

Think of it like **Lego for AI workers**: you say what you want, the system assembles the pieces, and the workers can improve over time.

### What the Recruiter Wants

They said: 


- **Star, fork, and watch** the repo on GitHub.
- **Create issues** (bug reports, ideas, doc improvements).
- **Submit pull requests** (fixes, features, docs).
- They’ll **review your contributions** and may offer a **contract** ($25–$55/hour, paid weekly).

So your job is: **show up on GitHub, participate, and ship small wins** (especially docs and micro-fixes at first).

---

## Part 2: Project Structure — What Lives Where

```
hive/
├── core/           # 🧠 The “brain” — framework that runs agents
├── tools/          # 🔧 19 tools agents use (search, files, web, etc.)
├── exports/        # 📦 Ready-made agents (when you build them)
├── docs/           # 📚 Documentation, guides, quizzes
├── scripts/        # ⚙️ Setup and automation scripts
├── .claude/        # 🤖 Skills for building agents (Claude Code)
└── .github/        # 🔄 CI/CD, issue templates, PR checks
```

### Module-by-Module (Simple Explanations)

| Module | What it does | What you’re trying to achieve |
|--------|----------------|-------------------------------|
| **core/** | **Framework** — defines how agents are built and run. Contains: **graph** (nodes, edges, executor), **runtime** (runs agents, records decisions), **LLM** (talks to OpenAI/Anthropic/Gemini), **credentials**, **testing**. | A reusable “engine” so any agent can run, use tools, and self-improve. |
| **tools/** | **aden_tools** — 19 MCP tools (file read/write, grep, web search, scrape, PDF, CSV, etc.). Agents call these to do real work. | Give agents abilities (search, read files, edit code) without hardcoding everything. |
| **exports/** | **Agent packages** — each folder is one agent (e.g. `support_ticket_agent`, `market_research_agent`). Built using the framework + tools. | Pre-built examples and templates; you add more as you build new agents. |
| **docs/** | **Documentation** — READMEs, guides, i18n, quizzes, architecture. | Help humans (and AI) understand and use Aden. |
| **scripts/** | **Setup & automation** — `setup-python.sh` installs framework + tools; other scripts for CI, etc. | One-command setup and smooth developer experience. |
| **.claude/** | **Skills** — instructions for Claude Code to build agents (`/building-agents-construction`, `/testing-agent`, etc.). | Guide AI to create and test agents correctly. |
| **.github/** | **GitHub config** — workflows (CI), issue templates, PR template, CODEOWNERS. | Automated checks and clear process for contributions. |

### Core Concepts (Minimum You Need)

- **Node** — One step in an agent (e.g. “call LLM,” “run tool,” “route to next step”). Each node gets context, does work, returns results.
- **Graph** — A map of nodes + edges. Edges say “if success go here, if failure go there.”
- **Executor** — Runs the graph: follows edges, runs nodes, handles retries.
- **Runtime** — Tracks what happened (decisions, outcomes). Used for monitoring and self-improvement.
- **MCP (Model Context Protocol)** — Standard way for AI tools to be exposed. Aden’s 19 tools are MCP tools.

---

## Part 3: What Aden Is Trying to Achieve (Objectives)

1. **Goal-driven development** — You describe outcomes; the system generates agent structure and code.
2. **Self-improving agents** — Failures are captured; the system can evolve the graph and redeploy.
3. **Production-ready** — Observability, cost control, human-in-the-loop, evaluation.
4. **Easy to extend** — New tools, new agents, new nodes without rewriting the core.

Contributing **docs**, **micro-fixes**, and **good first issues** directly supports “easy to understand” and “reliable”—both are part of these objectives.

---

## Part 4: Learning Path (Zero → Beginner → Contributing → Advanced)

### Phase 0: Tools You Need (Week 1)

1. **Git** — [git-scm.com](https://git-scm.com/). Learn: `clone`, `status`, `add`, `commit`, `push`, `pull`, `branch`.
2. **GitHub** — Account, star/fork/watch, create branches, open issues, open PRs.
3. **Python 3.11+** — [python.org](https://www.python.org/downloads/). Run `python --version`, `pip install`.
4. **Code editor** — VS Code or Cursor.

**Resources:**  
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)  
- [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)

### Phase 1: Understand the Repo (Week 1–2)

1. **Star, fork, watch** [github.com/adenhq/hive](https://github.com/adenhq/hive) (as the recruiter asked).
2. **Clone your fork** and open it in your editor.
3. **Read in order:**
   - `README.md` — overview, features, comparison.
   - `CONTRIBUTING.md` — how to contribute, issue assignment, micro-fixes, docs.
   - `ENVIRONMENT_SETUP.md` — how to run things locally.
   - `DEVELOPER.md` — structure, workflows, conventions.
4. **Do the “Getting Started” quiz:** `docs/quizzes/01-getting-started.md`. It forces you to click around the repo and README.
5. **Join Discord** and say hi in `#introductions` (they mention this in the quiz).

### Phase 2: Run the Project (Week 2–3)

1. **Setup (Windows):**  
   - Use **WSL** (Windows Subsystem for Linux) if you can — Aden recommends it.  
   - Or PowerShell/Git Bash + Python 3.11+.
2. **Run setup:**
   ```bash
   cd hive
   ./scripts/setup-python.sh
   ```
   If that fails, follow `ENVIRONMENT_SETUP.md` manual setup.
3. **Verify:**
   ```bash
   python -c "import framework; import aden_tools; print('OK')"
   ```
4. **Run tests:**
   ```bash
   cd core && python -m pytest
   cd tools && python -m pytest
   ```
   Get used to “tests pass” = you didn’t break anything.

### Phase 3: First Contributions (Week 3–4)

**Start with non-code work.** The project explicitly allows **documentation** and **micro-fixes** without claiming an issue first (see `CONTRIBUTING.md`).

#### A. Documentation (Best First Step)

- Fix **typos** in README, CONTRIBUTING, ENVIRONMENT_SETUP, DEVELOPER, or any `docs/` file.
- **Clarify** a confusing sentence.
- Add a **short “Windows users”** or “Common error” note where you struggled.

**How to contribute:**
1. Fork → create branch `docs/fix-typo-in-readme` (or similar).
2. Edit the file, save.
3. Commit: `docs: fix typo in README` (see “Commit Convention” in CONTRIBUTING).
4. Push, open PR. Use “docs” in the title or add the `documentation` label so it’s clear.

#### B. Micro-fixes

**Rules (from CONTRIBUTING):**  
- **&lt; 20 lines** changed.  
- **Only** typos, docs, or linting.  
- **No** new features, refactors, or logic changes.  
- Use “micro-fix” in PR title or add `micro-fix` label.

#### C. Good First Issues

1. Go to [github.com/adenhq/hive/issues](https://github.com/adenhq/hive/issues).
2. Filter: `good first issue` or `help wanted`.
3. **Comment:** “I’d like to work on this!”
4. **Wait for assignment** (within ~24h).
5. Then implement, test, and open a PR.

### Phase 4: Bigger Contributions (Month 2+)

- **Claim** `help wanted` issues (comment first, get assigned).
- **Suggest** doc improvements or small features via issues, then implement after assignment.
- **Add tests** for new or untested code paths.
- **Improve** tool READMEs in `tools/` (see `BUILDING_TOOLS.md`).

### Phase 5: Advanced (Ongoing)

- **Build a small agent** using Claude Code skills (`/building-agents-construction`, `/testing-agent`).
- **Add a small MCP tool** (follow `tools/BUILDING_TOOLS.md`).
- **Triage issues** (e.g. `triage-issue` skill), propose solutions, or implement them.

---

## Part 5: How to Contribute — Step-by-Step Checklist

### Recruiter’s Checklist

| Task | How |
|------|-----|
| **Star** | GitHub repo → click ★ Star. |
| **Fork** | GitHub repo → Fork → create fork under your user. |
| **Watch** | GitHub repo → Watch → “All Activity.” |
| **Create issues** | Repo → Issues → New Issue. Use Bug Report or Feature Request template. |
| **Submit PRs** | Fix an issue or do a docs/micro-fix → Fork → branch → commit → push → Open Pull Request. |

### Before Every PR

1. **Issue assigned to you** (or it’s a docs/micro-fix — no assignment needed).
2. **Branch from latest `main`:**  
   `git checkout main && git pull upstream main` (if you add `upstream`), then `git checkout -b feature/your-feature`.
3. **Make small, focused changes.**
4. **Run tests:**  
   `cd core && python -m pytest`; `cd tools && python -m pytest`.
5. **Commit message:**  
   `type(scope): description` — e.g. `docs(readme): fix typo in Quick Start`.
6. **PR title** follows same convention. Fill out the PR template.

### Commit Types (from CONTRIBUTING)

- `feat` — new feature  
- `fix` — bug fix  
- `docs` — documentation  
- `style` — formatting only  
- `refactor` — refactor  
- `test` — tests  
- `chore` — maintenance  

---

## Part 6: Focus Areas for “I Need This Job”

1. **Documentation** — Low risk, high visibility. Fix unclear bits wherever you got stuck.
2. **Micro-fixes** — Typos, tiny docs tweaks, lint. Proves you can follow rules and use Git.
3. **Good first issues** — Show you can read code, run tests, and ship a small change.
4. **Discord** — Be helpful, ask good questions, share what you learned.
5. **Consistency** — A few merged PRs over time beats one big random PR.

---

## Part 7: Useful Links

- **Repo:** [github.com/adenhq/hive](https://github.com/adenhq/hive)  
- **Issues:** [github.com/adenhq/hive/issues](https://github.com/adenhq/hive/issues)  
- **Discord:** [discord.com/invite/MXE49hrKDk](https://discord.com/invite/MXE49hrKDk)  
- **Docs:** [docs.adenhq.com](https://docs.adenhq.com)  
- **Setup:** `ENVIRONMENT_SETUP.md`  
- **Contributing:** `CONTRIBUTING.md`  
- **Developer:** `DEVELOPER.md`  
- **Quizzes:** `docs/quizzes/` (start with `01-getting-started.md`)

---

## Part 8: Your First 7 Days — Concrete Plan

**Day 1:** Create GitHub account (if needed). Star, fork, watch `adenhq/hive`. Join Discord, introduce yourself.

**Day 2:** Clone your fork. Read `README.md` and `CONTRIBUTING.md`. Skim `ENVIRONMENT_SETUP.md`.

**Day 3:** Install Python 3.11+, Git. Run `./scripts/setup-python.sh` (use WSL on Windows if possible). Fix any setup issues using `ENVIRONMENT_SETUP.md`.

**Day 4:** Run `python -m pytest` in `core` and `tools`. Browse `docs/quizzes/01-getting-started.md` and do the README scavenger hunt.

**Day 5:** Find **one** typo or unclear sentence in `README` or `docs/`. Create a branch, fix it, commit, push, open a **docs** PR.

**Day 6:** Find a `good first issue`, comment “I’d like to work on this!”, and start looking at the code. Ask in Discord if stuck.

**Day 7:** Either get assigned and continue on that issue, or do another small **docs** or **micro-fix** PR. Celebrate your first merged PR.

---

You’ve got this. Start with **Star, Fork, Watch**, then **one doc fix**, then **one good first issue**. Consistency and following the rules matter more than big features. Use this doc as your roadmap and adjust as you go.
