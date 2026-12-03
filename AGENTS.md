# stevencarpenter

This is the GitHub profile repository of `stevencarpenter`. GitHub shows `README.md` on the profile page. `scripts/project_activity.py` reads commit and tag history from the GitHub GraphQL API for each repository in its `PROJECTS` list. It then writes one weekly activity strip per repository as an SVG and rewrites the project table in `README.md`.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

## Commands

    python3 -m unittest discover -s scripts                       # unit tests, under 1 second, no network
    GITHUB_TOKEN=$(gh auth token) python3 scripts/project_activity.py  # regenerate the table and the SVGs

The unit tests are the check for a change. The second command needs network and a GitHub token. It calls the GitHub API and rewrites `README.md` and `assets/activity/`.

## Layout

- `scripts/project_activity.py`: the generator. `PROJECTS` sets the repositories and their row order. `WEEKS` sets the window length.
- `scripts/test_project_activity.py`: `unittest` tests for the pure functions. They import the module by name, so run them with `-s scripts`.
- `assets/activity/`: generated SVGs. One per repository, plus `months.svg` (the month axis) and `legend.svg`.
- `.github/workflows/project-activity.yml`: runs the generator every day at 09:17 UTC and on manual dispatch. It commits any change as `chore: update project activity` and pushes it to the branch of the run. The scheduled run uses `main`. A manual run uses the selected branch.

## Rules

- Do not edit the text between `<!-- project-activity:start -->` and `<!-- project-activity:end -->` in `README.md`, or the SVGs in `assets/activity/`, by hand. The next workflow run overwrites them. Change the generator instead.
- Keep both markers in `README.md`, the start marker first. The generator exits with an error without them.
- The generator writes files but never deletes them. When you remove a repository from `PROJECTS`, delete its SVG in `assets/activity/`.
- The workflow pushes to `main` most days. Fetch and rebase on `origin/main` before you push.
- Do not start the workflow by hand or push to `main`. Open a pull request.
- Use the Python standard library only. The workflow runs the system `python3` and installs no packages.
