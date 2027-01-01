---
name: blood
description: This skill should be used when the user asks to "write Blood code", "use Blood", "build with Blood", "run blood", "test blood", "integrate Blood", or modifies `.blood` files, `package.blood`, `workspace.blood`, or Blood store directories.
---

# Blood

Blood is a store-backed language for building anything, with a self-hosting compiler. Use the installed `blood` toolchain at `$HOME/.blood/bin/blood`.

## Environment

- Toolchain: `/home/openhands/.blood/bin/blood` (v0.0.30)
- Clang: `/usr/bin/clang-18` (Clang 16+ required)
- Persistent PATH configured via `~/.profile`, `~/.bashrc`, and `~/.config/environment.d/90-blood.conf`.

## Workflow

1. Before writing a reusable helper, run `blood pkg search <kw>` and `blood map --sig 'std.*<kw>*'`.
2. Edit `.blood` files, then `blood test` for the inner loop.
3. Finish gate: `blood check` + `blood lint`; `blood build` for binaries.
4. Compiler/repo work follows `AGENTS.md` and `docs/{compiler-workflow,style,invariants}.md` in the Blood repo.

## References

- Blood repo: `/workspace/project/blood`
- Skill source: `/workspace/project/blood/skills/blood/SKILL.md`
- References: `/workspace/project/blood/skills/blood/references/{language,errors,traps,packages}.md`
EOF