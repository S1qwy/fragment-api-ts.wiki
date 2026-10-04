# Purchases and Giveaways

**3.0.0 / Payments**

## Methods

| Method | Arguments |
|:--|:--|
| `purchaseStars` | username, amount, showSender=true, paymentMethod="gram" |
| `purchasePremium` | username, months, showSender=true, paymentMethod="gram" |
| `topupGram`, `topupTon` | username, amount, showSender=true |
| `giveawayStars` | channel, winners, amount, paymentMethod="gram" |
| `giveawayPremium` | channel, winners, months=3, paymentMethod="gram" |
| `rechargeAds` | accountId, amount |
| `getGatewayPrice` | accountId, credits |
| `rechargeGateway` | accountId, credits |
| `batchPurchase` | items, paymentMethod="gram" |

`purchase` retains positional dispatch:
input, username, amount, months, showSender, paymentMethod.

For object inputs, use `showSender`. The legacy `show_sender` field is accepted
when `showSender` is absent.

## Result discrimination

- `"messages" in result`: unsigned TON preparation.
- `"invoice" in result`: unpaid EVM invoice.
- Otherwise: purchase or giveaway receipt.

Automatic payment requires both seed and provider key.

## Fee and balance accounting

Native payments append:

`ceil(paymentNanoton * 50 / 10000)`

The fee destination is:

`UQAcsdD09x9dzj7Jc-MznN-SLUxPPMmwKQxsC2Ax_F03TBAH`

The explicit principal excludes attached gas.

USDT-TON and EVM invoices do not receive this native percentage fee.
Gas-only administrative operations use zero principal.

Preparation rejects a missing native principal rather than estimating one from
arbitrary outgoing messages.

The balance requirement is outgoing native value plus the configured reserve.

## External signing

Use the real sender account and final `messages`, not `raw.transaction.messages`.

Preserve payloads, stateInit, expiration, sender identity, request ID, and the
original Fragment session.

`confirmRequest(reqId, boc, referer)` reports an already signed and broadcast
transaction. It does not establish fulfillment on its own.

## Confirmation

The purchase poller recognizes `mode="done"` and `need_update=false` after
application-error checks.

This is Fragment's service signal, not independent proof of every contract action.

A confirmation failure returns `confirmed=false` with `confirmationError`.
Do not pay again merely because confirmation timed out.

## Batches

Items are processed in order, one invoice at a time.

An invoice is not split to fit a wallet. Highload configuration does not change
this per-invoice behavior.

`succeeded` includes prepared items. It is not a fulfillment counter.

An uncertain submission marks the current item `unknown` and skips the remainder.

## Giveaways

Stars `amount` is the total package.

Packages:
500, 1000, 1500, 2500, 5000, 10000, 25000, 35000, 50000, 100000,
150000, 500000, 1000000.

Winner maximum: `min(amount / 100, 10000)`.

Premium supports 1–24000 winners and 3, 6, or 12 months.

## EVM

The SDK does not sign or broadcast EVM transactions.

Verify the RPC network, invoice network, token contract, destination, exact
raw token amount, decimals, and expiration before external payment.

Use `BigInt(invoice.invoiceAmountRaw)` for arithmetic.