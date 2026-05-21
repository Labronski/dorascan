# DoraScan

A multi-chain blockchain explorer built for support investigation workflows. Look up wallet addresses and transaction hashes across multiple networks from a single interface — no more switching between Etherscan, Polygonscan, Arbiscan, and a dozen other explorers depending on the chain.

Used actively by a Web3 support team, averaging ~600 lookups per week.


---

## The Problem

Blockchain support investigations require looking up transactions across many different networks. Each network has its own explorer with its own URL format, search behavior, and data layout. Switching between them mid-investigation is slow, and the inconsistent UIs mean you're re-learning the layout every time you change chains.

DoraScan routes any lookup — wallet address or transaction hash — to the right network APIs automatically and returns results in a consistent, readable format.


---

## Features

- Single search interface for both wallet addresses and transaction hashes
- Automatic network detection and API routing
- Multi-chain support: Ethereum, Polygon, Arbitrum, Optimism, Base, and more
- Consistent output format regardless of which chain the transaction is on
- Surfaces key details: transaction status, timestamps, gas used, token transfers, and wallet activity
- Fast lookup — reduces manual investigation time significantly


---

## Stack

- **JavaScript** — core logic and API integration
- **HTML / CSS** — frontend interface
- **Blockchain Explorer APIs** — Etherscan, Polygonscan, Arbiscan, and equivalent APIs for supported chains


---

## Notes

DoraScan is an internal tool and the live environment is not publicly accessible. The source code is not included in this repository as it contains environment-specific API configurations. This README documents the project's purpose, design, and impact.

The API proxy layer handles authentication server-side so no keys are exposed in the frontend.
