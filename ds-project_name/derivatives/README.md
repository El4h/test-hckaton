# Derivatives

Output the analyses produce from the data in the parent directory, one
subdirectory per processing step or pipeline, each with its own
`dataset_description.json` naming what generated it and at which
version.

What belongs in version control here is covered by the two questions in
the dataset README one directory up: participant-level derivatives such
as preprocessed timeseries are normally too large for git and live in an
archive alongside the raw data, while group-level results, model
outputs, scores and the numbers behind the figures are small enough to
commit, once they have been checked for identifying information.
