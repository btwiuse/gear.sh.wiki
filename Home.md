Welcome to the [Gear Shell](https://gear.sh) wiki!

Gear Shell is a code snippet playground based on Polkadot.js Apps and Subshell

## Design Goals

The goal of this project is to make it easy for developers to

- experiment with the Gear-JS API
- write scripts to interact with different wallets

It is intended to be used in a browser, so there is no need of installation.

## Features comparison

Gear Shell provides two ways to execute code snippets, each having their pros and cons:

- In‐browser Gear‐JS Playground
  - link: https://gear.sh/#/playground
  - pros:
    - lightweight, no backend needed
  - cons:
    - unable to import packages
    - no file system access
    - limited network access due to cross origin policy

- Remote Deno REPL
  - link: https://gear.sh/#/console
  - pros:
    - interactive REPL with tab completion
    - import arbitrary package from an URL
  - cons:
    - resource heavy, relies on a backend worker
    - user experience easily affected by network latency


## Components Overview

The components of Gear Shell are currently scattered around different places:

- https://github.com/subdirectory/subshell Deno worker & signing bridge client (TypeScript)
- https://github.com/subdirectory/deno Deno binary with some enhancements to REPL experience (Rust)
- https://github.com/btwiuse/apps Frontend (TypeScript)
- https://github.com/btwiuse/gear.sh Code snippets for the in-browser playground & this wiki (TypeScript)
- https://github.com/btwiuse/gear-js Deno port of the @gear-js/api package (TypeScript)
- https://github.com/btwiuse/k0s Deno worker registry & remote signing bridge (Golang)

In the future they will be moved into the https://github.com/gearshell organization