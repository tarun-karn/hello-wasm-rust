# Hello WASM Rust 🦀🌐

A beginner-friendly **Rust + WebAssembly (WASM)** project that shows how to compile Rust code to WebAssembly and use it in the browser with JavaScript using **wasm-bindgen** and **wasm-pack**.

---

##  What This Project Does

- Compiles Rust code to WebAssembly
- Exposes Rust functions to JavaScript
- Calls Rust code directly from the browser
- Uses a simple `greet()` function as an example

---

##  Rust Code Example

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
````

---

## 📁 Project Structure

```
hello-wasm-rust/
├── src/
│   └── lib.rs          # Rust source file
├── pkg/                # Generated WASM & JS bindings
├── index.html          # HTML entry point
├── hello_wasm_rust.js  # JavaScript glue code
├── Cargo.toml
├── Cargo.lock
└── README.md
```

---

## 🛠 Prerequisites

Make sure you have the following installed:

* **Rust**

  ```bash
  rustup target add wasm32-unknown-unknown
  ```

* **wasm-pack**

  ```bash
  cargo install wasm-pack
  ```

* **Python 3** (for local server)

  ```bash
  python3 --version
  ```

---

## ⚙️ Build the Project

Run the following command in the project root:

```bash
wasm-pack build --target web
```

This will generate the `pkg/` folder containing the `.wasm` file and JavaScript bindings.

---

## 🌐 Run in Browser

Start a local server:

```bash
python3 -m http.server 8080
```

Open your browser and visit:

```
http://localhost:8080
```

---

## 📦 Technologies Used

* Rust
* WebAssembly (WASM)
* wasm-bindgen
* wasm-pack
* JavaScript
* HTML

---

## 🎯 Learning Outcome

This project helps you understand:

* How Rust compiles to WASM
* How JS interacts with WASM modules
* Basic Rust–WASM project structure

---
