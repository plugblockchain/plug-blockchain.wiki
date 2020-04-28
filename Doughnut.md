Doughnuts are Proofs of Delegation between two or more cryptographic keypairs. Doughnuts let us prove that one address delegates something to another address.

For example, if `Alice` wants to let `Bob` use her account, but only to send tokens to `Charlie`. This could be achieved using a doughnut by doing the following:
* `Alice` creates a doughnut which sets:
  * `Alice` as the issuer
  * `Bob` as the holder
  * Sending funds to `Charlie` as a rule in the permission domain
* `Alice` signs the doughnut and gives it to `Bob`
* When `Bob` wants to send funds to `Charlie` with `Alice`'s account, `Bob` should attach the doughnut when signing and sending an extrinsic.

This guide covers:
* How to create a doughnut in your D'App using the Javascript SDK
* How to send an encoded doughnut from your D'App to a Pl^g blockchain
* How to write a `DispatchVerifier` hook on your blockchain to interpret a doughnut

## Using Javascript SDK to create a doughnut

The following instructions will help you use the Javascript SDK to play with doughnut.

### 1. Install plug-doughnut

Run `npm` or `yarn` command to install the package.

```js
npm install plug-doughnut or yarn add plug-doughunut
```

### 2. Create doughnut
There has a initialise function to help you create a doughnut with necessary fields.
```js
const Doughnut = require('plug-doughnut').Doughnut;
 
const issuer = new Uint8Array(32);
const holder = new Uint8Array(32);
const expiry = 100;
const not_before = 1;
 
const doughnut = Doughnut
    .new(issuer, holder, expiry, not_before)
    .add_payload_version(1)
    .add_domain('cennznet', [1, 2, 3])
};
```

You can access the fields in the doughnut with getter functions:

```js
const issuer = doughnut.issuer;
const holder = doughnut.holder;
const expiry = doughnut.expiry;
```

### 3. Encode the doughnut

There has a `encode` function to help you encode the doughnut object, and at the same time you can use `decode` function to recover the doughnut from encoded value.

```js
const encoded_doughnut = doughnut.encode();
const doughnut = Doughnut.decode(encoded_doughnut);
```

The encoded doughnut is a Uint8Array like this example:

```
[
 64, 24, 64, 22, 126, 150, 15, 176, 190, 210, 156, 179, 149, 142, 84, 153, 4, 203, 61, 62,
  185, 76, 45, 162, 220, 254, 188, 163, 187, 63, 39, 186, 113, 126, 12, 60, 121, 179, 67,
  105, 121, 244, 39, 137, 174, 55, 85, 167, 73, 111, 50, 249, 10, 145, 141, 125, 105, 138,
  38, 93, 144, 45, 224, 70, 206, 246, 116, 196, 94, 16, 0, 115, 111, 109, 101, 116, 104, 105,
  110, 103, 0, 0, 0, 0, 0, 0, 0, 128, 0, 115, 111, 109, 101, 116, 104, 105, 110, 103, 69,
  108, 115, 101, 0, 0, 0, 128, 0, 0, 0, 8, 185, 184, 138, 72, 86, 187, 125, 166, 109, 176,
  31, 104, 162, 235, 78, 157, 166, 8, 137, 191, 33, 202, 128, 138, 165, 73, 244, 67, 247, 37,
  13, 218, 44, 244, 54, 137, 179, 56, 110, 152, 170, 180, 218, 107, 177, 170, 58, 91, 62, 24,
  240, 248, 244, 13, 51, 235, 3, 21, 63, 79, 192, 137, 6
]
```

## Send doughnut to blockchain

### 1. Create a signed and encoded doughnut

```js
const Doughnut = require('plug-doughnut').Doughnut;
const domain = 'awesome_node';

const doughnut = Doughnut
    .new(issuer, holder, expiry, not_before)
    .add_domain(domain, 0x00)
    .sign(issuer_secrect_key)
    .encode();

```

### 2. Add encoded doughnut in the extrinsic

We do a normal balance transfer and add the encoded doughnut in the option parameter.

```js
// Create the API and wait until ready
const provider = new WsProvider("ws://localhost:9944");
const types = PlugRuntimeTypes.default;
const api = await ApiPromise.create({ provider, types });

// Send transfer extrinsic with doughnut
const options = { doughnut: doughnut.encode() };
const txHash = await api.tx.balances
  .transfer(keyring.bob.address, "1_500_000_000")
  .signAndSend(keyring.alice, options);

```

## Get domain through dispatch verifier

In this part we are trying to show an example how to get the domains in the `verify_dispatch` function which is implemented in the plug-blockchain.

In the [node-template](https://github.com/plugblockchain/plug-blockchain/blob/54c2032ff210824976823220c4f5ea0d0390323e/bin/node-template/runtime/src/lib.rs#L158) we define `DelegatedDispatchVerifier` as `DummyDispatchVerifier`.

```rust
type DelegatedDispatchVerifier = DummyDispatchVerifier<Self::Doughnut, Self::AccountId>;
```

So we can modify the [verify_dispatch](https://github.com/plugblockchain/plug-blockchain/blob/54c2032ff210824976823220c4f5ea0d0390323e/frame/support/src/additional_traits.rs#L104) function for DummyDispatchVerifier to print out the domains:

```rust
use sp_runtime::{Doughnut, DoughnutV0};
use log::{trace};

fn verify_dispatch(doughnut: &Self::Doughnut, module: &str, method: &str) -> Result<(), &'static str> {
    let doughnut = DoughnutV0::try_from(doughnut.clone()).unwrap();
    let domain = doughnut.get_domain("awesome_node").unwrap()[0];
    trace!("awesome_node domain's value: {}", domain);

    Ok(());
}
```

After send the transfer extrinsic to the local node. We can see the output in the console log.

## Config permission domain

We can set a permission domain specific for our `awesome_node` in the `DelegatedDispatchVerifier` implementation for DummyDispatchVerifier. Only doughnut contains `awesome_node` domain will be verified.

```rust
impl<D: PlugDoughnutApi, A: Parameter> DelegatedDispatchVerifier for DummyDispatchVerifier<D, A> {
	type Doughnut = D;
	type AccountId = A;

        // The doughnut permission domain it verifies
	const DOMAIN: &'static str = "awesome_node";

	fn verify_dispatch(doughnut: &Self::Doughnut, module: &str, method: &str) -> Result<(), &'static str> {
            let doughnut = DoughnutV0::try_from(doughnut.clone()).unwrap();
            let domain = doughnut.get_domain(Self::DOMAIN).ok_or("Doughnut does not grant permission for awesome_node domain")?;
            trace!("Permission domain for awesome_node is verified, domain value: {}", domain);

            Ok(());
        }
}
```

We can try to send same kind of transactions included doughnut with different domains. Only doughnut contains permission domain: `domain: "awesome_node"` would be verified and the transaction could be processed successfully