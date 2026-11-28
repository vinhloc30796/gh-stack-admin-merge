# gh-stack-admin-merge

A [GitHub CLI](https://cli.github.com/) extension that merges a
[stack of pull requests](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs)
from the bottom up and bypasses the merge rules that you are permitted to bypass.

`gh stack merge` and the merge box on GitHub obey the rules of the base branch:
required checks, reviews and the merge queue. When you have permission to bypass
those rules, this extension merges the stack anyway, the same as
`gh pr merge --admin` does for one pull request.

## Install

```bash
gh extension install vinhloc30796/gh-stack-admin-merge
```

It needs `gh` and [`jq`](https://jqlang.org/download/).

To update it, run `gh extension upgrade stack-admin-merge`. To keep one version, add
`--pin v0.1.0` to the install command. The versions are on the
[releases page](https://github.com/vinhloc30796/gh-stack-admin-merge/releases).

## Quickstart

1. Look at the plan first. `-n` merges nothing:

   ```bash
   gh stack-admin-merge <stack or pr> -n
   ```

   You can give the stack number or any pull request of the stack.

2. Merge the whole stack:

   ```bash
   gh stack-admin-merge <stack or pr>
   ```

   It asks before each pull request. Answer `y` to merge it. Any other answer stops,
   and the pull requests that merged stay merged. Add `-y` to merge with no question.

   Or merge only the bottom part, up to and including one pull request:

   ```bash
   gh stack-admin-merge <stack or pr> --until <pr>
   ```

3. Update your local branches:

   ```bash
   gh stack sync --prune
   ```

## Flags

| Flag | Meaning |
|---|---|
| `-u, --until <pr>` | Merge up to and including this pull request. Default: the top one. |
| `-m, --method <method>` | `squash`, `merge` or `rebase`. Default: `squash`. |
| `-n, --dry-run` | Show the pull requests that would merge. Merge nothing. |
| `-y, --yes` | Do not ask before each merge. Without a terminal, it does not ask. |
| `-R, --repo owner/repo` | Default: the repository of a pull request URL, else of the current directory. |

A pull request can be a number or a URL. With a URL, the command runs from any
folder.

## How it works

GitHub merges a stacked pull request only through the
[asynchronous merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request-asynchronously).
It permits a rule bypass only on the bottom unmerged pull request of a stack. So the
extension merges one pull request at a time:

1. It finds the stack, and the open pull requests from the bottom up to `--until`.
2. It refuses to start when one of them is a draft or has conflicts, so the plan
   does not merge in part.
3. For each pull request, it waits until GitHub has rebased it onto the base of the
   stack and can merge it. It shows the state of the pull request and asks. Then it
   merges it with `bypass_rules`.

## If it stops

| Message | Do this |
|---|---|
| `draft PRs cannot merge` | Mark the pull requests ready for review, then run the command again. |
| `PRs with conflicts` | Rebase the stack (`gh stack rebase` and `gh stack push`, or **Rebase stack** on GitHub), then run the command again. |
| `not in a GitHub repository` | Run it in a clone of the repository, or add `-R owner/repo`. |
| It stops after some merges | The pull requests below the failure stay merged. Fix the cause and run the same command again. It skips the merged pull requests. |
| `stopped` | You did not answer `y`. Run the same command again to continue from the first open pull request. |

## Limits

- Only github.com repositories with stacked pull requests.
- You need permission to bypass the rules of the base branch, for example the admin
  role, or a place in the bypass list of the ruleset. Without it, GitHub refuses
  the first merge.
- It does not use the merge queue, because a bypass merges directly.
- Unlike `gh stack merge`, the whole stack does not merge as one operation. Each pull
  request is a separate merge.

## Release

1. Set `version` in `gh-stack-admin-merge` to the new version, and commit.
2. Push a tag with the same version: `git tag v0.2.0 && git push origin main v0.2.0`.

The release workflow runs shellcheck, checks that the tag matches `version`, and
publishes the release with notes from the commits.

## License

[MIT](LICENSE)
