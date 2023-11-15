The in-browser playground is based on the Polkadot.js Apps implementation with the following imports added, making it possible to invoke signing requests from the execution context:

```
import { web3Enable, isWeb3Injected, web3Accounts, web3FromAddress } from "@polkadot/extension-dapp";
```

Usage docs for the imports can be found at https://polkadot.js.org/docs/extension/

Visit https://gear.sh/#/ts to give it a try:

## Get a list of connected wallets

```
const wallets = await web3Enable("Gear Shell")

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
    "address": "5GWbaUA3kik9UAzdkymxamcwrwRSwqs7FPzYkZpYTinngVgg",
    "meta": {
      "genesisHash": null,
      "name": "Demo",
      "source": "polkadot-js"
    },
    "type": "sr25519"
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
    "address": "5CtLwzLdsTZnyA3TN7FUV58FV4NZ1tUuTDM9yjwRuvt6ac1i",
    "meta": {
      "genesisHash": "",
      "name": "SUDO",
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
    "address": "5C4hrfjw9DjXZTzV3MwzrrAr9P1MJhSrvWGWqi1eSuyUpnhM",
    "meta": {
      "name": "Zero",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5D4tCSC54aCigaK2EJBtzpDuinJigfQzkoQWF9vtn3TJ6vC1",
    "meta": {
      "genesisHash": null,
      "name": "0//0",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5G773xmmgCB4MJ7HetkMN3PRmJDRjrVdzxwjyBTiP72Je3Xb",
    "meta": {
      "genesisHash": null,
      "name": "npos miner",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CfnXPstxwnCy4nQLrten8GV5H5MN4YwU8sk5XAedszN4mj6",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 1",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5EkaVGyiHgsnXYXDJP1xYEXW5sq6G9KSExB3DrDcQfpQPSNV",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 2",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5D2TnGv9EvZqP7z7HZd7BWYX2A3FTr1bPvEczXT1Zm4avzfj",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 3",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CXnruiAygTuG9ezYSbtN6sEe6MQgmf72bvyCfS8FfrWrrRA",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 4",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5GE6FYyF77591m3UMR5oej8SWaudbGcUPJEubNkBFjtqZSaC",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 5",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CfbpjnXEDnKhbwAFdFeTgf2cHkS9uCSRHDDoChjcTmkA9rK",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 6",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5EXc2wNghq7xJHVQgVWk7sgeFiZb3JVLctRLkLpdKLyA6Br6",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 7",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5HVZgLDGLLpe98fZGHXNBeERaDV4N8soffHLBPWVhGtGrPDe",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 8",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5H6G6g286X7Cxyq2UrEQfKFoP32GUCetWmxsMPpwqhjrg3j3",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 9",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5HKYEGrqRFD21cZLbmeunm8t7SaJCvycmFofcMzPEPGxXP6J",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 10",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5HnJFaqcdp1HkLRaFkWkm6tRrCZ7TYPjR2KqjH6H6QBVqVRu",
    "meta": {
      "genesisHash": null,
      "name": "npos miner reward",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CrYBc9GQ5B7VczsLQf3qDNUzwbNTxFTB5tQHfp5EZu2eWUo",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 11",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5EU81SSp44U88S6W9aAJp5SMSnqR7NQANVRp5DbCkmNZGka1",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 12",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CRmyaV5oYs3W42u2anUAZebH4GZhSSrZVdmJu2TkTQERe33",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 13",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5HapcHZTjDKJUmn1yG4sBzYd9y7LoJ1WsqQ6rEFznYm6XfTk",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 14",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5EFab6S2EoQDCdnventfkbcBr7Pz2YwEdhN3unU7ZGa55eyJ",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 15",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CRzMswkRZTPfw5Xk8z4CangaMEhSvagqcSAeiUjfFnboyEh",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 16",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5CywbMz6oYh49KVuuzeLACbZ5LrTFarDiNeyourW6xE7LnCU",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 17",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5F542NxpDsATG5gxLKGywqsAPzjSbzCzqTiuBeucAQZSe2Mx",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 18",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5G9UiEH4crwiPzHriDKsE6kqsDPR4v1qzZqq2UycwpGG9cfH",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 19",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5DLWRHKXZm25isas8mrBMWyCoXciHeE8Cr6AULZaLrN14r1T",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 20",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5EAXv6iXPmiRRgszthCjooTNQeqNmVDeP7vEBCJyiSS6cYri",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 21",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5Dr86tCGtycT3sQmFsTVoYc7XcR3Sb9CtQzLRqoTzv5xDmmc",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 22",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5HpjAkoxyeJVu8JC27mHVdmyd4fTqqhRu3ooh9jU57LLYZrW",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 23",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5FvJe6NHZHqSNaoazQFvq6yREG2JLaMV4hUUQuE5Cv5eTRhp",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 24",
      "source": "polkadot-js"
    },
    "type": "sr25519"
  },
  {
    "address": "5DcXjSmY4pT4nvyqct9jM1KZH6vf14aZGFm6VhUcTQ5L3CV1",
    "meta": {
      "genesisHash": null,
      "name": "npos miner 25",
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