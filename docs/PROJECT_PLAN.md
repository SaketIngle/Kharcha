# Kharcha: Project Plan

> **Kharcha** is a working name. Rename it on Day 0 if you like.
> An Android app that reads bank SMS, turns them into clean, categorized transactions **on the phone**, and shows where your money goes.

**Owner:** Abhiraj · **Collaborator:** Claude (app shell and code reviews) · **Started:** December 2026

---

## Contents

1. [Goals](#1-goals)
2. [Who builds what](#2-who-builds-what)
3. [Technology stack](#3-technology-stack)
4. [Architecture](#4-architecture)
5. [The contract between app and brain](#5-the-contract-between-app-and-brain)
6. [Repository structure](#6-repository-structure)
7. [Timeline](#7-timeline)
8. [Daily workflow](#8-daily-workflow)
9. [Git and GitHub guide](#9-git-and-github-guide)
10. [Evaluation and targets](#10-evaluation-and-targets)
11. [Privacy rules](#11-privacy-rules)
12. [Risks](#12-risks)
13. [Resume and interview prep](#13-resume-and-interview-prep)
14. [Learning resources](#14-learning-resources)

---

## 1. Goals

**Product goal:** a friend installs the app, it reads their bank SMS, and within seconds they see an accurate monthly breakdown of what they spent and on what.

**Learning goals (the real reason for the project):**
- Information extraction from messy real-world text (regex → AI fallback)
- Applied ML for categorization (rules → embeddings and k-NN → LLM, learning from corrections)
- Evaluation: labelled datasets, field-level accuracy, regression testing
- Privacy-preserving system design
- Kotlin, a working understanding of Android, and a Python API backend
- **Git and GitHub the way teams use them:** branches, pull requests, code review, CI, releases

**Out of scope for v0.1:** iPhone support, cloud sync and accounts, Play Store release, natural-language questions. All of these are parked in Phase 2 and 3, not forgotten.

---

## 2. Who builds what

| Claude builds: the **app shell** | Abhiraj builds: the **brain** |
|---|---|
| SMS permission flow | Data model for transactions |
| Reading the SMS inbox (history backfill) | Extraction: per-bank regex templates |
| Live listener for new SMS | Non-transaction detection (OTP, offers, failed, reminders) |
| Local database (Room) and storage | Privacy masking before anything leaves the phone |
| Screens: transaction list, monthly total, category correction | AI fallback service for unknown SMS formats (Python backend) |
| Export-for-labelling button | Merchant name cleanup |
| Wiring the app to call your code and your backend | Categorization pipeline and learning from corrections |
| | Labelled dataset, evaluation harness, accuracy reports |

**Rules of collaboration:**
1. Claude's code arrives as **pull requests you review and merge**. You don't merge anything you can't explain.
2. Your code goes through **pull requests that Claude reviews**: bugs, edge cases, style, and likely interview questions.
3. When you're stuck, Claude gives hints first, and code only when you ask for it.
4. Design decisions in your area are yours. Claude lays out trade-offs; you decide and record why in the devlog.

---

## 3. Technology stack

| Layer | Technology | Why this choice | Owner |
|---|---|---|---|
| Language (app and parser) | **Kotlin** | Android's main language; feels like Python with types | Both |
| UI | **Jetpack Compose** | Modern Android UI, less boilerplate than XML layouts | Claude |
| Local database | **Room** (SQLite) | Standard on Android; a unique index handles duplicates for free | Claude |
| Async work | **Kotlin coroutines** | Reading thousands of SMS without freezing the screen | Claude |
| Parser library | **Pure Kotlin module** (`parser-core`) | No Android dependency → runs and tests on your laptop in seconds; can be open-sourced on its own | **Abhiraj** |
| Tests | **JUnit** + a labelled JSONL dataset | Unit tests plus an accuracy table on real data | **Abhiraj** |
| Backend | **Python + FastAPI** | Your comfort zone; quick to build an API | **Abhiraj** |
| LLM | Groq or Gemini API (OpenAI-compatible) | Fast and cheap; check current free-tier limits before choosing | **Abhiraj** |
| Embeddings | `sentence-transformers` (e.g. `all-MiniLM-L6-v2`) or an embeddings API | For merchant → category similarity | **Abhiraj** |
| Backend hosting | Free tier of Render or Fly.io (check current limits) | A public URL the app can call | **Abhiraj** |
| Version control | **Git + GitHub** | Branches, PRs, issues, project board | Both |
| CI | **GitHub Actions** | Runs every test on every pull request | Both |
| Distribution | **GitHub Releases** (signed APK) | The Play Store restricts SMS permission, so sideload | Both |
| IDE | Android Studio (app and parser), VS Code or PyCharm (backend) | | |

**Deliberate simplification:** v0.1 keeps all data **on the phone**. No accounts, no cloud database. That removes a large chunk of work (auth, sync, security of a database) and makes the privacy story stronger. Cloud sync (Supabase) is a Phase 2 feature.

---

## 4. Architecture

```mermaid
flowchart LR
    subgraph Phone["📱 Android phone (on-device)"]
        A[SMS inbox / new SMS] --> B[App shell<br/>reads + filters senders]
        B --> C[parser-core<br/>templates + filters]
        C -->|parsed| D[(Room database)]
        C -->|unrecognized| M[Masker<br/>removes personal data]
        D --> E[Screens<br/>list · totals · corrections]
        E -->|user corrects category| D
    end
    subgraph Backend["☁️ Your FastAPI backend"]
        F[/parse-fallback<br/>LLM + verification/]
        G[/categorize<br/>rules → k-NN → LLM/]
    end
    M -->|masked text only| F
    F -->|structured JSON| C
    D -->|merchant name only| G
    G -->|category| D
```

**How one SMS flows through the system:**
1. A bank SMS arrives. The app shell checks the sender ID (`VM-HDFCBK-S` → HDFC) and ignores personal messages.
2. **Your parser** runs on-device: is it a real transaction? If so, it extracts amount, direction, account, merchant, date and reference.
3. If no template matches, **your masker** replaces names, phone numbers and UPI IDs with placeholders, and only then is the text sent to **your fallback service**. The service checks the LLM's answer against the text before trusting it.
4. The transaction is stored locally. Duplicates are rejected by a unique key.
5. Only the **merchant name** ("Zomato", "Canteen Store") goes to **your categorizer**. The phone caches merchant → category, so most transactions never need the network.
6. When the user corrects a category, the correction is stored and becomes training data.

---

## 5. The contract between app and brain

The app shell and your code meet at a small set of interfaces. The shell ships with **placeholder implementations that do nothing**, so the app runs on day 1 and gets smarter as you replace them.

```kotlin
// What the app gives you
data class RawSms(val sender: String, val body: String, val receivedAtMillis: Long)

// What you give back
sealed interface ParseResult {
    data class Parsed(val txn: ParsedTransaction) : ParseResult
    data class NotTransaction(val kind: NonTxnKind) : ParseResult
    data class Unrecognized(val sms: RawSms) : ParseResult
    data object NotFromBank : ParseResult
}

fun interface SmsParser {
    fun parse(sms: RawSms): ParseResult
}

interface Categorizer {
    suspend fun categorize(merchant: String, amountPaise: Long, direction: Direction): String
    suspend fun recordCorrection(merchant: String, newCategory: String)
}
```

`ParsedTransaction` starts with a minimal set of fields (amount, direction, date). **Designing its full set of fields is your Day 3 task.** Changing the contract is allowed: open a PR, explain why, and update the app side together.

**Rule:** money is stored as **paise in a `Long`**, never as a `Double`. (Why? Try `0.1 + 0.2` in Kotlin.)

---

## 6. Repository structure

```
kharcha/
├── README.md                  What it is, screenshots, how to run, accuracy numbers
├── docs/
│   ├── PROJECT_PLAN.md        This file
│   ├── devlog/                One short note per working day (feeds the README + interviews)
│   └── decisions/             Short records of big design choices ("why SMS over email")
├── app/                       🟦 Claude: Android app shell
├── parser-core/               🟩 Abhiraj: pure-Kotlin parser library
│   ├── src/main/kotlin/...    parser, filters, masking, merchant cleanup
│   └── src/test/kotlin/...    unit tests + labelled evaluation
├── backend/                   🟩 Abhiraj: FastAPI (fallback + categorizer)
│   ├── app/
│   └── tests/
├── labelling/
│   ├── LABELLING.md           Labelling guide + category list
│   └── synthetic_samples.jsonl   Made-up examples only. Real data is NEVER committed
├── tools/                     labelling + redaction scripts
├── .github/
│   ├── workflows/ci.yml       Runs all tests on every PR
│   └── pull_request_template.md
└── .gitignore                 Blocks SMS data, secrets, build output
```

---

## 7. Timeline

The focused phase is about **14 days**: 12 planned plus 2 buffer days, because you're learning Kotlin and Git along the way. After that, work continues casually from the Phase 2 list.

### Day 0 (today): setup
- [ ] Install Git, Android Studio and Python 3.11+.
- [ ] Create the GitHub repo and push this plan as the first commit (see §9.2).
- [ ] Create the GitHub Project board and milestones (§9.6).
- [ ] Decide on the project name.

### Phase 1: focused build

| Day | Claude (app shell) | Abhiraj (brain) | Git skill you'll practise | Done when… |
|---|---|---|---|---|
| **1** | Opens PR: app shell with placeholder parser, export button | Kotlin tour (half a day). Review Claude's PR, walkthrough session, merge it | Reviewing a PR, leaving comments, merging | App runs on your phone and lists bank SMS |
| **2** | Answers questions about the shell | Export your SMS, collect 3–4 friends' redacted samples, label ~200, fix the category list | `.gitignore`, keeping data out of git | 200 labelled SMS on your laptop (not in git) |
| **3** | — | Design `ParsedTransaction`. Build the evaluation harness: load labels, run parser, print accuracy per field | First feature branch + PR of your own | Eval runs and shows 0% (nothing parses yet), which is correct |
| **4** | — | Non-transaction filter + templates for your own bank | Small, frequent commits | Your bank's transactions parse correctly |
| **5** | — | Templates for friends' banks + a generic low-confidence fallback | Rebasing on `main`, resolving a conflict | `is_transaction` ≥ 95% on your labels |
| **6** | Adds a settings screen + "unrecognized SMS" view | Privacy masker (reversible placeholders) + tests | Writing tests before code | No personal data survives masking in tests |
| **7** | Wires the app to call the fallback endpoint | FastAPI fallback service: LLM call + check that every extracted value appears in the SMS | Python CI job, secrets in `.env` | Unknown formats get parsed, invented values get rejected |
| **8** | — | Merchant cleanup (`ZOMATO*ORDER 8847` → Zomato) + person vs merchant detection | Opening issues for bugs you find | Merchant names look clean in the app |
| **9** | Category chip on each row + "change category" screen | Categorizer v1: rules + embeddings k-NN, `/categorize` endpoint | Releases and tags (dry run) | Every transaction shows a category |
| **10** | Phone-side cache of merchant → category | Learning from corrections + LLM fallback for unknown merchants | Code review on a bigger PR | A correction changes future transactions of that merchant |
| **11** | Monthly breakdown by category screen | Full evaluation report: accuracy per field and per category, share of SMS handled on-device | Writing a good README | Numbers you'd put on a resume |
| **12** | Release build config | Privacy review checklist (§11). Deploy backend | Tag `v0.1.0`, publish APK on GitHub Releases | Release live, shared with 10–20 friends |
| **13–14** | Fixes from feedback | Fixes from feedback, README with screenshots + numbers, devlog wrap-up | Hotfix branch → `v0.1.1` | Friends are using it |

### Phase 2: casual, one feature at a time
Pick whatever user feedback says matters most. Each is a separate issue and PR.
1. Hostel splits: detect payments to friends, track who owes whom
2. Subscription and recurring-payment detection (periodicity in time series)
3. Budgets and nudges
4. Self-learning templates: the LLM proposes a regex for a new format, you test it, cache it
5. Natural-language questions ("how much on food in November?") using safe text-to-SQL
6. Cloud backup and multi-device sync (Supabase with row-level security)

### Phase 3: ambitious
- Publish `parser-core` as an open-source library for Indian bank SMS parsing
- On-device categorization model (TensorFlow Lite), so no network is needed at all
- Writeup: how RBI's Account Aggregator framework would replace SMS parsing

---

## 8. Daily workflow

```
morning   git switch main && git pull                  get the latest code
          git switch -c feat/<today's-task>            new branch for today's work
during    code → test → commit (small, often)           every 30–60 min of progress
          ./gradlew :parser-core:test                  eval must not get worse
evening   git push -u origin feat/<task>               upload your branch
          open a pull request on GitHub                 fill in the PR template
          paste the PR link to Claude for review        fix what comes up
          merge when CI is green                        then delete the branch
          write docs/devlog/day-NN.md                   5–10 lines (template below)
```

**Devlog template** (`docs/devlog/day-03.md`):
```markdown
# Day 3: evaluation harness
**Built:** loader for labels.jsonl, field-level accuracy table
**Learned:** Kotlin sealed interfaces; why paise not Double
**Decision:** score only labelled fields (null = not scored), because…
**Numbers:** is_transaction 0% (parser is a stub; expected)
**Tomorrow:** HDFC + SBI templates
```
These notes become your README, your blog post, and the answers to "tell me about a challenge you faced".

---

## 9. Git and GitHub guide

### 9.1 One-time setup
```bash
git --version                                   # check Git is installed
git config --global user.name  "Abhiraj"
git config --global user.email "you@example.com"   # same email as your GitHub account
git config --global init.defaultBranch main
git config --global pull.rebase true            # cleaner history when pulling
```
**Authentication:** the easiest route is the GitHub CLI:
```bash
gh auth login        # choose GitHub.com → HTTPS → login with browser
```
(Alternative: set up an SSH key. Search "GitHub add SSH key" for the official guide.)

> 💡 You're a student: the **GitHub Student Developer Pack** gives you GitHub Pro free, which unlocks branch protection on private repos and more Actions minutes.

### 9.2 Create the repo (Day 0)
```bash
mkdir kharcha && cd kharcha
git init
mkdir docs && mv ~/Downloads/PROJECT_PLAN.md docs/
echo "# Kharcha" > README.md
git add .
git commit -m "docs: add project plan"
gh repo create kharcha --public --source=. --push
```
**Public or private?** Go **public from day 1**. It's what recruiters see, branch protection is free on public repos, and it forces good habits: real SMS data must *never* enter the repo anyway (§11).

### 9.3 The mental model
```
working directory  ──git add──▶  staging area  ──git commit──▶  local repo  ──git push──▶  GitHub
     (your files)                (what goes in                  (history on         (shared
                                  the next commit)               your laptop)        copy)
```
- A **commit** is a snapshot with a message. Make many small ones.
- A **branch** is a movable label pointing at a commit. Work on branches; `main` is always working.
- A **pull request (PR)** is a request to merge a branch into `main`, with review and CI checks.

### 9.4 Branch naming
| Prefix | Use for | Example |
|---|---|---|
| `feat/` | New feature | `feat/hdfc-templates` |
| `fix/` | Bug fix | `fix/sbi-date-parsing` |
| `test/` | Tests or eval only | `test/eval-harness` |
| `docs/` | Docs, devlog | `docs/day-03-devlog` |
| `chore/` | Setup, deps, CI | `chore/github-actions` |

### 9.5 Commit messages (Conventional Commits)
```
<type>(<scope>): <what changed, imperative, ≤ 72 chars>

<optional body: WHY you made the change>
```
Good:
```
feat(parser): add HDFC UPI debit and credit templates
fix(parser): accept masked refs like <NUM_1> in SBI template
test(eval): score only labelled fields
```
Bad: `update`, `fixed stuff`, `final final v2`.

### 9.6 Issues, project board and milestones
- **Milestones:** `v0.1 MVP` (Days 1–14), `v0.2` (Phase 2).
- **Labels:** `app-shell`, `parser`, `ai`, `backend`, `infra`, `bug`, `good-first-task`.
- **Issues:** one per row of the timeline table. Link each PR to its issue by writing `Closes #12` in the PR description, and GitHub closes the issue when the PR merges.
- **Project board** (GitHub Projects): columns `Todo → In progress → In review → Done`.

### 9.7 Pull requests
Create `.github/pull_request_template.md`:
```markdown
## What
<!-- one or two sentences -->

## Why
<!-- link the issue: Closes #__ -->

## How I tested
- [ ] `./gradlew :parser-core:test` passes
- [ ] Eval accuracy did not drop (paste the table if it changed)
- [ ] No SMS data, keys, or secrets in this diff

## Questions for the reviewer
```
**Reviewing Claude's PRs (practice for real teams):**
- Read the diff file by file. Comment on any line you don't understand: "what does `goAsync()` do?" is a perfectly good review comment.
- Check out the branch and run it: `gh pr checkout <number>`.
- Approve only when you could explain the code to someone else.

### 9.8 How Claude's code gets into your repo
- **Option A (recommended, closest to a real team):** connect your GitHub repo to our conversation. Claude pushes a branch and opens a PR; you review it on GitHub, comment, and merge.
- **Option B:** Claude sends a zip. You create a branch, copy the files in, commit, push and open the PR yourself. That's more Git practice, but less realistic.

### 9.9 CI with GitHub Actions
Create `.github/workflows/ci.yml` (on Day 3, once you have tests):
```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  parser:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - run: ./gradlew :parser-core:test

  backend:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: backend } }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - run: pytest

  android:
    runs-on: ubuntu-latest        # GitHub's Ubuntu runners include the Android SDK
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - run: ./gradlew :app:assembleDebug
```
Then protect `main`: **Settings → Branches → Add rule** → require a pull request before merging, and require the CI checks to pass. Now nothing broken can reach `main`, not even from you.

### 9.10 Releases
```bash
git switch main && git pull
git tag -a v0.1.0 -m "First release: parsing + categorization"
git push origin v0.1.0
gh release create v0.1.0 app-release.apk --title "v0.1.0" --notes "First public build"
```
Use **semantic versioning**: `MAJOR.MINOR.PATCH` (bug fix → `0.1.1`, new feature → `0.2.0`).

### 9.11 Everyday commands
| Task | Command |
|---|---|
| What changed? | `git status` · `git diff` · `git diff --staged` |
| Stage part of a file | `git add -p` |
| History, compactly | `git log --oneline --graph --all` |
| Switch / create branch | `git switch <b>` · `git switch -c <b>` |
| Update your branch with latest main | `git fetch && git rebase origin/main` |
| Undo unstaged changes in a file | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
| Fix the last commit message | `git commit --amend` (only before pushing) |
| Park work temporarily | `git stash` · `git stash pop` |
| Undo a pushed commit safely | `git revert <commit>` |

### 9.12 Mistakes you'll make (everyone does) and fixes
- **Merge conflict:** Git shows `<<<<<<<` / `=======` / `>>>>>>>` markers. Edit the file to the version you want, delete the markers, `git add` it, then continue (`git rebase --continue`).
- **Committed to `main` by accident (not pushed yet):** `git switch -c feat/x` (the work comes with you), then `git switch main && git reset --hard origin/main`.
- **Committed a secret or API key:** **revoke the key immediately** in the provider's dashboard. Deleting it in a new commit isn't enough, because it's still in history.
- **Committed SMS data:** if not pushed, `git reset HEAD~1`. If pushed, tell Claude before doing anything else. Rewriting history is possible but needs care.
- **Never** use `git push --force` on `main`. On your own feature branch, use `--force-with-lease` (only after a rebase).

---

## 10. Evaluation and targets

The labelled dataset (~200 SMS from Day 2, growing over time) is the ground truth. Every PR that touches the parser must show the eval doesn't get worse.

| Metric | What it measures | v0.1 target |
|---|---|---|
| `is_transaction` accuracy | Correctly separates transactions from OTPs, offers etc. | ≥ 98% |
| Amount accuracy | Exact match, in paise | ≥ 99% |
| Direction accuracy | Debit vs credit | ≥ 99% |
| Account / reference / date | Field-level exact match | ≥ 95% |
| On-device share | Transactions parsed without the LLM | ≥ 90% |
| Fallback verified rate | LLM answers that pass the grounding check | Track it |
| Category accuracy (top-1) | Against your labels | ≥ 85% |
| Correction learning | After 1 correction, same merchant is right next time | 100% |

Keep a results table in the README and update it at each release. Showing how the numbers improve over time is strong resume material.

---

## 11. Privacy rules

These are non-negotiable, and good interview material.

1. **Raw SMS never leave the phone.** Only masked text (fallback) and merchant names (categorization) do.
2. **The backend refuses unmasked text** (phone numbers, UPI IDs, long digit runs), as a second line of defence.
3. **Only the last 3–4 digits** of an account are ever stored.
4. **No SMS data in git, ever,** not even masked. Real labels live in a git-ignored folder. Only synthetic samples are committed.
5. **API keys** live in `.env` (backend) and `local.properties` (app), both git-ignored.
6. **Friends' samples:** ask permission, run the redaction script on *their* laptop, delete the samples when no longer needed.
7. **Day 12 checklist:** search the git history for 10-digit numbers and `@` UPI IDs before making the release.

**.gitignore essentials:**
```gitignore
# build output
.gradle/
build/
local.properties
.idea/
__pycache__/
.venv/
# secrets
.env
*.keystore
# personal data: real SMS never enter git
labelling/private/
*.jsonl
!labelling/synthetic_samples.jsonl
```

---

## 12. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Bank SMS formats vary more than expected | High | Labelled eval set, generic fallback, LLM fallback |
| Banks change their wording later | Medium | Eval catches it, LLM fallback covers it until you add a template |
| Android learning curve slows you down | Medium | Claude builds the shell; walkthrough session; you work mostly in pure Kotlin |
| LLM invents values | Medium | Grounding check: every value must appear in the SMS |
| LLM free tier limits or cost | Low | Most SMS handled by templates; cache merchant → category on the phone |
| Play Store won't allow SMS permission | Certain | Sideload via GitHub Releases |
| Scope creep | High | Anything not in Phase 1 goes into a Phase 2 issue, not into today's branch |
| Personal data leaks into the repo | Medium | `.gitignore`, PR template checkbox, Day 12 history scan |

---

## 13. Resume and interview prep

**Resume bullets (fill in your real numbers at the end):**
- Built a privacy-preserving SMS transaction parser for Indian banks in Kotlin, achieving **[X]%** field-level accuracy on **[N]** labelled messages across **[B]** banks, with **[Y]%** parsed fully on-device.
- Designed an LLM fallback with masking and grounding verification, rejecting **[Z]%** of model outputs that contained values not present in the source text.
- Built a transaction categorizer (rules → embedding k-NN → LLM) with learning from user corrections, reaching **[C]%** top-1 accuracy; shipped to **[U]** users via GitHub Releases with CI on every PR.

**Questions to be ready for:**
- Why parse on-device instead of sending SMS to a server?
- Why store money as paise in a `Long`?
- How do you know your parser is correct? What happens when a bank changes its format?
- How do you stop the LLM from making up an amount?
- How does deduplication work? What breaks it?
- Why k-NN on embeddings for categories rather than training a classifier?
- How would this work at 1 million users? What would you change?
- What would you do differently if you started again? (Your devlog will answer this.)

---

## 14. Learning resources

**Kotlin**
- Kotlin tour: kotlinlang.org/docs/kotlin-tour-welcome.html
- Kotlin Koans: small exercises in the browser (search "Kotlin Koans")

**Android** (for understanding the shell)
- *Android Basics with Compose* (free, Google): developer.android.com/courses. Units 1–2 are enough.

**Git and GitHub**
- *Pro Git* book (free): git-scm.com/book. Chapters 1–3 cover 90% of daily use.
- GitHub Skills (interactive courses inside GitHub): skills.github.com
- Learn Git Branching (visual, in the browser): learngitbranching.js.org
- "Oh Shit, Git!?!": ohshitgit.com, for when something goes wrong
- Conventional Commits: conventionalcommits.org

**Backend and AI**
- FastAPI tutorial: fastapi.tiangolo.com/tutorial
- Sentence-Transformers docs: sbert.net

---

*This plan is a living document. When reality differs from the plan, update it in a PR, so the history shows how the project actually evolved.*
