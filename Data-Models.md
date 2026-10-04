# Data Models

**3.0.0 / TypeScript contracts**

Public interfaces are exported from fragment-api-ts.
They describe runtime objects; interfaces are not constructors.

## Exact values

Native base-unit fields and EVM raw token amounts are decimal strings.

Use BigInt for arithmetic. JSON.stringify works without a custom BigInt replacer.

Display wallet balances remain numbers and must not be used for payment accounting.

## PreparedTransaction

Important fields:

- status: prepared
- reqId, itemKind, target, amount
- validUntil, senderAddress, confirmReferer
- messages, raw
- paymentMethod
- paymentNanoton, feeNanoton
- gasReserveNanoton, requiredNanoton
- requiredUsdtUnits

Each message contains address, amount, optional payload, and optional stateInit.

## TransactionResult

- txHash: complete external-message hash
- boc: signed external-message BOC
- status: broadcast, confirmed, or unknown
- confirmed
- paymentNanoton, feeNanoton
- confirmationError
- optional sequence and display-balance fields

Do not log boc.

## PurchaseResult and giveaway receipts

PurchaseResult contains type, username, amount, paymentMethod and common receipt
fields: transactionId, confirmed, feeNanoton, reqId, confirmationError.

Giveaway results contain channel and winners. Premium amount means months.

## EVM

EvmPaymentResult has status=invoice and an EvmInvoice.

The invoice includes request identity, network, token contract, destination,
hex amount, exact raw amount, decimal display amount, precision, and expiration.

## BatchResult

- total
- succeeded
- failed
- chunksSent
- items
- preparedTransactions

Item states: prepared, broadcast, confirmed, failed, unknown.

Accepted preparations count toward succeeded.

## WalletInfo

Includes address, actual provider state, gramBalance, balanceTon,
usdtBalance, balanceUsdt, and exact balanceNanoton.

A null USDT balance means unavailable, not zero.

## Marketplace

ListingItem contains slug, name, status, price, and date.

ItemInfo adds auction fields, owner, timestamps, and independent bid, ownership,
and offer histories with cursors.

GiftFiltersInfo contains collections and attribute categories.
Responsive duplicate filters are merged.

## Compatibility naming

Historical gram fields refer to native TON.

Returned aliases include tonPrice, tonRate, priceTon, balanceTon, and balanceUsdt.

## Withdrawals

Initialization:
ok, confirmMessage, confirmButton, confirmHash, error.

Confirmation:
ok, needUpdate, mode, html, error.

Inspect errors and challenges explicitly.