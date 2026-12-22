<a href="https://netrona.me"><img src="assets/netrona-banner.png" alt="Netrona. Wire Robinhood Chain into one plan." width="100%"></a>

Netrona finds the protocols on Robinhood Chain from their own contracts and wires them together. Pick a swap here and a
vault deposit there; Netrona joins them into one plan, rehearses it on the newest block, then hands it to your wallet.

**[Open netrona.me](https://netrona.me)** · [Composer](https://netrona.me/composer) · [Protocol map](https://netrona.me/graph) · [Docs](https://netrona.me/docs) · [Developers](https://netrona.me/developers) · [X](https://x.com/netroname)

#### Four moves behind every plan

1. **Find.** Factories on chain tell Netrona which contracts exist and what each one accepts. No list is kept by hand.
2. **Connect.** Each market becomes a wire from the token it takes to the token it gives back.
3. **Rehearse.** A fresh quote and a dry run on the newest block list every token in and out before the wallet opens.
4. **Sign.** One transaction through the Netrona router, or step by step to each protocol.

#### What stays yours

- **Custody.** Funds move from your wallet to the protocol. When a transaction ends, the router holds nothing.
- **Exact spend.** An approval covers only what the step uses. Netrona never asks for an unlimited allowance.
- **Open entry.** Any protocol with public contracts can be wired in, with no listing deal.
- **Facts, not ratings.** Protocol pages show what their contracts report. Nothing is scored or ranked.

#### Wired today

Uniswap V3 · Uniswap V4 (hook-free pools) · ERC-4626 vaults, including Morpho Vaults V2 · Morpho Blue lending.
Router fee: 10 basis points of the amount in, shown in the plan before you sign.

#### Repositories

- [**netrona**](https://github.com/NetronaDev/netrona) · the full product: contracts, SDK, indexer, MCP server and the site.
- [**contracts**](https://github.com/NetronaDev/contracts) · the Solidity sources exactly as deployed on Robinhood Chain (4663), with every address.
- [**verify**](https://github.com/NetronaDev/verify) · read-only checks of the live deployment that anyone can run.

#### Check it yourself

```sh
git clone https://github.com/NetronaDev/verify && cd verify
npm install && npm run verify
```

```text
ok    router source is an exact match on Sourcify
ok    router fee is 10 bps
ok    uniswapV3Adapter is allowlisted on the router
ok    ntrLock holds at least the NTR it owes
ok    router holds no USDG
...
57 passed, 0 failed
```
