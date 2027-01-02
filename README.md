# deploy

The release workflow shared by the apps built with Vantage.

An app's repository keeps one small workflow that calls it:

```yaml
# .github/workflows/deploy.yaml
name: deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    uses: vantage-public/deploy/.github/workflows/deploy.yaml@main
    with:
      app: books
    secrets: inherit
```

`app` is the app's name on the cluster. Add `api: <name>` when the Dockerfile takes an `API` build
argument.

A repository that builds more than one app calls the workflow once for each, and names the
Dockerfile when it isn't the one at the root:

```yaml
jobs:
  cms:
    uses: vantage-public/deploy/.github/workflows/deploy.yaml@main
    with:
      app: cms
      dockerfile: deploy/vantage.Dockerfile
    secrets: inherit
  cms-site:
    uses: vantage-public/deploy/.github/workflows/deploy.yaml@main
    with:
      app: cms-site
      dockerfile: deploy/site.Dockerfile
    secrets: inherit
```

An app made of several images that are released together, such as a server and an agent that runs
beside it, names the others in `images`, one per line as `<name>=<Dockerfile>`. They are pushed as
`apps/<name>` at the app's version, and only `apps/<app>.yaml` is proposed: the app's chart runs
them as its `workers`.

```yaml
jobs:
  deploy:
    uses: vantage-public/deploy/.github/workflows/deploy.yaml@main
    with:
      app: books
      images: |
        books-agent=agent/Dockerfile
    secrets: inherit
```

Images that are stages of one Dockerfile name the stage after `#`, such as
`books-agent=agent/Dockerfile#agent` and `books-sync=agent/Dockerfile#sync`: what the stages share
is built once.

On each run it:

1. builds the image from the repository's root for Arm, and pushes it to the shared registry as
   `apps/<app>:<day>-<commit>`. The build's layers are kept in the registry as
   `apps/build-cache/<repository id>-<app>:<Dockerfile>`, so the next run rebuilds only what
   changed;
2. opens a pull request on [gitops](https://github.com/vantage-public/gitops) that sets that
   version in `apps/<app>.yaml`, or updates the one already open for the app.

Merging that pull request is the release: Argo CD rolls the app out. Only an admin of `gitops` can
merge it.

It works only when called from a protected `main` of a repository in this organisation: Google
admits this workflow file from there and nothing else. The app's namespace, hostname, secrets and
databases are not set here; they come from the app's entry in `vantage-terraform`.
