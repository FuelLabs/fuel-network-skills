# Native assets and standards

Verified against Sway `v0.71.2`, `sway-libs` release material and the public
Sway standards repositories as of 2026-07-23; the standards and library
catalog and how to depend on them were re-checked against `sway-standards`
`v0.11.0` and `sway-libs` `v0.28.0` with forc `0.73.1` on 2026-12-23.
Re-resolve implementations and tags before adoption.

## Model assets natively

Fuel assets are first-class UTXO values rather than contract-local token
balances. An `AssetId` is derived from the issuing `ContractId` and a `SubId`.
Write the derivation and sub-asset namespace into the protocol specification;
do not assume a contract has only one asset.

For every asset-moving method, state:

- accepted asset IDs and exact/minimum/maximum amounts;
- decimal scale, rounding direction and dust behavior;
- source of truth for balance/accounting;
- recipient and change destination;
- mint, burn and supply caps;
- fee accounting and failure atomicity.

Validate `msg_asset_id()` and `msg_amount()` at payable entry points before
updating storage. Keep contract accounting reconciled with native contract
balances. Assign every retained amount to exactly one named state; after each
transition and failure path, assert the native balance equals the internal sum.

Derive rounded debits/releases from before/after state rather than rounding a
delta independently, and account for every remainder. Finalize refunds and
early returns in one path that records whether value was already counted. Keep
accounting unconditional when skipping zero transfers and guard each asset
independently.

## Construct the full transaction

Provision the output shape the operation requires:

- coin outputs for fixed address transfers;
- change outputs for unused input value;
- variable outputs when dynamic transfers can create output coins;
- contract inputs and matching outputs for every contract read/call/balance
  interaction.

Do not rely on output order unless the invariant explicitly binds it. Test
extra, missing, duplicate and reordered outputs; wrong asset; zero amount;
mixed assets; maximum amount; fee/dust edges; exact-fit, over-cap, tie,
remainder and scaled-to-zero cases. Treat validation and rounding switches as
protocol changes and test both settings.

Treat messages crossing domains as a schema and conservation problem. Test
field order and widths, hash construction, decimal conversion, base-asset
forwarding, fee-on-transfer behavior, finality and outstanding-message
migrations in every participating implementation.

## Separate interfaces from implementations

Use SRC standards to define interoperability; do not assume a standard
interface supplies a secure implementation. Keep the two catalogs distinct:

- `sway-standards` defines interfaces: SRC-20 native asset, SRC-3 mint/burn,
  SRC-5 ownership, SRC-7 onchain and SRC-15 offchain metadata, SRC-6 vault,
  SRC-14 upgradeable proxy, and others. An NFT is an SRC-20 asset, not a
  separate standard — see [src-interfaces.md](src-interfaces.md) for exact
  signatures, the supply/decimals convention and ownership-transfer mechanics.
- `sway-libs` provides implementation libraries, not standards: asset,
  ownership, admin, pausable, reentrancy, upgradability and related utilities.
  Review the exact pinned implementation, configuration and audit scope.
  Verified API signatures, their fixed storage slots and the
  library/toolchain compatibility rule (each release tag declares the oldest
  forc that builds it, and an older forc refuses) are in
  [sway-libs.md](sway-libs.md).

Depend on both as Git dependencies pinned to a release tag, one package per
standard or library, not through the forc.pub registry or `forc add <pkg>`
(the registry is read-only since 2026-12):

```toml
[dependencies]
src20 = { git = "https://github.com/FuelLabs/sway-standards", tag = "v0.11.0" }
ownership = { git = "https://github.com/FuelLabs/sway-libs", tag = "v0.28.0" }
```

`sway-standards` `v0.11.0` and `sway-libs` `v0.28.0` are a pair that name
each other and both require forc `0.73.1` or newer. Take all standards from
one tag and all libraries from the tag paired with it; mixing tags of one
repository gives the project two copies of a package, and forc `0.73.1` does
not warn about it.

For proxies or external code, namespace storage, document the implementation
resolution rule, protect upgrade authority, validate code identity, and design
a rollback/migration path. An interface match does not prove layout
compatibility.

## Secure mint, burn and transfer paths

- Authorize mint/burn independently from general administration.
- Bind mint amount, sub-ID and recipient.
- Prevent supply arithmetic overflow and cap bypass across sub-assets.
- Verify burn consumes the intended native asset and reconciles stored supply.
- Avoid transferring to a contract that has no callable withdrawal path.
- Emit enough structured events/receipts to reconstruct supply and authority
  changes.
- Test pause/ownership transitions during pending operations.

Historical Fuel audits repeatedly found decimal conversion, asset accounting,
message-layout and ownership-transfer mistakes. Use those as test classes, not
as claims that the current pinned implementation remains vulnerable.
