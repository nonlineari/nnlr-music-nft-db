# Stamped Release Pipeline and Lean Stack Plan

Date: 2026-12-28

## Section 1: Fixed Sequence (Bytes → CIDs → Metadata → Contract → Mint)

- **Distribution tier (lossy, fan-facing):** GIF for animated sleeve art / teaser loops, MP4 (H.264/AV1) for visual-music motion, MP3 for streamable audio.
- **Permanent tier (lossless archival):** Master WAV/FLAC + high-res source artwork uploaded to Arweave (one-time ~$7/GB, TX ID never rots). IPFS + Filecoin pinning for working copies (~$2.50/TB/mo).
- Metadata JSON (name, description, pressing number, matrix code, attributes pointing at Arweave TX + IPFS CID) uploaded as its own object. Token references that CID.
- Polygon ERC-721 mint last: serial-number attributes, edition caps, 5% EIP-2981 royalty to label wallet.
- Burn-to-redeem (Courtyard-style): burn token, ship physical vinyl.
- **Risk note:** Lossy distribution copies cannot reconstruct full fidelity. Token CID must point at the lossless Arweave master.

## Section 2: Lean Stack

- Python stays for data layer (index_files.py, SQLite schema, SHA-256 dedup).
- Collapse Avalanche Python client + NEAR JavaScript stack into **Go** (preferred): one static binary, ms startup, goroutines for multi-chain RPC, readable.
- Rust as floor option for edge hardware (Xserve/mini-PC revival) if memory is critical; compile-time and borrow-checker tax noted.
- PHP dropped entirely (high memory/request, no native crypto/CID story).
- JSON remains the interchange format between modules.

## Section 3: rac-delta for Distribution

- Open differential sync (MIT, Rust + Node SDKs).
- 1 MB chunks, BLAKE3 hashes, rd-index.json manifest.
- Only changed/missing chunks transfer; cross-file dedup for shared audio regions.
- Adapters: S3, GCS, Azure, SSH, HTTP, local.
- Replaces rsync-style full-file pushes for stamp propagation.

## Section 4: Portal and Payment

- NLS HK Portal remains pure presentation (React, AudioContext, WebMIDI, i18n, GitHub Pages).
- Payment page is a sibling static route (e.g. payment.nlsrecords.org), linked after audioTrigger.
- USDC on Base or Polygon (~2¢ gas).
- On confirmation: write release CID + TX hash to lightweight index (IPFS JSON or FastAPI metrics row).
- Gate: ~30-line resolver in useSoundPortal.ts mapping connected wallet → CID index before SoundLiveInjector mounts.
- IRD books record only label receiving wallet per release, not per fan.
- Open decision: permanent vs time-boxed CID unlock (permanent on limited pressing effectively gives the file away after first sale).

## Section 5: Risks

1. Avalanche mint function is currently a placeholder (fake Keccak hashes) — live calls resolve to nothing.
2. Repo is public; Warp agent co-author signature (nnlr-systems.local) in history since 2026-06-04 advertises Avalanche/NEAR paths.
3. No CI, no webhooks, no secrets beyond .gitignore — small surface, no automated guardrails.
4. Arweave/Filecoin clients require API keys (Bundlr / Filecoin Pin) via env vars; not in repo.
5. DefiLlama soft-throttles aggressive polling; 30 s is floor.
6. rac-delta SDKs are Rust/Node; integrating into Go binary requires FFI or sidecar (untested).

## Next Steps

- Implement Go binary for Arweave upload → IPFS pin → metadata → Polygon mint sequence.
- Add polygon_nft.py / Go equivalent + mint_stamped_release method.
- Wire rac-delta manifests into Sexy Sequence event schema.
- Decide permanent vs time-boxed unlock.

Branch: docs/stamped-release-lean-stack-plan
