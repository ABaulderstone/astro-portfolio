---
title: Deli
description: A catalogue system for a local delicatessen, with a Spring Boot API, a React CRM for staff and a static Astro storefront. Hosted on Azure, defined in Bicep, and deployed by GitHub Actions, with staging and prod environments and no stored secrets.
date: 2026-12-01
stack:
  [
    Spring Boot,
    Java,
    SQL Server,
    React,
    Astro,
    Azure Container Apps,
    Azure SQL,
    Azure Static Web Apps,
    Bicep,
    GitHub Actions,
    Docker,
    Playwright,
  ]
repo: https://github.com/ABaulderstone/deli-project
url: https://egmstaging.dev/
---

## Why build it

A local deli needed a website that staff could keep up to date themselves: products, prices, photos, opening hours and the odd banner. This is a real paid project, the difficult part wasn't the code, it was running the thing: hosting, deploys, costs, and what happens if someone else has to take it over. An excellent lesson in documentation, stakeholder management, and handling infrastructure.

## What it is

There are three apps in one repo:

- **A Spring Boot API** on SQL Server, which owns the catalogue, staff accounts (with two-factor sign-in for the support role) and product images.
- **A React CRM** where staff manage categories, products, variants and photos.
- **An Astro storefront**, built from the API's public catalogue endpoint into a static site.

Customers only ever load the static storefront, so the API can sleep most of the day. That one decision shaped most of the infrastructure.

## Try it

Both apps are running on staging:

