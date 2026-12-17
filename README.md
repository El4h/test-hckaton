# publication_code_doc_template

A template for publication-accompanying repositories, including code and
analysis documentation. Dependencies are managed with
[uv](https://docs.astral.sh/uv/) and containers are built with
[podman](https://podman.io/) and
[Apptainer](https://apptainer.org/).

## Repository layout

| Path | Contents |
| --- | --- |
| `project_name/` | The code the analyses call, installed as a package |
| `analyses/` | Notebooks documenting the analyses, one per step |
| `tests/` | `pytest` tests for the code in `project_name/` |
| `ds-project_name/` | The BIDS dataset and its derivatives, with the rules on what may be committed |
| `myst.yml` | The book's table of contents and configuration |
| `api.md` | The API reference page, which links to the pdoc output |
| `generate_images.sh` | Generates and builds the container definitions |
| `build_book.sh` | Builds the book and the API reference |
| `.github/workflows/` | Spelling, formatting, test, container and book CI |

## Using the template

1. Create a repository from this template on GitHub.
2. Rename the two directories named after the project:

   ```bash
   git mv project_name <name>
   git mv ds-project_name ds-<name>
   ```

   Then replace every remaining occurrence of `project_name`. List the
   files that still carry it, leaving out the two that are generated:

   ```bash
   git grep -l project_name -- . ':!Dockerfile' ':!Singularity.def'
   ```

   Work through what that command lists rather than a list written
   here, which goes out of date as files are added. `Dockerfile` and
   `Singularity.def` carry the name too, but they are written by
   `generate_images.sh` and are regenerated in step 6 rather than
   edited.

   Two of the occurrences are paths rather than labels, and the book
   build fails on them if they are missed: the wrapper pages `code.md`,
   `data.md` and `derivatives.md` each `include` a README by path, so
   the paths inside them have to follow the two directories renamed
   above.
3. Fill in `[project]` in `pyproject.toml`: description, authors,
   keywords and the URLs.
4. Add the runtime requirements to `dependencies` in `pyproject.toml`,
   then create the lock file:

   ```bash
   uv lock
   ```
5. Fill in `ds-<name>/dataset_description.json`, and read
   `ds-<name>/README.md` before putting any data in the directory. It
   sets out which files belong in version control and which belong in an
   archive, and what to check each file for first.
6. Regenerate the container definitions, so that they carry the new
   name:

   ```bash
   bash generate_images.sh both
   ```
7. Update `toc` in `myst.yml` to name the notebooks the project
   actually has, since the placeholder entries point at
   `analyses/preprocessing.ipynb`, `analysis_1.ipynb` and
   `analysis_2.ipynb`. A file listed there that does not exist fails the
   book build.
8. For the container workflow to publish, add the `DOCKERHUB_USERNAME`
   and `DOCKERHUB_TOKEN` secrets to the repository. Publishing switches
   itself on once the repository is no longer named
   `publication_code_doc_template`; see `PUBLISH` in
   `.github/workflows/container_build_publish.yml`.
9. For the book to publish, switch on GitHub Pages under
   Settings -> Pages with the source set to GitHub Actions. The book
   workflow is gated the same way as the container one, so it publishes
   once the repository has a name of its own.

## Setting up the environment

The environment is described by `pyproject.toml` and pinned by
`uv.lock`. Both are committed, so the versions an analysis ran with are
recoverable from the repository.

Install uv, if it is not present already:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Create the environment and install the package into it:

```bash
uv sync
```

`uv sync` reads `.python-version` for the interpreter, installs the
locked dependencies, adds the `dev` dependency group with the formatting
and test tooling, and installs `project_name` in editable mode. Add
`--extra notebooks` for Jupyter Lab and the kernel.

Run anything inside that environment with `uv run`:

```bash
uv run python -c "import project_name"
uv run jupyter lab
```

### Changing dependencies

```bash
uv add numpy           # add a runtime dependency
uv add --dev pytest    # add a development dependency
uv remove numpy        # drop one
uv lock --upgrade      # re-resolve within the declared bounds
```

Each of these rewrites `uv.lock`. Commit `pyproject.toml` and `uv.lock`
in the same commit, since CI installs with `--frozen` and fails when the
two disagree.

## Data

`ds-<name>/` carries the dataset. Two questions decide whether a given
file belongs there in version control, and a file has to pass both: it
has to be small enough for git, and it has to be free of identifying
information. Raw fMRI, raw EEG and participant-level derivatives are
normally too large and live in an archive that issues a DOI, with
DataLad available for retrieving them; behavioural data, model outputs
and group-level results are small enough to commit once they have been
checked. `ds-<name>/README.md` gives the thresholds, the list of things
to check for, and where the information hides outside the top-level
columns of a table.

Check before committing rather than afterwards. A push is public, and
removing a file in a later commit leaves it in the history.

## Running the checks

The workflows in `.github/workflows/` run these commands. Run them
locally before committing:

```bash
uv run codespell
uv run flake8 project_name/ tests/
uv run pytest
bash build_book.sh
```

The book build is the one that needs something uv cannot install; see
the Documentation section below.

## Documentation

The notebooks in `analyses/`, the per-directory READMEs and this file
are built into a [Jupyter Book](https://jupyterbook.org/) by
`build_book.sh`. `myst.yml` holds the table of contents and the
configuration.

```bash
bash build_book.sh
```

That writes the book to `_build/html/` and the API reference to
`_build/html/api-reference/`, and is the same script the book workflow
runs, so what CI publishes is what a local build produces.

The book is built with `--strict`, so an error the build reports ends
it: a table of contents entry that resolves to nothing, a
cross-reference with no target, a notebook that fails to render. An
unknown directive and a plugin that cannot be loaded are reported and
still exit zero, so a pass is not on its own proof that the log is
clean.

Notebook execution is off. MyST inserts the outputs already stored in
each `.ipynb` rather than re-running it, which is what the analyses
need: the notebooks are committed with their outputs and the dataset
they read is not always present in a checkout. To re-run them instead,
with the dataset in place:

```bash
bash build_book.sh execute
```

### Node

Jupyter Book 2 runs on MyST, which is a Node application, so **Node 18
or newer has to be on `PATH`**. `uv` cannot supply it, which makes this
the one check that does not run from a bare `uv sync`. `build_book.sh`
checks the version first and says so rather than failing part-way
through.

On a shared machine whose system Node is older, the `docs` extra
already carries `nodeenv`, which fetches a Node into the project
environment and so leaves the system one alone:

```bash
uv run --extra docs nodeenv --node=22.11.0 .venv/nodeenv
export PATH="$PWD/.venv/nodeenv/bin:$PATH"
bash build_book.sh
```

Run the three lines one at a time rather than as a block. On a checkout
that already has the Node, the first reports `Environment already
exists` and exits 2, which means there is nothing to do and the export
is the line to carry on from. Add `--force` to replace it.

`--extra docs` matters: `uv run` syncs the environment to the extras it
is given, so a bare `uv run nodeenv` can remove the very tool it is
asked to run.

`npm` and `node` have to be reached through that `PATH`. Calling
`.venv/nodeenv/bin/npm` directly runs it under whatever `node` is on
`PATH`, which on a machine with an older system Node fails with a
missing `node:` builtin rather than anything that names the cause.

`.venv/` is git-ignored, so that Node is not committed and each checkout
provisions its own. The alternative is to let the book workflow build in
CI, where the runner supplies a current Node, and to skip the book when
running the checks locally.

### The API reference

Jupyter Book 2 does not generate API documentation from Python
docstrings, so [pdoc](https://pdoc.dev/) renders the package separately
into `_build/html/api-reference/` and `api.md` links to it. Both steps
run from `build_book.sh`, so the reference cannot fall out of step with
the book around it.

The reference is a sibling of the book's own `api/` page rather than the
same path. MyST renders every page to `<route>/index.html`, so `api.md`
produces `_build/html/api/index.html`, and pdoc writes an index of its
own; sending pdoc to that directory replaced the book's page, because
pdoc runs second.

### Published book

The book workflow builds on every push and pull request, and publishes
to GitHub Pages from `main`. It needs Pages switched on with the source
set to GitHub Actions, which is step 9 above. The site then appears at
`https://<owner>.github.io/<repository>/`.

A pull request builds the book but does not publish it, and the build
runs with `--strict`, so a broken table of contents or notebook fails
the check rather than reaching the published site.

## Containers

`generate_images.sh` writes the container definitions with
[neurodocker](https://github.com/ReproNim/neurodocker), which it runs
through `uvx`, so generating them needs no container runtime. Inside the
images, `uv sync --frozen` installs the versions from `uv.lock`, which
has to be committed before an image can be built.

Generate both definitions:

```bash
bash generate_images.sh both
```

Generate and build both images:

```bash
bash generate_images.sh both local
```

`Dockerfile` is built with `podman`, which runs rootless and needs no
daemon. `Singularity.def` is built with `apptainer build --fakeroot`,
which also needs no daemon. Both require an `/etc/subuid` and
`/etc/subgid` entry for your user.

Set `APPTAINER_TMPDIR` and `APPTAINER_CACHEDIR` to local scratch before
building the `.sif`, or apptainer will place several GB of intermediates
under `/tmp` and `$HOME`:

```bash
export APPTAINER_TMPDIR=/raid/$USER/apptainer-tmp
export APPTAINER_CACHEDIR=/raid/$USER/apptainer-cache
```

### Running the containers

The OCI image starts Jupyter Lab on port 8888:

```bash
podman run --rm -p 8888:8888 project_name:local
```

Mount the dataset to work on data that is kept outside the image. `:Z`
relabels the mount for SELinux and is harmless where SELinux is not
enforced:

```bash
podman run --rm -p 8888:8888 \
    -v /path/to/ds-project_name:/home/project_name/ds-project_name:Z \
    project_name:local
```

If podman reports that it `could not find slirp4netns`, the container is
left with no network interface beyond loopback, and `-p` publishes
nothing. Rootless podman needs `slirp4netns` or `pasta` to give a
container its own network namespace. Where neither is installed, share
the host network instead, which puts Jupyter on port 8888 of the host
directly:

```bash
podman run --rm --network=host project_name:local
```

`podman build` is unaffected, because it runs its steps in the host
network namespace already.

The Apptainer image bind-mounts `$HOME` and the current directory
already. `apptainer run` starts Jupyter Lab, the same command the OCI
image starts:

```bash
apptainer run project_name.sif
```

Use `apptainer exec` to run anything else in the image. The `%runscript`
that `apptainer run` executes is a fixed command and does not forward
arguments, so `apptainer run project_name.sif pytest` starts Jupyter and
discards `pytest`:

```bash
apptainer exec project_name.sif pytest
apptainer exec project_name.sif python -c "import project_name"
```

### Published images

The container workflow builds the image on every push and pull request,
and publishes it to Docker Hub and the GitHub Container Registry on
pushes to `main` and on `v*` tags. The template repository itself only
builds and never publishes, since its image would carry the placeholder
name; step 7 above covers switching publishing on. A tag push publishes
the version number, so pull by that tag rather than by `latest`:

```bash
podman pull ghcr.io/vccn-lab/project_name:1.2.3
```

The `.sif` is not published by CI. Push one from a local build with:

```bash
REGISTRY_OWNER=vccn-lab IMAGE_TAG=1.2.3 \
    bash generate_images.sh singularity local push
```

That stores it as an OCI artifact, so it is retrieved with
`apptainer pull oras://...` rather than with `podman pull`.

#### What publishing commits you to

Publishing an image makes your project the redistributor of every
piece of software inside it, so each one's licence has to allow that.
Most of what a scientific Python project installs is permissive. Two
kinds are worth checking before you switch publishing on:

- **Copyleft components**, such as the GPL and AGPL tools that arrive
  through a Debian base image or through `datalad`. These may be
  redistributed, but the distributor has to offer the corresponding
  source. Saying where it can be had is usually enough.
- **Proprietary components**, which may not be redistributable at all.
  The common way these arrive is unasked for: `torch` on PyPI declares
  the CUDA runtime as a requirement whenever
  `platform_system == "Linux"`, so a Linux resolution pulls in around
  nineteen NVIDIA and CUDA packages, most under
  `LicenseRef-NVIDIA-Proprietary`. NVIDIA grant redistribution of some
  of those conditionally and per component rather than freely.

To see what a resolution actually contains:

```bash
uv export --no-dev --format requirements-txt     | sed 's/[=<>;].*//' | sort -u
```

A project that does not need a GPU can take `torch` from the CPU
index, which declares none of the CUDA packages:

```toml
[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cpu" }]
```

Anything genuinely needed but not redistributable is better installed
into a running container than baked into a published one.

[NOTICE](NOTICE) records the components in this repository's images that
carry such a requirement, and where their source is to be had. It also
carries the two commands that regenerate the inventory, for the apt
packages and for the Python ones. Revisit it when dependencies change,
and before switching publishing on.

The images install the runtime requirements and the `notebooks` extra
without the development group, so the formatting and test tooling is not
in them. Run the checks on the host, or against a bind mount of the
source, rather than inside a published image.

## License

This project is licensed under the BSD 3-Clause License. The full text
is in the LICENSE file at the repository root.
