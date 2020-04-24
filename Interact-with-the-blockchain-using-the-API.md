### Setup

Install Node.js (`>=10.16.3`) and Yarn (`>= 1.19.0`).

Clone the api template project and configure it
```
git clone https://github.com/plugblockchain/api-template.git
cd api-template
yarn install
```

Run your built node (see previous step if you haven't built a node yet)
```
../../target/debug/awesome-node --chain=dev --base-path=/tmp/awesome-test --validator --alice
```

Run the default script:
```
node index.js 
```

Should see output similar to:
```
Connecting to ws://localhost:9944
...
You are connected to chain Development using Awesome Node v2.0.0-alpha.5
```

### Sending a transaction to the blockchain


### Getting data from the blockchain

* Use a query
* Use an RPC call

