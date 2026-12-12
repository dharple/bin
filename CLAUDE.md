# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A public collection of small, standalone utility scripts meant to be dropped onto `$PATH`. There is no build system, package manager, or test suite. Each file at the repo root is one executable command, with no file extension.

This repo is public. Don't commit anything machine- or user-specific: no hostnames, private paths, keys, or personal data in scripts, examples, or commit messages.

## Checking changes

- Shell scripts: `shellcheck <script>`
- PHP scripts: `php -l <script>`
- To try a script, run it directly from the repo root, e.g. `./draw-title "hello"`.

## Conventions

- **Languages:** POSIX `sh` (`#!/bin/sh -e`), `bash` (`#!/usr/bin/env bash`), or PHP CLI (`#!/usr/bin/env php`). Use the simplest one that does the job. New files must be executable (`chmod +x`).
- **Header:** every script begins with a short comment describing what it does, followed by the `Legal Stuff` copyright block pointing at `LICENSE` (BSD 2-Clause). Copy the header from an existing script of the same language.
- **Style:** indent with 4 spaces (see `.editorconfig`). The tabs in `gitr`'s usage heredoc are intentional, since they're part of the output. PHP scripts end with the `// vim:ai:cin:et:ts=4:sw=4:fo+=or` modeline.
- **Git subcommands:** scripts named `git-<name>` work as `git <name>` once on `$PATH`. `gitr` runs a git (or `composer`/`npm`/`symfony`) command in every repo under the current directory, up to 5 levels deep, skipping `vendor/` and dot directories. A repo can opt out with `gitr skip enable`, which creates `.git/skip-gitr`.
- **Shared code:** `has-hidden-utf8` and `show-hidden-utf8` run `build-hidden-utf8-pcre` from their own directory (`__DIR__`) to get their regex. Keep these three scripts together and keep the generator's output format stable.
- **README.md** is the index of scripts, grouped by category. Add or update an entry there whenever a script is added, renamed, or changes behavior.
