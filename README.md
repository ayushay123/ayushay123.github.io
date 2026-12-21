# ayushay123.github.io

Personal blog, built with [Jekyll](https://jekyllrb.com/) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, started from [Chirpy Starter](https://github.com/cotes2020/chirpy-starter). Deployed to GitHub Pages by `.github/workflows/pages-deploy.yml` on every push to `main`.

Live site: <https://ayushay123.github.io>

## Writing a post

1. Open [`_templates/new-post.md`](_templates/new-post.md) and copy all of it (the "Copy raw file" button on GitHub).
2. In the `_posts` folder, choose **Add file → Create new file**, name it `YYYY-MM-DD-labname-walkthrough.md` (for example `2026-12-21-induction-walkthrough.md`), paste, and fill in the placeholders.
3. Upload the screenshots to `assets/img/labname-walkthrough/`, the same folder named in the post's `media_subpath`.
4. Commit to `main`. The site updates about a minute later.

### Common mistakes

| Mistake | What happens | Do this instead |
| --- | --- | --- |
| File named `...walkthrough.md.md` or with capitals/spaces | The post's web address ends in `.md` or looks wrong | `YYYY-MM-DD-labname-walkthrough.md`, lowercase, one `.md` |
| `media_subpath` folder does not match the screenshots folder | Every screenshot in the post is broken | Copy the folder name exactly, with a `/` at both ends |
| `* []` | The brackets show as text | `* [ ]` (a space inside), or `* [x]` for a ticked item |
| `![text](https://...)` for a link | A broken image instead of a link | `[text](https://...)` (no `!`) |
| `---` right under a line of text | That line turns into a big heading | Leave an empty line above `---` |
| A category spelled differently from other posts, e.g. `Active Directory Hacking` | A second, separate category page | Reuse an existing name: `Active Directory`, `Windows Hacking`, `Linux` |

Posts dated later than the time of the push are still published (`future: true` in `_config.yml`), so the date can't hide a post.

## Running locally

```shell
bundle install
bundle exec jekyll s
```

Then open <http://127.0.0.1:4000>.
