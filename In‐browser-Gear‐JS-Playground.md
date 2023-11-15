The in-browser playground is based on the Polkadot.js Apps implementation with the following imports added, making it possible to invoke signing requests from the execution context:

```
import { web3Enable, isWeb3Injected, web3Accounts, web3FromAddress } from "@polkadot/extension-dapp";
```