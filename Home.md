# CMB Paperized Wiki

Server-side Paper port of [Cinch's Missing Blocks](https://modrinth.com/mod/cinchs-missing-blocks).
A CraftEngine pack plus a companion plugin — players join with a completely vanilla client.

## Pages

- **[Home](Home.md)** — what this is, requirements, install
- **[Commands](Commands.md)** — every `/cmb` subcommand and permission
- **[Configuration](Configuration.md)** — every `config.yml` key, what it does, and what needs a reload
- **[How it works](How-it-works.md)** — furniture, carriers, hitboxes, and why nothing vanilla changes
- **[Known limitations](Known-Limitations.md)** — including why Jade shows carrier blocks
- **[Building from source](Building.md)** — the pack is generated at build time from the upstream mod

## Quick facts

| | |
|---|---|
| Server | Paper 1.21.1 – 26.3 (also Purpur, Folia, Canvas) |
| Java | 21+ (Paper 26.x itself needs 25) |
| Dependency | CraftEngine 26.9+ |
| Client mod | none |
| Pieces | 996 (347 blocks + 649 furniture) |
| Items | 1,822 |
| Recipes | 1,383 |
| CraftEngine internal states used | 368 of 5,056 |

## Upstream

CMB Paperized is a port. The original mod is by
[Cinchtail](https://modrinth.com/mod/cinchs-missing-blocks) and is a client-side
Fabric/NeoForge mod. This port serves that content to a vanilla client instead.

The pack is generated at build time from the pinned upstream commit, so updates to the
original mod arrive by bumping the pin — see [Building](Building.md).