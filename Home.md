Welcome to the [Gear Shell](https://gear.sh) wiki!

Gear Shell is based on Polkadot.js Apps and Subshell

## Goals

The goals of this project is to make it easy for developers to experiment with the Gear-JS API.

## Implementation

Gear Shell provides two ways to execute code snippets:

- In‐browser Gear‐JS Playground
  - link: https://gear.sh/#/playground
- Remote Deno REPL
  - link: https://gear.sh/#/console

## Build from source

The components of Gear Shell are currently scattered around different places:

- https://github.com/subdirectory/subshell Deno worker
- https://github.com/btwiuse/apps Frontend
- https://github.com/btwiuse/gear-js Deno port of the @gear-js/api package
- https://github.com/btwiuse/k0s Deno worker registry

In the future they will be moved into the https://github.com/gearshell organization