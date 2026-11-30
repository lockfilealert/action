# LockFileAlert GitHub Action

Upload your lockfiles and SBOMs to [LockFileAlert](https://lockfilealert.com) on every push, and fail the build when a known vulnerability of a chosen severity is open.

LockFileAlert keeps watching after the build: when a new CVE hits a package in your `composer.lock`, `package-lock.json` or any other lockfile, you get an alert by email, Slack, webhook or an issue in your tracker.

## Usage

```yaml
name: Dependency check
on: [push]

jobs:
    lockfilealert:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: lockfilealert/action@v1
              with:
                  token: ${{ secrets.LOCKFILEALERT_TOKEN }}
                  fail-on: high
```

Without `files`, every supported lockfile in the working directory is uploaded: `composer.lock`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `Gemfile.lock`, `Cargo.lock`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `requirements.txt`, `go.mod`, `pubspec.lock` and `mix.lock`.

### Upload an SBOM

```yaml
            - uses: anchore/sbom-action@v0
              with:
                  format: cyclonedx-json
                  output-file: sbom.json
            - uses: lockfilealert/action@v1
              with:
                  token: ${{ secrets.LOCKFILEALERT_TOKEN }}
                  files: sbom.json
                  fail-on: critical
```

### Check without uploading

```yaml
            - uses: lockfilealert/action@v1
              with:
                  token: ${{ secrets.LOCKFILEALERT_TOKEN }}
                  command: check
                  fail-on: high
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `token` | | API token of the application. Create it on the application's page and store it as a secret. **Required.** |
| `command` | `upload` | `upload` uploads and waits for the scan; `check` shows open vulnerabilities without uploading. |
| `files` | | Lockfiles or SBOMs (CycloneDX or SPDX JSON), separated by spaces. Empty uploads every supported lockfile. |
| `fail-on` | | Fail when an open vulnerability of `critical`, `high`, `medium` or `low` or higher exists. Empty never fails. Vulnerabilities marked as not affected never fail the build. |
| `application` | | Application ID. Empty uses the application of the token. |
| `name` | | Name for the upload. |
| `working-directory` | `.` | Directory to run in. |
| `version` | `1` | Version of the [`lockfilealert`](https://www.npmjs.com/package/lockfilealert) CLI. |

The action runs the [LockFileAlert CLI](https://lockfilealert.com/docs/cli) with `npx` and needs Node.js 18 or newer, which GitHub-hosted runners have.

Exit codes: `0` passed, `1` `fail-on` reached, `2` error.

## Getting a token

1. Sign up at [lockfilealert.com](https://lockfilealert.com) and create an application.
2. Open the application, go to **API token** and create a token.
3. Add it to your repository under **Settings → Secrets and variables → Actions** as `LOCKFILEALERT_TOKEN`.

CI and API uploads are available on the Pro and Agency plans. Want to try first? [Check a lockfile](https://lockfilealert.com/check) without an account.

## Other CI systems and servers

- GitLab CI, Bitbucket Pipelines, Azure DevOps, CircleCI: [CI/CD integration](https://lockfilealert.com/docs/ci-cd)
- Linux servers (dpkg, rpm, apk packages and runtimes): [server agent](https://lockfilealert.com/docs/server-agent)

## License

MIT
