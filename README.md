# Nexus Protocol

## Next-Generation Multi-Collateral Lending Platform on Stacks

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Stacks](https://img.shields.io/badge/Built%20on-Stacks-orange.svg)](https://stacks.co)
[![Clarity](https://img.shields.io/badge/Language-Clarity-purple.svg)](https://clarity-lang.org)

## Overview

Nexus Protocol is an advanced decentralized lending infrastructure with intelligent risk management, built on the Stacks blockchain. The protocol provides a sophisticated multi-asset collateral system that maximizes capital efficiency while maintaining robust security through Bitcoin's foundation.

By supporting both STX and xBTC as collateral, Nexus bridges traditional Bitcoin security with cutting-edge DeFi innovation, offering users unprecedented flexibility in managing their digital asset portfolios.

## Key Features

### 🏦 Multi-Asset Collateral Support

- **STX Collateral**: Native Stacks tokens for seamless integration
- **xBTC Collateral**: Wrapped Bitcoin for enhanced capital efficiency
- **Flexible Ratios**: Dynamic collateral management across multiple assets

### 🤖 Intelligent Liquidation Engine

- **Automated Risk Assessment**: Real-time health factor monitoring
- **Fair Liquidation**: 10% penalty with transparent pricing
- **Authorized Liquidators**: Permissioned liquidation system for security

### 📊 Real-Time Oracle Integration

- **Price Feeds**: Live STX and xBTC price data
- **Confidence Scoring**: Oracle reliability metrics (1-100%)
- **Staleness Protection**: Maximum 1-hour price age validation

### 💰 USDx Synthetic Token

- **SIP-010 Compliant**: Full standard compatibility
- **Stable Value**: USD-pegged synthetic asset
- **Mint & Burn**: Direct vault-based token management

### 🛡️ Advanced Security Model

- **200% Minimum Collateralization**: New position requirements
- **150% Liquidation Threshold**: Conservative risk management
- **Multi-layered Access Control**: Owner and operator permissions
- **Emergency Controls**: Protocol shutdown capabilities

## Technical Architecture

### Smart Contract Structure

```text
nexus.clar
├── System Constants & Configuration
├── Data Structures & Storage Maps
├── SIP-010 Token Implementation (USDx)
├── Oracle Price Feed Management
├── Vault Lifecycle Management
├── Intelligent Liquidation Engine
├── Analytics & Monitoring Suite
└── Governance & Administration
```

### Core Data Structures

#### Vault Registry

```clarity
{
  owner: principal,
  stx-collateral: uint,
  xbtc-collateral: uint,
  debt: uint,
  last-update: uint,
  is-active: bool
}
```

#### Oracle Price Feeds

```clarity
{
  price: uint,
  timestamp: uint,
  confidence: uint
}
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks smart contract development tool
- [Node.js](https://nodejs.org/) - For running tests and development scripts
- [Stacks Wallet](https://wallet.hiro.so/) - For interacting with the protocol

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/bless-sun/nexus-protocol.git
   cd nexus-protocol
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify contract syntax**

   ```bash
   clarinet check
   ```

4. **Run tests**

   ```bash
   npm test
   ```

### Local Development

1. **Start Clarinet console**

   ```bash
   clarinet console
   ```

2. **Deploy contracts**

   ```clarity
   ::deploy_contracts
   ```

3. **Interact with the protocol**

   ```clarity
   ;; Create a new vault
   (contract-call? .nexus create-vault u1000000 u0)
   
   ;; Mint USDx tokens
   (contract-call? .nexus mint-usdx u1 u500000)
   ```

## Protocol Usage

### Creating a Vault

```clarity
;; Create vault with 1 STX collateral
(contract-call? .nexus create-vault u1000000 u0)
```

### Managing Collateral

```clarity
;; Add more STX collateral to vault #1
(contract-call? .nexus add-collateral u1 u500000 u0)

;; Withdraw STX collateral from vault #1
(contract-call? .nexus withdraw-collateral u1 u200000)
```

### Minting and Burning USDx

```clarity
;; Mint 0.5 USDx against vault #1
(contract-call? .nexus mint-usdx u1 u500000)

;; Burn 0.2 USDx to reduce debt
(contract-call? .nexus burn-usdx u1 u200000)
```

### Monitoring Vault Health

```clarity
;; Check vault health factor
(contract-call? .nexus calculate-health-factor u1)

;; Verify vault safety
(contract-call? .nexus is-vault-safe u1)

;; Get vault details
(contract-call? .nexus get-vault u1)
```

## Risk Parameters

| Parameter | Value | Description |
|-----------|--------|-------------|
| **Minimum Collateral Ratio** | 200% | Required ratio for new positions |
| **Liquidation Threshold** | 150% | Health factor triggering liquidation |
| **Liquidation Penalty** | 10% | Additional penalty for liquidated positions |
| **Stability Fee** | 2% | Annual fee on outstanding debt |
| **Max Price Age** | 1 hour | Maximum oracle price staleness |

## Oracle Integration

### Supported Assets

- **STX**: Stacks native token
- **xBTC**: Wrapped Bitcoin on Stacks

### Price Feed Management

Only authorized oracle operators can update price feeds:

```clarity
;; Set oracle operator (owner only)
(contract-call? .nexus set-oracle-operator 'SP... true)

;; Update asset price (operators only)
(contract-call? .nexus update-price "STX" u1500000 u95)
```

## Liquidation System

### Liquidator Authorization

```clarity
;; Authorize liquidator (owner only)
(contract-call? .nexus set-liquidator 'SP... true)
```

### Liquidation Process

1. **Health Check**: Vault health factor < 150%
2. **Authorization**: Only authorized liquidators
3. **Debt Payment**: Liquidator burns equivalent USDx
4. **Collateral Transfer**: Liquidator receives 110% collateral value
5. **Vault Closure**: Vault marked inactive

## Testing

### Running the Test Suite

```bash
# Run all tests
npm test

# Run specific test file
npx vitest tests/nexus.test.ts

# Check contract validity
clarinet check
```

### Test Coverage

- ✅ Vault creation and management
- ✅ Collateral operations
- ✅ USDx minting and burning
- ✅ Oracle price updates
- ✅ Liquidation scenarios
- ✅ Access control mechanisms
- ✅ Error handling

## API Reference

### Public Functions

#### Vault Management

- `create-vault(stx-amount, xbtc-amount)` - Create new vault
- `add-collateral(vault-id, stx-amount, xbtc-amount)` - Add collateral
- `withdraw-collateral(vault-id, stx-amount)` - Withdraw collateral

#### USDx Operations

- `mint-usdx(vault-id, amount)` - Mint synthetic USD
- `burn-usdx(vault-id, amount)` - Burn synthetic USD
- `transfer(amount, from, to, memo)` - Transfer USDx tokens

#### Oracle Functions

- `update-price(asset, price, confidence)` - Update asset price
- `get-price(asset)` - Get current asset price

#### Liquidation

- `liquidate-vault(vault-id)` - Liquidate undercollateralized vault

### Read-Only Functions

- `get-vault(vault-id)` - Get vault details
- `get-user-vaults(user)` - Get user's vault list
- `calculate-health-factor(vault-id)` - Calculate vault health
- `is-vault-safe(vault-id)` - Check vault safety
- `get-protocol-stats()` - Get protocol statistics

## Security Considerations

### Smart Contract Security

- **Access Controls**: Multi-layered permission system
- **Input Validation**: Comprehensive parameter checking
- **Overflow Protection**: Safe arithmetic operations
- **Reentrancy Guards**: State-changing function protection

### Economic Security

- **Conservative Ratios**: High collateralization requirements
- **Price Oracle**: Multiple validation layers
- **Liquidation Incentives**: Fair liquidator compensation
- **Emergency Controls**: Protocol shutdown capabilities

### Audit Status

🔄 **Security audit in progress** - Professional audit scheduled

## Governance

### Protocol Administration

- **Owner Controls**: Critical parameter updates
- **Oracle Management**: Authorized operator system
- **Emergency Functions**: Shutdown capabilities
- **Upgrade Path**: Future governance integration

### Parameter Updates

Only the contract owner can modify:

- Liquidation ratios
- Oracle operators
- Authorized liquidators
- Emergency shutdown

## Roadmap

### Phase 1: Core Protocol ✅

- [x] Multi-collateral vault system
- [x] USDx synthetic token
- [x] Oracle integration
- [x] Liquidation engine

### Phase 2: Enhanced Features 🚧

- [ ] Governance token launch
- [ ] Additional collateral types
- [ ] Interest rate models
- [ ] Flash loan functionality

### Phase 3: Ecosystem Growth 📋

- [ ] Mobile application
- [ ] Institutional features
- [ ] Cross-chain integration
- [ ] Advanced analytics

## Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Process

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Stacks Foundation** - For the robust blockchain infrastructure
- **Hiro Systems** - For excellent development tools
- **Community Contributors** - For ongoing support and feedback

---

⚠️ **Disclaimer**: This protocol is experimental software. Use at your own risk. Always do your own research before interacting with DeFi protocols.

Built with ❤️ on Stacks
