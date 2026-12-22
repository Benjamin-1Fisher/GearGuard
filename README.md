# GearGuard

**Event equipment tracking** · React · TypeScript · Vite · Hebrew RTL

At the end of a campus event, a team needs to know which items are still out and who can retrieve them. This hackathon prototype brings checkouts, returns and recovery tasks into one dashboard.

![GearGuard dashboard showing event readiness and outstanding equipment](docs/screenshots/overview.png)

## Run the demo

```sh
npm ci
npm run dev
```

Open [localhost:5173](http://127.0.0.1:5173). The development command builds the app and launches a Vite preview. The demo starts with [sample data](src/data/gearGuardMock.ts) and saves changes in browser storage.

1. Check out an available critical item and mark it as missing during return.
2. Create a recovery task in [Rescue Mode](src/components/GearGuard/RescueMode.tsx).
3. Mark the item as returned and check which other items still block closure.

## What allows the team to close an event?

The dashboard separates a progress score from the final decision. Every critical item in use must be returned or awaiting inspection, and any damaged item blocks closure. The [event controller](src/components/GearGuard/EventCommandCenter.tsx) implements both rules.

[Item types](src/types/gearGuard.ts) · [Checkout](src/components/GearGuard/CheckoutPanel.tsx) · [Returns](src/components/GearGuard/ReturnRitual.tsx) · [Activity log](src/components/GearGuard/ActivityTimeline.tsx)
