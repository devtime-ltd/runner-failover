# runner-failover

Route CI jobs to your self-hosted runner when it's online, and to a fallback
runner when it isn't. One promise: **your CI never blocks because of this
action.** Any API error, bad token, or rate limit selects the fallback with a
warning, by design and without configuration.

Built as a composite action with no dependencies beyond `curl` and `jq` (both
preinstalled on GitHub-hosted runners), so there is no Node runtime to go
stale.

## Usage

```yaml
jobs:
  determine-runner:
    runs-on: ubuntu-24.04
    outputs:
      runner: ${{ steps.pick.outputs.runner }}
    steps:
      - uses: devtime-ltd/runner-failover@v1
        id: pick
        with:
          primary: self-hosted,homelab
          fallback: ubuntu-24.04
          token: ${{ secrets.RUNNER_READ_PAT }}

  build:
    needs: determine-runner
    runs-on: ${{ fromJson(needs.determine-runner.outputs.runner) }}
    steps:
      - uses: actions/checkout@v7
      # ...
```

## Inputs

| Input | Description |
| --- | --- |
| `primary` | Comma-separated labels of the preferred runner. Selected when at least one online runner has **all** of these labels. |
| `fallback` | Comma-separated labels used when no primary runner is online (or the check fails). |
| `token` | Token that can read the repository's self-hosted runners. See below. |

## Outputs

| Output | Description |
| --- | --- |
| `runner` | JSON array of labels; use with `fromJson()` in `runs-on`. |
| `used-fallback` | `"true"` when the fallback was selected. Useful for alerting when your self-hosted capacity is down. |

## Token

The default `GITHUB_TOKEN` cannot list self-hosted runners (the `administration`
permission is not grantable to workflow tokens), so you need a fine-grained PAT
with **Administration: read-only** on the repository, stored as a secret.

[Create the token with everything prefilled](https://github.com/settings/personal-access-tokens/new?name=runner-failover&description=Read-only%20runner%20status%20for%20the%20runner-failover%20action&administration=read&expires_in=90),
then:

1. **Set the Resource owner to your organization by hand.** Do not trust a
   URL-prefilled owner: a [known GitHub bug](https://github.com/orgs/community/discussions/188111)
   can visually select the org while creating the token under your personal
   account.
2. Choose "Only select repositories" and pick your repo.
3. Generate, and save it as a repository secret (e.g. `RUNNER_READ_PAT`).

If the token ever expires, CI keeps working: every run simply uses the
fallback runner and annotates a warning until you rotate it.

## Behaviour details

- "Online" means GitHub reports the runner as online at check time; a runner
  that dies between the check and job assignment will still queue that job.
- Matching requires all `primary` labels on a single runner (subset match).
- Checks the first 100 runners in the repository.
- Repo-level runners only in v1; org-level runner support may come later.

## License

MIT
