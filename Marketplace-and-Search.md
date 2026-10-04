# Marketplace and Search

**3.0.0 / Discovery**

## Recipient lookup

- `getStarsRecipient(username)`
- `getPremiumRecipient(username, months=3)`
- `getAdsTopupRecipient(username)`
- `getGiveawayStarsRecipient(channel, winners=1, amount=500)`
- `getGiveawayPremiumRecipient(channel, winners=1, months=3)`

Inputs accept usernames, leading @, and public t.me links.

A missing recipient returns null. Verification, subscription, and other API
failures are not silently converted into missing recipients.

## Search

`searchUsernames(query="", sort?, filter?, offsetId?)`

`searchNumbers(query="", sort?, filter?, offsetId?)`

`searchGifts(query="", collection?, sort?, filter?, view?, attr?, offset?)`

Sort values: `price`, `price_desc`, `price_asc`, `listed`, `ending`.

Filters: empty string, `auction`, `sale`, `sold`.

Server availability can be narrower than local validation.

## Pagination

Usernames and numbers return `nextOffsetId`.
Gifts return `nextOffset`.

Stop on null, guard against repeated cursors, and bound page counts.

Gift numeric cursors must fit JavaScript's safe integer range.

## Gift filters

`getGiftFilters(collection?)` returns collections and trait categories.

Supported categories: Model, Backdrop, Symbol.

Wrapped field names such as `attr[Model]` are accepted.
Values are JSON-encoded arrays, not comma-separated strings.

Use exact values returned by the filter endpoint.

## Details and prices

- `getUsernameInfo`
- `getNumberInfo`
- `getGiftInfo`
- `getStarsPrice`
- `getStarsPrices`
- `getPremiumPrices`

Native prices remain decimal strings.

## Public history

- `getOrdersHistory(itemType, slug, offsetId)`
- `getOwnersHistory(itemType, slug, offsetId)`
- `getOffersHistory(itemType, slug, offsetId)`

These return raw API dictionaries.

Asset types: username=1, number=3, gift=5.

## Parsing boundaries

HTML can change independently of SDK releases.

Parsers preserve partial table rows, decimal precision, desktop statuses,
ownership transfer labels, and merged responsive filters.

An empty parsed result is not proof that the account or marketplace is empty.