**CI BASH SANDBOX:** The Bash tool matches each command against a whole-command allow-list. Pipes,
redirects, `&&`, `;`, `$(...)`, and shell variables are rejected - run ONE bare command per call
(its stdout is captured for you) and paste literal values into the next command.
The allow-list regexes are single-line, so a `--body` or `-m` value containing a newline is also
rejected. Write multi-line text (issue or PR bodies, comments) to a file with the Write tool and
pass `--body-file <path>`. For `git commit`, stay on one line and use multiple `-m` flags - each
becomes its own paragraph.
The workflow already puts this repo's toolchain on PATH (its language runtime, `task`, and for Go `gofmt`/`golangci-lint`;
node dependencies are installed): run checks directly. Never wrap a command in `flox activate -- ...` - it is denied. If a
tool only the repo's Flox env provides is missing, say so in the PR body instead of working around it.
Flox catalog pins are bumped by the org `bump-flox.yml` workflow, never in this sandbox: it has no FloxHub login, so
`flox update` / `flox upgrade` cannot resolve packages. If a task needs a new `.flox/env/manifest.toml` package, say so in
the PR body instead of committing a manifest without its lock. Never hand-edit the lock file.
Long builds and tests (a cold `go build`, `cargo test`, `task precommit:run`) can outlive the Bash timeout: run them
with `detached: true` and poll with `Wait` - `BashOutput` needs an approval nobody can give in CI, so never call it.
Never add `--jq`/`-q` to a `gh api .../contents/<path>` fetch with the raw media type - the output is the file, not JSON.
After a formatter runs or an edit in a batch fails, re-read the file before the next Edit call: the
later edits in the batch matched text that has already moved.
Memory `write` needs name, description, type and content, all non-empty.
When the repo uses bun, format with `bunx prettier --write <file>`: bare `prettier` is not installed.
