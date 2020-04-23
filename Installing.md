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

* Follow [this guide provided by substrate.dev](https://substrate.dev/docs/en/overview/getting-started#getting-started-on-windows)

#### 2. Install and set up Rust

1. Install Rust on your machine [here](https://rustup.rs/) 
2. Use Rust stable by default:
```
rustup default stable
```
2. Install the following nightly toolchains:
```
rustup install nightly
rustup target add --toolchain=nightly wasm32-unknown-unknown
```


