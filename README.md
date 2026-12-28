# The Higher Algebraic Geometry Times

[Read the blog](https://igoralexandrecaetano.github.io/igor-alexandre.github.io/blog/) · [Subscribe to the Atom feed](https://igoralexandrecaetano.github.io/igor-alexandre.github.io/feed.xml)

My notes on algebra and geometry. Jekyll builds this site from Markdown, Liquid templates and static assets. GitHub Pages serves the result.

## Who needs to sign in?

Anyone can read the blog. GitHub checks permissions when someone changes the repository or publishes a build.

### Reading a note

1. A browser requests `GET /igor-alexandre.github.io/2026/10/12/ring-theory-is-fun.html`.
2. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) returns HTML already built from the [post](_posts/2026-10-12-ring-theory-is-fun.md), the [article layout](_layouts/post.html) and the [site layout](_layouts/default.html). Jekyll runs during the build. There is no application server checking the request.
3. The browser loads the [stylesheet](assets/notes.css), fonts and illustrations. The [head template](_includes/head.html) loads MathJax from jsDelivr only for pages with `math: true`. The existing analytics option is unset. The current notes need no JavaScript.

The blog has no login form, authentication middleware, user database or session API. Its code collects no passwords, sets no session cookies and issues, stores or refreshes no reader tokens. Hosting is separate. GitHub [documents visitor IP logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).

### Publishing a change

1. An editor [authenticates to GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github). For example, an editor can use a signed-in browser or an SSH key for Git. GitHub checks repository access. This source tree cannot tell us which method an editor used.
2. In the [Pages run for commit 2ff6e74](https://github.com/IgorAlexandreCaetano/igor-alexandre.github.io/actions/runs/38248120519), GitHub checked out `main`, built the site with Jekyll and uploaded the generated files as a deployment artifact. GitHub manages that workflow. There is no custom workflow file here.
3. The [deployment job](https://github.com/IgorAlexandreCaetano/igor-alexandre.github.io/actions/runs/38248120519/job/114807246726) uses two credentials with different purposes.

| Credential | Role |
| --- | --- |
| [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token) | GitHub creates a repository-scoped token for each job. The deployment job uses its `pages: write` permission to call the Pages API. The token expires at job completion or its lifetime limit, whichever comes first. |
| [OpenID Connect ID token](https://github.com/actions/deploy-pages#oidc) | The job uses `id-token: write` to request a short-lived signed statement about the workflow run. Pages checks claims such as the branch against deployment rules. |

The [deploy action](https://github.com/actions/deploy-pages/blob/368f82528645a54fb793d4d04e342629a3f51346/src/internal/api-client.js#L111-L130) sends the artifact ID, build version and ID token to `POST /repos/{owner}/{repo}/pages/deployments`. The job token authenticates that API request. Neither token is part of the published pages. Keep secrets out of posts, templates, assets and [site configuration](_config.yml). The repository and rendered files are public.

## Writing a note

Create a dated Markdown file in [`_posts/`](_posts/). For example, a file named `2026-10-13-an-example.md` could start with

```yaml
---
layout: post
title: "What happens when we swap the factors?"
description: "A short example with two matrices."
math: true
---
```

Omit `math` when plain text is enough. For TeX, put a display equation between lines containing `$$`, then explain it in words. Give diagrams a caption that conveys the result. The [homepage](_layouts/home.html) lists the latest three posts. The [archive](blog.md) lists every post. Both use the same [template](_includes/posts.html).

Keep local links under the project path with Liquid's `relative_url` filter. Check the post, navigation, keyboard focus and feed before publishing. See GitHub’s [local Jekyll preview guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).

The site uses [Newsreader](https://github.com/productiontype/Newsreader) under the [SIL Open Font License](assets/fonts/OFL.txt). Its Latin fonts are served locally.
