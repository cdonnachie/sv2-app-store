# Stratum V2 Solo — Umbrel community app store

An [Umbrel](https://umbrel.com) community app store containing one app: a
**Stratum V2 solo mining pool** for miners such as the Bitaxe, running entirely on
your own node.

Each miner is paid directly in the coinbase of any block it finds — the payout address
is part of the miner's username — so nothing is ever held on your behalf and there is
nothing to withdraw.

## Install

In umbrelOS: **Settings → App Store → Add community store**, then paste:

```
https://github.com/cdonnachie/sv2-app-store
```

The app then appears in the app store as **Stratum V2 Solo Pool**.

## Before you mine

The app ships with a placeholder payout address and **refuses to start until you
change it**. After installing, open the app's settings in umbrelOS and set
`POOL_PAYOUT_ADDRESS` to your own Bitcoin address, then restart the app.

(On an older umbrelOS without a settings field for it, edit
`~/umbrel/app-data/sv2-pool/docker-compose.yml` instead and restart.)

That address is only the fallback, used when a miner's username does not carry a valid
address of its own. Check it carefully: a block found while it is wrong pays whoever
controls that address, and there is no way to undo it.

## What it installs

Four containers: a pruned Bitcoin Core (about 20 GB), a one-shot key generator for the
SV2 authority key pair, the pool itself, and a dashboard. It bundles its own Bitcoin
Core because Umbrel's Bitcoin Node app does not enable the mining IPC interface that a
Stratum V2 template provider needs.

Port 3333 is published for miners to connect to. Port 8333 is deliberately not
published, so this app can coexist with Umbrel's Bitcoin Node app.

## Source

This store is generated from
[`packaging/umbrel`](https://github.com/cdonnachie/bitcoin-sv2-pool/tree/main/packaging/umbrel)
in the main repository, which is where issues and changes belong:

<https://github.com/cdonnachie/bitcoin-sv2-pool>
