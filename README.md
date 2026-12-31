# gutenberg-trial

An unofficial copy of [Gutenberg](https://wordpress.org/gutenberg/), the WordPress editor, kept for a short experiment with its browser tests in CI. It isn't connected to the Gutenberg or WordPress projects, and nothing here goes back to them.

**Don't use this copy on a website.** It holds old versions and gets no updates. The real plugin is at [wordpress.org/plugins/gutenberg](https://wordpress.org/plugins/gutenberg/).

- The branches named `replay-` and a number hold Gutenberg's own code and history, plus `.github/why-is-my-test-red.yml` and `.github/workflows/trial-suite.yml`. Gutenberg's own workflow files are left out. Links and @names are taken out of the commit messages, so all commit ids differ from the original's.
- The branch `main` holds only this page, the same two files and `.github/workflows/analyse-failure.yml`.

Gutenberg's code belongs to its authors. Its licence, GPL-2.0-or-later with newer parts also under MPL-2.0, is in the file `LICENSE.md` on the `replay-` branches.
