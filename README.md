# gaddaa-contracts

> The trust layer of Gaddaa — Soroban smart contracts that hold, grow, and distribute funds with zero human custody.

---

## What This Is

`gaddaa-contracts` contains the Soroban smart contracts that run on the Stellar blockchain and power the two on-chain features of Gaddaa: time-locked savings vaults and group Ajo escrow.

This is where the real trustlessness lives. The `gaddaa-api` backend handles user accounts, fiat onramp, and business logic. But when money needs to be locked, held collectively, or distributed on a schedule — it comes here. No admin wallet holds these funds. No backend key can release them early. The contract state machine is the only authority.

Both contracts are written in Rust using the Soroban SDK. They are deployed on Stellar Testnet for the Stellar Drips wave and will migrate to Mainnet at production launch.

---

## The Two Contracts

### Contract 1: Savings Vault (`savings_vault`)

A time-locked, yield-bearing individual savings vault.

A user deposits USDC into the vault and sets an unlock timestamp. The funds are locked until that date. The contract sweeps idle funds into a yield-bearing token on Stellar (YLDS or USDY) to earn passive yield while the savings period runs. On the unlock date, the user calls `withdraw()` and receives their full principal plus accrued yield.

If they need to break the lock early, they call `break_lock()`. A penalty (configured at vault creation, e.g. 5%) is deducted and the remainder is returned. The penalty is redistributed as protocol yield.

**Why this matters:** A savings account with friction. The penalty is not punishment — it is the product. Friction creates discipline. Discipline builds wealth.

---

### Contract 2: Ajo Escrow (`ajo_escrow`)

A group savings contract with zero default risk and a yield-based incentive mechanic.

A group creator initialises the contract with member addresses, a contribution amount, a contribution frequency, and a maturity date. Every member contributes periodically into the contract. Nobody can withdraw anything until the maturity date — there is no mid-cycle payout, no rotation, no "collect and ghost" attack vector.

While the group saves, the pooled funds are deployed into a yield-bearing token on Stellar. On the maturity date, the contract calculates payout tiers:

- **Perfect payers** (zero missed contributions): receive full principal + a proportional share of all group interest earned
- **Partial payers** (one or more missed contributions): receive principal only — their interest share is forfeited

The forfeited interest is redistributed to perfect payers as a bonus. Discipline is rewarded. Defaulting costs you the upside, not your principal.

**Why this matters:** Traditional ajo fails because someone holds the money. This contract has no such person. The code is the treasurer. Mathematical trust — not social trust.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Rust |
| Smart Contract SDK | Soroban SDK |
| Network | Stellar Testnet (Mainnet at launch) |
| Testing | Soroban test utilities (native Rust testing) |
| Build Tool | Cargo |
| Deployment | Stellar CLI |
| Explorer | Stellar Expert / Stellar Laboratory |

---

## Project Structure

```
gaddaa-contracts/
├── contracts/
│   ├── savings_vault/
│   │   ├── src/
│   │   │   ├── lib.rs           # contract entry point
│   │   │   ├── storage.rs       # vault state definitions
│   │   │   ├── vault.rs         # core vault logic
│   │   │   └── yield.rs         # yield token integration
│   │   ├── Cargo.toml
│   │   └── README.md            # contract-specific docs
│   └── ajo_escrow/
│       ├── src/
│       │   ├── lib.rs           # contract entry point
│       │   ├── storage.rs       # group state definitions
│       │   ├── escrow.rs        # contribution and payout logic
│       │   ├── yield.rs         # yield token integration
│       │   └── distribution.rs  # maturity payout calculation
│       ├── Cargo.toml
│       └── README.md            # contract-specific docs
├── tests/
│   ├── savings_vault_test.rs    # full lifecycle tests
│   └── ajo_escrow_test.rs       # group contribution and payout tests
├── scripts/
│   ├── deploy_testnet.sh        # deploy both contracts to testnet
│   └── invoke_example.sh        # example CLI invocations
├── Cargo.toml                   # workspace config
└── .stellar/                    # Stellar CLI config and network settings
```

---

## Contract Interfaces

### Savings Vault

```rust
// Initialise a new vault
fn deploy(
    env: Env,
    owner: Address,
    unlock_timestamp: u64,
    penalty_bps: u32,        // penalty in basis points e.g. 500 = 5%
) -> BytesN<32>              // returns vault_id

// Deposit USDC into the vault
fn deposit(
    env: Env,
    vault_id: BytesN<32>,
    amount: i128,
) -> ()

// Withdraw on or after unlock date — full principal + yield
fn withdraw(
    env: Env,
    vault_id: BytesN<32>,
) -> i128                    // returns total amount released

// Break lock early — penalty deducted, remainder returned
fn break_lock(
    env: Env,
    vault_id: BytesN<32>,
) -> i128                    // returns amount returned after penalty

// Query vault state
fn get_vault(
    env: Env,
    vault_id: BytesN<32>,
) -> VaultState              // balance, yield, unlock date, status
```

### Ajo Escrow

