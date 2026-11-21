# Vimniscient: notes for coding agents

A Rust + ratatui Vim trainer whose lessons run in the learner's own Neovim. The README explains the product and the lesson format; `VIMNISCIENT_RESEARCH_AND_ROADMAP.md` holds the current direction and the ground rules for changes.

## Layout

- `src/core/`: lessons, scheduling, progress, today's plan, `generate.rs` (generated practice texts), `corpus.rs`, `mnemonics.rs`.
- `src/ui/`: the ratatui screens. `src/system/`: Neovim, Hyprland and environment integration (`doctor.rs`).
- `content/`: lessons, cards, drills, missions, corpus and mnemonics, embedded at build time with rust-embed. `content/nvim/runner.lua` runs tasks inside Neovim.
- `extras/nvim/vimniscient.lua`: optional plugin config that users copy into their Neovim.

## Checks

```sh
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings   # CI fails on any warning
cargo build --examples && python3 tests/live.py      # plays lessons in tmux
python3 tests/check_neovim.py                         # solutions in real Neovim
UPDATE_GOLDEN=1 cargo test                            # after lesson or card edits; review the golden diff
```

## Content rules

- Written texts (shown in Learn) must be about the keys they drill: name or describe the key so the edit leaves the sentence true. Each task needs at least two written texts (`variants:`).
- Recall, reviews, Endless and Quick use generated texts when a task has `generate:`. A new generator kind must pass `tests/check_neovim.py` for 150 seeds.
- Key meanings and hooks live in `content/mnemonics.yaml`. Quote a `~` key in YAML, or it becomes null. Hooks are lowercase, because keys are case-sensitive.
- Avoid `s`/`S` in tasks (flash.nvim takes them). Neovim 0.12's default `an`/`in` operator-pending maps swallow typed-ahead words starting with "an" or "in" after `ct;`, so generated names avoid those.
- Corpus sources and licences: `content/corpus/sources.md`.

## Runner gotchas (`content/nvim/runner.lua`)

which-key replays keys (fast `ciw` gets garbled and counted twice), hardtime and precognition interfere with fast operator input, and lualine redraws on every key. The runner switches all of these off for each session. Count keystrokes with `vim.on_key`. Decode session JSON so that JSON null does not become the truthy `vim.NIL`.

## Decisions to respect

- No LLM or online dependencies in the app.
- No lowercase aliases for `:Hint`, `:Skip`, `:Reset` (declined).
- VimGolf is an optional extra, not part of the daily plan.
- Theme: Catppuccin-based, without orange or peach accents.
- The website lives in a separate private repository (`vimniscient-website`), not in this one.

## Releases

The maintainer uses the build installed with `uv tool` daily, so keep `main` working. After every code change, once the checks pass: commit, push to `main`, reinstall with `uv tool install --force --reinstall ~/Projects/code/vimniscient`, and confirm the installed binary is the new one (the maintainer's rule, after finding a stale install). Pushing a `vX.Y.Z` tag runs `release.yml`: maturin wheels to PyPI, `cargo publish` to crates.io and a GitHub release. The version lives in `Cargo.toml` only; `pyproject.toml` reads it. Commit messages are a short plain sentence without a type prefix.
