# blockchain

A toy proof-of-work blockchain in about a hundred lines of TypeScript: blocks are linked by hashes, the difficulty depends on the time since the previous block, and `builder.ts` mines a chain block by block (`verify` checks each one).

```sh
npx tsx builder.ts
```

The model and the checks are in `node/`: `MyBlockchain`, `hash`, `verify`. Written in December 2023 to understand proof of work; not a product.

README written with AI assistance.
