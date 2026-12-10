# Legends of Ixia — Quartz Site

This repo builds the Legends of Ixia wiki from an Obsidian vault and publishes it with Quartz v5 + GitHub Pages.

- **Live site:** https://scamemailco-alt.github.io/Legends-Of-Ixia/
- **Source vault:** `D:\DocumentsD\D&D Stuff`
- **Branch that deploys:** `v5`
- **Deploy pipeline:** GitHub Actions → GitHub Pages (`.github/workflows/deploy.yml`)

## The normal update loop

After editing notes in Obsidian, do this from `C:\Users\wesle\quartz`:

    npx quartz sync

That's it. `sync` commits your content, pushes to the `v5` branch, and GitHub Actions rebuilds and deploys the site automatically. Wait a minute or two, then refresh the live site.

If you want to preview locally before publishing:

    npx quartz build --serve

Then open http://localhost:8080. Press Ctrl+C to stop the server.

If `sync` refuses to run because you have uncommitted changes, commit them manually first:

    git add .
    git commit -m "Update notes"
    git push

## Adding or editing content

- Put notes in `content/`. Subfolders become URL paths (`content/Characters/Amelia Rosegold.md` → `/Characters/Amelia-Rosegold`).
- Every site needs a homepage. Keep `content/index.md` present — it's what renders at the root URL. If it's missing, the site returns an XML feed instead of a page.
- Wikilinks (`[[Note Name]]`) work, resolved by shortest path.
- Frontmatter controls title, tags, and dates:

      ---
      title: Amelia Rosegold
      tags:
        - character
      ---

## Keeping notes off the site

Two separate concerns — don't confuse them:

1. Hide from the published site — add to `ignorePatterns` in `quartz.config.yaml`:

       ignorePatterns:
         - private
         - templates
         - .obsidian
         - "**/drafts"

   Or enable the `ExplicitPublish` plugin and only pages with `publish: true` in frontmatter will appear.

2. Keep the source file off GitHub entirely — this repo is public, so `ignorePatterns` alone does not hide the `.md` file. Add the path to `.gitignore` as well, and remove it from tracking with `git rm --cached <path>` if it was already committed.

## Theme and branding

- Site title (top-left): `pageTitle` in `quartz.config.yaml`.
- Base URL: `baseUrl: scamemailco-alt.github.io/Legends-Of-Ixia` — no `https://`, no trailing slash. Only change this if the repo or username changes.
- Obsidian theme: managed by `@quartz-themes/core`:

      - source: "@quartz-themes/core"
        enabled: true
        options:
          theme: Minimal   # any theme from Obsidian's community list
          mode: both       # both / dark / light

- Fonts and colors: the `theme` block in `quartz.config.yaml`.

After any config change, run `npx quartz sync` again.

## Deploying / troubleshooting

- Check the deploy: repo → Actions tab → latest "Deploy Quartz site to GitHub Pages" run. A green check means deployed; red means click in and read the failing step.
- Site shows an XML tree instead of a page: `content/index.md` is missing. Recreate it and sync.
- 404 on the live site: confirm Settings → Pages → Source is set to GitHub Actions, and that the workflow run's `deploy` job (not just `build`) succeeded.
- Local build looks fine, live site doesn't: run `npx quartz build` and check `dir public\index.html` exists. If it's missing locally, the content root has no homepage.
- Pages URL needs a trailing slash. Visit `https://scamemailco-alt.github.io/Legends-Of-Ixia/` (with the slash). Quartz generates `file.html` pages, and GitHub Pages doesn't always redirect the extensionless form.

## Useful commands

| Command | What it does |
|---|---|
| `npx quartz sync` | Commit, push, and trigger a deploy |
| `npx quartz sync --no-pull` | Same, but skip pulling remote changes first |
| `npx quartz build` | Build the site into `public/` locally |
| `npx quartz build --serve` | Build and preview at http://localhost:8080 |
| `npx quartz plugin install` | Reinstall configured plugins (needed after plugin config changes) |
| `npx quartz plugin add <package>` | Add a new plugin and register it in config |
| `git status` | See what's changed before syncing |
| `git log origin/v5 --oneline -5` | Confirm recent pushes reached GitHub |

Two things worth remembering, since they've bitten you already:

- `sync` pulls by default; if it complains, use `npx quartz sync --no-pull`.
- If the deploy branch ever stops being `v5`, update `branches: - v5` in `.github/workflows/deploy.yml` to match or Actions will silently stop firing.
