# AGENTS.md

## Cursor Cloud specific instructions

This repository contains Advent of Code 2021 solutions written in Ruby (Ruby 3.2, standard library only). Each numbered directory (`01/`, `02/`, `03/`, ...) holds one day's puzzle scripts (`puzzle01.rb`, `puzzle02.rb`) plus that day's `input.txt`.

### Services / how to run

- There is no server, build step, package manifest (`Gemfile`), or test suite. The "application" is the set of standalone Ruby scripts.
- Run a puzzle with `ruby puzzleNN.rb`. Each script prints its answer to stdout.

### Non-obvious gotchas

- Scripts read their input via the relative path `File.readlines('input.txt')`, so you MUST `cd` into the puzzle's directory before running. Running from the repo root (e.g. `ruby 01/puzzle01.rb`) fails with `No such file or directory -- input.txt`. Correct form: `cd 01 && ruby puzzle01.rb`.
- `02/puzzle01.rb` intentionally prints a per-line `Action: ...` trace before the final `Distance/Depth/Puzzle` result line; the last line is the answer.
