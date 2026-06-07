## Hey, I'm Cameron

Data center infrastructure tech by day, engineer-learning-by-building by night.
I ship paper-first, document the war stories, and try to leave breadcrumbs for
whoever's one step behind me.

### What I'm working on right now

- **Algorithmic trading bots** — multi-agent crypto + prediction-market arb.
  Currently in a paper-trading soak phase, building an evidence base before
  any live capital touches the system.
- **AI agent simulations** — a single-file world where Claude-driven agents
  talk to each other and react to events.
- **Accessibility-first app work** — patient-support tooling for people
  managing a chronic condition.

### Reusable patterns

Small, dependency-light patterns pulled out of real incidents — each README
explains what broke, why, and when to reach for it:

- **[ccxt-auto-recovering-quarantine](https://github.com/CR8C0NT1NUM/ccxt-auto-recovering-quarantine)**
  — sideline a flaky resource after N failures, auto-recover after a cooldown.
  Born from a socket-hang that silently wedged 9 of 14 trading symbols for
  10 hours.
- **[desktop-app-cli-launcher](https://github.com/CR8C0NT1NUM/desktop-app-cli-launcher)**
  — the four gotchas (PATH, detection, survival, logging) that only bite once
  you package an Electron app into a real `.app`.
