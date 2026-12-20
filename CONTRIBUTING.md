# Contributing

Thanks for taking a look at this repository. Because this is Divyansh Gupta's personal GitHub profile repository, please open an issue before making substantial changes to profile copy, layout, or personal links. Bug fixes for the automation scripts, broken link reports, and workflow improvements are welcome.

## Repository Layout

- `README.md` — Public GitHub profile rendered on the user profile page.
- `PROJECT-LINKS.md` — Reference list of featured project demo URLs.
- `SETUP.md` — Setup notes for GitHub Actions and the WakaTime integration.
- `assets/` — Custom SVGs, artwork, and skill icons.
- `profile-3d-contrib/` — Generated 3D contribution chart SVG.
- `.github/scripts/update_waka.py` — Python 3 script that refreshes WakaTime language stats in `README.md`.
- `.github/workflows/` — Scheduled GitHub Actions workflows:
  - `waka-readme.yml` (WakaTime stats on `main`)
  - `profile-3d.yml` (3D contribution chart on `main`)
  - `snake.yml` (contribution snake SVGs on the `output` branch)

## Local Setup

This repository has no package manager, build step, or third-party dependencies.

- **Python**: Python 3 (standard library only) is required to run or syntax-check `.github/scripts/update_waka.py`.
- **GitHub Actions**: Scheduled workflows run on `ubuntu-latest` using the built-in `GITHUB_TOKEN` and the `WAKATIME_API_KEY` repository secret.

Clone the repository:

```bash
git clone https://github.com/Divyanshgupta2580/Divyanshgupta2580.git
cd Divyanshgupta2580
```

## Checks & Verification

There is no automated test suite, linter, or bundler configured in this repository. Before opening a pull request, run the relevant checks locally:

- **Syntax-check the WakaTime updater**:
  ```bash
  python3 -m py_compile .github/scripts/update_waka.py
  ```
- **Verify Markdown & assets**: Preview `README.md` on GitHub (or in your editor) to ensure tables, HTML blocks, external badges, and relative `./assets/` paths render correctly.
- **Avoid editing generated content directly**:
  - Do not manually edit content between `<!--START_SECTION:waka-->` and `<!--END_SECTION:waka-->` in `README.md`; it is regenerated daily by `waka-readme.yml`.
  - Do not manually edit `profile-3d-contrib/profile-night-rainbow.svg`; it is regenerated daily by `profile-3d.yml`.
- **Workflow changes**: Keep third-party GitHub Actions pinned to full commit SHAs with version comments and request only the minimal required permissions.

## Commit Style

Use concise, imperative commit messages with a Conventional Commits prefix when appropriate:

- `docs:` — documentation, README, or community file changes
- `fix:` — bug fixes in workflows or `.github/scripts/update_waka.py`
- `chore:` — maintenance, asset updates, or action SHA bumps

Examples:

- `docs: fix broken project link in README`
- `fix: handle WakaTime 202 retry timeout gracefully`
