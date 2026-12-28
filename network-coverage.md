# Network coverage

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

Compare the assessment capability register with the narrower Vigil reading paths. These are configured capabilities, not live connection tests. Market data may come from an external provider.

## All networks

| Network | Source checks | Vigil contract reads | Factory events | Holder scan |
| --- | --- | --- | --- | --- |
| Robinhood Chain | supported | Eligible | Eligible | Eligible |
| Ethereum | supported | Eligible | Eligible | — |
| BNB Chain | supported | Eligible | Eligible | — |
| Base | supported | Eligible | Eligible | — |
| Starknet | unsupported | — | — | — |
| Solana | unsupported | — | — | — |
| HyperEVM (Hyperliquid) | partial | Eligible | — | — |
| HyperCore (Hyperliquid L1) | unsupported | — | — | — |
| Elysium (Kinetiq) | partial | Eligible | — | — |
| Arbitrum One | supported | Eligible | — | — |
| Optimism | supported | Eligible | — | — |
| Polygon PoS | supported | Eligible | — | — |
| Avalanche C-Chain | supported | Eligible | — | — |
| Core \* | supported | Eligible | — | — |
| Citrea \* | supported | Eligible | — | — |

\* Internal project intake only. A dash means this reading path is unavailable.

Network support does not override report type. A trading app can have web monitoring without contract monitoring. Supported source checks still require matching source files.

[Meynord Vigil →](https://github.com/Meynord/vigil) · [Audit methodology →](README.md)

**Vigil — Not yet supported on Solana.** This limitation belongs to Meynord and does not reduce a project score. Each subject check reads at most 16 contract and wallet addresses in total. Historical wallet tracing is separate from balance observations and is currently limited to Robinhood Chain.

## Assessment capability matrix

Each row is a configuration entry. Market quotes, token checks and direct holder reads are separate capabilities.

| Network | Network identity | Contract reads | Published source |
| --- | --- | --- | --- |
| Robinhood Chain | supported | supported | supported |
| Ethereum | supported | supported | supported |
| BNB Chain | supported | supported | supported |
| Base | supported | supported | supported |
| Starknet | supported | supported | unsupported |
| Solana | supported | partial | unsupported |
| HyperEVM (Hyperliquid) | supported | supported | partial |
| HyperCore (Hyperliquid L1) | partial | unsupported | unsupported |
| Elysium (Kinetiq) | supported | supported | partial |
| Arbitrum One | supported | supported | supported |
| Optimism | supported | supported | supported |
| Polygon PoS | supported | supported | supported |
| Avalanche C-Chain | supported | supported | supported |
| Core * | supported | supported | supported |
| Citrea * | supported | supported | supported |

| Network | Upgradeability | Owner and admin | Token checks |
| --- | --- | --- | --- |
| Robinhood Chain | supported | supported | supported |
| Ethereum | supported | supported | partial |
| BNB Chain | supported | supported | partial |
| Base | supported | supported | partial |
| Starknet | partial | partial | partial |
| Solana | supported | supported | supported |
| HyperEVM (Hyperliquid) | supported | supported | partial |
| HyperCore (Hyperliquid L1) | unsupported | partial | partial |
| Elysium (Kinetiq) | supported | supported | partial |
| Arbitrum One | supported | supported | partial |
| Optimism | supported | supported | partial |
| Polygon PoS | supported | supported | partial |
| Avalanche C-Chain | supported | supported | partial |
| Core * | supported | supported | partial |
| Citrea * | supported | supported | partial |

| Network | Holders | Buy and sell test | Market data |
| --- | --- | --- | --- |
| Robinhood Chain | supported | supported | supported |
| Ethereum | unsupported | unsupported | supported |
| BNB Chain | unsupported | unsupported | supported |
| Base | unsupported | unsupported | supported |
| Starknet | unsupported | unsupported | partial |
| Solana | unsupported | unsupported | supported |
| HyperEVM (Hyperliquid) | unsupported | unsupported | supported |
| HyperCore (Hyperliquid L1) | partial | unsupported | partial |
| Elysium (Kinetiq) | unsupported | unsupported | supported |
| Arbitrum One | unsupported | unsupported | supported |
| Optimism | unsupported | unsupported | supported |
| Polygon PoS | unsupported | unsupported | supported |
| Avalanche C-Chain | unsupported | unsupported | supported |
| Core * | unsupported | unsupported | supported |
| Citrea * | unsupported | unsupported | supported |

Core and Citrea are internal intake only. Solana account and authority data do not establish program analysis. Starknet class and ABI data do not establish source verification. HyperCore native assets differ from HyperEVM contracts.
