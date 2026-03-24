# Security Audit Portfolio

**Stats:** 7 High (Solo) · 45 High (Total) · 11 Medium (Solo) · 41 Medium (Total) · 6× 1st Place · 18× Payouts

---

## Public Contest Audits

| Date | Contest | Platform | Language(s) | Project Type | Payout (USDC) | Highs | Mediums | Rank |
|------|----------|----------|-------------|--------------|--------------|-------|---------|------|
| Apr '25 | ZetaChain Cross-Chain | Sherlock | Go, Rust, Solidity, Move, FunC | Cosmos-SDK Cross-chain Protocol | 93,611.78 | 3 | 9 | #1 |
| Feb '25 | SEDA Protocol | Sherlock | Go, Rust | Cosmos SDK Oracle Chain | 47,011.09 | 13 | 6 | #1 |
| Oct '24 | Orderly Solana Vault Contract | Sherlock | Rust | Solana Contract / Perp DEX | 20,967.50 | 2 | 1 | #1 |
| Sep '24 | WOOFi Swap on Solana | Sherlock | Rust | Solana Contract / DEX | 21,503.15 | 2 | 2 | #1 |
| Sep '24 | Flayer | Sherlock | Solidity | EVM Contract / NFT AMM | 1,239.89 | 3 | 5 | #12 |
| Aug '24 | Axelar Network | Code4rena | Go, Rust | Cosmos-SDK Bridge / CosmWasm Contract | 6,041.26 | 1 | 1 | #3 |
| Jul '24 | Kwenta Staking Rewards Upgrade | Sherlock | Solidity | EVM Contract / Staking | 6,500.00 | 0 | 1 | #1 |
| Jun '24 | Andromeda – Validator Staking ADO & Vesting ADO | Sherlock | Rust | CosmWasm Contract / Staking | 9,200.28 | 1 | 5 | #1 |
| Apr '24 | Renzo | Code4rena | Solidity | EVM Contract / Liquid Restaking | 257.72 | 3 | 0 | #31 |
| Feb '24 | Rio Network | Sherlock | Solidity | EVM Contract / Liquid Restaking | 7,058.64 | 5 | 0 | #4 |
| Jan '24 | Blast | Cantina | Solidity | EVM Contract / L2 | 7,890.70 | 0 | 3 | #37 |
| Jan '24 | Notional Update #5 | Sherlock | Solidity | EVM Contract / Lending | 4,190.68 | 1 | 2 | #3 |
| Aug '23 | Dopex | Code4rena | Solidity | EVM Contract / Options Protocol | 482.63 | 2 | 2 | #41 |
| May '23 | Chainlink CCIP and ARM Network | Code4rena | Solidity | EVM Contract / Cross-chain | 343.12 | 0 | 0 | #36 |
| Mar '23 | Asymmetry | Code4rena | Solidity | EVM Contract / Liquid Staking | 94.45 | 1 | 0 | #52 |
| Mar '23 | zkSync Era System Contracts | Code4rena | Solidity, Yul | EVM L2 System Contracts (zkEVM) | 2,079.11 | — | — | #8 |
| Feb '23 | Ethos Reserve | Code4rena | Solidity | EVM Contract / Stablecoin | 9,417.93 | 1 | 1 | #5 |
| Jan '23 | Popcorn | Code4rena | Solidity | EVM Contract / Yield Aggregator | 6,380.37 | 5 | 3 | #2 |

---

## Private Audits

