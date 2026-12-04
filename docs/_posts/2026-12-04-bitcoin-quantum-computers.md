---
layout: post
title: "What Happens to Bitcoin After Quantum Computers Arrive? (No Technical Explanation)"
date: 2026-12-04 00:00:00 +0000
categories: blockchain
image: /assets/images/bitcoin-quantum.png
---

What happens to Bitcoin if a powerful quantum computer arrives tomorrow?
Will Bitcoin break? What can you do to protect your coins?

<img alt="A never-spent Bitcoin address hides its public key, while a reused address exposes it." src="../assets/images/bitcoin-quantum.png" width="720">

I won't go into the technical details.

Every Bitcoin address is derived from a public key. That public key stays hidden until the owner spends from the address.
After the first outgoing transaction, it is public forever.
Without the public key, nobody can take the coins, not even with a quantum computer.
But once the public key is known, someone with a quantum computer _can_ take control of the address and its funds.

Most modern wallets already use one-time addresses: they generate a fresh address as soon as you send a transaction.
Some services, though — exchanges, payment gateways — reuse one address for many payments. Their funds are exposed, so they need to switch to one-time addresses. It is extra work, but doable.

There is a harder problem: coins in addresses that were reused or already spent, or whose owners lost their wallets.
We used to think of them as burned and gone forever. Now the public keys are on-chain and a quantum computer could claim them.

We can design new locks that a quantum computer cannot break. In Bitcoin they are bulkier: signatures are much larger, so blocks grow and checking them costs more.
It is a serious challenge, but it has solutions, and Bitcoin is working on post-quantum cryptography.

Ethereum is different. Your address stays the same after the first transaction, so it is more exposed to a quantum attack.
