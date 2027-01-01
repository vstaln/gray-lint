# gray-lint

Checks code for Gray as it changes.

```bash
gray plugin install lint
```

| Part | On by default | What it does | Command |
|---|---|---|---|
| `lens` | yes | Language checkers after a file is written, added to the tool's result | `/lens` |
| `shadcn-lint` | yes | shadcn and Tailwind rules after `.tsx` and `.css` writes, and the `shadcn_lint` tool | `/shadcn` |
| `uv` | yes | Rewrites pip, poetry and venv commands to uv | `/uv` |
| `lsp` | no | The `lsp_check` tool: runs the project's own checker (cargo, tsc, pyright, ruff or go vet) and lists what it finds | `/lsp` |

Switch a part with `gray plugin enable lint/lsp` or `gray plugin disable
lint/uv`. `/lint` lists the parts that are on.

`lsp` used to be a plugin of its own. Anyone who had it keeps it: updating
moves them here with that part on, and `gray lsp check` still works.

MIT
