# penv-cloud connect

The reusable workflow that penv-cloud Connect stubs call.

This repository is public **so you can read it before you run it**. When you connect a repository in
penv-cloud, it opens a pull request into your repo adding a small workflow that calls the file in
this repository — which means this code runs inside your CI. You should be able to audit every line
of it, and it is kept small enough that you can.

## What it does

[`.github/workflows/connect.yml`](.github/workflows/connect.yml) proves one thing: that a pipeline
can authenticate to penv-cloud as the machine identity you bound to it.

1. Asks the runner for a short-lived OIDC token, with your workspace id as the audience.
2. Exchanges that token for a credential that expires within the hour.
3. Lists the secret **names** it can reach and prints the count.

That is the whole job.

## What it does not do

- **Reads no repository secrets.** There is nothing to store — the identity is proved per run by a
  token the runner mints on demand. That is the entire point of Connect.
- **Reads no secret values.** Listing returns names only, so proving access reveals nothing.
- **Writes nothing.** No files, no commits, no step outputs, no `$GITHUB_ENV`.
- **Uses no third-party actions.** `curl` and `jq`, both already on the runner. A compromised
  action here would run in every customer's pipeline.
- **Does not deliver secrets to your build.** That is a separate workflow you write yourself.

The OIDC token and the credential live in a single shell in a single step, and both are masked.
Neither becomes a step output or an environment file, because either would make them readable by
every later step and printable whenever debug logging is on.

## Pin by SHA, never by tag

Stubs reference this workflow by **full 40-character commit SHA**:

```yaml
jobs:
  connect:
    uses: OWNER/REPO/.github/workflows/connect.yml@<40-char sha>
```

Never a tag. A tag can be moved by whoever owns it after you adopt it, which is precisely how
`tj-actions/changed-files` was turned malicious for 23,000+ repositories in a single afternoon
(CVE-2025-30066). A commit SHA cannot be repointed. Repinning is a deliberate act you take after
reading the diff, and that is the point.

Changes here reach you as a new pull request you review — never silently.

## The caller must grant `id-token: write`

```yaml
permissions:
  id-token: write
  contents: read
```

This does **not** inherit into a reusable workflow owned by another account. Without it the runner
mints no token at all, and the failure reads like a penv-cloud bug rather than a missing permission.
The generated stub already includes it.

## Inputs

| Input | Required | Default | What it is |
|---|---|---|---|
| `audience` | yes | — | Your penv-cloud workspace id, which is also the OIDC audience. A token minted for another workspace cannot authenticate to yours. |
| `api-origin` | no | `https://penv.cloud` | The penv-cloud API origin. Set only for a self-hosted deployment. |

## Removing it

Delete the workflow from your repository, or revoke the trust in penv-cloud. Revoking stops it
working immediately, whether or not the workflow is still there.