| Date | Protocol | Type | Language(s) | Project Type | Company | Team | Findings Summary |
|------|----------|------|-------------|--------------|---------|------|-----------------|
| Mar '26 | Lombard – Solana Contracts | Collaborative Audit | Rust | Solana Contract / Bitcoin Staking | Sherlock | — | — |
| Mar '26 | Rain Update | Collaborative Audit | Rust | Solana Contract | Sherlock | — | — |
| Jan '26 | Rain Solana | Collaborative Audit | Rust | Solana Contract | Sherlock | — | — |
| Jan '26 | Celestia (ZK ISM Verifier) | Collaborative Audit | Go | Cosmos SDK App | Sherlock | — | — |
| Jan '26 | Tempo | Collaborative Audit | Rust | L1 Node | Sherlock | — | — |
| Nov '25 | Rain Plasma & Celo Deployment | Collaborative Audit | Solidity | EVM Contract | Sherlock | — | — |
| Nov '25 | Rain Solana Update | Collaborative Audit | Rust | Solana Contract | Sherlock | — | — |
| Oct '25 | Aptos Consensus Observer | Collaborative Audit | Rust, Move | L1 Node (Aptos) | Sherlock | — | — |
| Oct '25 | MegaETH – Validator | Collaborative Audit | Rust | EVM L2 Node (Stateless Validator) | Sherlock | — | — |
| Sep '25 | Meteora | Collaborative Audit | Rust | Solana Contract / AMM | Sherlock | — | — |
| Aug 12, 2025 | ODTE – On-Demand Trading Engine (Solana Prediction Market) | Solo Audit | Rust | Solana Contract / Prediction Market | Solo | gjaldon | 3 Critical, 2H, 2M, 4L, 14 Informational; decimal precision mismatch causing all "Over" bets to win, unbounded price manipulation, and round duration gaming — all enabling vault drainage |
| May '25 | Interchain Labs – Cosmos EVM Code Review & Security Assessment | Collaborative Audit | Go | Cosmos SDK Module / EVM Integration | Sherlock | — | — |
| Mar '25 | IOTA EVM | Collaborative Audit | Go | EVM L2 | Sherlock | — | — |
| Jan '25 | IOTA | Collaborative Audit | Rust, Move | L1 / Move Smart Contracts | Sherlock | — | — |
| Dec '24 | GMX Solana | Collaborative Audit | Rust | Solana Contract / Perp DEX | Blackthorn | — | — |
| Dec '24 | Rain Solana | Collaborative Audit | Rust | Solana Contract | Sherlock | — | — |
| Aug 24, 2024 | Vaultcraft – AnyConverter Vaults (Yield Aggregator) | Solo Audit | Solidity | EVM Contract / Yield Aggregator | Solo | gjaldon | 1H, 2L; reserved assets still withdrawable by depositors |
| Jul 2, 2024 | Vaultcraft – Peapods Vaults (Yield Aggregator) | Solo Audit | Solidity | EVM Contract / Yield Aggregator | Solo | gjaldon | 1M, 2L; slippage check against vault balance instead of received amount |
| May 18, 2024 | Vaultcraft – Pendle Vault (Yield Aggregator) | Solo Audit | Solidity | EVM Contract / Yield Aggregator | Solo | gjaldon | 3H, 5M, 2L; slippage, incorrect conversions, wrong data structures, denomination mismatch |
| May 16, 2024 | Reserve Protocol (Staking & Multi-Rewards Vault) | Private Audit | Solidity | EVM Contract / Stablecoin | Trust Security | Holladiewaldfee, gjaldon | 1H, 2M, 3L; rounding issue in rewards calc can lose up to 1e7 WBTC |
| Apr 29, 2024 | Dinero apxETH (Auto-compounding Vault / ETH LST) | Private Audit | Solidity | EVM Contract / Liquid Staking | Spearbit | Optimum, DefSec, gjaldon | 1H (solo); share↔asset conversion discrepancy leading to insolvency |
| Apr 11, 2024 | Juice Finance (Blast Lending Protocol) | Security Review | Solidity | EVM Contract / Lending | Trust Security | cccz, Holladiewaldfee, 100proof, ladboy, gjaldon | No formal report; issues with yield accruals at >utilization cap and incorrect interest calc |
| Apr 8, 2024 | Reserve Protocol (Arbitrum Support) | Private Audit | Solidity | EVM Contract / Stablecoin | Trust Security | Holladiewaldfee, gjaldon | 1L (Governance delay bypass when Sequencer is down), 2 QA |
| Mar 30, 2024 | Reserve Protocol (Base Collateral Plugins & CompoundV3) | Private Audit | Solidity | EVM Contract / Stablecoin | Trust Security | Holladiewaldfee, gjaldon | 1L, 3 QA; small scope with previously reviewed code |
| Jan 27, 2024 | Reserve Protocol v3.2.0 | Private Audit | Solidity | EVM Contract / Stablecoin | Trust Security | cccz, Holladiewaldfee, gjaldon | 1H (external integration), 1M (BasketHandler config flag), 3L |
| Jan 2, 2024 | Reserve Protocol (Mitigation Review) | Mitigation Review | Solidity | EVM Contract / Stablecoin | Trust Security | cccz, Holladiewaldfee, gjaldon | Mitigation review for the Oct '23 audit |
| Dec 25, 2023 | Optimism (EVM L2) | Private Audit | Solidity, Go | EVM Contract / L2 | Trust Security | trust, gjaldon | 1H; reentrancy vulnerability enabling double withdrawal via CrossDomainMessenger reinit |
| Dec '23 | Rain | Collaborative Audit | Solidity | EVM Contract | Sherlock | — | — |
| Oct 9, 2023 | Reserve Protocol (Full Codebase Audit) | Private Audit | Solidity | EVM Contract / Stablecoin | Trust Security | cccz, Holladiewaldfee, gjaldon | 2H, ~4M; H-2: misconfigured price feed pricing wBTC at ~$1; H-4: missed reward tokens in Curve Gauge |
| June 8, 2023 | Curvance (Cross-chain Lending & Borrowing) | Collaborative Audit | Solidity | EVM Contract / Lending | Trust Security | trust, zachobront, gjaldon (only report writing) | ~140 total issues; large complex codebase with low test coverage |
| May 15, 2023 | TimeswapV2 (Oracle-less Lending & Borrowing) | Private Audit | Solidity | EVM Contract / Lending | Trust Security | jeiwan, gjaldon | 1H, 1M (personal); 5 additional issues found by jeiwan |
| — | ModeETH (Yield Token / ETH LST on Mode) | Private Audit | Solidity | EVM Contract / Liquid Staking | Spearbit | — | Redacted (not yet public); ModeETH gets its yield from PirexEth LST on Mainnet |

