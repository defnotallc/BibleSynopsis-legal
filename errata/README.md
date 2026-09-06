# Errata feed

`overrides.json` is read by the Bible Synopsis iOS app (`RemoteContentManager`)
to correct individual content fields between App Store releases — typos and
accuracy fixes, not new content. It lives in this repository because it is
public: `raw.githubusercontent.com` will not serve a file from the private
`BibleSynopsis` code repo without a token, so a feed hosted there returns 404
for every user.

Feed URL (hard-coded in the app):

    https://raw.githubusercontent.com/defnotallc/BibleSynopsis-legal/main/errata/overrides.json

## Format

```json
{
  "schemaVersion": 1,
  "overrides": [
    { "id": "char-peter", "field": "historicalContext", "value": "Corrected text…" }
  ]
}
```

`schemaVersion` must be `1`. The app ignores a feed whose version it does not
recognise, which is the kill switch: bump this to disable the feed for every
installed build at once.

## Publishing an erratum

1. Add the content ID to `allowedIDs` in `RemoteContentManager.swift` and ship
   that build. **The allowlist is in code, not in this feed** — a feed listing
   an ID the app does not allow is ignored, so this file alone cannot change
   arbitrary content.
2. Add the override entry here and push to `main`.
3. Installed apps pick it up on the next foreground fetch. Responses are
   ETag-cached; a failed fetch keeps the last good copy.

An empty `overrides` array is the correct steady state — it means no corrections
are outstanding.
