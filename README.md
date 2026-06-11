# StreamNook Plugins

The official plugin index for [StreamNook](https://github.com/winters27/StreamNook). The StreamNook app reads `index.json` from this repository to power its plugin marketplace: what you see under Settings, Plugins comes from here.

## How it works

- `index.json` lists every plugin available through the official index: name, version, author, capability tier, download location, and content hashes.
- The index and every plugin artifact are signed. StreamNook verifies both signatures and the artifact hash before anything is installed, and nothing from a plugin runs before you review what it can do and approve it.
- Plugins run as separate programs. StreamNook starts them, supervises them, and talks to them over a narrow interface; a plugin only ever gets the capabilities you grant it.

## Getting a plugin listed

See [PUBLISHING.md](PUBLISHING.md) for the full walkthrough: packaging, signing, hosting your release, and opening a pull request that adds your entry to `index.json`.

The short version:

1. Build your plugin against the StreamNook plugin specification (shipped with the app source under `docs/plugins/`).
2. Package it as a zip with `plugin.toml` at the root, and sign the zip with your minisign key.
3. Host the zip and its signature on your own releases page.
4. Open a pull request adding your entry to `index.json`.

## What this index lists

This index carries plugins in the Safe and Unofficial-interfaces tiers: extensions a reasonable viewer can run without putting their Twitch account at risk. Plugins that automate watching or claiming, or change how ads are delivered, are not accepted here regardless of quality; the app supports adding third-party sources for anything outside this index's policy.

## Repository layout

```
index.json           the signed index the app consumes
index.json.minisig   detached signature by the index operator
PUBLISHING.md        how to publish a plugin
MAINTAINING.md       operator notes: keys, signing, review checklist
```
