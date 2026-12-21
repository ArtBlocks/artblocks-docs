---
order: 800
description: How the Art Blocks Generator assembles generative art from on-chain data.
---

# The Art Blocks Generator

The Art Blocks Generator combines artist scripts, token hashes, and dependency libraries into a complete, browser-viewable HTML document — entirely from data stored on the blockchain. This document explains how it works, the structure of the `tokenData` object, and related requirements for artist scripts.

For the full technical specification for building Art Blocks projects, see the [Art Blocks Generator Specification](https://mcp.artblocks.io/mcp) resource (`artblocks://generator-spec`) available via the MCP server.

---

## HTML Document Structure

The Generator builds an HTML document that includes, in order:

1. CSS styles for full-viewport canvas rendering
2. The `tokenData` object injection
3. The [IPFS gateway fallback](#ipfs-gateway-fallback) script, when the token's core contract is an Engine Flex contract that sets a preferred IPFS gateway
4. Script tags for any Dependency Registry libraries a FLEX project adds as external asset dependencies
5. The project's library (p5.js, Three.js, etc.). When the library is on chain, the generator inlines its gzip-compressed ABX FS file; otherwise it adds a script tag for the library's preferred CDN. Module-based libraries are reached through an import map (see below).
6. A small script that decompresses inlined libraries before anything else runs
7. A `<canvas>` element (for vanilla JS projects)
8. The artist's on-chain project script

The resulting HTML looks roughly like:

```html
<html>
  <head>
    <style>
      html { height: 100%; }
      body { min-height: 100%; margin: 0; padding: 0; }
      canvas { padding: 0; margin: auto; display: block; position: absolute; top: 0; bottom: 0; left: 0; right: 0; }
    </style>
    <script>
      let tokenData = {
        hash: "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
        tokenId: "42000001",
        externalAssetDependencies: [],
        preferredIPFSGateway: "https://ipfs.artblocks.io/ipfs/",
        preferredArweaveGateway: "https://arweave.net/"
      };
    </script>
  </head>
  <body>
    <!-- p5.js 1.9.0, inlined from its ABX FS file (gzip, base64) -->
    <script type="text/javascript+gzip" src="data:text/javascript;base64,H4sI..."></script>
    <!-- decompresses the library above before the artist's script runs -->
    <script src="data:text/javascript;base64,..."></script>
    <script>
      /* Artist's script injected here */
    </script>
  </body>
</html>
```

**Key guarantee:** By the time the art script executes, all library dependencies are loaded and available, and `tokenData` is fully populated.

---

## The `tokenData` Object

The `tokenData` object is a global injected before the art script runs. For standard projects:

```javascript
let tokenData = {
  // 32-byte hex hash — the primary source of randomness
  hash: "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
  // tokenId = (projectId * 1_000_000) + invocationNumber
  tokenId: "42000001"
}
```

For Engine Flex projects with external dependencies, `tokenData` also includes:

```javascript
let tokenData = {
  hash: "0x...",
  tokenId: "...",
  // URL to preferred Arweave gateway
  preferredArweaveGateway: "https://arweave.net/",
  // URL to preferred IPFS gateway
  preferredIPFSGateway: "https://designator-string.mypinata.cloud/ipfs",
  // Array of FLEX external asset dependencies
  externalAssetDependencies: [
    {
      dependency_type: "IPFS",         // "IPFS" | "ARWEAVE" | "ONCHAIN" | "ART_BLOCKS_DEPENDENCY_REGISTRY"
      cid: "QmbxU6subfSzzpxketBhVBVCGhFBPdTSB8nCtppGZtpZGf",
      data: null
    }
  ]
}
```

`preferredIPFSGateway` is present whenever the token's contract sets a preferred IPFS gateway, even if the project has no external assets.

### Dependency Types

| `dependency_type` | Description |
|---|---|
| `"IPFS"` | Content on IPFS. Script fetches using `preferredIPFSGateway + cid`. |
| `"ARWEAVE"` | Content on Arweave. Script fetches using `preferredArweaveGateway + cid`. |
| `"ONCHAIN"` | On-chain data. For PostParams, `data` contains a resolved key/value object. For BytecodeStorage, `data` contains the on-chain content string. |
| `"ART_BLOCKS_DEPENDENCY_REGISTRY"` | A library registered in the Dependency Registry. Injected as a `<script>` tag automatically — `data` is null; no manual fetch required. |

For a practical, artist-facing walkthrough of defining IPFS/Arweave CIDs, configuring preferred gateway URLs, and uploading assets, see [Decentralized Storage Assets](/creator-onboarding/artists/flex-assets/).

### IPFS Gateway Fallback

When a token's core contract is an Engine Flex contract that sets a preferred IPFS gateway, the generator adds a small script right after `tokenData`. If a request for an IPFS URL fails, for example because a gateway written into the project script has gone offline or restricts access, the script requests the same path once more from `tokenData.preferredIPFSGateway`. A CID identifies the content, so any gateway that serves it returns the same bytes.

- It retries `fetch` requests (`GET` and `HEAD`) and `img`, `audio` and `video` elements, including elements written in markup.
- It only touches IPFS URLs, either a `/ipfs/<cid>…` path or a `<cid>.ipfs.<host>` subdomain, and only uses the contract's gateway if it is an `https` URL.
- It never retries a `<script>`, an `import()` or a `<source>` element, so code is never loaded from the fallback gateway.
- The project sees only the final outcome. If the retry fails too, the project gets the original response or error.

The fallback does not check responses against their CIDs, so the contract's gateway is trusted for the data it serves. Scripts should still build IPFS URLs from `tokenData.preferredIPFSGateway` rather than hard-coding a gateway. Both the on-chain generator and the hosted generator include the fallback.

### Module-Based Libraries (Three.js v0.161+)

For module-based dependencies like Three.js v0.167.0, the generator wraps the art script in `<script type="module">` and reaches the library through an import map. When the module is on chain, the page carries its gzip-compressed ABX FS file and builds the import map from it before the art script runs:

```html
<script type="application/gzip" data-module="three">H4sI...</script>
<!-- decompresses the module and adds {"imports": {"three": "data:text/javascript;base64,..."}} -->
<script>...</script>
<script type="module">
  import * as THREE from 'three'
  // artist's script
</script>
```

When the module is not on chain, the import map points at the library's preferred CDN instead.

---

## The On-Chain Generator

The [Art Blocks On-Chain Generator](https://etherscan.io/address/0x953D288708bB771F969FCfD9BA0819eF506Ac718#readProxyContract) is a smart contract that performs the HTML assembly entirely from blockchain data. It was deployed to give Art Blocks tokens permanent, infrastructure-independent viewability.

Previously, viewing an Art Blocks piece required a centralized generator service to assemble the HTML. The on-chain generator removes that dependency: anyone can retrieve any Art Blocks artwork with a single call to the smart contract — no servers required.

Sixteen libraries in the Dependency Registry are stored on chain as ABX FS files, including every library used by the first 500 Art Blocks projects, so those projects render from the blockchain alone. The [supported versions table](#supported-script-types--dependency-versions) shows which versions are on chain.

### How It Works

The generator orchestrates three on-chain components:

- **Core Contracts** — Store the project's creative code and per-token hash data.
- **[Dependency Registry](https://etherscan.io/address/0x37861f95882ACDba2cCD84F5bFc4598e2ECDDdAF#readProxyContract)** — Manages JavaScript library dependencies; a library is on chain when the registry records its [ABX FS](https://docs.fs.abx.io) file, which the generator reads and inlines.
- **[scripty.sol](https://github.com/intartnft/scripty.sol)** — Gas-efficient on-chain HTML builder that stitches together large JS-based script tags.

### Retrieving a Token

To get the browser-viewable HTML for Chromie Squiggle #0:

1. Visit the Generator Contract on Etherscan: [0x953D288708bB771F969FCfD9BA0819eF506Ac718](https://etherscan.io/address/0x953D288708bB771F969FCfD9BA0819eF506Ac718#readProxyContract)
2. Call `getTokenHtml` with:
   - Core contract: `0x059edd72cd353df5106d2b9cc5ab83a52287ac3a`
   - Token ID: `0`
3. The returned HTML is complete and self-contained — paste it into a browser to view the artwork.

For a base64-encoded data URI (paste directly in browser address bar), call `getTokenHtmlBase64EncodedDataUri` instead.

### Viewing Tokens

The open-source [on-chain generator viewer](https://github.com/ArtBlocks/on-chain-generator-viewer) streamlines this process: choose a contract, project and token, and it renders the artwork from a single call to the generator.

- **On Ethereum:** the viewer itself is stored on Ethereum with [ABX FS](https://docs.fs.abx.io), at [1-2380ecc56b74eccb52f6aeac7590024c9e7fe8fe-1.abxfs.app](https://1-2380ecc56b74eccb52f6aeac7590024c9e7fe8fe-1.abxfs.app/). Every file it serves is read from the chain. See its [project on fs.abx.io](https://fs.abx.io/projects/1/0x2380ecc56b74eccb52f6aeac7590024c9e7fe8fe/1).
- **Hosted:** [onchain-generator.artblocks.io](https://onchain-generator.artblocks.io/)

Both show whether each project is fully on chain.

### Checking Whether a Project Is Fully On Chain

Call `getOnChainStatus` with the core contract and project ID. It returns three values:

| Value | Meaning |
|---|---|
| `dependencyFullyOnChain` | The project's library is stored on chain, or the project's script type loads no library (`js`, `svg`, `custom`). |
| `injectsDecentralizedStorageNetworkAssets` | The project loads IPFS or Arweave assets (Engine Flex). |
| `hasOffChainFlexDepRegDependencies` | The project adds a Dependency Registry library as a Flex asset that is not on chain. |

These values describe the project's library and its declared Flex assets. The generator cannot see URLs that a project script builds itself, so a script that loads content from the network reports `dependencyFullyOnChain` all the same.

---

## Supported Script Types & Dependency Versions

The project's script type and dependency version are set in the Art Blocks Creator Dashboard and determine which library the generator loads. Libraries are registered in the Art Blocks Dependency Registry, which records an ABX FS file for each version stored on chain.

| Script Type | Library | Versions | On chain | Notes |
|---|---|---|---|---|
| `js` | None (vanilla) | — | Nothing to load | Canvas API, raw WebGL, SVG |
| `p5js` | p5.js | 1.0.0, 1.9.0, 1.11.11 | All | `setup()` and `draw()` called automatically |
| `threejs` | Three.js | 0.124.0, 0.160.0, 0.167.0 | All | v0.161+ uses ES module import maps |
| `regl` | regl | 2.1.0 | All | WebGL wrapper |
| `tonejs` | Tone.js | 14.8.15, 15.0.4 | All | Audio synthesis |
| `svg` | None | — | Nothing to load | SVG-based output |
| `paperjs` | Paper.js | 0.12.15 | All | Vector graphics |
| `zdog` | Zdog | 1.1.2 | All | Pseudo-3D illustration |
| `babylonjs` | Babylon.js | 5.0.0, 6.36.0 | 5.0.0 | 3D engine |
| `aframe` | A-Frame | 1.2.0, 1.5.0 | 1.2.0 | WebVR/WebXR |
| `processing` | Processing.js | 1.4.6 | All | Processing port |
| `custom` | User-defined | — | Nothing to load | No wrapper template, full control |

---

## Local Development

For local development, create an `index.html` that mirrors the generator structure, with a mock `tokenData`:

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
  <script>
    let defined_hash = new URLSearchParams(window.location.search).get("hash")
    let tokenData = {
      tokenId: "0",
      hash: defined_hash || "0x" + Array.from({length: 64}, () =>
        "0123456789abcdef"[Math.floor(Math.random() * 16)]).join(""),
      externalAssetDependencies: [],
      preferredIPFSGateway: "https://ipfs.artblocks.io/ipfs/",
      preferredArweaveGateway: "https://arweave.net/"
    }
  </script>
  <style>
    html { height: 100%; }
    body { min-height: 100%; margin: 0; padding: 0; }
    canvas { padding: 0; margin: auto; display: block; position: absolute; top: 0; bottom: 0; left: 0; right: 0; }
  </style>
</head>
<body>
  <canvas></canvas>
  <script src="sketch.js"></script>
</body>
</html>
```

Use the `?hash=0x...` query parameter to test with specific hashes and verify determinism across reloads.

For a complete project scaffold with PRNG, canvas setup, and `window.$features`, use the MCP `scaffold_artblocks_project` tool — see the [Building Your Project](/creator-onboarding/artists/1-building-your-project/) guide.
