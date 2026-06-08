# SiloFi

```text
  ___ _ _     ___ _ 
 / __(_) |___| __(_)
 \__ \ | / _ \ _|| |
 |___/_|_\___/_| |_|
                    
 On-chain warehouse receipts for African agriculture.
```

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-blue.svg)](../.github/workflows/ci.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stellar](https://img.shields.io/badge/Stellar-testnet%20%7C%20mainnet-7D00FF.svg)](https://stellar.org)

## What Is SiloFi?

African smallholder farmers often hold real economic assets in the form of stored crops, but they cannot easily borrow against them, attract investors, or sell fractional ownership. The missing piece is a trusted digital mechanism that represents physical commodity custody without forcing every buyer to inspect a warehouse receipt by hand.

SiloFi puts warehouse receipts on-chain using Stellar's native asset issuance. A warehouse operator registers a Batch, uploads the WarehouseReceipt, issues Stellar tokens for the commodity, and manages a KYC-gated Investor allowlist. When the commodity is sold, proceeds flow on-chain to every token holder.

SiloFi is open source because this infrastructure should be auditable, self-hostable, and adaptable by cooperatives, warehouses, and agri-fintechs across Africa. Stellar is a strong fit because it offers sub-cent fees, 3-5 second finality, protocol-level compliance flags, USDC support, and native asset issuance without a smart contract. There is still no mature open-source infrastructure for this use case in Africa; SiloFi aims to be that starting point.
