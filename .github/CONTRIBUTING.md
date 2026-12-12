# Verify a Change

From a clean worktree, run the shared local Docker checker against the exact
commit before squash merging:

```sh
~/.local/bin/clean-check . "$(git rev-parse HEAD)"
```

The check uses committed files only. Keep the passing receipt and recheck the
exact merged commit if it will be released. If the checker is not installed,
use the project's verified clean-check runner setup; a missing hosted status is
not evidence of a pass.

The local suite checks HTML and local links. GitHub Pages' standard publishing
workflow is separate from test verification and remains enabled.
