---
title: "ZeroBunker: I built an open platform for LTO tape archiving"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

I built [ZeroBunker](https://zerobunker.eu), an open source platform where **anyone with LTO equipment can become a long-term archiving provider**, at prices they set themselves.

## Where it came from

It started with a need of my own. I work with artificial intelligence and I collect a lot of data: training sets, models, archives I don't open for months, but that I can't afford to lose.

Cloud storage is paid monthly, forever, and all the data sits with a single company. **I wanted the opposite: to pay once and have my data in several places, with different people.**

LTO tape was made for exactly this. The cartridge is written once and sits on a shelf, disconnected from any network. It uses no power and cannot be attacked remotely.

## What ZeroBunker is

ZeroBunker is not a storage company. It is open source software (AGPL-3.0 licence) and a public directory of independent providers.

Each provider has their own equipment, their own country, their own prices and their own payment accounts. The platform does not own any cartridges, does not receive money and does not take a commission.

Files are encrypted on your computer, in the desktop app, before they leave. **Neither the provider nor the platform can read them.** The vault password and the archive code stay only with you. If you lose them, nobody can recover them for you.

You pay upfront, directly to the provider: for temporary upload space and for the archiving. You pay nothing while the data sits on tape. You only pay again if you need a recovery.

## Anyone with LTO equipment can become a provider

If you have an LTO drive and a place where you can keep the cartridges offline, you can apply. You also need S3-compatible storage for temporary uploads, and a payment method: a Stripe account for cards, or a Bitcoin wallet.

**You set the prices.** There is no fixed rate imposed by the platform. The money goes straight to your account.

Every application is checked and approved before it appears in the directory. After approval, the provider confirms monthly that they still have all the cartridges. Anyone who doesn't confirm drops off the list, and incidents stay in their public history, which they cannot delete.

The directory has only just opened and has no approved providers yet. If you have the equipment, you could be among the first.

## My rule: data in three places

Data that matters should live in three places, not just one.

1. **First copy at a ZeroBunker provider.**
2. **Second copy at another ZeroBunker provider**, preferably in another country. The app lets you choose up to three providers, and each one keeps a complete copy.
3. **Third copy at home.** Ask your provider to send you an LTO cartridge with your archive, delivered to your home. You arrange this directly with them, not through the platform.

If one provider disappears, the other is still there. If both disappear, you have the cartridge in your cupboard. **That is how you make sure you don't lose your data.**

## The platform gives no guarantees

I'll say it plainly: **ZeroBunker guarantees nothing.** It is an open platform for everyone. The monthly confirmation is the provider's own statement; nobody goes to count their cartridges.

What the platform offers is transparency: code you can read, encryption done on your side, and the public history of every provider. That's why I insist on three copies. The safety comes from your data being in several places, not from a promise.

## Where to find it

The app is at [zerobunker.eu](https://zerobunker.eu), for macOS, Windows and Linux. The code is on GitHub: [the desktop app](https://github.com/ZeroBunker/ZeroBunker) and [the server](https://github.com/ZeroBunker/backend).

If you have data to keep long term, take a look at the project. If you have LTO equipment, apply and set your own prices.
