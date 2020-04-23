[Back](https://github.com/plugblockchain/plug-blockchain/wiki/Installing)

This guide shows you how to run a node in `development` mode. This mode is ideal for testing and getting started with Pl^g, because it comes preconfigured with a bunch of test accounts with funds.


#### 1. Clone it
```
git clone https://github.com/plugblockchain/plug-blockchain.git
```

#### 2. Build it
```
cd plug-blockchain/bin/node-template/
cargo build
```

#### 3. Run it

This will run the built Pl^g node, and store its database in the `/tmp/plug-test` folder - you will want to choose a different folder if you want to keep the chain data for later.
```
../../target/debug/plug --chain=dev --base-path=/tmp/plug-test --validator
```

You should see something similar to:
```
20XX-XX-XX 11:19:10 Plug Node
20XX-XX-XX 11:19:10   version 2.0.0-alpha.5-54c2032ff-x86_64-macos
20XX-XX-XX 11:19:10   by Plug Developers <admin@plug.team>, 2017-2020
20XX-XX-XX 11:19:10 📋 Chain specification: Development
20XX-XX-XX 11:19:10 🏷 Node name: milky-desk-3083
20XX-XX-XX 11:19:10 👤 Roles: AUTHORITY
20XX-XX-XX 11:19:13 🔨 Initializing Genesis block/state (state: 0x9707…3cc6, header-hash: 0x3f12…365b)
20XX-XX-XX 11:19:13 Loading GRANDPA authority set from genesis on what appears to be first startup.
```

#### 4. Configure it!
[Back](https://github.com/plugblockchain/plug-blockchain/wiki/Installing)
