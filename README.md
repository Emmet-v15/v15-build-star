# v15-build-star

The builder for star3: thin callers of [Emmet-v15/v15-build](https://github.com/Emmet-v15/v15-build)'s
workflows, so that star3's runs, caches and artifacts live here, with a 10 GB Actions cache of
their own. The build logic, the scripts and the docs are v15-build's (its README.md,
"Builders"); nothing here builds anything by itself.

- `.github/workflows/build.yml`: v15-build's `build.yml` at main, dispatched by its
  `scripts/dispatch.sh`, with star3's secrets passed one by one by name.
- `.github/workflows/push.yml`: v15-build's `push.yml` for star3 alone, every 10 minutes: each
  new commit on its main is checked, and a failure opens an issue here.

Runs never start on a push or a pull request, and fork pull requests' workflows wait for
approval.
