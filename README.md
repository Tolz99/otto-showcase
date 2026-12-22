# Otto – the back office for restaurants

> Closed source. This repo is a write-up of what Otto does and how it was built. No code lives here.

**Live:** [ottofnb.com](https://ottofnb.com) · **iOS app:** on the App Store _(add link)_

<!-- Drag otto-walkthrough.mp4 into this README on github.com to embed the 2-minute walkthrough -->

## The problem

A small restaurant runs on five disconnected tools and a spreadsheet: the POS, the delivery apps, supplier invoices on WhatsApp, a stock count on paper, and an accountant who sees it all a month late. The owner never knows today's real margin.

## What Otto does

- **Sales** pulled from the POS every night, split by channel (dine-in, delivery apps, WhatsApp orders) with fees worked out per channel
- **Expenses and supplier bills**, stock, recipes, waste and purchasing in one place
- **A full general ledger**: every sale, bill and stock movement posts real journal entries, with month close and accountant export
- **Tax**: UAE VAT returns, Jordan GST returns and JoFotara e-invoicing
- **Daily briefing**: at 9 AM Otto tells the owner how yesterday went and flags anything unusual, on the phone and in the app
- **Phone app** for the owner on the floor, live on iOS

## How it's built

- One codebase, one deployment, a separate Postgres schema for every restaurant
- Next.js app plus a background worker, Postgres on Supabase, hosted on Fly.io, Expo for the phone app
- Country rules live in one place, so adding a market is configuration, not a fork
- The ledger can only be written by the posting engine; corrections reverse and re-post, never edit
- A test suite of 600+ cases, browser tests for anything touching sign-in, access or money
- Built with Claude Code, from first commit to production

## Status

In production, running my own shop as client one. Taking on new restaurants now.

## Screenshots

_Add 3 or 4: dashboard, daily briefing, a stock or recipe screen, the phone app._

---
Built by [Talal](https://github.com/Tolz99). Want Otto for your restaurant? [ottofnb.com](https://ottofnb.com)
