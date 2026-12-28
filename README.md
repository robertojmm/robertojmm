# Hi, I'm Roberto 👋

**Senior Backend Engineer** · Node.js · TypeScript · NestJS · distributed systems

📍 Málaga, Spain · Looking for backend roles, or full-stack ones where AI is part of the work

[Website](https://robertojmm.com) · [CV](https://robertojmm.com/cv) · [LinkedIn](https://www.linkedin.com/in/roberto-j-mu%C3%B1oz-de-le%C3%B3n-42872017b/) · [Contact](https://robertojmm.com/contact)

I've spent 6 years building production backends, most of them on real-money slot platforms: bets, balances, game sessions, wallet integrations and promotions. Every bet and payout has to stay correct through retries, crashes and duplicate requests.

## Problems I've worked on

That code is private, so I wrote up how each one was solved, always as part of a team:

- **[A wallet that doesn't answer](https://robertojmm.com/work/failed-payments).** I implemented the retries and the handling of each error, so that an outage never means lost or duplicated money.
- **[One player, two servers](https://robertojmm.com/work/duplicate-sessions).** I designed how instances agree on a single live session per player, with Redis Pub/Sub, locks and acknowledgements.
- **[Checking that a slot pays what it should](https://robertojmm.com/work/rtp-simulations).** Simulations split into parallel jobs, where I fixed healthy workers being taken for dead.

## Side projects

| Project | What it does | The hard part |
|---|---|---|
| **[Owned?](https://github.com/robertojmm/owned)** · [demo](https://owned-library.vercel.app) | Scan a book and know whether you already own it, even offline | Several devices that end up with the same data, in whatever order changes arrive |
| **[Card Hub](https://github.com/robertojmm/card-hub)** · [demo](https://card-hub-games.vercel.app) | Card games in the browser | The server is the referee, so nobody can cheat |
| **[Next Set](https://github.com/robertojmm/next-set)** · [demo](https://next-set-steel.vercel.app) | The gym log I use myself | Keeping it simple: plain functions, and no layers it doesn't need |

Every demo opens without signing up.

## How I work

- **Failure cases first.** What happens when the answer never arrives matters as much as the happy path.
- **Architecture has to earn its place.** Card Hub is hexagonal because it has real rules. Next Set isn't, because it doesn't need it.
- **AI writes most of the code in my side projects, and I answer for it.** I decide the design and review the changes, and the tests have to pass.

## Stack

| | |
|---|---|
| **Backend** | Node.js, TypeScript, NestJS, PHP |
| **Messaging** | RabbitMQ, Kafka, Redis, BullMQ, WebSockets |
| **Data** | PostgreSQL, Kysely |
| **Quality** | Unit, integration and end-to-end tests, CI/CD, Prometheus, Grafana |
| **Frontend** | React, Next.js |
