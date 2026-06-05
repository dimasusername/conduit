# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Read `README.md` for the domain, goals, hard constraints (C++17/20, zero-dep
core, CMake `-Werror`, Linux x86_64), and the ITCH 5.0 protocol details. Don't
restate them here.

## Status

Bare skeleton: `src/`, `include/`, `lib/`, `tests/` hold only `.keep`
placeholders. No `CMakeLists.txt`, no tests. Add the build/test commands to this
file once they exist.

## Agent notes

- The zero-dependency core and `-Werror` are the project's reason for existing —
  don't relax them to make progress. No suppressed warnings, no library pulled
  into the parse/book-build path.
