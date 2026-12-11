# CODEOWNERS Checker

Paste a GitHub `CODEOWNERS` file and a list of changed paths. For each path it shows who owns it, which line won, and which earlier lines matched and lost.

**Live:** https://thiraphat-ps-dev.github.io/codeowners-checker/

One HTML file. No build step, no dependencies, no network requests.

## What it does

In a CODEOWNERS file the last line that matches a path decides its owners, so the answer to "who reviews this file?" depends on line order as much as on the patterns. CODEOWNERS Checker works that out for a list of paths.

- **Owner per path.** Each path shows its owners, the line number and pattern that won, and a sentence on why that pattern matches (anchored at the root or not, a whole directory, direct children only).
- **The lines that lost.** Every earlier line that also matched the path is listed under it, nearest first.
- **Paths with no owner.** A path is listed as having no owner when no line matches it, when the winning line has a pattern and no owners (this is how CODEOWNERS removes ownership), or when the winning line lists only owners GitHub cannot read. These are shown first.
- **Per-owner summary.** How many of the pasted files each user, team or email is asked to review, with the paths.
- **Problems in the file, with line numbers.**
  - Syntax the GitHub docs say does not work: `!` negation, `[ ]` character ranges, and `\#` to start a pattern with `#`.
  - Owners that are not `@username`, `@org/team-name` or an email address, for example a missing `@` or a comma between owners.
  - The same pattern on two lines. Only the later line counts.
  - "Shadowed here": a line that matches some of the pasted paths and wins none of them, because a later line matches the same paths.
  - A line whose first word looks like an owner, a pattern that cannot match anything (`/`, or an empty part as in `a//b`), and a file of 3 MB or more, which GitHub does not load.
- **Lines that matched nothing.** Folded, as information. They may match other files in the repository.

## Input it understands

The left box takes the text of a CODEOWNERS file. The right box takes paths, one per line, in any of these forms, detected per line:

- plain paths, as printed by `git diff --name-only`
- `git status --short` (`XY path`, `R  old -> new`, quoted paths)
- `git diff --name-status` (`M<tab>path`, `R087<tab>old<tab>new`)
- `git diff --stat` (`path | 12 ++--`, `Bin` lines, `{old => new}` renames; the totals line is dropped)

For a rename the new path is used. A leading `./` or `/` is removed, repeated paths are checked once, and Windows (CRLF) line ends are fine in both boxes.

## Pattern rules

Taken from GitHub's page [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), including every pattern in its example file:

- The last matching line wins. A line with a pattern and no owners removes ownership.
- `*` matches every file. `*.js` matches at any depth.
- `/build/logs/` is the directory at the repository root and everything below it. `apps/` is an `apps` directory anywhere. `/apps/github` matches the directory's contents too.
- `docs/*` matches `docs/getting-started.md` and not `docs/build-app/troubleshooting.md`. This differs from `.gitignore`.
- `**/logs` matches a `logs` directory at any depth.
- Paths are case sensitive. `#` starts a comment, also after the owners on a line.
- `!`, `[ ]` and `\#` do not work.
- CODEOWNERS files must be under 3 MB.

Taken from the gitignore rules, which the GitHub page says CODEOWNERS mostly follows but does not spell out one by one: a `/` in the middle of a pattern anchors it at the root, `*` and `?` stop at `/`, `**` stands for any number of directories, `\` makes the next character literal (so a space in a path is written `\ `), and a name without wildcards matches a file or a whole directory. These rules were compared with `git check-ignore` on generated patterns and paths (`node crosscheck.js`).

## Limits

- It reads the two texts you paste. It cannot read the repository, so it cannot tell whether a path exists, whether a pattern matches any real file, or which `CODEOWNERS` file GitHub uses when a repository has several (`.github/`, the root, then `docs/`).
- It cannot tell whether a user or team exists, is visible, or has write access. GitHub assigns no owner in those cases, and this tool will still show the name.
- "Shadowed here" and "matched nothing" are about the pasted paths only. Other files in the repository can give a different picture.
- Where the GitHub docs are silent, the tool makes these choices, which were not checked against GitHub itself:
  - A line using `!`, `[ ]` or `\#` is left out completely. The docs say this syntax does not work and that lines with invalid syntax are skipped, but do not say whether each of these counts as invalid or is read as literal text.
  - A line with a malformed owner still takes part in matching, and only that owner is dropped. GitHub may skip the whole line instead.
  - Which characters are allowed in a user or team name is not documented. The tool accepts letters, digits, `-` and `_` for users and organizations, and also `.` for team names.
  - A `#` starts an inline comment only at the start of a word. `docs/a#b` is read as a pattern.
  - `docs/*.md` and other patterns that end in a wildcard other than a bare `*` follow gitignore: a directory whose name fits brings its contents along.
  - "Under 3 MB" is read as 3,000,000 bytes.
- GitLab and Bitbucket use similar files with different rules (sections, `!` exclusions). Those are not handled.
- A directory in the path list (for example `?? scripts/` from `git status`) is checked as one path. The files inside it can have other owners.
- `git diff --stat` shortens long paths to `.../name`. Those lines are listed as unreadable; use `--name-only` or `--stat=200`.
- A plain path that starts with two status letters and a space, such as `AM notes.txt`, is read as `git status` output.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4183
```

Checks, with Node and git installed:

```bash
node test.js        # the rules above, the docs example, each problem type, each input format
node crosscheck.js  # the matcher against git check-ignore in a scratch repository
```

## License

MIT
