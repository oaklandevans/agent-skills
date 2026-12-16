# agent-skills

My personal [Agent Skills](https://agentskills.io), in one repo, shared by
every coding agent I use: **Claude Code**, **GitHub Copilot** and **opencode**.
Nothing here is specific to one vendor.

## Setup (once per machine)

```bash
git clone https://github.com/oaklandevans/agent-skills.git ~/.agents/skills
~/.agents/skills/install.sh
```

| Agent | Where it reads skills | How this repo gets there |
|---|---|---|
| GitHub Copilot (CLI, VS Code, JetBrains) | `~/.agents/skills` | the clone itself |
| opencode | `~/.agents/skills` | the clone itself |
| Claude Code | `~/.claude/skills` | one symlink per skill, made by `install.sh` |

If you clone somewhere else, `install.sh` links `~/.agents/skills` to the
clone, as long as that path doesn't already exist.

## Updating

```bash
cd ~/.agents/skills && git pull && ./install.sh
```

Re-running `install.sh` is safe. It links new skills and removes links to
deleted ones.

## Adding a skill

1. Create `<skill-name>/SKILL.md` at the repo root. The folder name must
   equal the `name` in the frontmatter.
2. Run `./install.sh --check` to validate it, then `./install.sh`.
3. Commit on a branch and open a pull request. Changes go through PRs,
   not straight to `main` (see [`AGENTS.md`](AGENTS.md)).

The [`writing-portable-skills`](writing-portable-skills/SKILL.md) skill has
the full rules. Ask any agent to "add a skill to my agent-skills repo" and it
will follow them.

## Skills from other repos

Some skills are copied from other public repos instead of written here. They
are listed in [`upstream.txt`](upstream.txt), and each copied folder has the
original `LICENSE` and an `UPSTREAM.md` that links to the exact source commit.

To pull in their latest versions, run this on a branch, review the diff and
open a pull request:

```bash
./sync-upstream.sh
```

Nothing syncs on a schedule. If you'd rather have GitHub do the work, run
the [`sync-upstream.yml`](.github/workflows/sync-upstream.yml) workflow by
hand from the Actions tab: it opens a pull request when something changed. It
needs **Allow GitHub Actions to create and approve pull requests** turned on
in the repo's Settings → Actions → General, and you'll have to approve the
PR's Check run before it can merge.

Don't edit those folders by hand: the next sync overwrites them. To add
another skill, add a line to `upstream.txt` (only for licenses that allow
copying, such as MIT or Apache 2.0) and run the script.

The script changes two things in the copies:

- It leaves out files the source repo marks as not needed at run time
  (`export-ignore` in its `.gitattributes`), such as demo images.
- It removes `SKILL.md` frontmatter fields outside the standard set (`name`,
  `description`, `license`, `compatibility`, `metadata`), such as
  `disable-model-invocation`. Some agents honor those fields and others
  ignore them, so removing them makes a skill behave the same in every
  agent. Each `UPSTREAM.md` lists the fields removed from that skill.
  `./install.sh --check` rejects any non-standard field that is left.

## Keep private info out (this repo is public)

Never commit secrets, personal details, home-directory paths or
client/employer information. [`AGENTS.md`](AGENTS.md) has the full checklist,
and every agent working in this repo reads it before committing. Claude Code
reads it through the `CLAUDE.md` link.

`install.sh` also turns on a pre-commit hook that blocks commits containing
likely secrets, email addresses, home paths, private IPs or files like `.env`
and `*.pem`. Scan the whole repo any time, including new files you haven't
staged yet, with:

```bash
.githooks/pre-commit --all
```

If it flags a line that is safe, add `privacy-check: allow` to that line. If
the line is in a skill copied from another repo, list it in
[`.githooks/privacy-allow.txt`](.githooks/privacy-allow.txt) instead, because
the next sync would overwrite the comment.

The same check (`./install.sh --check`) runs on GitHub for every pull request
and push to `main` ([`check.yml`](.github/workflows/check.yml)), so it still
catches problems from a machine where the hook isn't turned on.

## Using skills in a single project instead

To pin skills to one repo (for teammates or cloud agents), copy the skill
folder into that project's `.agents/skills/`. Copilot and opencode read that
folder. Claude Code reads `.claude/skills/`, so add a symlink there too.

## Skills

| Skill | What it does |
|---|---|
| [accessibility](accessibility/SKILL.md) | Audit and fix accessibility against WCAG 2.2: keyboard use, screen readers, contrast, forms and focus (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [angular-developer](angular-developer/SKILL.md) | Modern Angular code and architecture: signals, forms, DI, routing, SSR, testing (from [angular/skills](https://github.com/angular/skills)) |
| [angular-new-app](angular-new-app/SKILL.md) | Create a new Angular app with the Angular CLI (from [angular/skills](https://github.com/angular/skills)) |
| [best-practices](best-practices/SKILL.md) | Check security, browser compatibility and code quality against current web best practices (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [blast-radius](blast-radius/SKILL.md) | Before a change ships, find what it could break outside the diff, and prove the fact it's safe because of by running real code (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [brainstorming](brainstorming/SKILL.md) | Pin down requirements and design through questions before building a feature, then write a spec (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [core-web-vitals](core-web-vitals/SKILL.md) | Find and fix LCP, INP and CLS problems using field and lab measurements (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [executing-plans](executing-plans/SKILL.md) | Work through an implementation plan task by task in the current session (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [finishing-a-development-branch](finishing-a-development-branch/SKILL.md) | Check tests pass, then choose whether to merge, open a PR, keep or discard a finished branch (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [frontend-design](frontend-design/SKILL.md) | Visual design direction for new or reworked UI: aesthetics, typography, avoiding templated defaults (from [anthropics/skills](https://github.com/anthropics/skills)) |
| [how](how/SKILL.md) | Explain how part of the codebase works, or where new code should live, through a read-only exploring subagent (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [performance](performance/SKILL.md) | Make pages load faster: measure first, then fix what slows loading and rendering (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [playwright-expert](playwright-expert/SKILL.md) | Write and fix Playwright end-to-end tests: page objects, fixtures, API mocking, CI, flaky tests (from [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills)) |
| [principle-boundary-discipline](principle-boundary-discipline/SKILL.md) | Validate data and handle errors where it enters the system, trust types inside, and keep business logic in pure functions (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [principle-type-system-discipline](principle-type-system-discipline/SKILL.md) | Make the compiler reject impossible states: distinct types for look-alike primitives, external data parsed at the boundary, types derived from schemas (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [receiving-code-review](receiving-code-review/SKILL.md) | Check review feedback is technically right before acting on it (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [requesting-code-review](requesting-code-review/SKILL.md) | Get finished work reviewed against its plan before merging (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [seo](seo/SKILL.md) | Improve search visibility: meta tags, structured data, sitemaps and crawlability (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [subagent-driven-development](subagent-driven-development/SKILL.md) | Run an implementation plan with a fresh subagent per task and a review after each. Holds the scripts `executing-plans` also uses (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [systematic-debugging](systematic-debugging/SKILL.md) | Find the root cause of a bug, test failure or unexpected behavior before proposing a fix (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [technical-writing](technical-writing/SKILL.md) | Writing standard for docs, READMEs, PR descriptions and commit messages: one kind of doc at a time, short plain sentences, nothing open to two readings (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [test-driven-development](test-driven-development/SKILL.md) | Write a failing test first, then the code to make it pass, for any feature or bugfix (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [typescript-best-practices](typescript-best-practices/SKILL.md) | TypeScript rules with examples: discriminated unions, branded types, no `as` casts, exhaustive switches, types derived from schemas (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [unslop](unslop/SKILL.md) | Remove AI tells from any writing: filler, hedging, stock vocabulary, dashes, decorative formatting (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [using-git-worktrees](using-git-worktrees/SKILL.md) | Set up an isolated git worktree before feature or plan work (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [verification-before-completion](verification-before-completion/SKILL.md) | Run the checks and read their output before claiming work is done, fixed or passing (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [viewing-ui-changes](viewing-ui-changes/SKILL.md) | Open the app in a browser after a UI change: screenshots at phone, tablet and desktop widths plus console errors, failed requests and overflow, using the project's own Playwright. Installs nothing |
| [web-quality-audit](web-quality-audit/SKILL.md) | Audit a site's performance, accessibility, SEO and best practices with Lighthouse, then hand each problem to the focused skill (from [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills)) |
| [why](why/SKILL.md) | Explain why code is the way it is from the commits and PR discussions behind it, citing what the authors wrote and marking guesses as guesses (from [pstack](https://github.com/cursor/plugins/tree/main/pstack)) |
| [writing-concise-ui-tech-designs](writing-concise-ui-tech-designs/SKILL.md) | Write a concise UI tech design doc, or condense an existing one, into seven fixed sections holding only what an engineer needs to build, integrate and test the feature |
| [writing-plans](writing-plans/SKILL.md) | Turn a spec into a step-by-step implementation plan before touching code (from [obra/superpowers](https://github.com/obra/superpowers)) |
| [writing-portable-skills](writing-portable-skills/SKILL.md) | Rules for adding skills to this repo so they work in every agent |
