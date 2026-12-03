# ALIKWE Studio Downloads

This repository publishes ALIKWE Studio installers. It does not contain the
application source.

## Download

Download the installer for your operating system from the
[Releases page](https://github.com/AbrahamBonke/alikwe-downloads/releases).

## Publishing a release

The **Build and publish releases** workflow builds the selected source ref and
publishes only the installers here. It is manually triggered from the Actions
tab. The source ref and public release tag must both be provided.

Before running it, add these repository secrets under **Settings → Secrets and
variables → Actions**:

- `SOURCE_REPOSITORY`: the private source repository in `owner/name` format.
- `SOURCE_REPO_TOKEN`: a fine-grained personal access token restricted to that
  repository, with **Contents: read-only** permission.

Never put the token in this repository or in a workflow input. The workflow
uses the token only to check out the source and does not persist Git credentials.

macOS builds are unsigned unless Apple signing and notarization credentials are
configured. macOS may warn users when they first open an unsigned app.
