# portfolio

My professional portfolio — a one-page [Hugo](https://gohugo.io) site with its own layouts (no theme), deployed to GitHub Pages by GitHub Actions.

Live (once Pages is on): <https://bjl14710.github.io/portfolio/>

## Where to edit

| What | File |
| --- | --- |
| Contact links (GitHub, LinkedIn, email) and accent color | `hugo.toml` → `[params]` — empty values are hidden |
| Hero, about, stats, scrolling skills strip, contact line | `data/profile.yaml` |
| Jobs (Experience tabs) | `data/experience.yaml` — exact titles only |
| Side projects (cards) | `data/projects.yaml` |
| Skills grid | `data/skills.yaml` |
| Case studies | `content/case-studies/*.md` (order by `weight`) |
| Résumé PDF | add `static/resume.pdf`; every Résumé link switches to it automatically |
| Look | `assets/css/main.css`; markup in `layouts/` |

`hugo` prints a `WARN` for each job missing a title and while `static/resume.pdf` is missing.

## Run locally

```bash
hugo server   # Hugo >= 0.146; CI uses 0.172.2
```

## Deploy

1. Repository **Settings → General → Danger zone → Change visibility → Public** (Pages on a free account needs a public repo).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Merge to `main`. `.github/workflows/hugo.yml` builds every branch and PR, and deploys only from `main`.
