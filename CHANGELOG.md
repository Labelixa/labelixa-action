# Changelog

All notable changes to the Labelixa ZPL Lint action are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.4] - 2026-12-24

### Security
- An `api-url` that is not https is refused when `api-key` or `badge` is
  used (plain http is accepted only for localhost).
- Direct API calls do not follow redirects, and `cli-version` defaults to
  `0.4.0`, which has the same two protections for every other call.
- File names are escaped in annotations: a name with a line break in a
  pull request could inject workflow commands.

## [1.0.3] - 2026-10-20

### Changed
- The job summary shows an API error as the server's sentence only. The
  CLI report carries the error body as it came (a small JSON object), and
  the summary table used to print that JSON. Text that is not JSON is
  still shown as it came; `report.json` is written as the CLI produced it.

## [1.0.2] - 2026-10-19

### Fixed
- Trailing slashes in `LABELIXA_API_URL` are stripped with a loop instead
  of the `/\/+$/` pattern, which backtracked polynomially on a long run of
  slashes.
- The job summary table escapes backslashes before pipes, so a backslash
  already in a message can no longer undo the pipe escaping.

## [1.0.1] - 2026-09-28

### Changed
- Preview links are opt-in: `previews` now defaults to `false`. A preview
  link uploads the label content to the API and stores it as a shareable
  snippet, so a workflow author has to ask for it with `previews: true`.

### Security
- No child process is started through a shell, on Windows either: npx is
  run through npm's JavaScript entry point with the current Node binary,
  so file globs and `cli-version` are passed as arguments and never parsed
  as commands. `cli-version` must be a version or range.

## [1.0.0] - 2026-09-23

### Added
- Composite action wrapping the `labelixa` CLI: lints the given files or
  globs (ZPL by default; EPL, TSPL and CPCL by extension or `language`),
  fails the step at the chosen severity (`fail-on`), and writes a JSON
  report.
- Job summary with one row per file, each finding linked to its rule page
  (`https://labelixa.com/zpl/rules/<code>`), plus before/after previews on
  pull requests when the API's preview links are available.
- Rendered PNGs (after, and before on pull requests) uploaded as a
  workflow artifact; workflow annotations on the exact line of each
  finding.
- API key from a repository secret only; anonymous quota without one.
- Result badge in the job summary (`/badge/zpl-lint/passing.svg` or
  `failing.svg`), and an opt-in repository badge (`badge: true`, needs
  `permissions: id-token: write`): the run reports its status with GitHub's
  OIDC token and `https://labelixa.com/badge/gh/OWNER/REPO.svg` shows it.
  Public repositories only; pull request runs leave the badge unchanged.
