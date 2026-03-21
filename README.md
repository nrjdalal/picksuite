# picksuite

Test fixture repository for [gitpick](https://github.com/nrjdalal/gitpick). Provides a known structure for testing file, folder, branch, and symlink cloning.

## Structure

```
file.txt             # root file
folder/nested.txt    # nested file
folder/deep/file.txt # deeply nested file
symlink.txt          # symlink → file.txt
symdir               # symlink → folder
```

## Branches

- `main` — primary test fixtures
- `dev` — branch cloning tests

> **Do not modify** — changes may break gitpick's test suite.
