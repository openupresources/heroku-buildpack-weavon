# heroku-buildpack-weavon

Installs [Weavon](https://weavon.org), a drop-in replacement for Pandoc, into
`/app/vendor/weavon/bin`, with a `pandoc` symlink. That directory is added to
`PATH` at dyno startup, so both `weavon` and `pandoc` resolve to Weavon.

## Usage

```sh
heroku buildpacks:add --index 1 https://github.com/openupresources/heroku-buildpack-weavon
```

## Configuration

- `WEAVON_VERSION`: the release tag to install (default `v0.3.1`). The downloaded
  tarball is cached between builds and replaced whenever this changes.

Apps using [Paru](https://heliotrope.github.io/paru/) can point it at the binary
explicitly with `PARU_PANDOC_PATH=/app/vendor/weavon/bin/pandoc`.