- [The storefront](https://egmstaging.dev/)
- [The CRM](https://crm.egmstaging.dev/)

The CRM needs a staff account, so if you'd like to try it out, [get in touch](/contact/) and I'll set you up.

## Hosting on Azure

Everything runs in Australia East:

- The API is a container on **Azure Container Apps**, scaling from zero to one replica.
- The database is **Azure SQL**, which pauses itself when nobody's using it.
- Product images live in **Blob Storage**. The CRM uploads straight to a private container with a short-lived SAS link, and the API processes each photo (turns it upright, strips its metadata and resizes it) into a public one. A lifecycle rule deletes any upload that's never confirmed after a day.
- The CRM and the storefront are two **Static Web Apps**
- Secrets live in **Key Vault**, and the container app reads them through a managed identity, so no secret appears in the templates or the workflows.

Because the API and the database both scale to zero, hosting costs stay minimal for the client. The catch is a cold start: the first CRM visit after a quiet spell can take a minute or so while both wake up. I priced the alternatives (a warm container, or a fixed-price database) and walked the client through them, and they were happy with the wait. Each environment also has a budget, with email alerts at 40% and 100%, in case something misbehaves.

## Infrastructure as code

I built staging by hand first, with the `az` CLI and the portal, to learn what each piece needed. Then I wrote it all as **Bicep**: one `main.bicep` with a module per concern (the container app, SQL, storage, static sites, DNS, email, identities and role assignments) and a parameter file per stage. To prove the templates, I compared them against the hand-built staging with `what-if` until nothing changed, and then rebuilt staging from Bicep. Prod gets built from the same templates.

A few things only work in stages. A managed certificate can't be bound to the API's custom domain until the DNS records exist, and the email domain has to be verified before it's linked. So the template takes "pass flags" (`deployApi`, `bindApiCertificate`, `linkEmailDomain`) and the first deploy runs in passes.

Some resources (the key vault, the container registry and the DNS zones) are shared by both stages and sit in their own resource group, with a delete lock on it. Prod's resource group is locked too.

## Branches and environments

- `feature/*` branches come off `develop`.
- Merging into `develop` deploys **staging**.
- A release is a PR from `develop` into `main`, and merging it deploys **prod**.
- Hotfixes come off `main` and get merged back into `develop` straight away.

Both long-lived branches are protected by a ruleset, so they only change through pull requests.

Staging has its own registrable domain rather than a subdomain of prod, so the two environments' CSRF cookies can never clash. The domain is never hard-coded anywhere: every workflow builds its URLs from a `SITE_DOMAIN` variable on the GitHub environment.

## CI

Each app has its own workflow, filtered by path, so a CRM-only PR doesn't wait on the Java suite:

- **Backend:** unit and integration tests against SQL Server, Azurite (a local stand-in for Blob Storage) and Mailpit, all started with Docker Compose in the runner. A second job builds the production image and checks it runs as a non-root user and reaches the app's startup guard, so a broken Dockerfile fails the PR rather than the deploy.
- **CRM and storefront:** lint, formatting, type-check, Vitest, then Playwright. The CRM's end-to-end tests mock every API call. The storefront builds from a committed sample catalogue, so neither needs a backend.
- **Infra:** builds every Bicep and parameter file and rejects any `'<placeholder>'` left in them.

On `main`, a separate job counts the tests in the JUnit reports and pushes a shields.io badge file to a `badges` branch. It's a separate job so that its write permission never reaches the job that runs PR code.

## Deploys

The branch picks the stage everywhere: `develop` deploys staging and `main` deploys prod, whether a run was started by a merge or by hand from the Actions tab.

The backend image is tagged with the hash of the `backend/` directory's tree, not the commit:

```bash
tag="$(git rev-parse --short=12 HEAD:backend)"
```

A release merge makes a new commit but leaves the tree as it was, so the prod deploy finds the image staging already ran and just points the container app at it. Prod never runs an image that staging didn't.

After `az containerapp update`, the deploy waits until the new revision is the one serving traffic (until then the old one keeps answering, so a successful request alone proves nothing). Then it polls an anonymous endpoint through the cold start until it answers 204. The CRM and storefront deploys build, upload to their Static Web App, and smoke-check the result. On staging, the storefront deploy also adds an `X-Robots-Tag: noindex` header and a disallow-all `robots.txt`, so staging never ends up in search results.

**Deploy infra** is manual only. It runs `what-if` and posts the diff to the job summary, and a second run with `deploy` applies it. It always passes the tag of the image that's currently running, so a Bicep change can never roll the API back. It shares a concurrency group with the backend deploy, because both write the container app.

## Signing in without secrets

GitHub Actions signs in to Azure with **OIDC**, so no Azure credentials are stored in GitHub. Each GitHub environment has its own managed identity in Azure, and each identity trusts only jobs from that environment, which in turn only accepts its own branch:

| Environment | Branch    | Can do                                                          |
| ----------- | --------- | --------------------------------------------------------------- |
| `staging`   | `develop` | Contributor on the staging resource group, push to the registry |
| `prod`      | `main`    | Contributor on the prod resource group, push to the registry    |
| `infra`     | either    | Owner of the subscription, so every run needs my approval       |

The federated credentials use GitHub's immutable subject (the owner's and repo's numeric ids), so renaming the repo or account doesn't break sign-in. I found that out when the first runs failed. The Static Web Apps' deploy tokens aren't stored either: each deploy reads its token with the Azure CLI as it runs.

## Rebuilding the storefront

The storefront is static, so a change in the CRM only reaches the website when the site is rebuilt. Asking staff to "go and run a deploy" wasn't an option, so the API does it:

1. A catalogue write records the change inside its transaction. Once the transaction commits, a listener dispatches the storefront workflow on its own thread, so a rolled-back write starts nothing and staff never wait on GitHub.
2. The workflow's first job waits five minutes in a concurrency group that cancels any run still waiting. A burst of edits ends up as one build.
3. After the wait, the site builds from that stage's own API and uploads.

```yaml
debounce:
  name: Wait for more changes
  concurrency:
    group: storefront-debounce-${{ github.ref_name }}
    cancel-in-progress: true
  steps:
    - run: sleep $(( DELAY * 60 ))
```

The API signs in to GitHub as a **GitHub App** with a single permission (Actions: read and write). That way the key isn't tied to my personal account and doesn't expire. The key lives in Key Vault. The repo is public, so a run's name only says what kind of thing changed ("Rebuild: opening hours changed"), never which item.

The CRM's Site details page reads the workflow runs back from GitHub to show when the site was last published and whether changes are waiting. It also has a **Publish changes now** button, which dispatches with no delay. A nightly scheduled build is the backstop, and it also takes expired banners out of the HTML.

## Built to hand over

I own the Azure subscription and run the site under a support plan, but everything is set up so it can be handed over. The deli has its own dedicated subscription, the whole environment is in Bicep, and `docs/deployment.md` is a runbook covering the branch model, every workflow, and the one-time setup in Azure and GitHub. Handing over means running the templates against a new subscription and moving the data, the same path that built staging.

## What's next

Staging is fully running, with the client's real catalogue imported through a small CLI tool that loads a folder of product photos through the API. Prod is next: the real domain, verifying the email domain for password resets and invites, and flipping the switch that enables prod deploys. After that come Dependabot, uptime checks and alerting, so the support side doesn't depend on me remembering to look.
