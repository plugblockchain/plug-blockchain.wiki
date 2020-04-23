This guide shows you how to run a node in `development` mode. This mode is ideal for testing and getting started with Pl^g, because it comes preconfigured with a bunch of test accounts with funds.


#### 1. Clone Pl^g
```
git@github.com:plugblockchain/plug-blockchain.git
```

#### 2. Build Pl^g
```
cd plug-blockchain/bin/node-template/
cargo build
```

#### 3. Run it
```
../../target/debug/plug --chain=dev --base-path=/tmp/plug-test
```
This will run the built Pl^g node, and store its database in the `/tmp/plug-test` folder - you will want to choose a different folder if you want to keep the chain data for later.

#### 4. Configure it!
