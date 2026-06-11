# Publishing a Plugin

How to take a working StreamNook plugin from your machine to the marketplace. The full protocol and manifest specification ships with the StreamNook source under `docs/plugins/`; this page covers the publishing side.

## 1. Get the plugin working locally

Develop against the local install flow first: in StreamNook open Settings, Plugins, Develop, and register the folder that contains your `plugin.toml`. You get the same capability and consent behavior an installed plugin gets, without any packaging.

A minimal plugin folder:

```
my-plugin/
├── plugin.toml      the manifest: identity, runtime, requested capabilities
├── my-plugin.exe    the entry executable (any language; talks JSON-RPC over stdio)
└── assets/          anything else you need
```

Manifest essentials (see MANIFEST.md in the spec for every field and constraint):

```toml
id          = "yourhandle.my-plugin"
name        = "My Plugin"
version     = "1.0.0"
author      = "yourhandle"
tier        = "A"
description = "One or two plain sentences about what it does."
homepage    = "https://github.com/yourhandle/my-plugin"
host_min    = "8.0.0"

[runtime]
kind      = "process"
entry     = "my-plugin.exe"
transport = "stdio"

[capabilities]
events       = ["on_watch_tick"]
host_methods = ["notify", "log"]
network      = "none"
```

Request only the capabilities you use. The consent dialog shows every line to the user, and a plugin asking for more than it plausibly needs reads exactly how you would expect.

## 2. Create your signing key

Install [minisign](https://jedisct1.github.io/minisign/) and generate a keypair:

```
minisign -G
```

Keep the secret key safe and offline. Your public key identifies you to every StreamNook user: the first install pins it, and future updates must be signed with the same key. Losing it or leaking it is a real problem, so treat it like a password.

## 3. Package and sign a release

Zip the plugin folder contents (the manifest must sit at the zip root, not inside a subfolder), then sign the zip:

```
minisign -Sm my-plugin-1.0.0.zip
```

That produces `my-plugin-1.0.0.zip.minisig`. Compute the hash StreamNook will verify:

```
certutil -hashfile my-plugin-1.0.0.zip SHA256
```

## 4. Host the release

Upload the zip and the `.minisig` to a stable, direct-download location you control. A GitHub release on your plugin's repository is the expected shape: create a release, attach both files, and use the asset URLs in your index entry.

## 5. Open a pull request

Add your entry to `index.json` in this repository:

```json
{
  "id": "yourhandle.my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "tier": "A",
  "description": "One or two plain sentences about what it does.",
  "homepage": "https://github.com/yourhandle/my-plugin",
  "host_min": "8.0.0",
  "released_at": "2026-06-10T00:00:00Z",
  "author": {
    "name": "yourhandle",
    "pubkey": "RW...your minisign public key..."
  },
  "artifact": {
    "url": "https://github.com/yourhandle/my-plugin/releases/download/v1.0.0/my-plugin-1.0.0.zip",
    "sha256": "...",
    "signature_url": "https://github.com/yourhandle/my-plugin/releases/download/v1.0.0/my-plugin-1.0.0.zip.minisig"
  }
}
```

Make the marketplace page worth opening. These optional fields drive the detail view in the app:

```json
{
  "icon_url": "https://raw.githubusercontent.com/yourhandle/my-plugin/main/assets/icon.png",
  "banner_url": "https://raw.githubusercontent.com/yourhandle/my-plugin/main/assets/banner.png",
  "readme_url": "https://raw.githubusercontent.com/yourhandle/my-plugin/main/README.md"
}
```

The README renders as plain markdown inside the app (headings, lists, images, code blocks; raw HTML shows as text). Lead with what the plugin does and a screenshot.

## 6. Review

Before an entry merges, review checks that:

- The manifest inside the artifact matches the index entry exactly (id, version, tier).
- The declared tier matches what the plugin actually does, including its network behavior.
- The signature verifies against the public key in the entry.
- The id is not squatting another author's namespace (`app.streamnook.*` is reserved for first-party plugins).

## Updating a release

Ship a new version by uploading a new signed zip and opening a pull request that bumps `version`, `artifact`, and `updated_at` in your entry. Sign with the same key; a key change without a rotation proof blocks updates for everyone who has your plugin installed (the spec's SIGNING.md covers rotation).

## What this index does not accept

Plugins that automate watching or claiming, or that alter ad delivery, are outside this index's policy and are not accepted regardless of implementation quality. The plugin system itself supports third-party sources with the same signed-index format, run by whoever chooses to operate them.
