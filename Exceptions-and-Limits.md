# Exceptions and Limits

**3.0.0 / Reliability**

## Failure is not uncertainty

BroadcastUncertainError means a submission may have occurred.
It carries reqId and txHash when available.

Stop and reconcile. Do not wrap payments in generic retry loops.

Confirmation failures usually return an unconfirmed receipt with
confirmationError rather than raising ConfirmationTimeout.

## Exceptions

All library exceptions inherit from FragmentError.

Configuration:
ClientError, ConfigurationError, ConfigError, CookieError.

Fragment:
FragmentAPIError, FragmentPageError, UserNotFoundError, ChannelNotFoundError,
AlreadySubscribedError, AnonymousNumberError, PaidMessageLimitError,
VerificationError, ParseError.

Transactions:
TransactionError, BroadcastUncertainError, ConfirmationTimeout, SeqnoError.

Operations:
OperationError, WalletError, UnexpectedError, RetryExhaustedError,
SessionStorageError.

Dependency and transport exceptions can also reach the application boundary.

## Limits

| Input | Limit |
|:--|:--|
| Stars | 50–10000000 |
| Premium months | 3, 6, 12 |
| Ads whole TON | 1–1000000000 |
| Premium winners | 1–24000 |
| Stars winners | package / 100, capped at 10000 |
| Bid or offer | 1–1000000000000 whole TON |
| Gateway credits | 1–1000000000000 |
| Numeric gift cursor | JavaScript safe integer range |

Boolean and string quantities are rejected.
JavaScript cannot distinguish 3 from 3.0.

## Defaults

HTTP timeout: 30000 ms.
OAuth deadline: 180000 ms.
Hash lifetime: 120000 ms.
Fulfillment polling: 2000 ms.
Fulfillment window: 60000 ms.
Native reserve: 50000000 nanotons.

## Transport

Only exact HTTPS Fragment URLs receive Fragment credentials.
Redirects are not followed automatically.
An explicit Bad request response permits one hash refresh.
Arbitrary POST network errors are not replayed.

## Concurrency

Locks are per client instance.

Ordinary wallets retain a submitted sequence guard. Another automatic submission
is blocked until the provider observes sequence advancement.

Sequence advancement permits sequencing; it does not prove invoice fulfillment.

Coordinate multiple clients and processes externally.

## Reporting issues

Include SDK, Node, and dependency versions, sanitized method arguments,
response structures, and expected results.

Never include seeds, cookies, login codes, OAuth tokens, or signed BOCs.
Do not repeat a payment merely to create another diagnostic log.