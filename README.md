# Speech4Health — group website

English academic group homepage for the **Speech4Health** group at the
**Shenzhen Loop Area Institute, Center of Language, Intelligence and Machines**,
led by Prof. ZhengJun Yue.

Built with [Jekyll](https://jekyllrb.com) + the
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme
(`remote_theme`), and deployed via GitHub Pages.

## Where to edit content

| What | File |
|---|---|
| Site title, PI info, social links | `_config.yml` (`author:` block) |
| Top navigation | `_data/navigation.yml` |
| Homepage intro + hero image | `index.html` |
| PI bio, education, contact | `_pages/about.md` |
| PhD students & interns cards | `_pages/people.md` |
| Research directions | `_pages/projects.md` |
| Publications | `_pages/publications.md` |
| News | `_posts/*.md` |
| Photos / logo / placeholders | `assets/images/` |

## Replace a photo

Put your image in `assets/images/` and point to it:

- PI photo → `_config.yml` → `author.avatar`
- Homepage hero → `index.html` (the `<img src="/assets/images/hero-placeholder.png">`)
- Each member → the `<img src=...>` inside their `.team-member` block in `_pages/people.md`

## Run locally (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
