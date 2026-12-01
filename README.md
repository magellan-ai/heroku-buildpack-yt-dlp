# heroku-buildpack-yt-dlp

Installs [yt-dlp](https://github.com/yt-dlp/yt-dlp) into `vendor/yt-dlp` and puts it on `PATH`.

## What it installs

The standalone x86-64 build (`yt-dlp_linux`), not the plain `yt-dlp` zipapp. The standalone
build carries its own Python and yt-dlp's optional dependencies, including `requests` and
`curl_cffi`, which yt-dlp needs to talk to an `https://` proxy.

Each build downloads the binary from the yt-dlp GitHub release and checks it against that
release's `SHA2-256SUMS`. This catches a corrupt or truncated download. It is not a defence
against a tampered release, because both files come from the same place.

## Choosing a version

By default every build installs the latest yt-dlp release. The build log prints which one:

```
Latest yt-dlp release is 2026.11.23
```

To pin a release, set `YT_DLP_VERSION` to its tag and rebuild:

```
heroku config:set YT_DLP_VERSION=2026.11.23 -a <app>
```

Unset it to go back to the latest release. A tag that doesn't exist fails the build.

Keep in mind that YouTube changes often and old yt-dlp releases stop working, so a pin is for
holding a known-good version during an incident, not for leaving in place.
