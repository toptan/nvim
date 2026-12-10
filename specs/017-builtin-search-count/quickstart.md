# Quickstart: Validating the Built-in Search Count

## Prerequisites

- Neovim 0.13+ with this config
- A scratch file: `printf 'foo\nbar\nfoo\nfoo\n' > /tmp/t.txt`

## Scenarios

| # | Steps | Expected | Covers |
|---|-------|----------|--------|
| 1 | `nvim /tmp/t.txt`, type `/fo` | Match previewed before `<CR>` | US1-4, FR-004 |
| 2 | Finish `/foo<CR>` | `[2/3]` on the command line; nothing at the end of the line | US1-1, FR-001 |
| 3 | `n`, `N` | Count follows the match | US1-2 |
| 4 | `<Esc>` | Highlights cleared | US1-3, FR-003 |
| 5 | `yy`, then `dd` | Only the yank is highlighted | US2-1, US2-2, FR-005 |
| 6 | `:checkhealth vim.deprecated` | No deprecated functions | SC-002 |
| 7 | `nvim --headless "+qa"` | Exit 0, no output | SC-001 |
| 8 | `git grep -n 'config\.search\|SearchCountLabel' -- . ':!specs'` | No matches | FR-002, SC-003 |
| 9 | A file with over 999 matches, search | `[n/>999]` | edge case |
