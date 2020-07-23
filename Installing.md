#### 1. Set up the compiler toolchain environment

For Debian-based Linux:
```
sudo apt install -y build-essential clang cmake gcc git libclang-dev libssl-dev pkg-config
```

For MacOS (using [Homebrew](https://brew.sh/)):
```
brew install openssl cmake llvm
```

For Windows

* Follow [this guide to setup your Linux subsystem for Windows](https://github.com/plugblockchain/plug-blockchain/wiki/Set-up-the-compiler-toolchain-environment-for-Windows)

#### 2. Install and set up Rust

1. Install Rust on your machine [here](https://rustup.rs/) 
2. Use Rust stable by default:
```
rustup default stable
```
3. Install the following nightly toolchains:
```
rustup install nightly
rustup target add --toolchain=nightly wasm32-unknown-unknown
```

[Next: Building a new Project with Plug->](https://github.com/plugblockchain/plug-blockchain/wiki/Build-a-new-project-with-PL%5EG)


