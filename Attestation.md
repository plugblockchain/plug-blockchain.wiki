The Attestation protocol provides an on-chain claim registry that aims to make sharing attested identity claims simple and cost efficient.

### Key Features

* Verify identity without exposing the user’s personal identifiable information
* Attested claims are easily queried and shared between parties
* High speed onboarding allows you to perform a KYC (know your customer) more efficiently

## Bringing the Attestation Runtime Module into your Blockchain

After following the [new project getting started guide](https://github.com/plugblockchain/plug-blockchain/wiki/Build-a-new-project-with-Plug), we will need to add the Attestation runtime module to your blockchain node.

### Add attestation to the cargo.toml

Open `bin/node-template/runtime/Cargo.toml`. 

Under dependencies, add the attestation module:
```toml
[dependencies]
# ...
prml-attestation = { path = "../../../prml/attestation", default-features = false }
```
Under features, add the attestation to the std list:
```toml
[features]
# ...
std = [
# ...
  "prml-attestation/std",
]
```

Save and close the `Cargo.toml` file.

### Adding Attestation to the runtime library

Open `bin/node-template/runtime/src/lib.rs`. 

We need to implement the Attestation Trait for the Runtime. A good place to add this is straight after implementing the `DoughnutRuntime`. This will set up any specific Types that the attestation depends on:
```rust
impl DoughnutRuntime for Runtime {
    //...
}

impl prml_attestation::Trait for Runtime {
    type Event = Event;
}
```

Now, we  need to add the Attestation as a member of the Runtime enum:
```rust
construct_runtime!(
    pub enum Runtime where
        Block = Block,
        NodeBlock = opaque::Block,
        UncheckedExtrinsic = UncheckedExtrinsic
    {
        // ...
        Attestation: prml_attestation::{Module, Call, Storage, Event<T>},
    }
);
```

Save and close the `lib.rs` file.

### Build it and Run it!

```
cargo build -p awesome-node
.target/debug/awesome-node purge-chain
./target/debug/awesome-node --chain=dev --base-path=/tmp/awesome-test --validator --alice --unsafe-ws-external --ws-port=9944 --rpc-cors=all
```

## Accessing Attestation with the API

The javascript API provides the following interfaces

```node
/// Extrinsics
api.tx.cennzxSpot.buyAsset(recipient, assetToSell, assetToBuy, buyAmount, maximumSell);
api.tx.cennzxSpot.sellAsset(recipient, assetToSell, assetToBuy, sellAmount, minimumBuy);
api.tx.cennzxSpot.addLiquidity(assetId, minimumLiqudityToBuy, maximumAssetToPlace, coreAssetToPlace);
api.tx.cennzxSpot.removeLiquidity(assetId, liquidityToWithdraw, minimumAssetToWithdraw, minimumCoreAssetToWithdraw);

/// RPC Calls
api.rpc.cennzxSpot.buyPrice(assetToBuy, buyAmount, assetToSell);
api.rpc.cennzxSpot.sellAsset(assetToSell, sellAmount, assetToBuy);
api.rpc.cennzxSpot.liquidityValue(account, exchangeAsset);
api.rpc.cennzxSpot.liquidityPrice(exchangeAsset, liquidityAmount);
```

_Note: if the calling account should always receive the traded token, we can set recipient to `null`:_

```node
api.tx.cennzxSpot.buyAsset(null, assetToSell, assetToBuy, buyAmount, maximumSell);
```

To pay transaction fees in a nominated asset through the CENNZX Spot exchange, we can use a "transaction payment" object:
```node
import {generateTransactionPayment} from '@cennznet/types/runtime/transaction-payment/TransactionPayment';
// ...
const transactionPayment = generateTransactionPayment({tip:0, assetId:CENNZ, maxPayment});
const unsub = await api.tx.genericAsset.transfer(CENNZ, bob.address, 10000)
  .signAndSend(alice,  {transactionPayment}, (result) => {
// ...etc
```
