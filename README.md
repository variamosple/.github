# variamosple/.github

Shared GitHub Actions workflows of the VariaMos organization.

| Path | What it is |
|---|---|
| `.github/workflows/deploy.yml` | Reusable deployment workflow: build, check, publish and deploy one service |
| `.github/workflows/stryker.yml` | Reusable mutation testing (Stryker), score published as a commit status |
| `.github/workflows/npm-package-ci.yml` | Reusable checks of the npm packages (`variamos_components`, `variamos_security`) |
| `.github/dependabot.yml` | Weekly updates of the actions named by their commit, minor and patch releases in one pull request |
| `workflow-templates/deploy.yml` | Starter workflow that calls the deployment, offered in "Actions > New workflow" of every repository |

## Deploy a service

Add `.github/workflows/deploy.yml` to the service repository:

```yaml
name: deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    # The commit of the tag v2.2 (git ls-remote https://github.com/variamosple/.github v2.2)
    uses: variamosple/.github/.github/workflows/deploy.yml@COMMIT_SHA # v2.2
    with:
      image: vms_language_reviews          # image name on Docker Hub
      service: vmslanguagereviewsaws       # service name in the production compose file
      health-url: https://app.variamos.com/vms_language_reviews/health
      health-name: vms_language_reviews
    secrets:
      ACRUSERNAME_DOKCERHUB: ${{ secrets.ACRUSERNAME_DOKCERHUB }}
      ACRUSERPASSWORD_DOKCERHUB: ${{ secrets.ACRUSERPASSWORD_DOKCERHUB }}
      AWS_HOST: ${{ secrets.AWS_HOST }}
      VARIAMOS_AWS_PEM: ${{ secrets.VARIAMOS_AWS_PEM }}
```

Pass these four secrets by name rather than `secrets: inherit`, which gives
the workflow every secret of the repository and of the organization. The
deploy key exists only in the `production` environment of the repository; it
is passed by name all the same, and the job of this workflow, which sets that
environment, gets its value. Not passed, it is an empty string and the
deployment stops before the server. Name the workflow by its commit rather
than by a tag, which can be moved.

The workflow runs in the context of the calling repository: it reads that
repository's secrets and variables, and its `production` environment (created
on the first run).

