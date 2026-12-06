[Leer en español](README.es.md)

# Encargado

A web panel for people who rent out apartments and offices: units, tenants, contracts, who owes what, payments and receipts. Built in Resistencia, Argentina, and live at https://encargado.com.ar.

> This is a showcase. The source code is private because Encargado is a product we sell. We can walk through it on a call.

## Screenshots

| | |
|---|---|
| ![Units board](screenshots/01-units-board.png) | ![Sign in](screenshots/02-sign-in.png) |
| Units board: each unit shows whether it is up to date, owes money, is reserved or is free. | Sign in on a phone. The panel can be installed on the home screen. |

Sample data, no real customer information.

## The problem

An owner with a few dozen units usually keeps track of rent in spreadsheets and WhatsApp chats. Late fees depend on each contract, and rent increases follow official indexes (ICL or IPC) that have to be looked up and applied by hand. Answering "who still owes me this month, and how much" takes time and is easy to get wrong.

## What it does

The panel is used only by the administrator. Tenants do not have accounts.

**Units and buildings**
- Board of units colored by status: up to date, owes, reserved, free.
- Buildings with their units; several units can be added to a building at once.
- Search and filters by type, status and building. The filters stay in the address, so the back button keeps them.

**Tenants and contracts**
- Tenant details with ID number (DNI or CUIT), the front and back of the ID card and up to six photos, stored privately.
- Contracts with due day, grace days, late fee rule, index and how often it updates, and security deposit.
- Guided three step flow to go from a free unit to a new contract. Two contracts cannot overlap on the same unit.
- Documents attached to each contract.

**Charges and debts**
- Monthly rent is generated automatically. Building expenses, utilities and adjustments are added with a reason.
- List of who owes, how much and how many days late, split by concept (rent, expenses, utilities, late fees).

**Payments**
- Full or partial payments, cash or transfer.
- Each payment gets a numbered receipt, as a PDF or as a WhatsApp message the owner sends with one tap.

**Increases, reservations and notices**
- When a contract is due for an increase, the panel proposes the new amount using the official ICL (central bank) or IPC (national statistics) figures. The owner confirms or corrects it.
- Reservations of free units with a deposit and an expiry date.
- Every payment is posted to a Telegram group, with a summary every Monday and a /resumen command on demand.

## How it is built

- Cloudflare Pages with Pages Functions for the API.
- Cloudflare D1 (SQLite) for the data, R2 for files, and a separate Worker on a schedule for monthly charges, expired reservations and the notice queue.
- Plain JavaScript on the front end, no framework. Self hosted fonts.
- Resend for sign-in codes by email, Telegram Bot API for notices.
- Tests with Node's built in runner against an in-memory SQLite database built from the real migrations.

Decisions worth telling:

- **Money is stored in integer cents and every balance is computed on the server.** Late fees, partial payments and balances come from one module, so the board, the debt list and the receipt never disagree.
- **Recording a payment is idempotent.** The form sends a key generated when it opens, so a double tap or a retry on a bad connection records one payment, not two.
- **A new device needs a code by email.** Email and password are enough on a phone the owner already used; on a new one, a six digit code that expires in ten minutes is also required, with rate limits per address and per account.
- **The installable app keeps no tenant data on the phone.** The service worker only stores the offline screen; API calls and panel pages always come from the network, so a borrowed phone does not keep debts or phone numbers after signing out.
- **A payment never waits for Telegram.** The notice is queued in the same database batch as the payment and sent later with retries, so a Telegram outage does not block or lose anything.

## Status

In production at https://encargado.com.ar since October 2026, with its first client managing apartments and offices. 57 commits and more than 180 automated tests.

## Contact

Built by Celfar, Resistencia, Argentina. https://celfar.com.ar
