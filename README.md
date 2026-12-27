# NNLR Music NFT Database

A database system for managing local music files and their corresponding NFT metadata for **Naked Nuras Loves Rave** / NLS Records.

## Overview

This project provides a comprehensive solution for:
- Indexing local music files with metadata
- Managing NFT information across protocols
- Tracking ownership and transaction history
- Organizing music collections for stamped-release minting

**Current focus:** Stamped Release Pipeline (Arweave permanence + IPFS/Filecoin working copies + Polygon ERC-721 serial stamps) with lean stack rewrite (Go preferred). See [LEAN_STACK_PLAN.md](LEAN_STACK_PLAN.md) on the `docs/stamped-release-lean-stack-plan` branch.

Experimental dual-protocol support (Avalanche + NEAR) and warpaint visual layer remain. See [EXPERIMENTAL_NFT.md](EXPERIMENTAL_NFT.md).

## Project Structure

```
nnlr-music-nft-db/
├── src/
│   ├── schema.sql           # Database schema definition
│   ├── database.py          # Database connection management
│   ├── avalanche_client.py  # Avalanche blockchain integration (placeholder mint)
│   ├── experimental_avalanche_nft.py
│   ├── protocol_factory.py
│   └── __init__.py
├── near-stack/              # Experimental NEAR (NEP-171) + warpaint
│   ├── experimental-nft.js
│   └── package.json
├── scripts/
│   └── index_files.py       # File indexing script
├── examples/
│   └── experimental_nft_example.py
├── LEAN_STACK_PLAN.md      # Stamped release + lean stack plan (this branch)
├── EXPERIMENTAL_NFT.md
├── PUSH_CHECKLIST.md
├── requirements.txt
├── README.md
├── LICENSE
└── COPYING
```

## Setup

### Prerequisites

- Python 3.8 or higher
- SQLite3
- Node.js + near-api-js (for experimental NEAR)
- Go (planned for lean stack binary)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/nonlineari/nnlr-music-nft-db.git
cd nnlr-music-nft-db
```

2. Install dependencies:
```bash
pip install -r requirements.txt
cd near-stack && npm install
```

3. Initialize the database:
```bash
python -c "from src.database import get_database; db = get_database(); db.initialize_schema()"
```

## Usage

### Indexing Local Music Files

```bash
python scripts/index_files.py /path/to/music/directory
```

Supported audio formats: MP3, WAV, FLAC, AAC, M4A, OGG, WMA.

### Current Integration Notes

- Avalanche client mint is a placeholder (fake Keccak hash). Do not use for live mints.
- See LEAN_STACK_PLAN.md for the target sequence: Arweave → IPFS/Filecoin → metadata JSON → Polygon ERC-721.

## Development

```bash
python -m pytest tests/
```

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

Dual-licensed under MIT OR GPL-3.0-or-later. See LICENSE and COPYING files for details.

## Support

- **Issues**: [GitHub Issues](https://github.com/nonlineari/nnlr-music-nft-db/issues)
- **Discussions**: [GitHub Discussions](https://github.com/nonlineari/nnlr-music-nft-db/discussions)
