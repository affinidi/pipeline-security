# Pipeline-security
This repository contains the various security actions required within the workflows of the Affinidi projects .

## Scanners 
The following scanners have been enabled in this repo and should be called from the desired repo to trigger the security scanning tools.

* Secret Detection : Gitleaks is used to find any potential secrets,passwords,keys etc that may have been committed by accident. 

## Usage

These workflows run inside your pipeline. Every snippet below follows three rules, so a change here, or a pull request against your repository, cannot reach more than it needs:

- **Pin to a commit SHA, not `@main`.** Use the newest commit on `main` (`git ls-remote https://github.com/affinidi/pipeline-security refs/heads/main`) in place of `<commit-sha>`, and let Dependabot or Renovate bump it.
- **Pass only the secrets the scanner needs, never `secrets: inherit`.** The called workflow then sees those secrets and nothing else from your repository.
- **Use `pull_request`, never `pull_request_target`.** `pull_request_target` runs with your secrets on pull requests from forks. With `pull_request`, GitHub withholds secrets from fork pull requests, so the scanners skip or fail there; that is intended.

### Secret detection (gitleaks)

```yaml
jobs:
  call-security-scanners-workflow:
    permissions:
      contents: read
    uses: affinidi/pipeline-security/.github/workflows/security-scanners.yml@<commit-sha>
    with:
      config-path: .github/labeler.yml
```

### Wiz CLI directory scan

Add this to `.github/workflows/checks.yaml` and `.github/workflows/release.yaml` in your repo:

```yaml
name: Wiz Scanner

on:
  push:
    branches:
      - main
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  call-workflow:
    permissions:
      contents: read
    uses: affinidi/pipeline-security/.github/workflows/wizcli-dirscan.yml@<commit-sha>
    secrets:
      WIZ_CLIENT_ID: ${{ secrets.WIZ_CLIENT_ID }}
      WIZ_CLIENT_SECRET: ${{ secrets.WIZ_CLIENT_SECRET }}
```

### Dart scanner

Add this to `.github/workflows/checks.yaml` and `.github/workflows/release.yaml` in your repo:

```yaml
name: Dart Scanner

on:
  push:
    branches:
      - main
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  dart-security-scan:
    permissions:
      contents: read
    uses: affinidi/pipeline-security/.github/workflows/dart-scanner.yml@<commit-sha>
    secrets:
      SNYK_SCANNER_TOKEN: ${{ secrets.SNYK_SCANNER_TOKEN }}
      SNYK_SCANNER_REGION: ${{ secrets.SNYK_SCANNER_REGION }}
      SNYK_GLOBAL_POLICY: ${{ secrets.SNYK_GLOBAL_POLICY }}
```

### Rust scanner

Add this to `.github/workflows/checks.yaml` and `.github/workflows/release.yaml` in your repo:

```yaml
name: Rust Scanner

on:
  push:
    branches:
      - main
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  rust-security-scan:
    permissions:
      contents: read
    uses: affinidi/pipeline-security/.github/workflows/rust-scanner.yml@<commit-sha>
    secrets:
      SNYK_SCANNER_TOKEN: ${{ secrets.SNYK_SCANNER_TOKEN }}
      SNYK_SCANNER_REGION: ${{ secrets.SNYK_SCANNER_REGION }}
      SNYK_GLOBAL_POLICY: ${{ secrets.SNYK_GLOBAL_POLICY }}
```

Your repository or organization must hold the secrets each snippet passes.
