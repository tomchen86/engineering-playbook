# engineering-playbook

[繁體中文](README.zh-TW.md)

A way of working for one person building software with AI agents, plus a starter repository you can copy as it is. It is not tied to any programming language.

| Path | Contents |
|---|---|
| [`PLAYBOOK.en.md`](PLAYBOOK.en.md) | The requirements of this system: what each practice has to guarantee, why, and when to change it (chapters 0–7). Read it when you change the system or adopt it for the first time, not for daily work. Translated from [`PLAYBOOK.md`](PLAYBOOK.md) (Chinese) |
| [`starter/`](starter/) | A model starting repository. Copy the whole folder for a new project |
| [`tests/`](tests/) | Self-tests for `trace_check.py`, `spec-check.sh` and the starter's settings |

## Day to day, you do only two things

Once you have decided what to build (opened the issue, ordered the roadmap), every feature that changes behavior needs only two decisions from you:

1. **Approve the spec.** After the spec author opens the draft PR, read the diff of the spec in it. If you agree, run the push command it prepared and type your SSH passphrase.
2. **Merge.** Read the reviewer's report, then run the merge command it prepared.

A PR that does not change behavior (typos, docs, refactors, dependency bumps) needs only the second. Agents cannot do either of these: they use a bot account, which can neither push the approved version nor merge. All other Git work, including syncing, comparing and preparing commands, is done by agents following `skills/`. If there are `(manual)` requirements, you also check them on a real device before a release (chapter 1).

## Starting a new project

You can hand this section straight to an agent. Open a session in the new project's folder and say one line, for example:

> Create the project by following "Starting a new project" in `<path to this repo>/README.md`. The project is: <one sentence>.

When you migrate an existing product, add: migrate from <commit> of <path>. The agent must stop and show you before it pushes, creates a GitHub repository or changes any GitHub setting. Only you can sign in to accounts in the browser and type the SSH passphrase. Until the bot is set up in step 8, everything here runs under your account; after that, every agent uses the bot (Roles in `AGENTS.md`).

1. Copy the starter and create the git repository:
   ```bash
   cp -R starter ../my-app && cd ../my-app && git init -b main
   ```
2. Chapter 0: confirm that this is a product you will maintain for a long time (the starter is designed for that level), fill in `docs/adr/0001-follow-engineering-playbook.md`, and record the commit of this playbook.
3. Choose the stack: fill in `scripts/check.sh` (test results go to `reports/junit/` as JUnit XML) and add the toolchain's setup steps to `.github/workflows/ci.yml`. If there is no app yet (for example, you start from an empty folder and move the code in later), replace the tools section with a single `echo` line for now, and keep the `trap` near the top of the file.
4. Fill in the project description and commands in `README.md` and `AGENTS.md`. Acceptance tests go in `tests/acceptance/` by default, which already has a `.gitkeep`. Change the Acceptance tests line in `AGENTS.md` only if the test tool cannot find them there (for example, a monorepo where each app has its own test configuration). Symlink `skills/` to the place where your agent tool reads skills (chapter 1). The spec check used in review needs Git 2.43 or later.
5. When you migrate an existing product: record the source path and commit in ADR 0001, and add a Migration section to `AGENTS.md`. It says where the spec author finds the old specs (for reference only; confirm them against the existing code and tests) and which code the implementer may refer to (move only what the spec requires).
6. Create the GitHub repository, push, and run `bash scripts/setup-github.sh`. At this point gh is still signed in as you by default.
7. Write the goal and the Not doing section of `docs/roadmap.md`.
8. Set up the two identities (chapter 3, point 2): agents always use the bot, and you do by hand what only you can do.
   - Add the bot as a collaborator, then accept the invitation as the bot.
   - First, sign in to a separate gh configuration that only you use: `GH_CONFIG_DIR=~/.config/gh-owner gh auth login`. From then on, merging and `setup-github.sh` use it.
   - Then make the bot gh's default (`gh auth login`, signing in as the bot in the browser), and sign your account out of the default configuration: `gh auth logout -u <your account>`. Otherwise an agent can switch back to you with `gh auth switch`.
   - Run `gh auth setup-git` once, so that git also uses the bot over https. Otherwise git takes your account from the system's credential store (for example, the macOS keychain).
   - Add a remote to the project that uses your SSH key: `git remote add owner git@github.com:<your account>/<repo>.git`. The key must have a passphrase, and must not be added to ssh-agent or the keychain, so that every push asks you for it.
   - Run the six permission checks in chapter 3. Create a GitHub Project only if you need one (chapters 1 and 3).
9. When the first feature starts, write the first spec by following the workflow in chapter 1.

You can also push `starter/` as a repository of its own and mark it as a template repository on GitHub, then start new projects with `gh repo create my-app --template <owner>/<repo> --clone`. The starter's CI does not run in the template repository itself.

## Changing this playbook

- When you change a guarantee or a decision (what must hold, and why), update the matching chapter of `PLAYBOOK.md` in the same commit. When you change only the wording of commands or steps, change only the skills or scripts.
- Self-tests: `python3 -m unittest discover -s tests -v`. CI runs them too.
- Projects that were already copied do not update on their own. Once there are at least two projects and the same file has been changed twice, turn the CI into a reusable workflow: each project's CI calls the workflow in this repository, so one change reaches them all.

## Credits

[Claude](https://claude.com/claude-code) translated the English version from the Chinese original.
