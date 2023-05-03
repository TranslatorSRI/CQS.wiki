## Running regression tests:

```
cargo test --release -- --nocapture
```

## Running integration tests:

```
curl -X POST http://localhost:8000/query -d @sample_input.json -H 'Content-Type: application/json' -H 'Accept: application/json' | jq > /tmp/sample_output.pretty.json
```