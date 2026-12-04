# Many2Mono

Tool for merging multiple git repositories into a single monorepo while preserving git history. The history steps work
for a repository in any language; the Maven steps are a separate group you can skip.

## What it does

- Clones multiple git repositories
- Moves each repository into its own subdirectory
- Merges all histories into a single monorepo
- Generates a root `pom.xml` aggregator
- Configures SCM, distribution management, and other Maven settings
- Copies license files and GitHub workflows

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
`ADDITIONAL_BRANCHES` or `MONOREPO_DIR_NAME`.

## Available Commands

The targets are split into groups. `make all` runs `check-config` and then the groups in this order:

| Group | Targets | Description |
|-------|---------|-------------|
| `make git` | `clone`, `merge`, `checkout-main` | Move each repository's history into its subdirectory and merge the histories. Works for any language |
| `make common` | `add-licence`, `add-gitignore`, `add-workflows` | Add license files, `.gitignore`, and the language-independent `.github/` files |
| `make maven` | `check-config`, `aggregator`, `add-maven-workflows` | Generate the root `pom.xml` and add the Maven workflows |
| `make finalize` | `commit`, `cherry-pick-init` | Commit the staged changes and cherry-pick that commit to every branch in `ADDITIONAL_BRANCHES`. Safe to rerun |

Each target in a group can also be run on its own:

| Command | Description |
|---------|-------------|
| `make clone` | Clone repositories to `tmp/` |
| `make merge` | Merge cloned repos into monorepo |
| `make checkout-main` | Switch the monorepo to `main` |
| `make add-licence` | Copy license files, remove from modules |
| `make add-gitignore` | Create `.gitignore` in monorepo |
| `make add-workflows` | Copy `templates/common/.github/` into the monorepo `.github/` |
| `make check-config` | Check that the variables the maven group requires are set |
| `make aggregator` | Generate root `pom.xml` |
| `make add-maven-workflows` | Copy `templates/maven/.github/` into the monorepo `.github/` |
| `make commit` | Commit the staged changes |
| `make cherry-pick-init` | Cherry-pick the `chore: monorepo initialization` commit from `main` to every branch in `ADDITIONAL_BRANCHES`. Does nothing if the tip of `main` is another commit, and skips a branch that already has it |

## Output Structure

```
monorepo/
├── pom.xml              # Root aggregator
├── .gitignore
├── .github/             # GitHub Actions, CODEOWNERS
├── LICENSE
├── CONTRIBUTING.md
├── CODE-OF-CONDUCT.md
├── SECURITY.md
├── module-one/          # First repository
│   └── pom.xml
└── module-two/          # Second repository
    └── pom.xml
```

## Documentation

See [CLAUDE.md](CLAUDE.md) for detailed documentation.
