[Back](https://github.com/plugblockchain/plug-blockchain/wiki/Installing)

This guide shows you how to run a node in `development` mode. This mode is ideal for testing and getting started with Pl^g, because it comes preconfigured with a bunch of test accounts with funds.


#### 1. Clone it
```
git clone https://github.com/plugblockchain/plug-blockchain.git
```

#### 2. Build it
```
cd plug-blockchain/bin/node-template/
cargo build -p node-template
```

#### 3. Run it

This will run the built Pl^g node, and store its database in the `/tmp/plug-test` folder - you will want to choose a different folder if you want to keep the chain data for later.
```
../../target/debug/node-template --chain=dev --base-path=/tmp/plug-test --validator
```

You should see something similar to:
```
20xx-xx-xx 12:17:34 Substrate Node
20xx-xx-xx 12:17:34   version 2.0.0-alpha.5-ffffffff-x86_64-macos
20xx-xx-xx 12:17:34   by Anonymous, 2017-2020
20xx-xx-xx 12:17:34 📋 Chain specification: Development
20xx-xx-xx 12:17:34 🏷 Node name: pricey-roof-2938
20xx-xx-xx 12:17:34 👤 Roles: AUTHORITY
20xx-xx-xx 12:17:35 🔨 Initializing Genesis block/state (state: 0x2c98…8264, header-hash: 0x334b…c99f)
20xx-xx-xx 12:17:35 Loading GRANDPA authority set from genesis on what appears to be first startup.
20xx-xx-xx 12:17:35 Loaded block-time = 6000 milliseconds from genesis on first-launch
20xx-xx-xx 12:17:35 📦 Highest known block at #0
```

#### 4. Configure it!
[Back](https://github.com/plugblockchain/plug-blockchain/wiki/Installing)
