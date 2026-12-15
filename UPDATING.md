# How to post an update

Use this each week (or whenever an app changes). There are three ways to do it. Pick whichever is easiest.

The online version at https://houjok2.github.io/hujo-apps/ updates by itself a minute or two after a change reaches GitHub. If you add a new app or engine, also add it to the welcome page, `index.html` at the top of the repo.

## Option A: ask Claude (easiest)

In the Claude desktop app's Code tab, open this repo's folder and say something like:

> Pull the latest Hujo Cut and Hujo Sound artifacts into this repo, add what changed to CHANGELOG.md, and push it to GitHub.

Claude copies the newest version of each app into its folder, writes the update log entry, and pushes. Check the log entry before it's pushed.

## Option B: GitHub website (no Terminal)

1. Get the app's newest files from Claude (download the artifact's page, plus any extra files it has).
2. On GitHub, open the app's folder (for example `apps/hujo-cut`).
3. Click **Add file → Upload files**, drag in the new `index.html` (and any changed files), and commit. Files with the same name are replaced.
4. Open `CHANGELOG.md`, click the pencil icon, and add what changed under **Unreleased** (there's a template at the top of the file).
5. When you're ready to call it a release, rename **Unreleased** to today's date (`YYYY-MM-DD`) and add a new empty **Unreleased** section above it. Commit.

## Option C: Terminal

From the repo folder:

```bash
git pull
# replace the changed files, edit CHANGELOG.md, then:
git add -A
git commit -m "Weekly update: Hujo Cut, Hujo Sound"
git push
```

## Adding a new app or engine version

1. Make a new folder: `apps/<app-name>/` for apps, `engine/hujo-engine-<number>/` for engines.
2. Put the app's `index.html` and any other files in it.
3. Copy a README from a similar app's folder and edit it.
4. Add a row for it to the table in the main `README.md`.
5. Add an **Added** entry for it in `CHANGELOG.md`.
6. If it bundles someone else's code, fonts or models, add them to `THIRD_PARTY_NOTICES.md`.

## Before every update, check:

- No passwords, API keys or tokens in the files.
- No personal information you don't want public (full name, address, school, email).
- Any new third-party code, fonts or images are allowed to be shared, and are listed in `THIRD_PARTY_NOTICES.md`.
