# Contributing to Trailmark

Thanks for wanting to help. Trailmark itself was built with AI
assistance, and contributions made with AI tools are welcome here —
encouraged, even. What matters is the change: does it respect the
specs, and is `make check` green. That bar is the same for everyone,
and it is the whole bar.

## Quickstart

You need Go (the version pinned in [go.mod](go.mod)). The test suite
needs no network access; it runs entirely against synthetic fixtures.
Running the TUI itself needs an interactive terminal, and local
Claude Code or Codex logs on the machine to be interesting — the
tests need neither.

```sh
git clone https://github.com/juanrubio/trailmark.git
cd trailmark
make check   # vet + full offline test suite
make build   # builds ./trailmark
```

One privacy rule up front: real session logs and memory files are
personal data. Never commit real ones — fixtures and demo data are
always synthetic.

## Where things live

[AGENTS.md](AGENTS.md) has the map of the repo and the rules that
aren't obvious from the code. It is written for AI coding tools and
new humans alike — start there, or point your agent at it.

## The contribution loop

1. **Issue first for bigger things.** Small fixes can go straight to
   a PR; anything larger deserves a short issue so the shape can be
   agreed before code is written.
2. **Docs before behaviour.** [PRD.md](PRD.md), [UX.md](UX.md), and
   [docs/providers.md](docs/providers.md) describe the exact
   behaviour. If your change alters behaviour, update the relevant
   doc in the same PR.
3. **Code and tests together.** New behaviour comes with tests;
   rendering changes update the visual expectations deliberately
   (how is in [AGENTS.md](AGENTS.md)). Test fixtures are always
   synthetic — never real logs or memory files.
4. **`make check` green**, then open the PR. Commit subjects are
   plain imperative sentences, as in `git log` ("Add read-only
   Memories browser for Claude Code and Codex").

Looking for a place to start? A new read-only harness adapter is the
most natural extension — [README.md](README.md) names GitHub Copilot
CLI, Muse Code, Pi, and OpenCode as future candidates, and
[docs/providers.md](docs/providers.md) is the contract to follow.
Bookmarks, personal labels, and previewable Markdown context export
are listed there as next enhancements too.
