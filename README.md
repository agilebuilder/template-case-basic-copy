# template-case-basic-copy

Minimal Core1 template case.

## Covers

- Direct Git template creation with `create --git-url`
- Default template config behavior when no `agilebuilder.yaml` exists
- Plain file and directory copy
- `.git` directory stripping from generated output

## Suggested test

```powershell
node dist\cli\index.js create --git-url <clone-url> --target D:\tmp\template-case-basic-copy --json
```

Expected files:

- `README.md`
- `src/index.js`
- `docs/usage.md`
