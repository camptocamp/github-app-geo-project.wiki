Module that apply the diff on the pull request.

Usage in the workflow:
```yaml
on:
  pull-request:

jobs:
  <name>:
    steps:
      ...
      - run: git diff --exit-code --patch > diff.patch
      - uses: actions/upload-artifact@v4
        with:
          name: <commit_message>.diff
          path: diff.patch
          retention-days: 1
        if: failure()
```

