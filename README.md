# GAGAutoHub1 — Grow a Garden Auto Hub

## Project overview
A Roblox Lua project for Grow a Garden automation and event utilities. Recent repository history identifies the Anubis event build and Ancient Trials investigation tools.

## Current project direction
- Auto collection, auto selling, and auto buying are the core Auto Hub workflow.
- Inventory-aware collection pause and safe resume after a payment/sell cycle were added to avoid collecting continuously while inventory is full.
- Ancient Trials tooling includes read-only progress tracking and separate reporting of submissions versus reward claims.
- The repository history includes Anubis event versions and guarded retry logic.

## Scope boundaries
Do not assume experimental sprinkler placement/removal or plant movement features are part of the current hub. Keep the core collection, selling, and buying workflow stable unless a feature is explicitly requested.

## Compatibility and safety
Roblox updates can change UI paths and remotes. Test in a private environment, review each script before execution, and avoid unverified remote loaders.