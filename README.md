# familiar-cats

A ten-cat theme pack for [familiar](https://github.com/khughitt/familiar).
Pixel-art cats, each with six states. Each cat also has six close-up profile pictures,
one per state, under `sprites/<member>/profile/<state>.png`, for notifications and phone
cards; the full figures stay the terminal art. The pack is spec-version 2: `ginger` holds the
reserved `default` role. The other nine have no roles: a project gets one by its pin,
or else by a hash of its project key.

The sprites are AI-generated, created at Keith Hughitt's direction; he takes
responsibility for them, as documented in `docs/asset-rights.md`.

## Install

```
familiar theme add https://github.com/khughitt/familiar-cats
```

The pack is validated whole and promoted atomically; an install receipt
records this repository's URL and the installed commit.

## Licensing

Everything in this repository is MIT licensed (see `LICENSE`) — including
`theme.yaml` and the per-image provenance manifests — with these exceptions:

- `sprites/**` images: CC BY 4.0, see `LICENSE-assets`.
- `README.md` and `docs/asset-rights.md`: CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/).
