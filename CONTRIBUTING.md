# Contributing to the RTS documentation

Thanks for helping improve the NYU Research Technology Services (RTS)
documentation at [services.rt.nyu.edu](https://services.rt.nyu.edu/). Corrections, clarifications,
new guides, and announcement posts are all welcome. You don't need to be a web
developer: most changes involve editing Markdown files.

If you only want to fix a typo, you can skip local setup. Click **Edit this
page** at the bottom of any page on the site, make the change in GitHub's
editor, and open a pull request.

## Contents

-   [Set up your environment](#set-up-your-environment)
-   [How to contribute](#how-to-contribute)
-   [Adding or editing a page](#adding-or-editing-a-page)
-   [Style guide](#style-guide)
-   [Spelling, linting, and formatting](#spelling-linting-and-formatting)
-   [CI checks](#ci-checks)
-   [Dependency updates (Dependabot)](#dependency-updates-dependabot)
-   [Getting help](#getting-help)

## Set up your environment

The site is built with [Docusaurus](https://docusaurus.io/) and needs
**Node.js** and **`pnpm`**. `mise.toml` pins the versions (Node 26.10, `pnpm`
12.4.1). CI reads its Node version from the same file, and the `pnpm` version
is also set in the `packageManager` field of `package.json` (which `corepack`
uses). See [Prerequisites](README.md#prerequisites) in the README for full
setup details, including `mise` on Windows and the `corepack` alternative. In
short:

1.  **Install Node and `pnpm`.**
    -   **Recommended (macOS, Linux, Windows):** install
        [`mise`](https://mise.jdx.dev), then run `mise install` from the repository
        root. `mise` reads `mise.toml` and installs the pinned Node and `pnpm`.
    -   **Windows alternative:** install Node with `winget install OpenJS.NodeJS`
        (or with [`fnm`](https://github.com/Schniz/fnm)), then run
        `corepack enable` to get `pnpm`.
    -   **Fallback on any platform:** if you already have a recent Node, run
        `corepack enable` and `pnpm` will be available.
2.  **Install dependencies:** `pnpm install`. This also installs a Git
    pre-commit hook (see [Pre-commit hook](#pre-commit-hook)).
3.  **Start the development server:** `pnpm start`. Open the URL it prints
    (usually [localhost:3000](http://localhost:3000/)). Pages reload automatically when you save
    a file.

Other useful scripts from `package.json`:

| Command          | What it does                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------- |
| `pnpm install`   | Installs dependencies and sets up the `Husky` pre-commit hook.                                  |
| `pnpm start`     | Development server with live reload.                                                          |
| `pnpm build`     | Production build into `build/`. Fails on broken internal links or images, so run it before opening a PR. |
| `pnpm serve`     | Serves the `build/` output locally, so you can preview exactly what will be deployed.        |
| `pnpm clear`     | Clears the Docusaurus cache. Try this if the dev server behaves strangely.                   |
| `pnpm format`    | Formats code and config files with `Prettier`. `pnpm format --check` only checks (what CI runs). |
| `pnpm lint`      | Runs `ESLint` (`lint:js`) and `Stylelint` on `src/**/*.css` (`lint:css`).                         |
| `pnpm typecheck` | Type-checks the TypeScript sources.                                                           |

## How to contribute

1.  **Fork** the repository on GitHub, or create a branch if you have write
    access to `NYU-RTS/rts-docs`.
2.  **Create a branch** with a descriptive name, for example
    `git switch -c hpc-fix-sbatch-example`.
3.  **Make your changes** and check them with `pnpm start` (and `pnpm build`
    before you push).
4.  **Commit and push** your branch, then **open a pull request** against
    `main`. Explain what you changed and why, and link any related ticket.
5.  **CI runs** (see [CI checks](#ci-checks)). For PRs from a branch in this
    repository, it starts automatically. For PRs from a **fork**, GitHub does
    not run workflows until a maintainer approves them (the **Approve and run
    workflows** button on the PR), so checks may show as waiting at first.
    Run the checks locally beforehand (see
    [Spelling, linting, and formatting](#spelling-linting-and-formatting)) and
    ask a maintainer to approve the run. Address any failures or review comments
    by pushing more commits to the same branch.
6.  A member of the RTS team (the code owners in `.github/CODEOWNERS`) reviews
    and merges the PR. Once merged, the site redeploys automatically: the
    **Deploy** workflow builds the site and publishes `build/` to the
    `gh-pages` branch, which serves [services.rt.nyu.edu](https://services.rt.nyu.edu/).

### PR previews

For pull requests opened from a branch of this repository, the
**Deploy PR previews** workflow builds the site and publishes it at:

```text
https://services.rt.nyu.edu/pr-preview/pr-<PR number>/
```

The workflow sets `PREVIEW_PATH=pr-preview/pr-<PR number>`, which
`docusaurus.config.ts` appends to the site's base URL, and deploys the build to
that folder on the `gh-pages` branch. Production deploys leave the
`pr-preview/` folder in place. A bot comments the link on your PR and updates
the preview on every push. The preview is removed when the PR is closed. Previews need write access to the
repository, and workflows on fork PRs only get a read-only token, so previews
(and the review comments posted by `Vale`) are not generated for PRs from forks.
In that case a reviewer can check your changes locally.

### Code and example scripts

Longer scripts and code examples used by the docs belong in the companion
repository [rts-docs-examples](https://github.com/NYU-RTS/rts-docs-examples).
Link to them from the docs rather than adding large files here.

## Adding or editing a page

### Where content lives

| Path                | Contents                                                                               |
| ------------------- | -------------------------------------------------------------------------------------- |
| `docs/hpc/`         | HPC (Torch cluster) docs. Shown as **HPC** in the navbar.                              |
| `docs/cloud/`       | Cloud docs. Shown as **Cloud**.                                                        |
| `docs/genai/`       | Generative AI docs. Shown as **Pythia**.                                               |
| `docs/srde/`        | Secure Research Data Environment docs. Shown as **SRDE**.                              |
| `blog/`             | Announcements, shown as **Announcements**. Authors and tags are defined in `blog/authors.yml` and `blog/tags.yml`. |
| `src/pages/`        | Standalone pages such as the home page and the Storage Finder (React/TSX).            |
| `src/components/`   | React components used by pages and MDX.                                                |
| `src/css/custom.css` | Site-wide styles.                                                                     |
| `src/data/storage-finder/` | Generated data for the Storage Finder. Don't edit by hand (see [CI checks](#ci-checks)). |
| `scripts/`          | Helper scripts (the Storage Finder data generator).                                    |
| `static/img/`       | Site-wide images (logos, navbar icons).                                                |
| `sidebars.ts`       | Sidebar definitions. Each section's sidebar is autogenerated from its folder.          |
| `docusaurus.config.ts` | Site configuration (navbar, footer, plugins, base URL).                             |
| `.vale.ini`, `vale-styles/`, `_typos.toml`, `lychee.toml` | Prose style, spelling, and link-check configuration (see [Spelling, linting, and formatting](#spelling-linting-and-formatting)). |

### Sidebar order and folder names

You normally don't need to touch `sidebars.ts`. Each sidebar is generated from
the folder structure (see the Docusaurus docs on
[sidebars](https://docusaurus.io/docs/sidebar) and
[autogenerated sidebars](https://docusaurus.io/docs/sidebar/autogenerated)):

-   **Ordering** comes from a numeric prefix on files and folders, for example
    `05_submitting_jobs/01_slurm_submitting_jobs.md`. Docusaurus strips the
    prefix from the URL and sidebar label. To insert a page, pick the next
    number, or renumber neighbours if you need it in between.
-   **Category labels** come from a `_category_.json` file in each folder:

    ```json
    {
      "label": "Tutorial: Apptainer on Torch"
    }
    ```

-   **Page titles** come from the first `# Heading` in the file. Existing docs
    don't use frontmatter, so you don't need it for a normal page. Add
    Docusaurus frontmatter (such as `sidebar_label` or `slug`) only when you
    have a specific reason.

### `.md` or `.mdx`?

Use `.md` for plain Markdown. Use `.mdx` when you need components, for example
tabs:

```mdx
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
  <TabItem value="mac" label="macOS">...</TabItem>
  <TabItem value="win" label="Windows">...</TabItem>
</Tabs>
```

In MDX, `{`, `}` and `<` have special meaning, and comments are written
`{/* like this */}`.

### Images and assets

Put images in a `static/` folder next to the page that uses them, and use a
relative path with descriptive alt text:

```md
![Globus File Manager](./static/globus_filemanager.png)
```

The build fails if an image path is broken. Keep screenshots reasonably sized,
and crop out personal information such as NetIDs and email addresses.

### Links

-   **Between docs pages:** use a relative path to the source file, including the
    extension. Docusaurus turns it into the correct URL, and the build fails if
    the target doesn't exist:

    ```md
    See [Slurm Accounts](./03_Slurm_Accounts/01_intro_slurm_accounts.mdx).
    See [SSH configuration](../02_connecting_to_hpc/01_connecting_to_hpc.mdx#configuring-your-ssh-client).
    ```

-   **External sites:** use full `https://` URLs with descriptive link text
    (not "click here"). External links are checked weekly by the link checker.
-   **Email:** `[hpc@nyu.edu](mailto:hpc@nyu.edu)`. Make sure the text and the
    `mailto:` target match.

## Style guide

The only style rules that are enforced automatically are `Vale`'s spelling,
repetition, and heading title case checks, plus `remark-lint`'s Markdown checks
(see [below](#spelling-linting-and-formatting)). The remaining conventions
below are **proposed**, based on what most existing pages already do. Follow
them for new content, and fix older pages when you touch them.

### Audience and tone

-   Write for researchers who are experts in their field but may be new to HPC,
    the command line, or cloud computing.
-   Address the reader as "you" and use the active voice and present tense: "Run
    `squeue` to see your jobs", not "Jobs can be seen by running `squeue`".
-   Be direct and concise. Lead with the task, then explain. Avoid jargon, or
    define it the first time you use it.
-   Don't promise timelines or policies that may change. Link to the official
    policy page instead.

### Headings

-   Use exactly one `#` heading per page (it becomes the page title), then `##`,
    `###` in order without skipping levels.
-   Use **title case** (Chicago style). `Vale` checks this:
    `## How Do I Export a File?`. Product names keep their own capitalization
    (`rclone`, `rsync`, `HDF5`, `SLURM`).
-   Keep headings short. Docusaurus uses them for the "On this page" table of
    contents and for link anchors, so renaming a heading can break `#anchor`
    links elsewhere.

### Names and terminology (proposed)

-   **Clusters and services:** "Torch" (the current NYU HPC cluster), "the Torch
    cluster", "NYU HPC", "Pythia", "SRDE", "Open OnDemand (OOD)". Refer to
    retired systems (such as Greene) only in a historical context.
-   **Slurm:** write "Slurm" in prose. Write commands in code style: `sbatch`,
    `squeue`, `srun`.
-   **Placeholders:** use `<NetID>` for the user's NetID (for example
    `ssh <NetID>@login.torch.hpc.nyu.edu`), and angle-bracket placeholders in
    general (`<project-id>`). Say what to replace them with.
-   **Paths, commands, file names, module names, and environment variables** go
    in inline code: `/scratch/<NetID>`, `module load`, `$HOME`.
-   Spell out an acronym on first use on a page, for example
    "Secure Research Data Environment (SRDE)".

### Code blocks

-   Always give a language for syntax highlighting: `bash` for shell commands,
    then `python`, `r`, `json`, `text`, and so on. Prefer `bash` over `sh`
    for consistency (proposed; both exist today).
-   Show commands without a leading `$` so readers can copy and paste them. When
    you need to show output, put it in a separate `text` block, or show the
    prompt (for example `[NetID@torch-login-... ~]$`) so it is clear what is
    typed and what is output.
-   Keep examples runnable and minimal. Put full scripts in
    [rts-docs-examples](https://github.com/NYU-RTS/rts-docs-examples).
-   Use ```` ```mermaid ```` for diagrams. Mermaid is enabled in the site config.

### Admonitions (callouts)

[Docusaurus admonitions](https://docusaurus.io/docs/markdown-features/admonitions)
are used throughout the docs. For other Markdown and MDX features (tabs, code
blocks, and so on), see the
[Docusaurus Markdown features guide](https://docusaurus.io/docs/markdown-features):

```md
:::tip
Use `squeue -u <NetID>` to list only your own jobs.
:::
```

Use them sparingly, with the type that matches the content:

| Type          | Use for                                                    |
| ------------- | ---------------------------------------------------------- |
| `:::note`     | Extra context the reader may need.                         |
| `:::tip`      | Optional shortcuts or best practices.                      |
| `:::info`     | Background information or announcements.                   |
| `:::warning`  | Things that can cause errors, lost time, or wasted allocation. |
| `:::danger`   | Things that can cause data loss or security problems.      |

You can add a title: `:::warning[Scratch is not backed up]`.

For long optional content, such as full output, use a collapsible
`<details><summary>...</summary>...</details>` block, as several existing
pages do.

### File and folder names (proposed)

-   Use a two-digit numeric prefix and lowercase words separated by underscores:
    `03_storage/04_research_project_space.mdx`.
-   Avoid spaces and, for new files, capital letters. Some older folders such as
    `03_Slurm_Accounts` predate this. Don't rename existing files without a
    reason, because that changes their URLs.

### Lists, tables, and formatting

-   Use numbered lists for steps that must be done in order, and bullets
    otherwise.
-   Use **bold** for UI elements the reader clicks (**Submit**, **Edit this
    page**), not for emphasis in general.
-   `Prettier` does not format Markdown in this repo (see `.prettierignore`), so
    keep the surrounding file's formatting style when you edit.

## Spelling, linting, and formatting

Most checks run in CI on every pull request, so you don't have to install all
of these tools. Running them locally just gives faster feedback.

### Pre-commit hook

`pnpm install` sets up a [`Husky`](https://typicode.github.io/husky/) pre-commit
hook that runs [`lint-staged`](https://github.com/lint-staged/lint-staged) on the
files you are committing (configured in `lint-staged.config.mjs`):

-   `ESLint` with `--fix` on `*.js, *.jsx, *.ts, *.tsx`
-   `Stylelint` with `--fix` on `*.css, *.scss`
-   `Prettier` on everything else it supports (Markdown and MDX are excluded by
    `.prettierignore`)

If the hook changes files, review the changes and commit them.

### `typos` (spell check)

CI uses [`typos`](https://github.com/crate-ci/typos) on `docs/`. To run it
locally, install it (`brew install typos-cli`, `cargo install typos-cli`, or a
binary from its releases page), then run:

```bash
typos docs/        # report
typos -w docs/     # fix automatically
```

**False positives:** add the word to `_typos.toml` at the repository root:

```toml
[default.extend-words]
namd = "namd"          # words: map the word to itself

[default.extend-identifiers]
JsonSerDe = "JsonSerDe" # whole identifiers, such as CamelCase names
```

### `Vale` (spelling, repetition, heading case)

[`Vale`](https://vale.sh/) checks `docs/` and `src/pages/` using `.vale.ini`, the
built-in `Vale` style (spelling and repeated words), and a custom `TitleCase`
rule for headings in `vale-styles/TitleCase/`. To run it locally,
[install `Vale`](https://vale.sh/docs/install), then:

```bash
vale docs/ src/pages/
```

**False positives:**

-   For an unknown word (tool names, commands, jargon), add it on its own line to
    `vale-styles/config/vocabularies/RTS/accept.txt`. Entries are
    case-sensitive, so add each capitalization you need (`Autoscaling` and
    `autoscaling`).
-   For a heading word that should stay lowercase or uppercase, add it to the
    `exceptions` list in `vale-styles/TitleCase/TitleCase.yml`.

### `remark-lint` (Markdown structure)

CI runs [`remark-lint`](https://github.com/remarkjs/remark-lint) with the
`remark-preset-lint-recommended` preset, MDX support, and a check for undefined
reference-style links (`[text][missing-ref]`). Common issues include
inconsistent list markers, undefined references, and malformed MDX. To
reproduce the CI check locally:

```bash
npm install -g remark-cli@10 remark-preset-lint-recommended remark-mdx@2 \
  remark-lint-no-undefined-references@4 remark-directive@3 remark-frontmatter@4
remark --use=remark-preset-lint-recommended --use=remark-mdx \
  --use=remark-directive --use=remark-frontmatter --ext .md,.mdx docs blog --quiet
```

Files listed in `.remarkignore` are skipped.

### Link checking

-   **Internal links and images** are checked by `pnpm build`. The site is
    configured to fail on any broken link, Markdown link, or image.
-   **External links** are checked by [`lychee`](https://lychee.cli.rs/) using
    `lychee.toml`. To run it locally after installing it (for example
    `brew install lychee`):

    ```bash
    lychee './docs/**/*.md' './docs/**/*.mdx' './blog/**/*.md' './blog/**/*.mdx'
    ```

    If a site works in a browser but always fails from CI (VPN-only, login
    required, bot protection), add a regex for it to the `exclude` list in
    `lychee.toml`, with a comment explaining why.

### Code formatting and linting

For changes to `src/`, config files, or scripts:

```bash
pnpm format         # Prettier: rewrite files in place
pnpm format --check # Prettier: check only (what CI runs)
pnpm lint           # ESLint + Stylelint (what CI runs)
pnpm lint:js --fix  # auto-fix what ESLint can
pnpm typecheck      # TypeScript
```

Recommended VS Code extensions (`Prettier`, `ESLint`, `Stylelint`) are listed in
`.vscode/extensions.json`. The repo also includes a `.harper-dictionary.txt`
for the [Harper](https://writewithharper.com/) grammar checker if you use it
in your editor.

## CI checks

All workflows live in `.github/workflows/`. Every third-party action is pinned
to a full commit SHA (see [Dependabot](#dependency-updates-dependabot)). The
workflows that build the site take the Node version from `mise.toml` and the
`pnpm` version from `packageManager` in `package.json`, so CI uses the same
versions as your local setup.

| Workflow (file)                                   | When it runs                                  | What it does and why                                                                                                                                                                 | If it fails                                                                                                                                         |
| ------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code Quality** (`code-quality.yml`)             | PRs to `main`, pushes to `main`               | Installs dependencies with `pnpm`, then runs `pnpm format --check` (`Prettier`) and `pnpm lint` (`ESLint` and `Stylelint`). Keeps the site code consistent.                                  | Run `pnpm format` and `pnpm lint` locally, fix the reported issues, and push.                                                                       |
| **Spelling** (`spellcheck.yaml`)                  | Every PR                                      | Runs `typos` on Markdown and MDX in `docs/`. Catches common misspellings cheaply.                                                                                                      | Fix the typo, or allowlist the word in `_typos.toml`.                                                                                               |
| **Vale Test** (`vale-test.yml`)                   | Every PR, or manually                         | Runs `Vale` 3.12 on `docs/` and `src/pages/` and posts review comments on the changed lines. Checks spelling, repeated words, and heading title case.                                   | Apply the suggestions, or add the word to `vale-styles/config/vocabularies/RTS/accept.txt`.                                                         |
| **Remark-lint** (`lint.yaml`)                     | PRs to `main`                                 | Runs `remark-lint` through `reviewdog` and comments on Markdown problems. Fails on warnings. Uses `npm -g` on purpose, to keep the remark plugin versions compatible (see the comment in the file). | Fix the commented lines. Reproduce locally with the command in [`remark-lint`](#remark-lint-markdown-structure).                                      |
| **Link checker** (`links.yaml`)                   | PRs to `main`, weekly (Monday), or manually   | Runs `lychee` on external links in `docs/` and `blog/`. Runs weekly because external links break even when nobody changes the docs. Internal links are covered by the build.            | Update or remove the dead link. If the site works in a browser but blocks CI, add it to `exclude` in `lychee.toml`. On the weekly run, open a PR with the fix. |
| **Deploy PR previews** (`preview.yml`)            | PR opened, updated, reopened, or closed        | Builds the site with `pnpm` under `pr-preview/pr-<N>/` and publishes it to the `gh-pages` branch, so reviewers can see the rendered change. Removes the preview when the PR closes.      | Usually a build error: run `pnpm build` locally and fix broken links, images, or MDX syntax. For fork PRs, the deploy step may fail on permissions; a maintainer can handle it. |
| **Deploy** (`deploy.yaml`)                        | Pushes to `main` (that is, merged PRs)        | Builds the production site with `pnpm` and publishes `build/` to the `gh-pages` branch, which serves [services.rt.nyu.edu](https://services.rt.nyu.edu/). Leaves PR previews in place.                       | Check the run log. It is almost always a build error that was not caught on the PR. Fix it in a new PR.                                             |
| **Sync Storage Finder Data** (`storage-finder-sync.yml`) | Weekly (Saturday), or manually          | Regenerates `src/data/storage-finder` from the Storage Finder Google Sheet with `scripts/storage-finder-data-generator`, lints and formats the output, and commits any changes to `main`. | Maintainers only. See `scripts/storage-finder-data-generator/MAINTENANCE.md` and `src/pages/storage-finder/README.md`. Usually a sheet or data format problem. |

Contributors don't need to do anything for the preview, deploy, or sync
workflows. Focus on getting Code Quality, Spelling, `Vale`, `Remark-lint`, and the
Link checker green.

## Dependency updates (Dependabot)

`.github/dependabot.yml` configures Dependabot to open pull requests that
update:

-   **GitHub Actions** used by the workflows, and
-   **npm packages** in `package.json` and `pnpm-lock.yaml`.

Dependabot checks on the 2nd and 16th of each month. It uses an **8-day
cooldown**: it only proposes a release once it has been public for at least 8
days. Most malicious package releases are found and pulled within a few days,
so waiting avoids installing a compromised version before anyone notices.

The workflows reference actions by **full commit SHA** with the version in a
comment, for example:

```yaml
uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

A tag such as `v7` can be moved to point at different code, including by an
attacker who compromises the action's repository. A commit SHA can't be
changed, so the workflow always runs exactly the code that was reviewed.
Dependabot understands this format and updates both the SHA and the version
comment.

**When you add or change a workflow**, pin every action the same way: look up
the commit SHA for the release tag on the action's GitHub releases page, and
add the version as a comment.

Reviewers of Dependabot PRs should check the changelog and that CI passes
before merging.

## Getting help

-   **Questions about these docs or a contribution:** open an
    [issue](https://github.com/NYU-RTS/rts-docs/issues) or ask in your pull
    request.
-   **Help with NYU HPC services themselves** (accounts, jobs, software): email
    [hpc@nyu.edu](mailto:hpc@nyu.edu), or see the support page in the HPC docs.
    Don't report account-specific problems in public GitHub issues.
-   Be respectful and constructive in issues, pull requests, and reviews. Assume
    good intent, and keep feedback focused on the content.
