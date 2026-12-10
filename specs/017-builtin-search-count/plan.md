# Implementation Plan: Built-in Search Count and Neovim 0.13

**Branch**: `master` (no feature branch) | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/017-builtin-search-count/spec.md`

**Note**: Written after the change was committed (`0ed8852`, `4901723`), for the record.

## Summary

Replace the custom search position label of feature 002 with Neovim's built-in search count,
turn on `'incsearch'`, move the `<Esc>` mapping to `config.keymaps`, use `vim.hl.hl_op()` for
the yank highlight and require Neovim 0.13 ([research](research.md)).

## Technical Context

**Language/Version**: Lua (LuaJIT) on Neovim 0.13.0

**Primary Dependencies**: Neovim core only (`'shortmess'`, `'incsearch'`, `vim.hl.hl_op`)

**Storage**: N/A

**Testing**: Manual scenarios in [quickstart.md](quickstart.md), headless and in tmux

**Target Platform**: Neovim 0.13+ in a terminal, macOS primary

**Project Type**: Personal editor configuration

**Performance Goals**: Startup below 100 ms (Principle III)

**Constraints**: No fallback for Neovim 0.12

**Scale/Scope**: Five Lua files edited or removed, plus the README

## Constitution Check

*Checked against version 1.1.0, before research and again after design.*

| Principle | Gate | Result |
|-----------|------|--------|
| I. Native-First | Built-in features replace custom code | ✅ Built-in search count |
| II. Modular Lua | Thin `init.lua`; one concern per module | ✅ `<Esc>` is a general keymap |
| III. Fast, Deferred Startup | No new startup work | ✅ One module fewer |
| IV. Reproducible & Fault-Tolerant | Clean headless start | ✅ |
| V. Consistent Style | `.editorconfig`, `desc` on keymaps, no `lua_ls` errors | ✅ |
| Technical Constraints | Neovim 0.13 or newer; no nightly APIs | ✅ |

No violations.

## Project Structure

### Documentation (this feature)

```text
specs/017-builtin-search-count/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/search.md
└── tasks.md
```

### Source Code (repository root)

```text
init.lua                   # - require("config.search")
README.md                  # Neovim 0.13; search key descriptions
lua/config/
├── autocmds.lua           # vim.hl.hl_op()
├── keymaps.lua            # + <Esc> mapping
├── options.lua            # 'incsearch' on, 'shortmess' without S, comment
└── search.lua             # deleted
```

**Structure Decision**: The existing layout stays; one module is removed.
