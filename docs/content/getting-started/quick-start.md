---
title: "Quick start"
description: "Run your first f1000 command."
weight: 30
---

Once `f1000` is on your `PATH`:

```bash
f1000 --help       # see the command tree
f1000 version      # build info
```

This is a fresh scaffold, so the command tree is just `version` for now. Add
your first real command in `cli/`, build on the `f1000` library package,
and document it here.

A good first command usually fetches one thing and prints it as JSON, so the
output pipes straight into `jq` and the rest of your tools.