```rust
// Create a new Ajo group
fn create_group(
    env: Env,
    members: Vec<Address>,
    amount_per_cycle: i128,
    cycle_frequency_days: u32,
    maturity_timestamp: u64,
) -> BytesN<32>              // returns group_id

// Record a member contribution for the current cycle
fn contribute(
    env: Env,
    group_id: BytesN<32>,
    member: Address,
    amount: i128,
) -> ()

// Called by scheduler on maturity date — distributes all funds
fn execute_payout(
    env: Env,
    group_id: BytesN<32>,
) -> ()

// Mark a missed contribution — triggers grace period or penalty
fn record_miss(
    env: Env,
    group_id: BytesN<32>,
    member: Address,
    cycle_index: u32,
) -> ()

// Query full group state
fn get_group(
    env: Env,
    group_id: BytesN<32>,
) -> GroupState              // members, contributions, yield, maturity date

// Query a specific member's contribution record
fn get_member_status(
    env: Env,
    group_id: BytesN<32>,
    member: Address,
) -> MemberStatus            // total contributed, missed cycles, payout tier
```

---

## Getting Started

### Prerequisites
- Rust (latest stable): [rustup.rs](https://rustup.rs)
- Stellar CLI: [Stellar CLI docs](https://developers.stellar.org/docs/tools/stellar-cli)
- Soroban target:

```bash
rustup target add wasm32-unknown-unknown
```

### Build

```bash
# Build all contracts
cargo build --target wasm32-unknown-unknown --release

# Run tests
cargo test
```

### Deploy to Testnet

```bash
# Fund a testnet account first via Stellar Laboratory friendbot
# Then run the deploy script
chmod +x scripts/deploy_testnet.sh
./scripts/deploy_testnet.sh
```

The script outputs the deployed contract IDs. Add these to `gaddaa-api/.env` as `SAVINGS_VAULT_CONTRACT_ID` and `AJO_ESCROW_CONTRACT_ID`.

---

## Security Principles

**No admin keys**
Neither contract has an admin function that allows any wallet — including the deployer — to withdraw funds unilaterally. Once funds are in the contract, only the contract's state machine can release them.

**All state transitions emit events**
Every deposit, contribution, payout, and penalty emits a Stellar contract event. Full auditability on-chain. The `gaddaa-api` backend streams these events to update internal state.

**Re-entrancy protection**
All state writes happen before any token transfers. Transfer-last pattern enforced throughout.

**Overflow-safe arithmetic**
All arithmetic uses Soroban's checked math. No silent overflows on fund calculations.

**Timestamp dependency minimised**
Unlock dates and maturity dates use Stellar ledger timestamps, not wall clock time. Manipulable only within the bounds of Stellar's consensus — acceptable for savings timeframes.

---

## Testing

Each contract has a full test suite covering:

- Happy path: deposit → wait → withdraw with yield
- Early break: deposit → break lock → verify penalty deducted correctly
- Group happy path: all members contribute every cycle → maturity → all get principal + equal yield share
- Partial default: one member misses a cycle → maturity → defaulter gets principal only, perfect payers share defaulter's interest
- Full default: member misses all cycles → still receives principal (no punishment beyond losing yield)
- Edge cases: zero yield periods, single-member groups, maturity date in the same ledger as final contribution

```bash
cargo test -- --nocapture
```

---

## How This Connects to gaddaa-api

The backend calls these contracts via the Stellar SDK's Soroban client. The flow:

1. User creates a savings goal in the app
2. `gaddaa-api` calls `savings_vault::deploy()` → stores returned `vault_id` in PostgreSQL
3. User funds the goal → `gaddaa-api` calls `savings_vault::deposit()`
4. A scheduled job in `gaddaa-api` polls `savings_vault::get_vault()` to update yield display in the UI
5. On unlock date, user taps "Collect" → `gaddaa-api` calls `savings_vault::withdraw()`

Same pattern for Ajo — the API is the orchestrator, the contract is the enforcer.

---

## Contributing

This is where the Soroban developers on the Stellar Drips wave live. If you are comfortable with Rust and want to contribute:

- Read the Soroban SDK docs at [developers.stellar.org](https://developers.stellar.org/docs/build/smart-contracts/overview)
- Understand both contract interfaces fully before writing any code
- Every new function needs a test before it gets merged
- No admin escape hatches — if a PR adds a function that lets any single address withdraw funds arbitrarily, it will not be merged
- Coordinate with the `gaddaa-api` team on contract IDs after testnet deployment

---

## Related Repos

| Repo | Description |
|---|---|
| [gaddaa-api](https://github.com/your-username/gaddaa-api) | Node.js backend — orchestrates contract calls, handles fiat flows |
| [gaddaa-web](https://github.com/your-username/gaddaa-web) | Next.js frontend — the user-facing product |

---

## Resources

- [Soroban Smart Contracts Overview](https://developers.stellar.org/docs/build/smart-contracts/overview)
- [Soroban SDK Reference](https://docs.rs/soroban-sdk/latest/soroban_sdk/)
- [Stellar CLI Reference](https://developers.stellar.org/docs/tools/stellar-cli)
- [Stellar Laboratory (Testnet)](https://laboratory.stellar.org)
- [Stellar Expert Explorer](https://stellar.expert)
- [YLDS on Stellar — Figure](https://thedefiant.io/news/defi/figure-ylds-launches-on-stellar)
- [Soroban Liquidity Pool Example](https://github.com/huuquyet/soroban-liquidity-pool)

