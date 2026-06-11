# Operator Notes

Setup and routine for whoever maintains this index. Users and plugin authors never need this page.

## One-time setup

1. Install [minisign](https://jedisct1.github.io/minisign/).
2. Generate the index operator keypair on a trusted machine:

   ```
   minisign -G -p streamnook-index.pub -s streamnook-index.key
   ```

   The secret key never enters this repository, CI, or any synced folder. Keep it offline with a backup. The public key goes in two places:

   - `operator_pubkey` in `index.json`.
   - Pinned in the StreamNook app: `OFFICIAL_INDEX` in `src-tauri/src/plugin_host/install.rs` (URL of the raw `index.json` plus this public key). Until that constant is set, the app does not load this index.

3. Generate a separate author keypair for first-party plugins (`app.streamnook.*` entries). Index key and author key stay separate so rotating one never invalidates the other.

## Publishing an index change

Every merge that touches `index.json` must be followed by re-signing:

```
minisign -Sm index.json -s streamnook-index.key
```

Commit `index.json` and `index.json.minisig` together. The app rejects an index whose signature does not match, so an unsigned merge takes the marketplace stale (clients keep their last verified copy semantics: they simply fail the refresh).

## Review checklist for a new entry

- Download the artifact, verify the hash and the signature against the entry's public key.
- Unpack and read the manifest: id, version, and tier must match the entry exactly.
- Sanity-check the declared capabilities against what the plugin plausibly does. `network = "none"` with networking code visible in the artifact is an automatic reject.
- Scope: this index lists the curated A and B tiers. Heavier or specialized add-ons (background automation, for example) are tier C and belong in community sources, not this index.
- Namespace: reject third-party entries under `app.streamnook.*`.
- For an update to an existing entry: same author key as pinned by prior releases, or a rotation proof per the spec's SIGNING.md (old key listed in `previous_pubkeys`, second signature file by the old key).

## Key rotation

If the operator key must rotate: keep the old public key in `previous_operator_pubkeys`, sign the new index with BOTH keys (`index.json.minisig` by the new key, `index.json.minisig.prev` by the old key), and ship a StreamNook release that pins the new key. Author key rotation for first-party plugins follows the same pattern per entry.
