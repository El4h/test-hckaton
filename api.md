# API reference

The reference for `project_name` is generated from the docstrings in the
package with [pdoc](https://pdoc.dev/), and is served alongside this
book at
[`api-reference/project_name.html`](api-reference/project_name.html).

Jupyter Book 2 does not generate API documentation from Python
docstrings, so the reference is produced separately and written into the
built site. `build_book.sh` runs both steps, and the book workflow runs
the same script.

Each module documents what its functions take and return:

| Module | Contents |
| --- | --- |
| `project_name.utils` | Shared helpers the other modules build on |
| `project_name.preprocessing` | Turning the data into the form the analyses consume |
| `project_name.analyses` | The measures the paper reports |

The docstrings are written in
[numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html) form,
with a `Parameters`, `Returns` and where relevant a `Raises` section, so
the reference states what each function does, what it accepts and what
it raises.
