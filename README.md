<img src="assets/netrona-mark.png" alt="Netrona" width="64" align="left">

### Netrona

Robinhood Chain protocols, wired together. Pick a swap here and a vault deposit there; Netrona joins them into one
plan, rehearses it on the newest block, then hands it to your wallet.

[netrona.me](https://netrona.me) · [Composer](https://netrona.me/composer) · [Protocol map](https://netrona.me/graph) · [Docs](https://netrona.me/docs) · [Developers](https://netrona.me/developers)

<br clear="left">

#### One plan, end to end

```mermaid
flowchart LR
    A([ETH in your wallet]) -->|Swap · Uniswap V3| B([USDG])
    B -->|Deposit · Morpho Vaults V2| C([Vault shares])
    C --> D{{Dry run on the newest block}}
    D --> E[[Your wallet signs]]
```

Every plan goes through the same four moves. **Find**: factories on chain tell Netrona which contracts exist and what
each one accepts. **Connect**: each market becomes a wire from the token it takes to the token it gives back.
**Rehearse**: a fresh quote and a dry run list every token in and out before the wallet opens. **Sign**: one
transaction through the Netrona router, or step by step to each protocol.

#### What stays yours

- **Custody.** Funds move from your wallet to the protocol. When a transaction ends, the router holds nothing.
- **Exact spend.** An approval covers only what the step uses. Netrona never asks for an unlimited allowance.
- **Open entry.** Any protocol with public contracts can be wired in, with no listing deal.
- **Facts, not ratings.** Protocol pages show what their contracts report. Nothing is scored or ranked.

#### Wired on Robinhood Chain (4663)

Router fee: 10 basis points of the amount in, shown in the plan before you sign. Protocols keep their own pool and
vault fees.

- NetronaRouter · [`0xA3b33Ce03A2A1c06FCf3D008C6f2893Beeb35A03`](https://robinhoodchain.blockscout.com/address/0xA3b33Ce03A2A1c06FCf3D008C6f2893Beeb35A03)
- Uniswap V3 adapter · [`0x902b1702b9DfB22D4F12c7248Dde1C3039F3F955`](https://robinhoodchain.blockscout.com/address/0x902b1702b9DfB22D4F12c7248Dde1C3039F3F955)
- Uniswap V4 adapter · [`0xa889c07832E52F64Afa6C9f5d45dA14cFC0D9A42`](https://robinhoodchain.blockscout.com/address/0xa889c07832E52F64Afa6C9f5d45dA14cFC0D9A42)
- ERC-4626 vault adapter · [`0xe23B3EaD8d652be0954C7A32a1caAcEC1cb6c23e`](https://robinhoodchain.blockscout.com/address/0xe23B3EaD8d652be0954C7A32a1caAcEC1cb6c23e)
- Morpho Blue adapter · [`0xfd6ea91019c7c8e36694d018FBD78cD00af9b371`](https://robinhoodchain.blockscout.com/address/0xfd6ea91019c7c8e36694d018FBD78cD00af9b371)
- NetronaRegistry · [`0x2FE0bEE0A2e32350a04FecB61Ba5FedAd625d633`](https://robinhoodchain.blockscout.com/address/0x2FE0bEE0A2e32350a04FecB61Ba5FedAd625d633)
- NetronaAutomation · [`0x16b3CeD62C79CFb1AB8C231e8A246f15028944AE`](https://robinhoodchain.blockscout.com/address/0x16b3CeD62C79CFb1AB8C231e8A246f15028944AE)

All seven have their source verified on [Sourcify](https://sourcify.dev) as an exact match.

#### Read it from the chain

```sh
RPC=https://rpc.mainnet.chain.robinhood.com
ROUTER=0xA3b33Ce03A2A1c06FCf3D008C6f2893Beeb35A03
cast call $ROUTER "feeBps()(uint16)" --rpc-url $RPC                                                   # 10
cast call $ROUTER "isAdapter(address)(bool)" 0x902b1702b9DfB22D4F12c7248Dde1C3039F3F955 --rpc-url $RPC  # true
```

Source: [NetronaDev/netrona](https://github.com/NetronaDev/netrona) holds the contracts, the SDK, the indexer, the MCP
server and the site.
