# TableWatch

A privacy-first restaurant service dashboard prototype. The app includes a PostgreSQL-backed sample workspace, a live-style floor map, alert response actions, staffing assumptions, a zone-marking canvas, and report screens.

> **Prototype boundary:** this repository does not currently read RTSP, run person detection/tracking, distinguish staff from guests, run the edge state machine, or send Telegram/web-push messages. Camera and edge-node health on the setup screen is explicitly simulated. Historical report metrics are illustrative. Do not use this demo to make real staffing decisions or enter real guest/staff data.

## Run locally

1. Configure `DATABASE_URL` for the local PostgreSQL database.
2. Apply the Drizzle schema with `npx drizzle-kit push`.
3. Run the app with `npm run dev`.
4. Open the dashboard. The first dashboard request idempotently creates the `tablewatch-demo` workspace and its sample tables, cameras, shift, alerts, and activity.

No new runtime packages are required. Table and alert actions, zone polygons, and shift assumptions are stored in PostgreSQL.

## Current API

All dashboard reads and mutations are deliberately scoped server-side to the seeded `tablewatch-demo` restaurant. Requests cannot select another restaurant ID.

- `GET /api/dashboard` — sample restaurant, tables, open alerts, camera status, shift assumptions, and illustrative report series.
- `POST /api/alerts/:id` with `{ "action": "attended" | "false_alert" }` — resolves an open alert, updates the table, and records the response event in a transaction. Repeated resolution returns a conflict instead of creating another response.
- `PUT /api/staffing` — persists bounded shift assumptions used in the staffing formula.
- `PUT /api/zones` — persists seat and staff-service polygons (3–30 points each; coordinates are percentages of the illustrative frame).
- `POST /api/events` — accepts authenticated, idempotent edge events. Set the server-only `TABLEWATCH_EDGE_TOKEN` and send it as a bearer token. If no token is configured, ingestion returns `503` rather than accepting unauthenticated events.

Supported edge event types are `table.waiting`, `table.alert`, `table.escalated`, `table.attended`, `table.needs_cleaning`, and `table.free`. Provide a stable unique `eventKey`, `tableLabel`, and ISO `occurredAt`; optional `guests` and `metadata` are validated. Retrying the same event key does not re-apply its table transition. An on-site edge agent still needs to own the durable offline queue, reconnect/backoff policy, clock-drift handling, and camera health checks.

## Data and privacy boundaries

- No video or audio is uploaded or stored by this app. The zone editor is an illustrative canvas that stores polygons, not camera frames.
- No face recognition, facial templates, age/gender inference, or individual waiter ranking is present.
- The event API takes a server-side bearer secret. Never expose `TABLEWATCH_EDGE_TOKEN` to browser code.
- The sample workspace is not an authentication system. Before a pilot, add sign-in, role enforcement, restaurant-specific tenant resolution, access logs, and database policies; review backup, encryption, retention, deletion, guest/staff notices, and a restaurant data-processing agreement.
- Ask qualified Indian counsel to review the DPDP Act/Rules, amendments, notice, retention, and processor obligations before a paid installation. Product UI is not legal advice.

## Risks to close before a pilot

### Blockers

1. **No real vision pipeline:** there is no RTSP capture, person detector, tracker, polygon-to-track assignment, or CPU benchmark. Build it on recorded footage first, keep processing on-site, and confirm the exact detector/model licence before choosing it.
2. **No production identity/tenant security:** the demo uses one fixed tenant without sign-in. Add authenticated restaurant membership, role checks on every operation, and verified tenant isolation before any real customer data.
3. **Staff-vs-guest ambiguity:** crowded tables, occlusion, aprons, lighting, and guests changing seats can create missed waits and false alerts. Use a consented, distinct staff marker and measure precision/recall on labelled clips before tuning thresholds.
4. **No edge reliability layer:** no camera reconnection, durable local event queue, clock-drift correction, restart recovery, or health alerting is implemented.

### High priority

- A detected staff visit is only a proxy for service. Keep the attended/false-alert feedback and test false alerts per table per shift; never present the detector as proof of service quality.
- Telegram escalation is not connected. Add delivery receipts, idempotency, retry policy, manager escalation, and duplicate-alert tests before operating a live shift.
- Reports are seeded examples, not computed from a representative restaurant dataset. Derive averages, p90, attendance, turnover, cleaning delays, and response time from validated events before making recommendations.
- Blocked camera views, dim dinner lighting, event loss, repeated guest counts, and alert fatigue need a one-camera monitored pilot and explicit stop criteria.

## Suggested folder map

```text
src/
  app/
    api/
      dashboard/route.ts     # tenant-scoped dashboard read model
      alerts/[id]/route.ts   # attended / false-alert response
      events/route.ts        # authenticated, idempotent edge ingestion
      staffing/route.ts      # saved shift assumptions
      zones/route.ts         # saved table polygons
    page.tsx                 # mobile-first operations dashboard
    globals.css              # dashboard and floor-map styles
  db/
    index.ts                 # Drizzle/PostgreSQL client
    schema.ts                # restaurant, users, cameras, tables, shifts, events, alerts
  lib/
    demo-workspace.ts        # idempotent sample workspace seed
```

## Recommended build order

1. Replace the illustrative setup canvas with a local frame/video zone tool; persist seat and service polygons without sending video to the cloud.
2. Build the independent, pure Python table state machine and unit tests for brief occlusion, walking staff, seat changes, camera dropouts, and threshold transitions.
3. Add licensed CPU person detection/tracking and apron-colour classification; measure precision/recall on labelled clips and target 3–5 FPS on the stated laptop.
4. Implement the on-site durable queue and health/reconnect behavior, then connect the signed edge event API and Telegram delivery receipts.
5. Replace seeded metrics with validated event-derived reports, then add authentication, tenant isolation, access audit, and production privacy controls before the paid pilot.

The practical pilot promise remains **“no table gets forgotten”**—only if the monitored pilot catches at least 90% of real waits while keeping false alerts below one per table per shift. Staffing recommendations should remain suggestions, use hand-timed inputs first, and be reported by shift and zone rather than by individual.