---

## Judging Roles

| Platform | Contest | Role | Notes |
|----------|---------|------|-------|
| Sherlock | Stealth Contest (Rust/Solana cross-chain governance & vesting) | Lead Judge | Feb–Mar 2025 · 150,000 USDC pool · 60 issues judged |
| Cantina | Eigenlayer AVS (Solidity) | Judge | — |
| Cantina | Optimism Safe Extensions (Solidity Multi-Sig) | Judge | — |
| Cantina | Omni Network (Cosmos SDK app) | Judge | — |

---

## Notable Findings by Contest

### ZetaChain Cross-Chain (Apr '25) — 93,611.78 USDC · 12 findings

| Severity | Title |
|----------|-------|
| High | Malicious Observer can use TON's Outbound Tracker to steal funds |
| High | TON Observer processes each hash and stores result of last nonce successfully processed |
| High | Attacker can deposit arbitrary SPL tokens in Solana Gateway and get credited a different token on ZEVM |
| Medium | ZetaCore can reset chain nonces but Solana Gateway cannot reset its nonce |
| Medium | Incorrect de-structuring of `parse_intent()` return value triggers unexpected operations |
| Medium | TON Gateway withdrawals can be DOS'd with invalid withdrawal recipient |
| Medium | TON Gateway transactions with skipped compute phase will cause a panic |
| Medium | Malicious Observer can broadcast Solana cancel tx instead of execute tx |
| Medium | Attacker can stuff a Solana Outbound transaction with multiple instructions to block finalization |
| Medium | Outbounds with insufficient gas for intrinsic cost make EVM TSS nonce out of sync with Zetacore |
| Medium | Attacker can flood Solana Observer with signatures to delay posting of inbound votes |
| Medium | Bitcoin Observers' signed transactions rejected due to invalid sighashes |

### SEDA Protocol (Feb '25) — 47,011.09 USDC · 19 findings

