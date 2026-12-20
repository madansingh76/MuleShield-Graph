# MuleShield Graph — FIN06 Cross-Bank Mule Network Detection

A browser-only, interactive prototype for the FIN06 hackathon demonstration. It uses synthetic accounts and transactions only.

## Open the complete website

1. Extract the ZIP file.
2. Keep `index.html`, `style.css`, and `app.js` together in the same folder.
3. Double-click `index.html` to open it in Chrome or Edge.
4. No server, API key, database, login, or installation is required.

## Nine working sections

1. **Dashboard** — six banks, 60 synthetic accounts, 368 baseline synthetic transfers, risk distribution, latest alerts and recent transactions.
2. **Transaction Network** — canvas graph, click account for details, drag nodes, pan empty space, wheel/plus/minus zoom, bank/risk/account filters, suspicious-edge highlighting and reset.
3. **Transaction Monitoring** — transaction search, bank filter, amount range and CSV export.
4. **Fraud Detection Center** — five explainable rule checks, scores, reason codes and inspect action.
5. **Risk Analytics** — score bands, bank-wise alerts, precision, recall, false-positive rate and false negatives against synthetic labels.
6. **Bank Monitoring** — six demo institutions and pairwise cross-bank transaction comparison.
7. **False Positive Control** — synthetic merchant context toggle, before/after false-positive-rate view and review notes.
8. **Case Investigation** — account case summary, related transfer evidence, review status and JSON report export.
9. **Settings & Simulation** — adjustable high-risk threshold, mule-spike scenario, generated transactions, reset, clear simulation alert view and dataset export.

## Detection rules

- Circular flow: +30
- Rapid receive-and-send movement within 30 minutes: +25
- Seven or more outgoing transfers: +20
- Fourteen or more incoming/outgoing transfers: +15
- Connections involving three or more banks: +10

The score is capped at 100. Medium begins at 30; high begins at 60 by default. The high threshold can be changed in Settings. Merchant context only suppresses its fan-out/frequency contribution; other rules continue to run.

## Important limitations

- This is a frontend educational prototype. It does not connect to banks, payment rails, real customers, or live transactions.
- Pattern matches and risk scores are triage indicators, not proof of fraud or wrongdoing.
- Precision, recall and false-positive rate are calculated against labels in this toy synthetic dataset only. They are not real-world performance claims.
- Review notes stay in the current browser session; no backend persistence is configured.
- The graph is a lightweight Canvas visualization, not a production graph database or a Cytoscape.js deployment.
- All alerts require human review.
