# tinydepot-site

Public marketing site for Tiny Depot (Tiny series #3, Ubersoft). The intended
domain is tinydepot.app. The game is the bus-depot sim whose source is
[tinydepot-dev](https://github.com/kikanshathomas/tinydepot-dev).

## Current state

`main` holds this README only. There are no pages, assets, or a Jekyll
config. GitHub Pages is off, so tinydepot.app is not served from this branch.

The first website draft is
[pull request #1](https://github.com/kikanshathomas/tinydepot-site/pull/1)
on `marketing/tiny-depot-site-v1`. That branch stays the site draft. Adding
pages on `main` beside it would be a second, competing site.

## How it would be published

The live pattern is
[tinyterminal-site](https://github.com/kikanshathomas/tinyterminal-site)
at tinyterminal.app: static HTML at the repo root, GitHub Pages from
`main`, a `CNAME` file for the domain, and a `_config.yml` whose job is to
keep internal files out of the Pages build. Pull request #1 follows that
pattern and sets `CNAME` to `tinydepot.app`.

After Thomas accepts a site, publishing is:

1. The site files land on `main`.
2. GitHub Pages is turned on for this repo, from `main` at the root.
3. DNS for tinydepot.app points at GitHub Pages.

Merging a site pull request leaves Pages off until those steps. The draft
also waits on a QA line in the company ledger and a real privacy effective
date before go-live.

When `_config.yml` is on `main`, its `exclude` list must contain `README.md`
and `docs/`. The draft config excludes `CLAUDE.md` and `.claude` only, and
sets `require_front_matter: true`, which copies any other markdown file onto
the public site. This branch has no `_config.yml`, because adding one here
would collide with pull request #1.

## Relation to tinydepot-dev

[tinydepot-dev](https://github.com/kikanshathomas/tinydepot-dev) is the game
source: `app/`, tests, `docs/`, and `design/`. Engineering docs stay there.
Game builds and the `tiny-core` pin stay in that repo.

[tinydepot](https://github.com/kikanshathomas/tinydepot) is the Android
packaging repo for Google Play, and it is its own stub. Play builds stay
there.

Store copy and brand for the site draft come from `ubersoft-company`, under
`games/tiny-depot/`.
