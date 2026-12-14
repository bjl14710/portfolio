# portfolio

My professional portfolio — a [Hugo](https://gohugo.io) site using the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages by GitHub Actions.

## Layout

| Path | What it holds |
| --- | --- |
| `hugo.toml` | Site config: home intro, menu, social links |
| `data/experience.yaml` | **Single source** for the Experience and Resume pages |
| `content/case-studies/` | Stories (stakes → decision → action → evidence); listed on the home page |
| `content/projects.md`, `content/skills.md` | Projects and skills pages |
| `static/resume.pdf` | Add your one-page PDF here; the download button appears once it exists |
| `layouts/_shortcodes/` | `experience` (timeline) and `resume-pdf` (download button) |
| `assets/css/extended/custom.css` | Timeline and button styles |
| `themes/PaperMod` | Theme, as a git submodule |

## Run locally

```bash
git clone --recurse-submodules https://github.com/bjl14710/portfolio.git
cd portfolio
hugo server        # needs Hugo extended >= 0.158 (CI uses 0.162.0)
```

`hugo` prints a `WARN` for every job missing an exact title and while `static/resume.pdf` is missing.

## Deploy

1. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
2. GitHub Pages on a free account needs the repository to be **public**.
3. Push to `main`. The workflow in `.github/workflows/hugo.yml` builds every branch and PR, and deploys only from `main`, to <https://bjl14710.github.io/portfolio/>.

To update the theme: `git submodule update --remote themes/PaperMod`.
