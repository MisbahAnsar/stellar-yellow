# Payment Tracker Contract

Soroban smart contract for logging and querying on-chain payment records.

## Functions

| Function | Description |
|----------|-------------|
| `log_payment(from, to, amount)` | Authorize sender and store a payment; emits payment event |
| `get_total()` | Total number of logged payments |
| `get_payment(id)` | Fetch a single payment by ID |
| `get_payments_range(start, limit)` | Paginated payment history |
| `get_recent_payments(limit)` | Most recent payments (newest first) |
| `payment_exists(id)` | Check if a payment ID is stored |
| `get_total_volume()` | Sum of all payment amounts (stroops) |

## Payment struct

```rust
pub struct Payment {
    pub from: Address,
    pub to: Address,
    pub amount: i128,
    pub timestamp: u64,
}
```

## Test

```bash
cargo test
```

## Deployed (Testnet)

```
CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2
```
