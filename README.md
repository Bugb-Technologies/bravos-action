# Bravos security gate

A GitHub Action that gates pull requests on the repository's
[GuardLink](https://docs.bugb.io/guardlink/) threat model. It makes the same rulings
as the pre-PR gate in [Bravos](https://docs.bugb.io/bravos/):

1. **The threat model parses and resolves:** `guardlink validate .`
2. **New claims meet the evidence bar:** `guardlink lint . --since <merge base>`
3. **No undisclosed new exposure:** each new unmitigated `@exposes` must be named in
   the pull request description by its threat and asset id, for example
   `#cmdi on #api`.
4. **No confirmed exploit on a changed file**, unless that file carries an
   `@ticket` for the same threat and asset. A ticket with an `until` date counts
   through that day (UTC). After it the claim blocks again, and the error names the
   ticket and its date.

It also writes `guardlink.sarif` for code scanning, and, where the repository keeps
Bravos security decision records (`.guardlink/records/`), reports whether a code
owner approved each record the pull request changes. That report never fails the
step: your branch protection is what makes a pull request wait for the review. It
runs the base branch's copy of Bravos's check, never the pull request's, and reads
reviews with the job's own token.

It runs guardlink (and, for the records report, Node): no model, no secret you add and
no licence. A gate input that fails or does not parse fails the step as unknown; it
never passes.

## Use

```yaml
name: security gate
on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

permissions:
  contents: read
  security-events: write
  actions: read
  # For the security decision records check (report-only); leave it out to skip that check.
  pull-requests: read

jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - id: bravos
        uses: Bugb-Technologies/bravos-action@v1
      - if: always() && steps.bravos.outputs.sarif-file && github.event.pull_request.head.repo.full_name == github.repository
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: ${{ steps.bravos.outputs.sarif-file }}
          category: guardlink
```

`fetch-depth: 0` is required: the gate compares against the merge base. `edited`
re-runs the gate when the description is changed to disclose an exposure.

## Inputs

| Input | Default | What it is |
| --- | --- | --- |
| `base-ref` | the pull request's base branch | the branch to compare against |
| `pr-body` | the pull request description | where new exposures must be named |
| `working-directory` | `.` | the folder that holds `.guardlink/` |
| `guardlink-version` | `2.10.0` | the guardlink version installed from npm (the one Bravos 1.43.0 pins) |
| `sarif` | `true` | write `guardlink.sarif` |
| `records-check` | `true` | report whether a code owner approved each security decision record this pull request changes; never fails the step |
| `github-token` | the job's token | the token the records check reads reviews with |

## Outputs

| Output | What it is |
| --- | --- |
| `sarif-file` | the path of `guardlink.sarif` |
| `new-exposures` | how many new unmitigated exposures the pull request adds |

## The threat model

The annotations come from your team or your coding agent. With Bravos
(`npm install -g @bugb-technologies/bravos`), `bravos setup` sets a repository up and
its skills write the annotations. `bravos setup --ci` writes this gate and a nightly
workflow as plain workflow files instead of this action. See
[Run Bravos in CI/CD](https://docs.bugb.io/bravos/guides/run-bravos-in-cicd/).

## Licence

Bravos Software Licence: see [LICENSE](LICENSE).
