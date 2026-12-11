# Releasing

Push a tag, and the [release workflow](../.github/workflows/release.yml)
publishes `stevedore` archives for Linux, macOS and Windows (amd64,
arm64), with `checksums.txt`, as a GitHub release made by GoReleaser:

```sh
git tag -a v0.1.0 -m v0.1.0 && git push origin v0.1.0
```

It also writes `Casks/stevedore.rb` in
[leeclarkuk/homebrew-tap](https://github.com/leeclarkuk/homebrew-tap), so
`brew install leeclarkuk/tap/stevedore` gets the new version. It pushes
over SSH with a deploy key that can write only to the tap: the private
half is the `HOMEBREW_TAP_DEPLOY_KEY` secret in this repository, and the
public half is a deploy key with write access on the tap.

A tag with a `-`, such as `v0.2.0-rc.1`, is a prerelease: GoReleaser
marks its GitHub release as one, so it doesn't become the latest
release, and the tap isn't updated.

Before tagging, check the configuration and build what would be
released, with the GoReleaser version the workflow uses:

```sh
go run github.com/goreleaser/goreleaser/v2@v2.20.3 check
go run github.com/goreleaser/goreleaser/v2@v2.20.3 release --snapshot --clean
```
