# evbogue.com

> **This website is no longer in use.** [evbogue.com](https://evbogue.com) now runs
> [ANProto App](https://anproto.com/#git/KVK0yrjwSZEeGtWjBKXw-nqnbv0jP95DzDr2u24l9Uo).
> This repository is kept for its posts and history. The instructions below
> describe the old site.

Source for [evbogue.com](https://evbogue.com).

Deno + Hono. Published evbogue.com posts are markdown files in `sites/evbogue.com/posts/`; unpublished drafts live in `sites/evbogue.com/drafts/`. `serve.js` renders published posts at request time. No build step.

## Source on ANProto Git

Clone the signed source history with Git.

```sh
git clone https://anproto.com/git/RB3B8k8VumcuYpfBW-dRRjMvvKxgdUxSqTnc6Ke7EMI.git evbogue.com
```

With a local APDS relay and the `git-remote-anproto` helper from [APDS](https://anproto.com/#git/ED1ltVKDC7TuRI-AW32V24gOIWuQ8_gVEa_KHHe3Jsg),
clone, pull and push directly between ANProto peers:

```sh
git clone anproto://RB3B8k8VumcuYpfBW-dRRjMvvKxgdUxSqTnc6Ke7EMI evbogue.com
```

[Browse the repository on anproto.com](https://anproto.com/#git/RB3B8k8VumcuYpfBW-dRRjMvvKxgdUxSqTnc6Ke7EMI).

## ANProto and historical timeline

The live ANProto App runs at [evbogue.com/app](https://evbogue.com/app).
This Deno service provides the writing archive and historical timeline media.
See [timeline data](timeline/README.md) for the remaining read-only endpoints.

## Run locally

```
deno task start
```

## Write a post

Draft markdown files in `sites/evbogue.com/drafts/`. When a post is ready, move it into `sites/evbogue.com/posts/`.

Use this frontmatter:

```
---
title: "Post title"
slug: post-title
date: 2026-04-24
tags: [tag1, tag2]
excerpt: "Optional one-liner for the homepage index."
---

Post body...
```

Commit and push. The VPS pulls periodically and serves anything in `sites/evbogue.com/posts/`. Files left in `sites/evbogue.com/drafts/` are not public and do not appear in the RSS feed.

## Archive

Staged evbogue.com Wayback drafts live in `archive/evbogue-drafts/`. Promote them to `sites/evbogue.com/posts/` in batches per `Agents/ARCHIVIST.md`. The FBTS PDF archive (2009–2011) is fully recovered — 171/171 posts are published.
