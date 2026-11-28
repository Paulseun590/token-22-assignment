# Token-2022 Remittance Stablecoin

An Anchor program demonstrating Token-2022 extensions for a remittance stablecoin, including transfer fees, frozen accounts for KYC, confidential transfers, and authority controls.

## Features

### Mint Configuration
- TransferFeeConfig for protocol-level transfer fees.
- MetadataPointer pointing to the mint account.
- DefaultAccountState set to Frozen.
- MintCloseAuthority.
- Account sizing calculated with `ExtensionType::try_calculate_account_len`.
- Extension initialization performed before mint initialization.

### Transfers
- Uses `transfer_checked_with_fee`.
- Calculates the expected fee using the current epoch and `calculate_epoch_fee`.
- Reads mint and token account state using `StateWithExtensions`.

### KYC Account Thawing
New token accounts are frozen by default through `DefaultAccountState`. The `thaw_kyc_account` instruction allows the freeze authority to thaw an individual account after KYC approval.

### Confidential Transfers and Reissued Mint
The reissued mint includes:
- PermanentDelegate.
- ConfidentialTransferMint with manual account approval.
- ConfidentialTransferFeeConfig.
- The required metadata, transfer-fee, default-state, and mint-close extensions.

The confidential transfer flow covers:
1. Configure confidential account.
2. Deposit tokens.
3. Apply pending balance.
4. Transfer confidential tokens.
5. Withdraw confidential tokens.

Pending balance is applied before withdrawal.

### Authority Controls
The program and tests demonstrate:
- Permanent Delegate authority over ordinary token balances.
- Delegated transfers.
- CPI Guard behavior.
- Owner approval and authority controls.

CPI Guard blocks the tested CPI-based delegated approval path. Direct approval by the token account owner remains possible.

## Confidential Balance and Sanctions Finding

A Permanent Delegate can transfer ordinary public token balances. However, confidential balances are handled through separate confidential-transfer instructions and cryptographic proofs.

If a sanctioned account holder deposits tokens into the confidential balance before the Permanent Delegate acts, the ordinary public seizure path cannot directly recover those tokens.

This creates a compliance gap. A system requiring seizure capability must consider additional controls around confidential deposits and withdrawals, wallet approval policies, and confidential-transfer auditing.

## Build and Test

Build the program:

```bash
anchor build --ignore-keys


```
Run the tests:

```bash
cargo test -p t22

```

## Technology

- Rust
- Anchor
- Solana
- SPL Token-2022
- LiteSVM