Before the first run, the repository needs its deploy key (see "Secrets and
variables used").

What it does:

1. builds the image from the repository (`context`, `dockerfile`);
2. checks it with Trivy and looks for environment or key files in it;
3. publishes it on Docker Hub with the `main` tag, and reads its digest
   (`sha256:…`) from the registry;
4. makes one SSH call with the deploy key of the repository. Whatever it
   sends, the server runs `sudo /opt/variamos/bin/deploy SERVICE` (forced
   command, repository `variamos_server`). On its standard input, since
   `v2.2`: the digest of the image just published (`@image=sha256:…`), then
   the values of `DEPLOY_VALUES`, if any. `bin/deploy` keeps the image in
   service, pulls **that digest** from the repository of the service (not
   whatever `:main` points to by then), writes the values, recreates **only
   this service**, waits until it is healthy and otherwise puts the
   previous image and values back and fails. Its output, which ends with
   the digest deployed, is shown in the run, and the server log keeps it;
5. with `health-url` (backend): waits up to 5 minutes for the new container to
   answer `{"serviceName": <health-name>, "status": "UP"}` with a fresh uptime,
   through nginx; with `page-url` (frontend): waits up to 5 minutes for the
   page to answer 200 with a `Last-Modified` after the build start and a main
   script that loads (Create React App `static/js/main.*.js` or Vite
   `assets/*.js`). This check only reports: the rollback is the one of
   `bin/deploy`, so a failure here (container healthy, public route not)
   leaves the run red and the new image in service; look at nginx first.

### Inputs

| Input | Default | Use |
|---|---|---|
| `image` | required | Image name on Docker Hub, without registry, account or tag |
| `service` | required | Service name in the production compose file |
| `context` | `.` | Build context |
| `dockerfile` | `./Dockerfile` | Path of the Dockerfile |
| `build-args` | empty | Since `v2.2`. Build arguments, one `NAME=value` per line, for example `GIT_SHA=${{ github.sha }}`. Never secrets: they stay in the image history |
| `build-env` | empty | Lines `NAME=value` written to `.env` before the build (they replace any `.env` of the repository), for the frontends. Pass `vars`, never secrets: anything in an image is public. A line without a value (missing variable) fails the run |
| `scan` | `report` | `report` shows the problems, `block` fails on a secret, a critical flaw that has a fix, or an environment or key file in the image |
| `allowed-files` | empty | Image paths the file check accepts, one per line |
| `health-url` | empty | Health URL, checked through nginx; empty means no public check (`bin/deploy` still checks the container) |
| `health-name` | empty | `serviceName` expected in the health answer (required with `health-url`) |
| `page-url` | empty | Page of a frontend to check instead of a health URL, for example `https://app.variamos.com/variamos_laboratory/` |

Example for a frontend that reads its settings at build time:

```yaml
    with:
      image: variamosple
      service: variamospleaws
      page-url: https://app.variamos.com/
      build-env: |
        REACT_APP_HOST=${{ vars.REACT_APP_HOST }}
        REACT_APP_URLVMSPROJECTS=${{ vars.REACT_APP_URLVMSPROJECTS }}
```

### Secrets and variables used

Read from the calling repository, its `production` environment or the
organization. Since v2.1, the secrets are declared in `workflow_call`: the
caller passes `ACRUSERNAME_DOKCERHUB`, `ACRUSERPASSWORD_DOKCERHUB`,
`AWS_HOST` and `VARIAMOS_AWS_PEM` by name (the last one from its environment).

- `vars.ACR_DOKCERHUB`, `secrets.ACRUSERNAME_DOKCERHUB`,
  `secrets.ACRUSERPASSWORD_DOKCERHUB`: Docker Hub;
- `secrets.AWS_HOST`: address of the server;
- `secrets.VARIAMOS_AWS_PEM`: the deploy key of the repository, in its
  `production` environment. Its public part is listed in
  `access/deploy-keys.tsv` of `variamos_server`, with the service it may
  deploy;
- `vars.VARIAMOS_SSH_KNOWN_HOSTS`: public host key of the server
  (`ssh-ed25519 AAAA...`, one per line, without the host name), checked at
  each connection. An organization variable; an environment may override it;
- `vars.VARIAMOS_DEPLOY_USER`: optional, `deploy` when absent. A variable and
  not a secret: GitHub masks every secret value in the logs, and a secret
  worth `deploy` hid that word everywhere. `secrets.AWS_USERNAME` is no longer
  read;
- `secrets.DEPLOY_VALUES`: optional, since `v2.2`. The values of the
  application layer of the service (`env/SERVICE.env.example` of
  `variamos_server`, ADR-0004 of the project), which the server writes into
  its environment file. One line per value, the value through `toJSON`,
  which keeps a value on several lines (a key) on one line:

  ```yaml
      DEPLOY_VALUES: |
        SMTP_PASSWORD=${{ toJSON(secrets.SMTP_PASSWORD) }}
        SMTP_HOST=${{ toJSON(vars.SMTP_HOST) }}
  ```

  An empty value (a secret or variable missing on GitHub) fails the run
  before the build; a name outside the application layer fails on the
  server before anything changes there. Values only go to the `deploy`
  account, whose key has the forced command. Without `DEPLOY_VALUES`, the
  server keeps the values it has.

## Versions

| Tag | Connection | Rollback |
|---|---|---|
| `v2.3` | As `v2.2` (`deploy.yml` unchanged); the actions of `stryker.yml` and `npm-package-ci.yml` named by their commit too | By `bin/deploy` on the server |
| `v2.2` | As `v2.1`; the image is deployed by the digest read at the push, values may be sent (`DEPLOY_VALUES`), build arguments (`build-args`), `actions/checkout` named by its commit. Needs the `bin/deploy` of `variamos_server` that reads the `@image` line: an older one refuses it (exit code 2, nothing changed) | By `bin/deploy` on the server |
| `v2.1` | As `v2`; the secrets it reads are declared, so a caller passes them by name | By `bin/deploy` on the server |
| `v2` (`0e594cf`) | Deploy key of the repository, one call to `bin/deploy SERVICE`, host key checked; secrets only through `secrets: inherit` | By `bin/deploy` on the server |
| `v1` (`e312116`, frozen) | `appleboy/ssh-action` with `AWS_USERNAME`, no host key check; with a deploy key, the forced command replaces its script | A second SSH call after a failed public check (with a deploy key, it only runs `deploy SERVICE` again and wrongly says "Rolled back") |

The inputs are the same. A caller moves from `v1` to `v2` by changing
`@v1` into `@v2`, once its deploy key is set and the organization has
`VARIAMOS_SSH_KNOWN_HOSTS`. `v1` is not moved any more; it is removed when no
repository uses it.

A caller moves from `v2` to `v2.1` by naming its commit and passing the
four secrets by name; a caller that keeps `secrets: inherit` works with both.
A caller moves from `v2.1` to `v2.2` by naming the commit of `v2.2`, nothing
else; it may then pass `DEPLOY_VALUES`.
A caller of `stryker.yml` or `npm-package-ci.yml` moves from `v2` to `v2.3`
by naming the commit of `v2.3`, nothing else: these two workflows are the
same, only their actions are named by their commit.
`v2` is not moved: since `v2.1`, a compatible change gets a new minor tag
rather than moving an existing one, so that a tag always names the same code.
Before `v2.1`, a compatible change of `v2` was first tried from one
repository with `@<branch>`, then the `v2` tag was moved. A change that
breaks the inputs or what a caller must set gets a new major tag (`v3`).
