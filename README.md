# Research Technology Services @ NYU

Source for the NYU Research Technology Services (RTS) documentation site,
published at [services.rt.nyu.edu](https://services.rt.nyu.edu/). It covers the Torch HPC cluster,
cloud computing, generative AI services, and the Secure Research Data
Environment (SRDE), plus an announcements blog and an interactive storage
finder.

The site is built with [Docusaurus 3](https://docusaurus.io/) (React +
TypeScript, MDX content) and uses [`pnpm`](https://pnpm.io/) as its package
manager.

## Companion repo for examples

Please add any scripts/code snippets used in the docs to
[rts-docs-examples](https://github.com/NYU-RTS/rts-docs-examples).

## Prerequisites

-   **Node.js 26.10** and **`pnpm` 12.4.1**. Both versions are pinned in
    [`mise.toml`](./mise.toml); `pnpm` is also pinned in the `packageManager` field
    of `package.json`. CI reads the same files, so local builds match CI.

### Installing Node and `pnpm` with `mise` (recommended)

[`mise`](https://mise.jdx.dev) installs the exact tool versions pinned in
`mise.toml`.

macOS / Linux:

```sh
curl https://mise.run | sh            # or: brew install mise
# Activate mise in your shell (zsh shown; see the mise docs for bash/fish)
echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
exec $SHELL

# In the repo root:
mise trust      # allow this repo's mise.toml
mise install    # installs the pinned Node and pnpm
```

Windows (`PowerShell`): `mise` also runs natively on Windows.

```powershell
winget install jdx.mise
# Restart the terminal, then in the repo root:
mise trust
mise install
```

If you'd rather not use `mise` activation on Windows, prefix commands with
`mise exec --`, e.g. `mise exec -- pnpm install`. See the
[`mise` Windows docs](https://mise.jdx.dev/installing-mise.html) for shell
activation options.

### Alternative: any Node install + `corepack`

If you already manage Node another way (`nvm`, `fnm`, the official installer,
`winget install OpenJS.NodeJS`, ...), install Node 26.10 and let
[`corepack`](https://nodejs.org/api/corepack.html) provide the `pnpm` version from
`packageManager`:

```sh
npm install -g corepack   # Node 25+ no longer bundles corepack
corepack enable
pnpm --version     # should print 12.4.1
```

## Getting started

```sh
git clone https://github.com/NYU-RTS/rts-docs.git
cd rts-docs
pnpm install
pnpm start         # dev server with live reload at http://localhost:3000/
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the project layout, how to add or
edit pages, the style guide, available commands, CI checks, and deployment and
PR previews.
