#### 1. Set up the compiler toolchain environment

For Debian-based Linux:
```
$ sudo apt install -y build-essential clang cmake gcc git libclang-dev libssl-dev pkg-config
```

For MacOS (using [Homebrew](https://brew.sh/)):
```
$ brew install openssl cmake llvm
```

#### 2. Install and set up Rust

1. Install Rust on your machine [here](https://rustup.rs/) 
2. Install the following nightly toolchains:
```
$ cargo --version
$ rustup install nightly
$ rustup target add --toolchain=nightly wasm32-unknown-unknown
```

