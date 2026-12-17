# Project name - Data

This directory holds the dataset for the `Project name`, following the
[BIDS](https://bids-standard.github.io/bids-starter-kit/) layout:
`dataset_description.json` describes the dataset, participant-level
directories hold the data, and `derivatives/` holds what the analyses
produce from it.

Whether a given file belongs here in version control depends on two
questions, and a file has to pass both. The first is about size, the
second about what the file contains. A behavioural table or a
questionnaire export passes the size question easily and is one of the
likeliest places to fail the second.

## 1. Is it small enough for git?

GitHub warns above 50 MiB per file and **refuses** a push containing a
file over 100 MiB, and recommends keeping a whole repository under 1 GB.
That makes the division roughly:

**Keep out of git:**

- raw fMRI, raw EEG and raw MEG
- preprocessed timeseries and other participant-level derivatives of
  comparable size
- anything else that would put a single file over 50 MiB, or the
  directory into the hundreds of MB

**Reasonable to commit:**

- `dataset_description.json`, `participants.tsv`, `*_events.tsv` and the
  other sidecars and metadata
- behavioural and questionnaire data, once it has passed section 2
- model outputs, fitted parameters and scores
- group-level and summary derivatives, and the numbers behind the
  figures in the paper

Data kept out of git belongs in an archive that issues a persistent
identifier — OpenNeuro, or a Zenodo or OSF deposit. Record the accession
or DOI in `dataset_description.json` under `DatasetDOI` and
`SourceDatasets`, and describe how to retrieve it below, so the
repository stays the place someone starts from.

### DataLad

[DataLad](https://www.datalad.org/) is supported for the files kept
outside git, and is not required. Where it is used, this directory is a
DataLad dataset: git carries the metadata and the annex pointers, and
`datalad get` retrieves the content. Consumers then need `datalad` and
`git-annex` installed, and the content has to be retrieved before an
analysis runs, including inside a container, where this directory is
bind-mounted rather than built in. A project that does not use DataLad
should say in this section where the data lives and how to fetch it.

## 2. Does it contain identifying information?

Check before committing anything, not afterwards: a push is public and
removing a file in a later commit leaves it in the history. At minimum,
look for

- dates of birth, scan dates, and dates of other personal events
- names in values, in column headers, in filenames and in file paths
- free-text fields, which are excluded unless there is a specific
  decision to include them
- health and medical information
- data describing people who are not participants, such as relatives,
  which is likewise excluded unless specifically decided otherwise

and look beyond the top-level columns of a table, because the same
information travels in places a flat key scan does not reach: nested
JSON objects inside sidecars, gzip and NIfTI headers, embedded tags in
audio and video, and per-volume or per-trial metadata. Sidecars repay
the attention in particular — a single template field that carries a
name reproduces into every sidecar in the dataset, which is a pattern
that has shown up in a public dataset used here.

When something turns up, report where it is rather than copying the
values into an issue, a commit message or a working file, and decide how
to handle it before it reaches a commit.
