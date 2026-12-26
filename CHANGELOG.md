# Changelog

## 1.0.1

No functional changes.

### Maintenance
- Updated the packaging tools (`@vscode/vsce` 4, `minimatch` 11) to resolve every `npm audit` advisory. They are development dependencies and were never part of the extension.

## 1.0.0

First stable release. No functional changes since 0.3.0: commands, settings, views and the minimum VS Code version (1.90) stay the same.

### Maintenance
- Built with TypeScript 6, and releases are packaged with Node.js 22.
- Dependabot checks the npm packages and GitHub Actions every week.

## 0.3.0

### Security
- Commit graph: row actions run only a fixed list of commands, and both panels accept nothing but full commit SHAs from their webview. Before, the graph ran `gitsight.<anything the page sent>`.
- Webviews: the Content Security Policy no longer allows remote images or inline styles; only the panel's own nonce'd style and script load.
- `gitsight:` URIs are validated before use, and reading the working-tree version of a file can no longer leave the repository (`../../…`).
- Commands invoked with `{ repo, sha }` arguments, and branch / tag names coming from the repository, are rejected if git could read them as an option.
- Remote URLs: only plain host names are accepted and the repository path is percent-encoded, so a crafted remote cannot produce a link to another site or break out of a hover link.
- Commit tooltips in the views escape the author, email and refs: a commit can no longer add links or remote images to them.
- The extension declares that it does not run in untrusted workspaces (Restricted Mode) or virtual workspaces.

### Performance
- Background git commands run with `GIT_OPTIONAL_LOCKS=0`: they no longer rewrite `.git/index`, which re-triggered a refresh of every view after each refresh and could collide with your own git commands.
- Saving a file no longer clears the blame cache or reloads every view, the CodeLens and the commit graph; only what shows working-tree state (file history, changes annotation) is refreshed.
- Commit graph: not reloaded while its tab is hidden (it reloads when shown again), stale `git log` results are dropped, and filtering toggles classes instead of rebuilding the whole table on each keystroke.
- Commit details: the four git queries run in parallel, and a slower earlier request can no longer overwrite a newer one.
- The remote provider is cached per repository (it was resolved with `git remote -v` on every hover), and repository lookup no longer does a synchronous `stat` on every call.

## 0.2.4

- README, CHANGELOG and release notes in English.
- Marketplace metadata: links to the issue tracker and homepage, gallery banner, pricing and more keywords.

## 0.2.3

- The extension ID is now `jamartif.gitsight-free`, because `gitsight` was already taken in the Visual Studio Marketplace. Settings (`gitsight.*`), commands and views are unchanged. If you installed an earlier version from a `.vsix`, uninstall it first so you do not end up with both.

## 0.2.2

### Security
- Release workflow: the version is validated as a whole string (`[[ =~ ]]`) before being written to `$GITHUB_OUTPUT`; with `grep`, a version containing a newline could add extra outputs.
- Branch and tag names are validated with `git check-ref-format`, which rejects names such as `branch.lock` or `a/.b`.

### Changes
- The `branchOrigin` history cache has a limit (500,000 SHAs, evicting the least recently used) and is cleared when a workspace folder is closed.
- `branchOrigin` uses the same limit (20,000 commits) for the commit's ancestry and for each branch's first-parent history, so it no longer misses the branch of old commits in long histories.

## 0.2.1

### Security
- Details panel: a commit message can no longer create its own links (e.g. `[#1](command:...)`). Only `#123` references are linked, to the remote's https issue URL, and the panel has `enableCommandUris: false`.
- Hovers: command links are limited to GitSight's own commands.
- Revisions starting with `-` are rejected before reaching git (prevents option injection such as `--output=<file>`). SHA search only accepts hexadecimal.
- Release workflow: the version typed by hand is passed through an environment variable instead of being interpolated into the script.

### Changes
- Author search treats the text literally (`--fixed-strings`), like message search.
- `branchOrigin` caches each branch's history while its tip does not change and runs at most 6 git processes at once.

## 0.2.0

- Commit details: shows the branch the commit was made on, the branch it branched from (with the fork commit) and the branches that contain it. Recovers the name of deleted branches from the merge commit message.
- Fixed the duplicated file count in the commit stats.

## 0.1.0

- First release: inline and status bar blame, hovers, CodeLens, file annotations (blame, heatmap, changes), Commits, File History, Line History, Branches, Remotes, Tags, Stashes, Worktrees, Contributors and Search & Compare views, interactive commit graph, commit details panel, links to GitHub/GitLab/Bitbucket/Azure DevOps/Gitea and Git actions (checkout, merge, rebase, cherry-pick, revert, reset, tags, stash, worktrees).