| Severity | Title |
|----------|-------|
| High | Attacker can front-run Withdraw and steal the withdrawal |
| High | Memory leak when executing Tally VM |
| High | Jailed validator with no registered key blocks proving scheme activation |
| High | Malicious proposer can submit large invalid transactions to bloat block storage |
| High | Any malicious validator can submit a vote extension with length < 65 bytes to crash validators |
| High | Tallying a Data Request with wildcard in consensus filter stores non-deterministic data and halts chain |
| High | Attackers can flood validators with Commit/Reveal execution messages to delay blocks or DOS node |
| High | Anyone can crash validators with a Tally VM program that panics `call_result_write` import |
| High | `call_result_write` import exploitable for unmetered execution and memory growth |
| High | WASI imports exploitable for unmetered execution or unbounded memory |
| High | Anyone can pass any length to some Tally imports to inflate memory, induce OOM, crash validators |
| High | Malicious validator can post arbitrary batches with just one signature |
| High | Request poster can set gas_price to 1 and drain validators' resources |
| Medium | Result can be censored by poster submitting `payback_address` unable to accept ETH |
| Medium | Anyone can post a request with `gasPrice` of 0 to halt SEDA chain |
| Medium | Chain can deadlock because new validators cannot submit vote extensions |
| Medium | Anyone can front-run vesting account creation to block it |
| Medium | Executors/Proxies can game rewards system using a pubkey that sorts first |
| Medium | Outlier gets reduced payout when there is consensus on errors |

### Rio Network (Feb '24) — 7,058.64 USDC · 5 findings · #4

| Severity | Title |
|----------|-------|
| High | Increase in exchange rate between queueing and rebalancing can break withdrawals |
| High | Undelegating Operator can break withdrawals and lead to insolvency |
| High | Eigenlayer withdrawals brick future withdrawals due to no update of current epoch |
| High | Deactivating an operator with a validator cap will always revert |
| High | Inflated operator utilization when out-of-order exits are reported can block ETH allocations |

### Orderly Solana Vault Contract (Oct '24) — 20,967.50 USDC · 3 findings

| Severity | Title |
|----------|-------|
| High | Anyone can call `lz_receive()` in SolanaVault to steal withdrawn funds from intended recipient |
| High | User can deposit any token in `SolanaVault` and get USDC in `SolConnector` |
| Medium | Executor will attempt unordered execution of messages because ordered execution option is not set |

### WOOFi Swap on Solana (Sep '24) — 21,503.15 USDC · 4 findings

| Severity | Title |
|----------|-------|
| High | Transfers from rebate manager's token vault always fail due to lack of bump seed |
| High | Quote pools expected to have same base/quote token but not enforced in swaps |
| Medium | Attacker can control rebate managers for supported tokens (only 1 rebate manager per quote token) |
| Medium | Rebate authority unable to claim fee due to incorrect constraint blocking rebate manager admin authority |

### Andromeda – Validator Staking & Vesting ADO (Jun '24) — 9,200.28 USDC · 6 findings

| Severity | Title |
|----------|-------|
| High | Minting and batch minting auth can be bypassed by anyone |
| Medium | Limited users are allowed access when not strict but fail due to underflow |
| Medium | Expired blacklisting leads to greater access |
| Medium | Permission checks will unnecessarily consume Limited uses |
| Medium | Valid VFS paths with usernames can always fail validation |
| Medium | Calculating tax amount does not include taxes in `WasmMsg::Execute` messages |

### Ethos Reserve (Feb '23) — 9,417.93 USDC · 2 findings · #5

| Severity | Title |
|----------|-------|
| High | Rewards will be locked in LQTYStaking Contract |
| Medium | DOS by directly transferring assets to Reaper Vault |

### Popcorn (Jan '23) — 6,380.37 USDC · 8 findings

| Severity | Title |
|----------|-------|
| High | First vault depositor can steal other's assets |
| High | Attacker can steal 99% of total balance from any reward token in any Staking contract |
| High | Attacker can deploy vaults with a malicious Staking contract |
| High | Staking rewards can be drained |
| High | Modifier `VaultController._verifyCreatorOrOwner` does not work as intended |
| Medium | DOS any Staking contract with Arithmetic Overflow |
| Medium | `MultiRewardStaking.changeRewardSpeed()` breaks the distribution |
| Medium | Faulty Escrow config will lock up reward tokens in Staking contract |
