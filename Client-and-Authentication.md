# Client and Authentication

**3.0.0 / Integration**

## Constructor

| Option | Default | Meaning |
|:--|:--|:--|
| `cookies` | absent | Object, JSON, or Cookie header |
| `seed` | absent | Payer mnemonic |
| `apiKey` | absent | Blockchain provider key |
| `apiProvider` | `tonapi` | `tonapi` or `toncenter` |
| `walletVersion` | `V5R1` | Contract version |
| `timeout` | `30000` | HTTP timeout in milliseconds |
| `proxy` | absent | Fragment/auth HTTP or SOCKS proxy |
| `sessionStorage` | absent | User-cookie persistence |
| `sessionId` | absent | Storage identifier |
| `autoRefreshCookies` | `false` | One recognized-expiration proof refresh |
| `sharedAuthSeed` | built in | Restricted proof wallet |
| `senderAccount` | absent | External signer's TON Connect account |
| `gasReserveNanoton` | `50000000n` | Native preflight reserve |
| `confirmationTimeout` | `60000` | Fulfillment polling milliseconds |
| `walletAuth` | inferred | Restricted capability mode |
| `walletAdapter` | absent | Explicit contract signing integration |

The Fragment proxy is not forwarded to blockchain provider requests.

## Cookies

Cookie mode requires `stel_ssid`, `stel_dt`, and `stel_token`.

Automatic cookie-mode payments additionally require `stel_ton_token`.

Restricted sessions are not persisted by the client.

## Sender accounts

Supply `address`, `chain`, `publicKey`, and `walletStateInit`.

Only mainnet chain `-239` is accepted. StateInit must derive the supplied address.

An explicit sender takes precedence over local derivation. Automatic signing
rejects an invoice whose sender differs from the payer.

## Authentication

`FragmentClient.authenticate(options)` performs wallet proof and, if necessary,
interactive Telegram OAuth.

Options include `seed`, `walletVersion`, `walletAdapter`, `phone`, `printQr`,
`onStatus`, `timeout`, `authTimeout`, and `proxy`.

The OAuth deadline defaults to 180000 milliseconds.

Status callbacks may be asynchronous. Events are `qr_link`, `phone_sent`,
`consumed`, and `confirmed`.

`refreshCookies()` performs wallet proof only. It does not repair an expired
Telegram login by silently launching an interactive flow.

## Lifecycle

Use `try/finally` and `await client.close()`.

`aclose()` is an alias. Cleanup is idempotent and executes even if cookie
persistence fails.

Do not close a client while application operations are still running.

Closing the client does not close an independently supplied Redis backend.

## Storage

`FileSessionStorage(directory, extension)` uses hashed filenames and atomic
replacement. Existing v2 sanitized filenames require explicit migration.

`RedisSessionStorage(url, prefix, ttl)` loads ioredis lazily. TTL is in seconds.

Both implement `save`, `load`, `delete`, `exists`, and `loadMetadata`.
Omitted metadata is preserved.

`FragmentClient.fromStorage` loads a full account session. A missing session
with a seed starts explicit authentication. Perform a direct storage lookup
first when interactive authentication must never start unexpectedly.

## Wallet adapters

`WalletAdapter.deriveAccount(seed)` returns a complete sender account.

`WalletAdapter.signExternal({ seed, prepared, provider })` returns a signed,
complete external-message BOC and must not broadcast it.

Highload adapters must manage their contract-specific query identifiers,
expiration, replay protection, and message packing. The SDK performs the
single provider submission after signing.

Adapters are trusted signing code and require independent review.