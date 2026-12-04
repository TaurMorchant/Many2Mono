# Many2Mono

Tool for merging multiple git repositories into a single monorepo while preserving git history. The history steps work
for a repository in any language; the Maven steps are a separate group you can skip.

## What it does

- Clones multiple git repositories
- Moves each repository into its own subdirectory
- Merges all histories into a single monorepo
- Generates a root `pom.xml` aggregator
- Configures SCM, distribution management, and other Maven settings
- Offers experimental commands to copy `.gitignore`, license files, and GitHub workflows

## Requirements

- **bash** (run in WSL or Linux)
- **git**
- **git-filter-repo** (`pip install git-filter-repo`)
- **xmlstarlet** (`apt install xmlstarlet`) - only for experimental BOM features

## Quick Start

### 1. Configure

Copy the template and fill in your values:

```bash
cp config.env.template config.env
```

Edit `config.env`:

```bash
# Required by the maven group
MONOREPO_GROUP_ID=com.mycompany.platform
MONOREPO_ARTIFACT_ID=my-platform
GITHUB_ORG=MyCompany
GITHUB_REPO=my-platform-monorepo

# Optional (defaults shown)
#MONOREPO_VERSION=1.0.0-SNAPSHOT
#JAVA_VERSION=17
#LOMBOK_VERSION=1.18.42
```

### 2. Define repositories

Edit `repos.txt` with one repository per line:

```
https://github.com/org/repo-one|module-one
https://github.com/org/repo-two|module-two
# comments are ignored
```

Format: `URL|subdirectory`

### 3. Run

```bash
# On Windows, run in WSL:
dos2unix Makefile repos.txt config.env

# Build the monorepo
make all
```

The monorepo will be created in `./monorepo/`.

To move only the history, for repositories in any language, run `make git`. It needs no `config.env` unless you set
`ADDITIONAL_BRANCHES`, `MONOREPO_DIR_NAME`, or `BASE_REPO_URL`.

Every repository must have `main`. A repository that lacks a branch from `ADDITIONAL_BRANCHES` is left out of that
branch of the monorepo: `make clone` prints `[WARN] Branch <branch> not found in <repo>, /<subdir> will be missing from
<branch> in the monorepo` and lists all such cases again when it finishes.

## Merging into an existing repository

Set `BASE_REPO_URL` in `config.env` to merge the repositories into an existing repository instead of an empty one:

```bash
BASE_REPO_URL=https://github.com/MyCompany/my-platform-monorepo
ADDITIONAL_BRANCHES=lts/26.4
```

`make git` clones that repository into `./monorepo/` and merges every repository from `repos.txt` into its `main` and
into each branch in `ADDITIONAL_BRANCHES`. The base repository's history is kept, and its URL stays the `origin` remote
of the monorepo.

- The base repository must have `main` and every branch in `ADDITIONAL_BRANCHES`. Otherwise `make clone` stops
  before cloning anything, with `[ERROR] Branch <branch> not found in base repository <url>`.
- A subdirectory from `repos.txt` must not exist in the base repository. Otherwise `make merge` stops with
  `[ERROR] /<subdir> already exists in <branch>, cannot merge <repo> into it`. The same check also stops two lines of
  `repos.txt` that name one subdirectory, with or without `BASE_REPO_URL`.
- The experimental `common` group keeps the `.gitignore` and `.github/` files that the base repository already has, and adds only
  the missing ones.
- The experimental `common` group looks only at `main`, and `cherry-pick-init` copies its commit to the other branches. If a branch
  in `ADDITIONAL_BRANCHES` has one of these files and `main` does not, the cherry-pick conflicts and `make finalize`
  stops.
- `cherry-pick-init` looks for an earlier `chore: monorepo initialization` commit only among the commits added on top
  of the base branch, so one that the base repository already has does not stop the new one.
- The `maven` group is written for a new monorepo. `aggregator` leaves an existing root `pom.xml` unchanged, so the
  merged modules are not added to it. The experimental `add-maven-workflows` target overwrites `.github/` files of
  the same name.

When you open a pull request from the result into the base repository, merge it with a merge commit. A squash merge
collapses the migrated history into a single commit.

## Available Commands

The targets are split into groups. `make all` runs `check-config` and then the groups in this order:

| Group | Targets | Description |
|-------|---------|-------------|
| `make git` | `clone`, `merge`, `checkout-main` | Move each repository's history into its subdirectory and merge the histories. Works for any language |
| `make maven` | `check-config`, `aggregator` | Generate the root `pom.xml` |
| `make finalize` | `commit`, `cherry-pick-init` | Commit the staged changes and cherry-pick that commit to every branch in `ADDITIONAL_BRANCHES`. Safe to rerun |

Each target in a group can also be run on its own:

| Command | Description |
|---------|-------------|
| `make clone` | Clone repositories to `tmp/` |
| `make merge` | Merge cloned repos into monorepo |
| `make checkout-main` | Switch the monorepo to `main` |
| `make check-config` | Check that the variables the maven group requires are set |
| `make aggregator` | Generate root `pom.xml` |
| `make commit` | Commit the staged changes |
| `make cherry-pick-init` | Cherry-pick the `chore: monorepo initialization` commit from `main` to every branch in `ADDITIONAL_BRANCHES`. Does nothing if the tip of `main` is another commit, and skips a branch that already has it (with `BASE_REPO_URL`, among the commits added on top of the base branch) |

### Experimental targets

Template copying is experimental. Run these commands explicitly on `main` before `make finalize`.
`make all`, `make git`, and `make maven` do not run them.

`make common` runs `add-gitignore` and `add-workflows`; license files and Maven workflows require separate commands.

| Command | Description |
|---------|-------------|
| `make common` | Run `add-gitignore` and `add-workflows` |
| `make add-gitignore` | Create `.gitignore` in monorepo unless it has one |
| `make add-workflows` | Copy the files from `templates/common/.github/` that the monorepo `.github/` does not have yet |
| `make add-maven-workflows` | Copy `templates/maven/.github/` into the monorepo `.github/` |
| `make add-licence` | Copy `LICENSE`, `CONTRIBUTING.md`, `CODE-OF-CONDUCT.md`, and `SECURITY.md` from `templates/common/licence/` to the monorepo root unless it has them, and remove them from the merged subdirectories. Run it before `make finalize`. When a module lacks a branch from `ADDITIONAL_BRANCHES`, `cherry-pick-init` conflicts on that branch, because git sees the removed files as moved to the root |

## Output Structure

```
monorepo/
├── pom.xml              # Root aggregator
├── module-one/          # First repository
│   └── pom.xml
└── module-two/          # Second repository
    └── pom.xml
```

## Documentation

See [CLAUDE.md](CLAUDE.md) for detailed documentation.
