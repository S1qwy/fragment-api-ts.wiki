# Fragment API TypeScript

**Documentation / 3.0.0**

One async client for Fragment purchases, marketplace discovery, and user-owned
account operations.

## Start here

1. [Client and Authentication](Client-and-Authentication)
2. [Purchases and Giveaways](Purchases-and-Giveaways)
3. [Marketplace and Search](Marketplace-and-Search)
4. [Asset Management](Asset-Management)
5. [Data Models](Data-Models)
6. [Exceptions and Limits](Exceptions-and-Limits)
7. [Examples](Examples)

## Authentication and payment are separate

A cookie session enables user-owned account operations.

Without cookies, the client uses restricted wallet-proof authentication.
Private account operations remain blocked. Verification rules still apply.

A payer seed plus provider key enables automatic TON submission.
A sender account or derivable account without both credentials enables preparation.

Never fund the shared authentication wallet.

## Native fee

Native payments append a separate 0.5% SDK fee on the explicit principal,
rounded upward to nanotons. USDT and EVM flows do not receive that native
percentage fee.

See [Purchases and Giveaways](Purchases-and-Giveaways).

## Migration from 2.x

- Purchases now return a union including unsigned preparations.
- Batches no longer merge unrelated invoice messages.
- Fulfillment is separate from submission.
- Base-unit monetary values are decimal strings.
- Session refresh no longer silently starts Telegram OAuth.
- Storage errors are visible.
- File storage uses hashed session identifiers.
- Close the client explicitly.
- Built-in signing supports V4R2 and V5R1; Highload signing requires an adapter.

This SDK is unofficial. Server-side authorization remains authoritative.