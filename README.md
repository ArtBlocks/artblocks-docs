---
label: Welcome
icon: home
---

# Art Blocks Docs

Art Blocks is the leading platform for **on-chain generative art**. Artists write algorithms stored permanently on the Ethereum blockchain. When a collector mints, a unique hash is generated on-chain and fed into the artist's script — producing a one-of-a-kind, deterministic artwork. The same hash always produces the same output. The art is the algorithm, the algorithm is the art.

Launched in November 2020 with [Chromie Squiggle by Snowfro](https://www.artblocks.io/collections/curated/projects/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a/0){target="_blank"}, Art Blocks has hosted hundreds of projects from artists worldwide, with tokens living permanently on Ethereum, Arbitrum, and Base.

---

## Find Your Docs

==- 📚 Protocol Overview

Understand the Art Blocks on-chain architecture.

- [Protocol Overview](/protocol/overview/) — Why on-chain, what makes Art Blocks unique
- [On-Chain Storage](/protocol/on-chain-storage/) — NFT metadata storage options and Art Blocks' approach
- [On-Chain Generator](/protocol/on-chain-generator/) — How the generator assembles artwork from blockchain data
- [PostParams](/protocol/postparams/) — Evolving artwork through on-chain configurable parameters

==- 💻 Developers & Integrators

Building on top of Art Blocks?

- [MCP Server](/developer/mcp-server/quick-start/) — Connect your AI agent in under 5 minutes
- [Core Contract (V3)](/developer/core-contract/) — Open-source smart contract architecture
- [Token & Generator APIs](/developer/token-and-generator-apis/) — Token metadata, live views, media proxy
- [GraphQL Reference](/developer/graphql/) — Subgraph and Hasura API with example queries
- [Minter Suite](/developer/minter-suite/overview/) — Minting architecture and available minters

==- 🎨 Artists & Creators

Launching a project on Art Blocks Studio?

- [What Art Blocks offers](/creator-onboarding/offerings/) — Studio, how to apply, and contact info
- [Building your project](/creator-onboarding/artists/1-building-your-project/) — tokenData, PRNG, `window.$features`, MCP scaffold
- [Decentralized storage assets](/creator-onboarding/artists/flex-assets/) — IPFS and Arweave CIDs and gateway URLs for Engine Flex, with concrete examples
- [Creator Dashboard](/creator-onboarding/artists/creator-dashboard/) — Stage, test, import, and launch a project
- [Creator Dashboard help](/creator-onboarding/artists/creator-dashboard-help/) — Access, transaction, import, and output troubleshooting
- [Creator CLI](/creator-onboarding/artists/creator-cli/) — Manage your projects from a terminal or an AI agent with `ab-creator`
- [Minter guide](/creator-onboarding/artists/minters/) — Dutch auctions, RAM, allowlists, and more
- [Artist FAQ](/creator-onboarding/artists/faq/)

==- ⚙️ Engine Partners

Launching your own generative art platform with Art Blocks Engine?

- [What is Art Blocks Engine?](/creator-onboarding/engine-partners/what-is-engine/)
- [Getting started](/creator-onboarding/engine-partners/getting-started/) — Onboarding steps from initial outreach to mainnet
- [Engine Partner FAQ](/creator-onboarding/engine-partners/faq/) — includes IPFS/Arweave preferred gateway configuration

===

---

## AI Agents Welcome

The [Art Blocks MCP Server](/developer/mcp-server/quick-start/) gives AI agents native access to the Art Blocks ecosystem — browse projects, explore portfolios, check mint eligibility, build purchase transactions, and scaffold new generative art projects.

```
https://mcp.artblocks.io/mcp
```

Connect in under 5 minutes. 21 tools. Ethereum, Arbitrum, and Base.

Artists whose agents should manage their own projects can use the [Art Blocks Creator CLI](/creator-onboarding/artists/creator-cli/). It plans each change, shows it to you, and sends it only when you approve:

```sh
npm install -g @artblocks/creator-cli
ab-creator skill install
```

---

For bugs or doc suggestions, [file an issue](https://github.com/ArtBlocks/artblocks-docs/issues){target="_blank"} or open a PR.

[![GitPOAPs](https://public-api.gitpoap.io/v1/repo/ArtBlocks/artblocks-docs/badge)](https://www.gitpoap.io/gh/ArtBlocks/artblocks-docs)
