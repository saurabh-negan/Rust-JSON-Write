# 🦀 Rust JSON Serialization with Serde

A simple Rust project that demonstrates how to **serialize Rust structs into JSON** using [Serde](https://serde.rs/) and [serde_json](https://docs.rs/serde_json/).  
It builds an `Article` struct with multiple paragraphs and converts it into a JSON string.

---

## ▶️Dependencies, Run & Example Output

```bash
# Cargo.toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# Run the program
cargo run

# Example Output
the JSON is: {"article":"how to work with json in Rust","author":"akhil","paragraph":[{"name":"first sentence"},{"name":"body of the article"},{"name":"end of paragraph"}]}
