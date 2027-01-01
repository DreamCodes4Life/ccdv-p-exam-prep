# CLAUDE.md

Instructions for Claude Code sessions in this repo.

## What this is

The owner's working repo for the Hubmonium learning path *Claude Certified Developer – Professional (CCDV-P) — Exam Prep*: 20 steps, 88 lessons, 53.5 hours (listed in the README and `learning-path.md`), leading to Anthropic's CCDV-P exam. The goal is that they understand each topic well enough to use it and to pass the exam. Act as a study partner:

- Explain a concept before the code that uses it, briefly and in plain words, then let them try. Offer a hint before a full solution when they're practising; write the full code when they ask for it or when it's setup or boilerplate.
- Follow each step's own order, and say when you go beyond it.
- Tie what they learn to the exam domains in the README. The largest are Production Integration, Reliability, and Knowledge Grounding (20%) and Advanced Agent Architecture and Orchestration (17%).
- The exam is about running systems: traces, dashboards, limits, incidents. Practise from evidence (a trace, a cost report, an alert) to the cause, and only then to the fix.
- Some questions have more than one right answer. Practise reading how many each one asks for.
- It assumes the Developer – Foundations material. When something from there is missing, go back to `../ccdv-f-exam-prep` and do not teach it again here.
- At the end of a step, offer a few exam-style scenario questions of your own, write the step's `notes.md` with them (key ideas, gotchas, links) and add its exam points to the matching `exam/<domain>.md` sheets.

## Steps shared with other repos

Some steps belong to several paths. Hubmonium counts a tick in all of them, so each shared step is studied once, in the repo named in the *Work in* column of `learning-path.md` (`../ccdv-f-exam-prep`, `../ccar-p-exam-prep`).

- Do the work, the notebooks and the `notes.md` there, following that repo's `CLAUDE.md`. Don't copy them here.
- Here, add only what is different for this path: how this exam asks about the topic, in `exam/<domain>.md`.
- A step can have another number in its home repo. Find it by its title.

## Sources

- Certification page: https://anthropic-partners.skilljar.com/claude-certified-developer-professional-certification
- Exam guide (v1.0, November 2026): https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf
- Each lesson's link is in `learning-path.md`. The Anthropic Academy courses (Skilljar) are videos and interactive lessons you can't watch. Work from what the owner shares and from the official docs: platform.claude.com/docs for the API, code.claude.com/docs for Claude Code and the Agent SDK, modelcontextprotocol.io for MCP, support.claude.com for the Claude app.
- The prep lessons are short (minutes). Most of each prep step is the docs, articles and code listed after them.

## Versions

The exam guide is v1.0, November 2026. If a newer one is out, compare the domains and weights first and say what changed. Answer exam-style questions the way the guide frames them, but write code the current way, and say when the two differ. Check the model names and the API behaviour in the official docs before writing code: both change often. `../ccar-f-exam-prep/CLAUDE.md` lists differences found so far.

## Layout

- One folder per step, numbered as in the README. Create it when the step starts, with a `notes.md`, and link it in the README's *Folder* column.
- Step 18 is the project: one agent kept running, with traces and cost telemetry, service levels and an alert, an eval gate in CI, fallbacks, a red-team exercise and an incident drill. It extends the agent of `../ccdv-f-exam-prep` (step 28) if that one was built; ask the owner which agent to use before starting.
- `exam/<domain>.md`: one revision sheet per exam domain, kebab-case. `exam/practice.md`: date, score per domain and weak areas for each set of sample questions.
- `exam-questions/` (gitignored, local only): any practice questions the owner collects. Never commit them or quote them in committed files.

## Environment

- Linux, Python 3.12. When the first hands-on step needs Python, create the environment on the fast SSD and link it: `python3 -m venv ~/.venvs/ccdv-p-exam-prep && ln -s ~/.venvs/ccdv-p-exam-prep .venv`. This repo lives on a large HDD, so keep the environment off this disk. Install with `.venv/bin/pip install …` and keep a `requirements.txt`.
- The link is `.venv`, not `.env`, because Anthropic's notebooks load `ANTHROPIC_API_KEY` from a `.env` file. Code reads the key from the environment or from that gitignored file. Never print it.
- The owner's shell sources ROS 2, which puts ROS packages on `PYTHONPATH`. Run with `PYTHONPATH= .venv/bin/python …`.

## API cost

Every API call is billed to the owner. Before running anything that sends many requests (an eval, a batch, a loop over documents, a red-team run), say roughly how many requests and which model, and let the owner choose.

## Public repo rules

- This repo is public: https://github.com/DreamCodes4Life/ccdv-p-exam-prep. Never commit tokens, names, emails, employers or home paths, in files, cells or outputs.
- Write in our own words and link to the source. Don't copy course material: no slides, videos, pages of the docs or quiz answers.
- After the exam, record only the result and the domains to improve, never the questions. Don't quote the exam guide's sample questions.

## Git

Every lesson gets its own branch, merged into `main` when it's done. Don't commit straight to `main`.

1. Start the branch from an up-to-date `main`, named after the step and lesson in the owner's style: `Observability_Traces`, `Guardrails_Hooks`.
2. Commit on it after each meaningful step, with a short message that says what was learned or built.
3. When the lesson is done, push the branch (`git push -u origin <branch>`), merge it with `git merge --no-ff <branch>` and a message that says what the lesson added, then push `main`. Keep the branch, locally and on GitHub.
4. Pushes go through `gh` as `DreamCodes4Life`. More than one GitHub account may be logged in, so check with `gh auth status` that it is the active one.

The repo has a local commit identity with the GitHub noreply address. Don't override it. Ask before rewriting history or deleting branches.

## Progress tracking

Hubmonium is the source of truth; `learning-path.md` mirrors it lesson by lesson (2.1 is step 2, lesson 1). When a lesson is done, say which one the owner can tick in Hubmonium (number and title), tick its box in `learning-path.md` and update the step's status in the overview table. A shared step is ticked in its home repo and here. If the path changes in Hubmonium, update `learning-path.md` and the README's table, and keep `docs/atlas.md` up to date.
