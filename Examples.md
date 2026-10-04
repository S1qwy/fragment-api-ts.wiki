# Examples

**3.0.0 / Executable workflows**

Examples live in the repository's examples directory.

Run with:

`npx tsx examples/<file>.ts <action>`

Use --help to list actions.

Payment and mutation actions require --execute.
This is an example safeguard, not a client authorization system.

## Files

| File | Coverage |
|:--|:--|
| basicSetup.ts | Read, payer, and external-sender configurations |
| authentication.ts | QR and phone login with file persistence |
| purchases.ts | Stars, Premium, USDT, EVM, batches, and giveaways |
| externalSigning.ts | Complete unsigned export and BOC reporting |
| marketplace.ts | Search, filters, details, prices, and public history |
| account.ts | Profile, assets, sessions, and private history |
| management.ts | Bids, offers, listings, assignment, subscriptions |
| transfers.ts | NFT transfers and separate withdrawal approvals |
| anonymousNumbers.ts | Code availability, delivery, termination |
| storage.ts | Existing file and Redis sessions |
| reliability.ts | Validation, restrictions, and raw API handling |

The common helper deliberately omits payer credentials in read mode and provider
keys in prepare mode.

Never use examples as a durable production payment queue.
Add authorization, reconciliation records, and cross-process payer coordination.