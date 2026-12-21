# S451 Server Documentation

**Generated:** 2026-04-06

S451 is a Swift/Vapor server that implements the 451 Protocol — a trust-focused, distributed blockchain and document storage system. All documents and blockchain blocks are stored in S3 (multi-provider), with etcd used only for coordination. Meilisearch provides full-text search.

---

## Documents in This Directory

| File | Description |
|---|---|
| [API_REFERENCE.md](API_REFERENCE.md) | Complete HTTP API reference derived from `routes.swift` |
| [CLI_REFERENCE.md](CLI_REFERENCE.md) | Reference for the `451` CLI tool (`cli451` in 451Core) |

---

## Architecture at a Glance

```
Client (Signator / Thesis / CLI / Instrument)
       │
       ▼ HTTP REST
S451 Server  (Vapor, routes.swift)
       │
       ├─── S3 (Backblaze / Wasabi / AWS)  ← all document & block storage
       ├─── etcd                           ← blockchain height counter + device tokens
       └─── Meilisearch                   ← full-text search indices
```

### Key Principles

- **Green blockchain.** Uses S3 timestamps and ETags for integrity. No proof-of-work.
- **No local storage.** All blockchain blocks live in S3. etcd holds only the counter.
- **Multi-provider redundancy.** Documents replicated to 2–3 S3 providers simultaneously.
- **Distributed protocol.** A correctly signed conformant-instrument block is valid before it reaches any node.
- **AT Protocol alignment.** DIDs and persona structures follow BlueSky's AT Protocol conventions.

---

## Blockchain Block Types (`CodableData`)

| Type | Description |
|---|---|
| `persona` | Identity registration |
| `publishedDocument` | Public document |
| `privateContract` | Private/signed document |
| `metadata` | Metadata-only record |
| `gpsLocationRecord` | GPS location claim |
| `timestampRecord` | Timestamp proof |
| `accessAttestation` | Sign in With 451 access record |
| `credentialAssertion` | Background check result |
| `dataRepositoryRegistration` | Repository registration |
| `dataIngest` | Instrument data ingest |

---

## Key Source Files

| File | Purpose |
|---|---|
| `Sources/S451/routes.swift` | All HTTP route registrations (single source of truth) |
| `Sources/S451/Services/BlockchainService.swift` | Block creation, consensus, checkpoints |
| `Sources/S451/Services/S3UploaderService.swift` | Multi-provider S3 upload orchestration |
| `Sources/S451/Services/MeilisearchService.swift` | Search index operations |
| `Sources/S451/Protocol/InstrumentConformanceSpec.swift` | 451 Instrument Conformance Spec v0.1 |
| `Sources/S451/Model/CodableData.swift` | Blockchain payload type enum |
| `Sources/S451/Model/BlockchainBlock.swift` | Block structure with multi-sig support |
| `Sources/S451/Model/DataRepositoryModels.swift` | Repository / ingest / instrument models |
| `Sources/S451/Model/PersonaProfile.swift` | Persona identity model |
| `Sources/S451/Model/IdentityAuthModels.swift` | Sign in With 451 auth flow models |
