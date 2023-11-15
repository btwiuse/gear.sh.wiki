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