---
# The title is set here because MyST takes a page's title from the
# page's own first heading, and the heading in this one arrives through
# the include below, after that point.
#
# It is "Data" rather than the "Project name - Data" of the heading in
# ds-project_name/README.md: the theme appends the project title to the
# page title, which would otherwise read "Project name - Data - Project
# name" in the browser tab.
title: Data
---

<!--
Wrapper page, so that this section's route reads /data/ rather than
the /readme-N/ that a file named README.md produces. MyST takes a page's
route from its filename and has no field to override it, and the
per-directory READMEs keep that name so GitHub renders them when
browsing into the directory. The content lives in ds-project_name/README.md; this file only
pulls it in, and myst.yml lists this file in the table of contents.
-->

:::{include} ds-project_name/README.md
:::
