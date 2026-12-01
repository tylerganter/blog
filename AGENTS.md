# Tyler's blog

This is a Jekyll and Minima blog deployed by GitHub Pages at https://tylerganter.com/blog/. See [README.md](README.md) for native macOS development and [.devcontainer/README.md](.devcontainer/README.md) for container setup.

## Posts and site changes

- Put posts in `_posts/YYYY-MM-DD-slug.md` and unpublished drafts in `_drafts/`. Set `title`, `date`, `tags`, and `description`. The homepage uses the description when present.
- Use Jekyll's `relative_url` filter for internal links and assets so they work under `/blog/`.
- Override Minima by placing files at the corresponding paths in `_layouts/`, `_includes/`, `_sass/`, or `assets/`. Use `markdown="1"` when a raw HTML wrapper needs to render Markdown.
- Keep inline HTML spans on one line in post Markdown. Use explicit markup for intentional ledes.
- Run `bundle exec jekyll build` after site changes. GitHub Actions deploys from `main`. Git LFS is configured (`.gitattributes`) for large media files in `assets/videos/`; the GitHub Actions workflow uses `lfs: true` on checkout so builds fetch the actual files instead of LFS pointers.

## Working in this repository

- Proceed with in-scope edits, builds, and tests under the session's permission settings. Preserve existing work and keep changes local when requested.
- Use a feature branch and PR for changes headed to `main`. Push and open a PR when requested or already authorized. Stage only the files intended for the commit.
- See the [GitHub workflow](.claude/skills/github/SKILL.md) for repo-specific PR conventions and the [GitHub App setup](.devcontainer/GITHUB.md) when a separate bot identity is needed for owner approval.
