# Test Report

Validated before packaging:

- `node --check src/worker.js` — passed
- `node --check public/app.js` — passed
- HTML structure and duplicate ID check — passed
- Fresh SQLite/D1-compatible migration sequence (`0001` then `0002`) — passed
- Atomic product purchase trigger — passed
- Insufficient stock rejection — passed
- Manual deposit one-time credit — passed
- Automatic payment one-time credit — passed
- Order refund one-time credit and stock restoration — passed
- Admin wallet adjustment and negative-balance protection — passed

A live SSLCOMMERZ transaction was not executed because merchant sandbox/live credentials were not provided. Run the included sandbox steps after adding your own credentials.
