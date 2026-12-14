# sa011.github.io

Personal academic website of Sk. Sabit Bin Mosaddek, live at **https://sa011.github.io**.

Built with [Jekyll](https://jekyllrb.com/) on the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see `LICENSE`).

## Local development

Uses a conda environment with Ruby 3.4, Node and ImageMagick:

```bash
conda create -n website -c conda-forge ruby=3.4 nodejs=20 imagemagick compilers make pkg-config
conda activate website
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Deployment

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.

## Where things live

| Content           | Location                                 |
| ----------------- | ---------------------------------------- |
| About page        | `_pages/about.md`                        |
| News              | `_news/`                                 |
| Research / papers | `_bibliography/papers.bib`               |
| Projects          | `_projects/`                             |
| Achievements      | `_achievements/`                         |
| Education         | `_education/`                            |
| CV                | `assets/json/resume.json`, `assets/pdf/` |
| Site settings     | `_config.yml`                            |

Anything in the repo root that isn't excluded in `_config.yml` is published to the website, so keep private notes and drafts out of this folder.
