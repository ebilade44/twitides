# TwinTides - Advanced Dual-Asset Staking Protocol
## Overview

TwinTides is a sophisticated dual-asset liquidity orchestration protocol built on the Stacks blockchain. It enables users to participate in synchronized dual-token staking with temporal reward mechanics and advanced yield optimization strategies.

## Features

### Dual-Asset Flow Management
- **Synchronized Staking**: Stake two complementary assets simultaneously
- **Flow Share Allocation**: Dynamic share calculation based on asset contribution ratios
- **Temporal Lock Mechanism**: Security-first approach with configurable lock periods

### ⚡ Advanced Yield Generation
- **Dynamic Yield Multipliers**: Adjustable reward rates based on market conditions
- **Block-Based Rewards**: Continuous yield accrual with every block
- **Compound Growth**: Rewards automatically compound over time

###  Security & Governance
- **Protocol Orchestrator System**: Decentralized governance with participant validation
- **Multi-Signature Safety**: Enhanced security through orchestrator verification
- **Emergency Controls**: Pool pause/resume functionality for crisis management

## Protocol Architecture

### Core Components

1. **Tide Flow Participants**: User registry tracking dual-asset positions
2. **Dual-Tide Pools**: Liquidity pools managing asset depth and flow shares
3. **Yield Computation Engine**: Real-time reward calculation and distribution
4. **Protocol Orchestration Layer**: Governance and administrative functions

### Smart Contract Functions

#### Public Functions

- `establish-dual-tide-flow()` - Initialize dual-asset staking position
- `dissolve-dual-tide-flow()` - Withdraw assets with accumulated rewards
- `transfer-protocol-orchestration()` - Transfer governance rights
- `calibrate-yield-multiplier()` - Adjust reward multipliers
- `toggle-tide-pool-operations()` - Emergency pool controls

#### Read-Only Functions

- `get-participant-flow-data()` - Query user staking information
- `get-dual-tide-pool-metrics()` - Retrieve pool statistics
- `calculate-flow-share-allocation()` - Preview share allocation

## Getting Started

### Prerequisites

- Stacks wallet (Leather, Xverse, or Hiro)
- Primary and Secondary tide tokens
- Minimum threshold: 100,000 units per asset

### Installation

```bash
# Clone the repository
git clone https://github.com/ebilade44/twitides.git
cd twitides

# Install dependencies
npm install

# Deploy to testnet
clarinet deploy --testnet
```

### Usage Example

```clarity
;; Establish a dual-tide flow with 1M primary and 1M secondary assets
(contract-call? .twintides establish-dual-tide-flow 
    .primary-tide-token 
    .secondary-tide-token 
    u1000000 
    u1000000)

;; Query your flow data
(contract-call? .twintides get-participant-flow-data tx-sender)

;; Dissolve flow after lock period expires
(contract-call? .twintides dissolve-dual-tide-flow 
    .primary-tide-token 
    .secondary-tide-token)
```

## Protocol Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Minimum Tide Threshold | 100,000 | Minimum asset amount per token |
| Temporal Lock Duration | 144 blocks | ~24 hours lock period |
| Base Yield Multiplier | 100 (1.00x) | Starting reward rate |
| Protocol Fee | 30 basis points | 0.3% protocol fee |

## Risk Considerations

- **Temporal Lock Risk**: Assets are locked for minimum 24 hours
- **Impermanent Loss**: Dual-asset exposure may result in relative value changes
- **Smart Contract Risk**: Protocol is audited but inherent risks remain
- **Governance Risk**: Orchestrator changes can affect protocol parameters

## Development

### Testing

```bash
# Run unit tests
clarinet test

# Check contract syntax
clarinet check

# Local development console
clarinet console
```

### Contributing

1. Fork the repository
2. Create your feature branch 
3. Commit your changes 
4. Push to the branch 
5. Open a Pull Request

## Security Audits

- [ ] Initial security review 
- [ ] Formal audit by CertiK
- [ ] Bug bounty program 


## Acknowledgments

- Built with for the Stacks ecosystem
- Inspired by innovative DeFi protocols
- Community-driven development approach


*TwinTides - Where dual assets flow in perfect harmony* 