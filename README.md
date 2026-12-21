# Dispatch action

## Usage

```yml
- name: Build step
  id: prev-step
  run: ...

- name: Dispatch for tests
  uses: empirical-run/dispatch-action@v1
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: production # or staging or mobile
    environment-variables: |
      BUILD_URL: ${{ steps.prev-step.outputs.url }}
    concurrency: |
      group: production/acme/web
      on-conflict: wait
```

## Inputs

Every input is optional.

- `auth-key`: Project API key, used to authenticate the request.
- `environment`: Slug of the environment to run the tests against. Without it, the run uses only the project's variables and the inputs of this step, and it has no reporters (no GitHub check, Slack or email).
- `name`: Name that tells this run apart from other runs on the same commit (1-100 characters), shown in the GitHub check, Slack and email. Defaults to the environment name.
- `branch`: Existing test repository branch to run. The run errors if the branch does not exist. Without it, a `pull_request` run uses the test branch named after the pull request's head branch, merged into the default branch, if that branch exists; other runs use the default branch.
- `tags`: Tags selecting the tests to run (e.g. `@smoke`), comma-separated or one per line. A missing `@` is added. Replaces the environment's tags.
- `exclude-tags`: Tags whose tests are skipped, comma-separated or one per line. Applied after every other selection. Replaces the environment's exclude tags.
- `test-case-ids`: Playwright test ids to run (e.g. `1bd02eced4141fc31282-084163cf0ce372bd31e7`), comma-separated or one per line. Only these tests run.
- `playwright-projects-match`: Glob patterns of the Playwright projects to run (e.g. `chromium*`), comma-separated or one per line. Replaces the environment's patterns.
- `playwright-projects-ignore`: Glob patterns of the Playwright projects to skip, comma-separated or one per line. Applied after `playwright-projects-match`. Replaces the environment's patterns.
- `environment-variables`: Environment variables for the test run, one per line (e.g. `NAME: value`). These override the environment's configured variables.
  - Use `BUILD_URL` to point the tests at the application build under test
  - For web, this points to a URL of the deployment (e.g. `https://staging.your-app.com`)
  - For mobile, this points to a downloadable file, ending in `.apk`, `.aab` or `.ipa`
- `metadata`: Key-value pairs for custom metadata, one per line (e.g. `key: value`).
- `concurrency`: Concurrency settings, with `group` and `on-conflict` (`cancel` or `wait`) on separate lines.
- `wait`: Defaults to `false`. When `true`, the step polls the run until it finishes and fails unless the run ended with no failures (snoozed failures are ignored). Bound the wait with the job's `timeout-minutes`. If the job is cancelled or times out while waiting, the action cancels the test run.
- `build-url`: **Deprecated**, the build URL is sent to tests as the `BUILD_URL` environment variable. Set it via `environment-variables` instead.

Reporters, reruns and the shard count can't be set from the action. Use the
[API](https://empirical.run/docs/api-reference/introduction) for those.

### Several runs on one commit

Give each run a `name` so each gets its own GitHub check, Slack message and email.

```yml
- name: Smoke tests
  uses: empirical-run/dispatch-action@v1
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: preview
    name: smoke
    tags: "@smoke"

- name: Checkout tests
  uses: empirical-run/dispatch-action@v1
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: preview
    name: checkout
    playwright-projects-match: chromium*
    tags: |
      @checkout
      @payments
```

### With metadata

```yml
- name: Dispatch for tests
  uses: empirical-run/dispatch-action@v1
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: production
    environment-variables: |
      BUILD_URL: ${{ steps.prev-step.outputs.url }}
    metadata: |
      version: 1.2.3
      pr_number: 42
```

### Wait for the run to finish

```yml
- name: Run tests
  uses: empirical-run/dispatch-action@v1
  timeout-minutes: 60
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: production
    wait: true
```

### Vercel deployments

If you are dispatching test run requests for Vercel deployments, it is a good idea to add the GITHUB_TOKEN
environment variable to pull branch info.

```yml
- name: Dispatch for tests
  uses: empirical-run/dispatch-action@v1
  with:
    auth-key: ${{ secrets.EMPIRICALRUN_KEY }}
    environment: production # or staging or mobile
    environment-variables: |
      BUILD_URL: ${{ github.event.deployment_status.target_url }}
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Versioning

Use `@v1` to receive backwards-compatible fixes without automatically adopting
breaking releases. Pin an exact version such as `@v1.0.0` when you need an
unchanging release reference.

## Development

Source lives in the empirical monorepo under `github-actions/dispatch` (part of
the pnpm workspace). The public `empirical-run/dispatch-action` repo is a
distribution mirror (`action.yml` + generated `dist/`), published by the
`sync-github-action-dispatch` workflow. Monorepo `main` syncs to both public
`main` (v1 and legacy `@main` consumers) and public `release/v2`. Stable
releases are published as exact and moving major-version tags. See the
[release guide](https://github.com/empirical-run/test-generator/blob/main/github-actions/RELEASING.md)
for the release steps.

```sh
pnpm install
pnpm --filter @empiricalrun/shared-types build
pnpm --filter @empiricalrun/dispatch-action build
```
