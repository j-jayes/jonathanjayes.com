# jonathanjayes.com

The SvelteKit sites around my blog. One pnpm workspace, four static sites on Firebase Hosting.

| Site | App | Firebase site |
|---|---|---|
| [jonathanjayes.com](https://jonathanjayes.com) | `apps/home` | `jonathanjayes-home` |
| [talks.jonathanjayes.com](https://talks.jonathanjayes.com) | `apps/catalogue`, built with `SECTION=talks` | `jonathanjayes-talks` |
| [projects.jonathanjayes.com](https://projects.jonathanjayes.com) | `apps/catalogue`, built with `SECTION=projects` | `jonathanjayes-projects` |
| [insta.jonathanjayes.com](https://insta.jonathanjayes.com) | `apps/insta` | `jonathanjayes-insta` |

The blog itself lives in [j-jayes/blog](https://github.com/j-jayes/blog) and the cookbook in [j-jayes/recipes](https://github.com/j-jayes/recipes).

## Working on it

```bash
pnpm install
pnpm dev              # home page
pnpm dev:talks        # talks catalogue
pnpm dev:projects     # projects catalogue
pnpm dev:insta        # instagram grid
pnpm build            # all four sites
```

Node 22 and pnpm 10. SvelteKit 3 takes its config through the `sveltekit()` plugin in each `vite.config.ts`, and `#lib/...` replaces `$lib`.

## Adding a talk or project

Add an entry to `data/catalogue.yaml`. The header of that file documents the fields. Then grab a thumbnail and check the links:

```bash
pnpm thumbs --only my-slug     # screenshot into apps/catalogue/static/thumbs/
pnpm check-links
```

`hidden: true` keeps an entry in the file but off the site. A bad `group` or a duplicate `slug` fails the build.

## Home page copy

All of it is in `apps/home/src/lib/content.ts`. The CV is `apps/home/static/cv/Jonathan-Jayes-CV.pdf`, so replacing that file keeps the link stable.

## Instagram

`.github/workflows/instagram-sync.yml` runs on the 1st of each month (or by hand with `gh workflow run instagram-sync.yml`). It pulls the latest posts with the Instagram API with Instagram Login, saves the images as WebP in `apps/insta/static/ig/`, writes `data/instagram.json`, refreshes the 60-day token, commits, and deploys the insta site.

It needs two repository secrets:

| Secret | What |
|---|---|
| `INSTAGRAM_ACCESS_TOKEN` | A long-lived token for a Creator or Business account |
| `GH_PAT` | A fine-grained token for this repo with *Secrets: read and write*, so the workflow can store the refreshed token |

Until `INSTAGRAM_ACCESS_TOKEN` exists the workflow skips with a warning rather than failing.

Getting the Instagram token (the old Basic Display API was shut down in December 2024, so it has to be this route):

1. In the Instagram app, switch the account to a professional account (Settings › Account type and tools › Switch to professional account › Creator). It's free and reversible.
2. At [developers.facebook.com/apps](https://developers.facebook.com/apps), create an app and pick the use case *Manage messaging & content on Instagram*.
3. Under *API setup with Instagram login*, *Generate access tokens*, add the Instagram account, log in and copy the token. It's already long-lived (60 days).
4. Store both secrets and run the sync:

```bash
gh secret set INSTAGRAM_ACCESS_TOKEN   # paste the token
gh secret set GH_PAT                   # fine-grained PAT, this repo only, Secrets: read and write
gh workflow run instagram-sync.yml
```

If the chain ever breaks (a run fails for 60 days in a row), generate a new token in step 3 and set it again.

## Deploys

A push to `main` builds and deploys only the sites whose files changed (`.github/workflows/deploy.yml`). Pull requests get Firebase preview channels. You can also deploy by hand:

```bash
firebase deploy --only hosting:home
```
