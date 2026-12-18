# afshinrahimi.github.io

Source for <https://afshinrahimi.github.io>, built by GitHub Pages with Jekyll from the `master` branch.

## Editing content

All content lives in YAML files, so most updates don't touch HTML:

| File | Content |
| --- | --- |
| `_config.yml` | Name, role, affiliation, email, profile links, navigation |
| `_data/news.yml` | News items, newest first (HTML allowed) |
| `_data/papers.yml` | Publications, newest first. `selected: true` puts a paper on the home page (top 5) |
| `_data/talks.yml` | Talks and posters |
| `_data/teaching.yml` | Courses by semester and supervised students |

Paper thumbnails go in `img/paper/<img>.jpg`. Styles are in `assets/css/main.css` (light and dark themes).

## Preview locally

```sh
jekyll serve --host 127.0.0.1
# open http://127.0.0.1:4000
```

The site was originally based on [Adam Lopez's website](https://github.com/alopez/alopez.github.com).
