The in-browser playground is based on the Polkadot.js Apps implementation with the following imports added by default, making it possible to invoke signing requests from the execution context:

```
import {
  web3Enable,
  isWeb3Injected,
  web3Accounts,
  web3AccountsSubscribe,
  web3FromAddress,
  web3FromSource
} from "@polkadot/extension-dapp";
```

Docs for the imports can be found at https://polkadot.js.org/docs/extension/

Although these functions are not part of the @gear-js/api package, they are essential if your frontend app needs to sign transactions using an external wallet. Therefore, their usage will be covered here too, so that you'll learn how to integrate your app with a wallet regardless of the frontend framework you're using.

The code snippets in the playground can be easily ported to run in a standalone web app by utilizing bundled polkadot.js packages: https://github.com/polkadot-js/build-bundle

Now let's go to https://gear.sh/#/ts and give them a try:

(the /ts path is used to distinguish from the original /js app from which this playground is forked. TypeScript execution support has yet to be implemented)

## List wallets

`web3Enable` initiates connection to all supported wallets and returns all connected wallets.

`isWeb3Injected` becomes true when at least one wallet is connected.

Currently these wallets are automatically supported because they are compatible with `@polkadot/dapp-extension`:

- Polkadot.js Extension
- SubWallet
- Talisman
- Polymesh Wallet
- Nova Wallet
- Parity Signer
- ...

Support for the following is planned in the future:
- Metamask Snaps for polkadot (experimental)
- WalletConnect

In a real project, it is necessary to call it once before you call any of these functions:

- `web3Accounts`
- `web3AccountsSubscribe`
- `web3FromAddress`
- `web3FromSource`

However, in the in-browser playground that is optional unless you want to know how many wallets are connected and get some information, for example, the wallet identifier via the `name` field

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

## List accounts

`web3Accounts` returns all accounts from connected wallets.

Each account has the `address` field along with some metadata attached under `meta`.

`meta.source` is identifier of the wallet which contains the account.

`meta.genesisHash` exists when the address is exclusively enabled on a specific network.

`type` indicates the cryptographic signature scheme of the account. Possible values include:

- sr25519 (default)
- ed25519
- ethereum
- ecdsa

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
    "address": "5DcXjSmY4pT4nvyqct9jM1KZH6vf14aZGFm6VhUcTQ5L3CV1",
    "meta": {
      "genesisHash": "0x186defe95770157dffc41ae90fa409410e172a40d52eb22459e889f7b7a838b4",
      "name": "VaraOnly",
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

## Subscribe to account changes

`web3AccountsSubscribe` takes a callback function that executes each time you add a new account or change your account name from your wallet.

```
let unsub = await web3AccountsSubscribe((accounts)=>{
  console.log(JSON.stringify(accounts, null, "  "))
})

// call unsub to stop subscription
// unsub()
```

The output is similar to the `web3Accounts` example above. If you add a new account in your wallet the new output will be printed until `unsub()` is called.

## Get signer from wallet identifier

`web3FromSource` takes a wallet identifier (aka "source"), and returns an [`InjectedExtension`](https://github.com/polkadot-js/extension/blob/master/packages/extension-inject/src/types.ts) object from it

The `signer` field is an implementation of the [Signer](https://github.com/polkadot-js/api/blob/977eb3f9ecb8a2fb57b46b7da7f797b56a9e8bf2/packages/types/src/types/extrinsic.ts#L135-L150) interface

```
let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';

let { signer } = await web3FromSource("polkadot-js")
```


## Get signer from address

`web3FromAddress` takes an address, and returns an [`InjectedExtension`](https://github.com/polkadot-js/extension/blob/master/packages/extension-inject/src/types.ts) object from it

The `signer` field is an implementation of the [Signer](https://github.com/polkadot-js/api/blob/977eb3f9ecb8a2fb57b46b7da7f797b56a9e8bf2/packages/types/src/types/extrinsic.ts#L135-L150) interface

```
let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';

let { signer } = await web3FromAddress(ALICE);
```

## Sign transaction

Having obtained a signer object, you can pass it to `api.setSigner` to make it the default signer.

Construct a transaction then pass the signing address to the signAndSend method, you should see a pop-up signing requests from your wallet

```
let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';
let { signer } = await web3FromAddress(ALICE);

api.setSigner(signer);

let tx = api.tx.system.remark("Hello");

await tx.signAndSend(ALICE);
```

## Fetch API

The playground also allows you to [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) remote resources. 

```
let resp = await fetch("https://varajson.deno.dev/api.query.system.number.json")

let varaBlockHeight = await resp.json()

console.log(varaBlockHeight)
```

You'll likely encounter cross origin errors if the remote url doesn't allow requests from arbitrary origin, but https://github.com/justjavac/deno_deploy_cors_proxy is your friend.

I deployed the cors proxy to https://no-cors.deno.dev/ and it will be used in this page onward. You are encouraged to deploy your own if it gets suspended.

Here is an example of fetching the content of a remote web page while bypassing the cors restriction by appending `https://no-cors.deno.dev/` to the resource url

```
let resp = await fetch("https://no-cors.deno.dev/https://example.com")

let exampleHtml = await resp.text()

console.log(exampleHtml)
```

And here is a more practical example where the same technique is applied to fetch a smart contract wasm binary and accompanying metadata from github releases.

```
let metaResp = await fetch("https://no-cors.deno.dev/https://github.com/btwiuse/gurls/releases/download/v0.0.1/gurls.meta.txt")

let metaText = await metaResp.text()

console.log(`0x${metaText}`)
```

```
let wasmResp = await fetch("https://no-cors.deno.dev/https://github.com/btwiuse/gurls/releases/download/v0.0.1/gurls.opt.wasm")

let wasmBuff = await wasmResp.arrayBuffer()

console.log(util.u8aToHex(new Uint8Array(wasmBuff)))
```

## Decode metadata

```
let metaResp = await fetch("https://no-cors.deno.dev/https://github.com/btwiuse/gurls/releases/download/v0.0.1/gurls.meta.txt")

let metaText = await metaResp.text()

let meta = ProgramMetadata.from(`0x${metaText}`)

console.log(JSON.stringify(meta, null, "  "))
```

## Deploy program

```
let metaResp = await fetch("https://no-cors.deno.dev/https://github.com/btwiuse/gurls/releases/download/v0.0.1/gurls.meta.txt")
let metaText = await metaResp.text()
let meta = ProgramMetadata.from(`0x${metaText}`)

let wasmResp = await fetch("https://no-cors.deno.dev/https://github.com/btwiuse/gurls/releases/download/v0.0.1/gurls.opt.wasm")
let wasmBuff = await wasmResp.arrayBuffer()

let program = {
  code: new Uint8Array(wasmBuff),
  gasLimit: 1000000000,
  value: 0,
  initPayload: "0x",
};

let { programId, codeId, salt, extrinsic } = await api.program.upload(program, meta);
let codeExists = await api.code.exists(codeId)

console.log("codeExists", codeExists)
console.log("codeId:", codeId)
console.log("salt:", salt)
console.log("programId:", programId)


let ALICE = '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY';
let { signer } = await web3FromAddress(ALICE);
api.setSigner(signer);

await extrinsic.signAndSend(ALICE)
```