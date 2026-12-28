# AEGIS Demo — P&C Insurance FDE Operations & Claims Intelligence

A standalone, interactive **Forward-Deployed Engineering (FDE)** concept demo for **Auto & Home P&C Insurance** (`FNOL → Triage → Reserve → SIU → Payout`).

> **100% synthetic demo telemetry.** No real policyholder, carrier, or claims data.

## Views Included
1. **Command Center** — Live KPIs (Combined Ratio, FNOL→Payout cycle, STP Fast-Track %, SIU Hit Rate, Open Reserves), HTML5 canvas intake chart, live event feed, and signed FDE Success Contract.
2. **Claims Triage** — Filterable adjuster workbench (`All`, `Auto`, `Home`, `Needs Review`, `SIU Escalated`) with closed-loop **Approve / Info / SIU** actions that update the audit log in real time.
3. **Fraud & SIU** — Explainable fraud scoring with SHAP-style reason codes and repair-shop ring links.
4. **Ontology (Digital Twin)** — Interactive explorer for 9 insurance object types (`Policyholder`, `Household`, `Policy`, `Coverage`, `Asset`, `FNOL`, `Claim`, `Estimate`, `SIUCase`) with backing Gold tables and RBAC rules.
5. **Models & Audit** — Model register (Fraud, Reserve, STP, Churn), fairness/bias checks, and immutable action audit log.
6. **FDE Build Manual** — 6-phase implementation playbook (*What*, *How*, and *Why*) with a PII-safe data contract example.

## Run Locally or Deploy
Because `index.html` is completely self-contained (zero build step, zero external dependencies):
- **Locally:** Just double-click `insurance-fde-demo/index.html` in any browser.
- **GitHub Pages / Vercel / Netlify:** Upload this folder as a static site — no build command needed.
