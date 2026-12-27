# NIP Money Management

A responsive, multi-page interface concept for organising Vatar account activity.

## Pages
- `index.html` — project landing page
- `dashboard.html` — account overview and integration status
- `transfers.html` — single-transfer workflow preview
- `bulk-transfer.html` — bulk-transfer workflow preview
- `history.html` — transaction history view
- `settings.html` — project and security information

## Run locally
Open `index.html` in a browser, or serve the repository with any static web host such as Vercel.

## Important integration note
This repository currently contains the front-end preview only. Live wallet balances, account linking and Vatar currency transfers are not implemented. The public Vatar Games SDK endpoints previously reviewed cover game sessions and purchase delivery; they should not be treated as a general wallet-transfer API. Implement live functions only after Vatar explicitly authorises the relevant Wallet API and provides its documentation.

Never put API secrets in browser code or public repository files. Keep credentials in server-side environment variables and verify every transaction with the official server endpoint.

NIP Money Management is an independent project and is not an official Vatar product.
