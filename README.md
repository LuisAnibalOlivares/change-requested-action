# change-requested-label-action

Composite action that reacts to a `changes_requested` review on a pull request:

1. Applies the `changes-requested` label to the pull request.
2. Converts the pull request back to draft (best effort, see below).

## Usage

```yaml
- name: Add "change requested" label if needed
  if: github.event.pull_request.draft == false
  uses: rapid-recovery-agency-inc/change-requested-label-action@main
```

## Inputs

| Input   | Required | Default        | Description                                                                                            |
| ------- | -------- | -------------- | ------------------------------------------------------------------------------------------------------ |
| `token` | no       | `GITHUB_TOKEN` | Token used for the draft conversion. Pass a PAT or GitHub App token for the conversion to take effect. |

## Draft conversion requires a non-default token

GitHub does not permit the workflow `GITHUB_TOKEN` (the `github-actions[bot]`
identity) to convert pull requests to draft: the `convertPullRequestToDraft`
GraphQL mutation fails with `FORBIDDEN` even when the workflow grants
`pull-requests: write`. Labeling is unaffected — it succeeds with the default
token.

Because of that platform restriction:

- With no `token` input, the conversion step warns and the workflow run stays
  green instead of failing. The label is still applied.
- To enable real conversion, create a PAT (or GitHub App token) with
  pull-request write access, store it as a repository or organization secret,
  and pass it in:

```yaml
- uses: rapid-recovery-agency-inc/change-requested-label-action@main
  with:
    token: ${{ secrets.PR_AUTOMATION_PAT }}
```
