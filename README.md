# Js' Technical Blog

Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

## Prerequisites

- [Hugo Extended](https://gohugo.io/installation/) (v0.158.0+)

If cloning fresh, initialize the theme submodule:

```bash
git submodule update --init --recursive
```

## Usage

Start the local development server (includes drafts):

```bash
make serve
```

Build the production site into `public/`:

```bash
make build
```

Clean generated build artifacts (`public/` and `resources/`):

```bash
make clean
```

## Creating Content

Create a new blog post (uses `archetypes/blog.md`, URL `/blog/YYYY/MM/DD/<slug>/`):

```bash
hugo new content blog/my-new-post.md
```

Create a new standalone page or short-note (uses `archetypes/default.md`):

```bash
hugo new content my-page.md
# or
hugo new content short-notes/my-note.md
```

> New files start with `draft: true` (visible in `make serve`, excluded from `make build`). Set `draft: false` when ready to publish.
