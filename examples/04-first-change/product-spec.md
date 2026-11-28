# Orders page states

**User.** A shipping operator checking what is ready to dispatch.

**Goal.** Tell the operator whether there are orders to work on and whether a retry is needed.

| API response | What the operator sees |
|---|---|
| HTTP 200 with order 1042 | Order 1042 in the orders list |
| HTTP 200 with an empty orders array | “No orders yet.” |
| HTTP 503 | “Orders are unavailable.” and a Retry button |
| HTTP 200 with order 1042 after Retry | Order 1042 in the orders list and the previous message cleared |

The page gets its data from the existing orders endpoint. The change does not alter the endpoint, shipping behavior, or access to orders. The tests use synthetic order 1042.
