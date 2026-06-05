# Neighborhood Tools — Case Study

> **Live:** [neighborhoodtools.org](https://neighborhoodtools.org) · **Write-up:** [devdudejeremy.com/projects/neighborhood-tools](https://devdudejeremy.com/projects/neighborhood-tools)

A peer-to-peer tool-sharing platform for the Asheville–Hendersonville, NC corridor. *Skip the purchase. Borrow local.*

![Neighborhood Tools — the live tool-sharing platform](assets/hero.png)

> This repository is a **case study**. The source is private; the product is live at the link above.

## The problem

Borrowing a drill from your neighbor works fine — until it doesn't come back. Most peer-to-peer lending apps stop at the listing. The interesting problems live *downstream* of the listing: the handoff, the deposit, condition disputes, and trust between strangers.

## What I built

- **Handover codes & deposit holds** — a borrow isn't "trust me," it's a verified handoff backed by a Stripe deposit hold that releases on a clean return.
- **Three-axis reputation** — every completed loan rates the borrower, the lender, *and* the tool's condition. Reputation lives on the member, the listing, and the relationship.
- **Disputes & incidents** — member-filed, photo-supported, routed to an admin resolution queue on a messaging thread attached to the original borrow record.
- **Instant dashboard** — "my listings" vs "my borrows" swap via XHR partials; the page chrome never re-renders.
- **Accessibility as a build constraint** — WCAG AA target, keyboard reachable throughout, ARIA landmarks on every page.

## Architecture

Custom PHP MVC with a front-controller pattern — 122 routes, no framework. The borrow lifecycle (request → approved → handed over → returned → closed) runs as MySQL stored-procedure state machines, so the rules are enforced in the database, not just the application layer. The server has no npm dependencies.

## Tech stack

PHP 8.2 (strict types) · MySQL 8 (stored procedures) · vanilla JavaScript · Stripe (deposit holds) · Cloudflare Turnstile

## Status

Live demo and will serve the Asheville–Hendersonville corridor at **[neighborhoodtools.org](https://neighborhoodtools.org)**. Source is private.

## Want something like this?

I build production web apps like this for clients — **[devdudejeremy.com](https://devdudejeremy.com)**.
