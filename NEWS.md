# pr.helpers (development version)

* The documentation of the development version is now at <https://morrison-lab.github.io/pr.helpers/dev/>.
  The old addresses redirect there.
  A later release will get a copy of its own, and a menu lists the versions.
  The site is now built by the shared `altdoc-multiversion-docs.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha):
  one job builds it with a token that can only read, and a second job deploys it.
  The link to the site in the advanced article now names its current address.

* The workflows now ask for only the permissions that they need.
  Apart from the Copilot setup, the checkout steps in this repository's own workflow files
  no longer store the job's token.
  The documentation workflow no longer pastes the tag typed for a manual run
  into a shell command.
  A new check, `lint-workflows.yml`, fails a pull request that brings such a problem back.

* The `/document` and `/style` comment commands no longer run a pull request's code with a token that can write.
  One job runs the code with a token that can only read, and a second job pushes the changed files.
  The commands refuse a pull request from a fork, since the workflow's token cannot push there,
  and stop when the branch changes while they run.

* The workflows now name each action from outside the lab by its full commit,
  with the version in a comment, so an action's owner cannot change the code that they run.
  Dependabot now proposes updates of both each week,
  and its pull requests skip the version and `NEWS.md` checks.

* The documentation check (`R-check-docs.yml`) now calls the shared `check-extra.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of carrying its own copy.
  It checks the same files as before.

* Added `AGENTS.md` and `.claude/settings.json` so AI coding agents load the shared lab rules from [`Morrison-Lab/ai-config`](https://github.com/Morrison-Lab/ai-config); both are excluded from the package build.

* The docs workflow installs the R package from `quarto-dev/quarto-r`,
  because `quarto-dev/quarto` has no R package and failed dependency
  resolution ([`gha#1137`](https://github.com/Morrison-Lab/gha/issues/1137)).

* The documentation check no longer fails when a newer `roxygen2` only rewrites
  the `Config/roxygen2/version` or `RoxygenNote` field in `DESCRIPTION`.
  It still fails on any other change to `DESCRIPTION`, `NAMESPACE`, or `man/`.

* Added `pr_init()`, `pr_resume()`, `pr_fetch()`, `pr_push()`, `pr_pull()`,
  `pr_merge_main()`, `pr_view()`, `pr_pause()`, `pr_finish()`, and
  `pr_forget()` helpers for pull/merge request workflows inspired by
  `{usethis}` and extended for GitLab support.
* Added `pr_request_url()` to generate GitHub pull request and GitLab merge request URLs from git remotes.
* Switched from pkgdown to altdoc for documentation generation. Now using Quarto Website for documentation with native math equation support via MathJax.
* Removed pkgdown-specific configurations and workflows.
* Retained RevealJS multi-format support for Quarto vignettes and articles.
* Fixed index page rendering by switching from `index.md` to `index.qmd` to properly process Quarto include directive (#58)
* Switched from `pkgdown` to `altdoc` (#45)
* Updated lintr configuration to match serodynamics reference with enhanced linter rules
* PR preview comments now use `recreate: true` to ensure they always appear at the bottom of the PR conversation, preventing them from being hidden in collapsed sections (#31)

* Added RevealJS presentation format for Quarto vignettes and articles in pkgdown documentation. HTML pages now display an "Other Formats" section with links to slide versions (#29)

# pr.helpers 0.0.0.9000

* Initial development version
