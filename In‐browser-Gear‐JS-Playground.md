The in-browser playground is based on the Polkadot.js Apps implementation with the following imports added, making it possible to invoke signing requests from the execution context:

```
import { web3Enable, isWeb3Injected, web3Accounts, web3FromAddress, web3FromSource } from "@polkadot/extension-dapp";
```

Docs for the imports can be found at https://polkadot.js.org/docs/extension/

Visit https://gear.sh/#/ts to give it a try:

## Get a list of connected wallets

```
let wallets = await web3Enable("Gear Shell")

console.log(JSON.stringify(wallets, null, "  "))
```

Example output:

```
[
  {
    "name": "polywallet",
    "version": "1.7.9",
    "accounts": {},
    "metadata": {},
    "provider": {},
    "signer": {},
    "network": {},
    "uid": {}
  },
  {
    "name": "polkadot-js",
    "version": "0.44.1",
    "accounts": {},
    "metadata": {},
    "provider": {},
    "signer": {}
  }
]
```

## Get a list of connected wallets

```
let accounts = await web3Accounts()

console.log(JSON.stringify(accounts, null, "  "))
```

Example output:

```
[
  {
    "address": "5C4hrfjw9DjXZTzV3MwzrrAr9P1MJhSrvWGWqi1eSuyUpnhM",
    "meta": {
      "name": "zero",
      "source": "polywallet"
    }
  },
  {
    "address": "5DfhGyQdFobKM8NsWvEeAKk5EQQgYe9AydgJ7rMB6E1EqRzV",
    "meta": {
      "genesisHash": null,
      "name": "DEV_PHRASE",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
    "meta": {
      "genesisHash": null,
      "name": "//Alice",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty",
    "meta": {
      "genesisHash": null,
      "name": "//Bob",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5FLSigC9HGRKVhB9FiEo4Y3koPsNmBmLJbpXg2mp1hXcS59Y",
    "meta": {
      "genesisHash": null,
      "name": "//Charlie",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5DAAnrj7VHTznn2AWBemMuyBwZWs6FNFjdyVXUeYum3PTXFy",
    "meta": {
      "genesisHash": null,
      "name": "//Dave",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "0x4E1AD1E649CC3d4Ad831cd1BF717De88EbE355ED",
    "meta": {
      "genesisHash": "0xfe58ea77779b7abda7da4ec526d14db9b1e9cd40a217c34892af80a9b332b76d",
      "name": "safe-to-discard",
      "source": "polkadot-js"
    },
    "type": "ethereum"
  }
]
```

## Sign transaction (web3FromAddress)

```
let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';

let alice = await web3FromAddress(ALICE)

api.setSigner(alice.signer)

await api.tx.system.remark("Hello").signAndSend(ALICE)
```

## Sign transaction (web3FromSource)

```
let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';

let polkadotJS = await web3FromSource("polkadot-js")

api.setSigner(polkadotJS.signer)

await api.tx.system.remark("Hello").signAndSend(ALICE)
```