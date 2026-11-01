# Lrssn style guide

This repo is for all the different style guides I'll use going forward.

## [Git](Git)

A guide for how to create, structure and maintain git repos. This also covers GitHub issues and pull requests.

## [JavaScript](Javascript)

A style guide for JavaScript. Based on the [Google styleguide](https://google.github.io/styleguide/jsguide.html).

## [TypeScript](Typescript)

A style guide for TypeScript. Heavily based on the [Google styleguide](https://google.github.io/styleguide/tsguide.html).

## [Docker](Docker)

A style guide for Docker images and development. Based on Docker's [building best practices](https://docs.docker.com/build/building/best-practices/).

## [Go](Go)

A style guide for the Go language. Heavily based on the [Google styleguide](https://google.github.io/styleguide/go/) and [Effective Go](https://go.dev/doc/effective_go).

## [Bash](Bash)

A guide for creating bash scripts for both Windows and Linux. Heavily based on the [Google styleguide](https://google.github.io/styleguide/shellguide.html).

## [Markdown](Markdown)

A guide for writing good markdown files. Heavily based on the [Google styleguide](https://google.github.io/styleguide/docguide/style.html).

## [LaTeX](Latex)

A style guide and theme for writing different types of documents and plugins in LaTeX. The theme uses the [color palette](Colors).

## [C++](Cpp)

A style guide for C++. Heavily based on the [Google styleguide](https://google.github.io/styleguide/cppguide.html).

## [Python](Python)

A style guide for Python. Heavily based on the [Google styleguide](https://google.github.io/styleguide/pyguide.html) and [PEP 8](https://peps.python.org/pep-0008/).

## [Perl](Perl)

A style guide for Perl. Based on [perlstyle](https://perldoc.perl.org/perlstyle) and Perl Best Practices.

## [Rust](Rust)

A style guide for Rust. Based on the [Rust style guide](https://doc.rust-lang.org/style-guide/) and the [Rust API guidelines](https://rust-lang.github.io/api-guidelines/).

## [Haskell](Haskell)

A style guide for Haskell. Based on [Johan Tibell's style guide](https://github.com/tibbe/haskell-style-guide) and the [Kowainik style guide](https://kowainik.github.io/posts/2019-02-06-style-guide).

## [Ruby](Ruby)

A style guide for Ruby. Based on the community [Ruby Style Guide](https://rubystyle.guide/) and [RuboCop](https://rubocop.org/).

## [Agentic development](Agentic)

A guide for working with AI coding agents: the instruction file, scoping tasks, permissions, verification, Git and review.
Based on the [AGENTS.md](https://agents.md/) convention and the [Claude Code documentation](https://code.claude.com/docs/).

## [Brand](https://github.com/Lrssn-blog/Brand-guide)

A guide for the Lrssn brand: name, logo, colors, typography, and voice and tone.
It lives in its own repository and builds on the [color palette](Colors).

## [Color themes](https://github.com/Lrssn-blog/Color-theme)

Lrssn Shore and Lrssn Hearth, the light and dark color themes, for VS Code, Neovim, terminals, Omarchy, the website and LaTeX.
They live in their own repository, and the [color palette](Colors) lists their main colors.

## [Design system](https://github.com/Lrssn-blog/Design-system)

The tokens, base styles and components that make a page look like Lrssn, in plain CSS, in Lrssn Shore and Lrssn Hearth.
It lives in its own repository, and takes its colors from the color themes and its rules from the brand guide.

## Checks

Pull requests run [markdownlint](https://github.com/DavidAnson/markdownlint-cli2) and a link check via GitHub Actions.
To lint locally, run `npx markdownlint-cli2`.

## Config files

Most guides have a `Tooling` section with linter and formatter settings.
The same settings are available as ready to copy files next to each guide, for example [`src/cpp/.clang-format`](./src/cpp/.clang-format).
They are generated from the code blocks in the guides, and CI fails if they differ.
After changing a block in a guide, run `scripts/configs.py --write` to update the files.

## Wiki

The guides are mirrored to the [GitHub wiki](https://github.com/Lrssn-blog/Style-guide/wiki) whenever `main` changes.
Do not edit the wiki directly, since the next sync overwrites it.
Edit the Markdown files in this repository instead.
The sync is done by [`scripts/sync-wiki.sh`](./scripts/sync-wiki.sh) in the `Wiki` workflow.

## License

Copyright (C) 2025 Lrssn-blog.

The guides and the other files in this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](./LICENSE) (CC BY-SA 4.0), with these exceptions:

- The code blocks in the guides and the ready to copy files in `src/`, which are the config files and `AGENTS.template.md`, are dedicated to the public domain under [CC0 1.0](./LICENSE-CC0).
  You can copy them into a project without credit or conditions.
- The scripts in `scripts/` are free software: you can redistribute them and modify them under the terms of the [GNU Affero General Public License](./LICENSE-CODE), either version 3 of the License or (at your option) any later version.
- `CODE_OF_CONDUCT.md` is adapted from the Contributor Covenant and keeps its license.
- Text and code taken from another style guide keep their original license, which the guide names at the top.
  The code samples taken from the Google style guides are licensed under the [Apache License 2.0](./LICENSE-APACHE).
