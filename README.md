# Netflix-Decision-Paralysis-Resolver

A Clarinet/Clarity project exploring a lighthearted concept: resolving the paradox of choice when picking what to watch. It contains two self-contained smart contracts (no cross-contract calls, no traits) that model the behaviors of browsing endlessly and gravitating back to comfort shows.

- endless-scroll-optimization-engine: Tracks browsing sessions, scroll events, and summarizes a user’s “decision paralysis” metrics.
- already-watched-recommendation-loop: Maintains a user’s personal loop of “comfort shows,” deterministically rotating recommendations.

This repository follows a simple workflow:
- main branch: Project initialization files and documentation only (no contracts development here).
- development branch: All Clarity contracts live here during development.

## Project Layout

```
Netflix-Decision-Paralysis-Resolver/
├─ Clarinet.toml
├─ package.json
├─ README.md
└─ contracts/
   ├─ endless-scroll-optimization-engine.clar
   └─ already-watched-recommendation-loop.clar
```

## Requirements
- Clarinet CLI (tested with clarinet 3.x)
- Git + GitHub CLI (gh)
- Windows PowerShell 5+ (this repo was scaffolded on Windows)

## Concepts

### endless-scroll-optimization-engine
- Users can start/end browsing sessions.
- Each session can log “scroll” events (e.g., navigating the catalog but not choosing anything).
- The contract aggregates stats per user for quick lookups.

### already-watched-recommendation-loop
- Users can curate a personal list of “comfort shows.”
- A deterministic index rotates through the list and suggests the next “familiar” title.
- No randomness and no external calls.

## Development

- Create new contract
  clarinet contract new <contract-name>

- Check and type-verify contracts
  clarinet check

- Test (optional if you add tests)
  clarinet test

## Design Constraints
- No cross-contract calls.
- No trait usage.
- Keep the Clarity code simple, explicit, and readable.

## Security Notes
- This is a playful example; it is not audited and not intended for production without review.
- Contracts avoid privileged actions beyond per-user state where possible.

## License
MIT