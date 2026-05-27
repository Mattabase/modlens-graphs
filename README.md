# ModLens Graph Registry

This repository is the ModLens graph registry.

`index.json` stores published graph entries.

Each graph entry uses the following schema fields:
- `modId`
- `version`
- `loader`
- `mcVersion`
- `targetType` (`mod` | `vanilla` | `modloader`)
- `backend`
- `model`
- `graphUrl`
- `sha256`
- `nodeCount`
- `edgeCount`
- `enriched`
- `updatedAt`

