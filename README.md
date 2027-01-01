# p6m7g8-actions/p6-gh-pr-labeler

- [p6m7g8-actions/p6-gh-pr-labeler](#p6m7g8-actionsp6-gh-pr-labeler)
  - [Usage](#usage)
  - [Behavior](#behavior)

## Usage

```yaml
      - name: Label PRs
        uses: p6m7g8-actions/p6-gh-pr-label@main
        with:
          gh_token: ${{ secrets.GITHUB_TOKEN }}
```

The `gh_token` input is optional. Repositories without the org PAT (for example user owned
`pgollucci/*` repos, which receive no org secrets) pass an empty value and the action falls back to
`github.token`. That token can add labels when the calling job grants `pull-requests: write`.

## Behavior

When the pull request author matches the `owner` input, the action adds both `contribution/core` and
`auto-merge` in a single `addLabels` call.

The label set is read back from the API with `listLabelsOnIssue` rather than from
`github.event.pull_request.labels`, because the event payload is a snapshot captured before the step ran.
Only labels that are actually missing are sent, and the step logs what it added.

Both labels therefore land on the first run. The action does not rely on a label event re-triggering the
workflow, so it behaves the same whether `gh_token` is a PAT or `GITHUB_TOKEN`.
