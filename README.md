# TwinSight

[Live demo (Persian)](https://twinsight.pages.dev/) · [مستندات فارسی](README.fa.md) · [Two-minute walkthrough (Persian)](docs/DEMO.md)

**Explore the impact of a software change before you ship it.** TwinSight is an interactive proof of concept built by BridgeX for Chargoon’s Pol innovation event. It gives a team one place to trace service dependencies, compare rollout options, and record a decision.

## What the demo shows

Start with the **guest checkout** scenario for a fictional online store. Trace how making an account optional affects orders and payments, and open the sample evidence behind those dependencies. Compare a full rollout with a limited pilot and a three-month deferral. The decision view separates expected benefits, delivery and operating costs, risks, and stop criteria.

Then import a **simulated payment-gateway ticket**. The app creates a new revision of the knowledge model and recalculates the last submitted analysis. Record a provisional decision and export it as JSON or print it from the browser. The demo also includes duplicate payments and faster search scenarios.

## What’s implemented

The browser workflow, dependency map, rule-based calculations, knowledge revisions, and report export all work locally. The app uses plain HTML, CSS, and JavaScript with a Persian right-to-left interface. Node.js serves and packages the site, and runs its tests. There are no npm dependencies, accounts, databases, or external services.

**All scenarios, source records, and numbers are synthetic.** The app does not connect to live tickets, code, or telemetry. It does not run an LLM or a trained prediction model. The risk score is an illustration, not a probability of failure. The benefit range comes from varying assumptions, not statistical confidence bounds. This prototype shows how that decision workflow could work; it does not claim to predict production outcomes.

## Run locally

Requires **Node.js 22+**.

```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080). The demo runs offline after cloning; no API keys or secrets are needed. Use **نمایش ایده** in the UI for the guided tour, or follow the [written walkthrough](docs/DEMO.md).

```bash
npm test       # Calculation, input validation, and knowledge-update tests
npm run build  # Static files in dist/
```

Read the [architecture notes](docs/ARCHITECTURE.md) for calculation assumptions or the [deployment guide](docs/DEPLOYMENT.md) for static and Docker packaging.

## Team

BridgeX built TwinSight as a team MVP. **Ali Jafari** coordinated the team and contributed to the documentation and event presentation. **Bahar Orouji** led prototype development.
