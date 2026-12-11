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
