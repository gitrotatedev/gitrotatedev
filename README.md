# Imran Hassen

**Full-stack engineer and creative developer, London.** Founder of Manage Drivers Limited, which builds ManageDrivers and runs the rotatedev studio.

I take products from a blank page to production: the data model, the API, the apps, and the interface details people remember. I work as the lead of a team of coding agents (Claude Code), so one engineer ships at the pace of a small team, with the tests to back it.

[managedrivers.com](https://managedrivers.com) &nbsp;·&nbsp; [rotatedev.com](https://rotatedev.com) &nbsp;·&nbsp; [imranhassen134@gmail.com](mailto:imranhassen134@gmail.com)

<br>

## Selected work

### ManageDrivers

<a href="https://managedrivers.com"><img src="assets/managedrivers-passenger.webp" width="100%" alt="The passenger tracking page on a phone: the car drives down Park Lane on a live map while the minutes away count down, then the page shows where the driver is waiting and the number plate."></a>

A fleet platform for organisations that run their own drivers. One product, three surfaces:

- **Office console** in Next.js.
- **Driver app** in Expo / React Native, with an offline queue.
- **Passenger link** that needs no install: a live map built for older and blind or partially sighted patients, tested to WCAG 2.2 AA.

Behind them, a Hono API on Cloudflare Workers and Supabase Postgres with row-level security. 3,440 checks run in CI. English and Arabic throughout.

[managedrivers.com](https://managedrivers.com) &nbsp;·&nbsp; [Case study](https://rotatedev.com/work/managedrivers) &nbsp;·&nbsp; Code is private: walk-through on request.

<br>

### MarketMaker

A crypto market-making system for Kraken, in Python. A rate-limited scanner sorts about 200 pairs by how their market is behaving (Hurst exponent, order-flow imbalance, entropy). One asyncio worker per chosen pair places post-only orders, under a shared drawdown kill-switch. Run live in January 2026: 158 fills, 72 exchange and network errors caught and retried without a worker stopping, and the bots stopped quoting on their own when the scanner's data feed went stale. It only trades assets that pass an eligibility screen against a third-party rating list.

[Code and README](https://github.com/gitrotatedev/MarketMaker)

<br>

### Sunnah Store, 3D redesign

<a href="https://sunnahstore-redesign.pages.dev"><img src="assets/sunnah-store-story.webp" width="100%" alt="The Sunnah Store scroll story: a teal gift box opens in 3D, the miswak lifts out and travels down the page through the trim and soak steps, then the box flips into the footer."></a>

Self-initiated, and the shop's owner loved it. The gift box opens in real-time WebGL and the miswak travels through a five-part scroll story.

- 4 objects modelled in code, with 26 physically based materials.
- Lighthouse: 100 best practices, 96 accessibility.
- 1.4 s on a mid-range phone.

[sunnahstore-redesign.pages.dev](https://sunnahstore-redesign.pages.dev)

<br>

### rotatedev.com

<a href="https://rotatedev.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/rotatedev-dial-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/rotatedev-dial-light.webp">
    <img src="assets/rotatedev-dial-dark.webp" width="100%" alt="The rotatedev.com 3D clock dial: the bezel turns as the page scrolls and the dial leans towards the pointer.">
  </picture>
</a>

My studio site. The hero is a live Three.js clock dial that keeps London time, and the work section plays a scroll-scrubbed product film, delivered in about 12 requests instead of about 700.

[rotatedev.com](https://rotatedev.com)

<br>

## Stack

TypeScript · Next.js · Expo / React Native · Hono · Cloudflare Workers · Supabase Postgres (row-level security) · Three.js / WebGL · Python (asyncio, ccxt, pandas) · Claude Code

## Contact

[imranhassen134@gmail.com](mailto:imranhassen134@gmail.com)

<sub>Clips are captured frame by frame from the real builds. ManageDrivers shows demo data; the passenger clip is sped up, a few minutes of driving in a few seconds.</sub>
