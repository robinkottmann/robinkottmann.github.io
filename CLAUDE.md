# Notes for Claude

Standing rules and notes for this repository. They apply to every session.

**Add something here only after asking Robin whether it should become a general
rule.** Do not record something just because it came up once.

## Pushing

Never push to `master` without asking first. `master` is what GitHub Pages
serves, so a push changes the live site straight away. Commit locally, show
what changed, then wait for explicit approval. Approval for one push does not
carry over to the next one.

## The publications page is hand-written

`/publications/` is a hand-written page, `_pages/publications.md`, with the
entries marked up directly in HTML. It is **not** generated from the
`_publications` collection that the academicpages template provides, even
though `_config.yml` still defines that collection. Edit the page itself;
adding a file under `_publications/` would publish a second, separate page.

## The live site cannot be fetched from a cloud session

The egress proxy blocks `robinkottmann.github.io`, and also `rwi-essen.de` and
`barmer.de`, so neither the published site nor those sources can be read from
here. Verify changes by building locally and reading the generated files under
`_site/` instead:

```
bundle install
bundle exec /opt/rbenv/versions/3.3.6/bin/jekyll build
```

The `jekyll` executable is not on the bundler path, so it needs its full path.
