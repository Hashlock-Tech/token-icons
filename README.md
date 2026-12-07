# token-icons

Token logos for [hashlock.markets](https://hashlock.markets). Our server looks a token's logo up here first, by chain
and contract address, and asks DexScreener only when this repo has no file for it. The server downloads the image
once and serves it from its own origin, so a viewer's browser never fetches from GitHub.

## Path and file rules

```
tokens/<chain>/<contract>.png
```

- `<chain>` is the Hashlock chain key: `ethereum`, `base`, `robinhood`, `solana` or `tron`.
- `<contract>` is the token's address as the server compares it: EVM addresses in lower-case hex (`0xabc…`),
  Solana and TRON addresses in base58 exactly as they are.
- PNG only. Square, at least 128×128 pixels, at most 1 MB. No SVG.

A file here is looked up only by chain and contract, never by symbol, so a logo cannot make a look-alike token pass
for the real one.

## Adding or changing a logo

Open a pull request that adds or replaces `tokens/<chain>/<contract>.png`. We merge only an image the project itself
publishes: on its website, in its brand kit, or on its DexScreener or Trust Wallet profile. Name that source (the
exact URL) in the pull request. A change is picked up within a week of the merge; a token that has never had a logo
is checked daily.

## Licence

Each logo belongs to its project and is published here only so hashlock.markets can show it next to that token.
This repo grants no rights to any logo.
