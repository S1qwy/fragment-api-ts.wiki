# Asset Management

**3.0.0 / User-owned operations**

Private account methods require your own full cookie session.
Restricted wallet-auth mode rejects them locally.

## Account reads

- `getProfile()`
- `getMyAssets(category="usernames")`
- `getMyBids(category="usernames", sort="desc")`
- `getSessions()`
- `listSessions()`
- `getStarsHistory(sort="desc")`
- `getPremiumHistory(sort="desc")`
- `getTopupHistory(sort="asc")`

Categories: usernames, numbers, gifts.

## Marketplace writes

- `placeBid(itemType, slug, bid)`
- `makeOffer(itemType, slug, amount)`
- `startAuction(itemType, slug, minAmount, maxAmount=0)`
- `sellAsset(itemType, slug, price)`
- `cancelAuction(itemType, slug)`

These require cookie mode, stel_ton_token, payer seed, and provider key.

Bid and offer amounts are whole TON.
Their explicit principal receives the native SDK fee.

An auction asking price is not a payment principal.
Listing and cancellation operations do not receive a percentage fee merely
because they contain an asking price.

Account transaction receipts do not run purchase fulfillment polling.

## Assignment and notifications

- `getAssignAccounts(itemType, slug)`
- `assignToTelegram(itemType, slug, assignTo?, waitForBotPayment=true)`
- `subscribeToItem(itemType, slug)`
- `unsubscribeFromItem(itemType, slug)`

Assignment may automatically pay an explicitly quoted bot-assignment charge when
a payer is configured. Set waitForBotPayment=false to review the charge first.

Inspect needPay, amount, and assignName rather than relying on ok alone.

## NFT transfer

1. `searchNftTransferRecipient(query)`
2. `initNftTransfer(slug, recipientToken)`
3. `transferNft(reqId, showSender=true)`

Review the asset and recipient before submission.

## Withdrawals

NFT:
- `getNftWithdrawalState(transaction)`
- `initNftWithdrawal(transaction, keepGift=false)`
- `confirmNftWithdrawal(transaction, confirmHash, keepGift=false)`

Stars:
- `getStarsWithdrawalState(transaction)`
- `initStarsWithdrawal(transaction, withdrawalData)`
- `confirmStarsWithdrawal(transaction, withdrawalData, confirmHash)`

Ads:
- `initAdsWithdrawal(transactionId)`
- `confirmAdsWithdrawal(transactionId, confirmHash)`

Initialization and approval are separate actions.
Use the original opaque state and reviewed confirmation challenge.

A constructible destination account is required, but a provider key is not
required merely to submit a withdrawal request.

## Anonymous numbers

- `getLoginCode(number)`
- `toggleLoginCodes(number, canReceive)`
- `terminateSessions(number)`

Only operate on numbers owned by the authenticated account.

Login codes remain secrets even though diagnostic inspection redacts them.
JSON serialization still contains the code.

## Session termination

`terminateSession(sessionId)` terminates one Fragment session.

It differs from terminating Telegram sessions associated with an anonymous number.
Supply an exact reviewed session identifier.