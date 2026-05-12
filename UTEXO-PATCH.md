# UTEXO patch for `vls-protocol-signer` 0.14.0

Upstream: [Validating Lightning Signer](https://gitlab.com/lightning-signer/validating-lightning-signer).

This tree is a vendored copy of crates.io `vls-protocol-signer` 0.14.0 with one behavioral patch for the RGB external-signer path.

## Behavior

- `src/handler.rs`
  - `Message::SignRemoteCommitmentTx` returns `SignCommitmentTxWithHtlcsReply`
  - instead of returning only the funding signature, it also returns HTLC signatures

## Why

RLN external-signer RGB / compatibility flows require the remote commitment signing path to return both:
- commitment signature
- HTLC signatures

This keeps the signer handler aligned with the expectations of the RLN external-signer adapter.

## Refreshing from upstream

Re-copy the crate from the registry or Git tag, then re-apply only the `src/handler.rs` patch above.
