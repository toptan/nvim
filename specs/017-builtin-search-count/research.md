# Research: Built-in Search Count and Neovim 0.13

Findings checked on Neovim 0.13.0, headless and in tmux, on 2026-12-11.

## R1. Search position

- **Decision**: Remove `shortmess:append("S")` and delete `config.search`.
- **Rationale**: The built-in count shows `[current/total]` on the command line and follows `n`
  and `N`. Over `'maxsearchcount'` (default 999) it shows `[2/>999]`.
- **Alternatives considered**: Keeping the right-aligned label: about 120 lines for the same
  information in another place.

## R2. Search preview

- **Decision**: `'incsearch'` on.
- **Rationale**: The owner's choice; it replaces feature 002's "confirm before jumping".

## R3. `<Esc>`

- **Decision**: `<Cmd>nohlsearch<CR>` in `config.keymaps`.
- **Rationale**: Without the label there is nothing else to clear, so a module for one mapping
  is not needed.

## R4. Yank highlight

- **Decision**: `vim.hl.hl_op()` with defaults, in the existing `TextYankPost` autocommand.
- **Rationale**: `vim.hl.on_yank()` is deprecated in 0.13 and removed in 0.14. A yank is
  highlighted, a delete is not, and `:checkhealth vim.deprecated` reports nothing.
- **Alternatives considered**: `vim.hl.hl_op or vim.hl.on_yank` for 0.12: rejected by the
  owner.

## R5. Minimum version

- **Decision**: Neovim 0.13 or newer, stated in the README and the constitution.
- **Rationale**: `vim.hl.hl_op()` does not exist in 0.12. On 0.12 the editor would start and
  then raise an error on the first yank.
