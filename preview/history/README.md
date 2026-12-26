# preview history

Every build published to `preview/index.html` is archived here as its own file, named
`<UTC timestamp>-<first 7 of sha256>.html`, so any earlier build can be restored without a rebuild.

`last-good.json` points at the build that passed the checks. It is the rollback target:

```json
{"file": "...", "path": "preview/history/...", "sha256": "...", "bytes": 0, "verified_utc": "...", "live_path": "preview/index.html"}
```

## Publishing a build

1. Smoke test first: upload, then fetch the served URL and hash the bytes. If the hash is wrong or the page
   does not render, stop. Do not run the full check set on a deploy that is already broken.
2. Archive the build: `PUT /repos/mostafa245987/planner/contents/preview/history/<stamp>-<sha7>.html`.
3. Update `last-good.json` with the new file, sha256, size and UTC time.
4. Put the same bytes at `preview/index.html`. `sha` is required to replace an existing file; take it from
   `GET /repos/mostafa245987/planner/contents/preview/index.html`.
5. Verify the served bytes hash to the build, then run the checks.

## Rolling back

One step, no rebuild, nothing from the build author:

1. `GET preview/history/last-good.json` and read `file` and `sha256`.
2. `GET preview/history/<file>` and base64 it.
3. `PUT preview/index.html` with those bytes, the current `sha`, and a message naming the build being restored.
4. Fetch the served URL and confirm the bytes hash to the `sha256` in the pointer.

To go back further than the last good build, pick any other file in this folder and follow the same step 3.
