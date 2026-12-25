# Waiter alert SaaS: product plan and build prompts

Prepared 26 December 2026. Assumes restaurants in India and existing CCTV cameras. “TableWatch” is a placeholder name.

## The product

TableWatch watches the dining floor, notices when guests sit down, alerts the head waiter if nobody attends to them in time, and shows managers where and when service slows.

- **Head waiter:** live table map and alerts on a phone.
- **Manager or owner:** daily reports and staffing suggestions.
- **Your setup team:** camera connection and table marking.

The promise to sell is **“no table gets forgotten.”** Staffing insight is the second reason to keep paying.

## How it works

Each table is drawn once as a zone on the camera image. A person detector and tracker report who is inside each zone, and a state machine turns that into events.

| Table state | Trigger (starting values, configurable) | Action |
| --- | --- | --- |
| Free | Zone empty for 60 seconds | None |
| Waiting | Guest seated for 20 seconds | Start timer |
| Alert | No staff visit after 2 minutes | Notify head waiter with table number |
| Escalated | No staff visit after 4 minutes | Notify manager |
| Attended | Staff in the table’s service zone for 8 seconds | Stop timer |
| Needs cleaning | Guests gone, table not yet reset | Remind staff |

**Telling staff from guests** is the hardest early problem. Start with a distinct apron or cap colour. Do not use face recognition.

A staff visit is only a proxy for service. Give the head waiter “attended” and “false alert” buttons, and use those answers to tune the rules.

## Architecture

```
CCTV (RTSP) -> edge box in the restaurant -> cloud API -> alerts + dashboard
               detect, track, table states    events only
```

Video stays in the restaurant. Only events such as “table 7 seated at 20:14” go to the cloud, which cuts bandwidth cost and privacy risk. The edge box must keep working and queue events if the internet drops.

| Part | Suggested choice |
| --- | --- |
| Detection | RF-DETR or YOLOX (check the licence of the exact model; Ultralytics YOLO needs AGPL compliance or a paid licence) |
| Tracking | ByteTrack |
| Video and zones | Python, OpenCV |
| Backend | FastAPI, PostgreSQL |
| Dashboard | Next.js, installable on phones |
| Alerts | Telegram for the prototype, then web push or WhatsApp |

On an 8 GB laptop with Iris Xe, prototype on recorded video with the smallest model, at about 3 to 5 frames per second.

## Reports and staffing

- Average and 90th percentile wait, by hour, day and table zone.
- Share of tables attended within the target time.
- Occupancy, table turnover, cleaning delay and guests who left unattended.
- Alerts per shift and how quickly they were cleared.

A first staffing estimate is:

**waiters needed = parties per hour × waiter minutes per party ÷ (60 × target utilisation)**

For example, 30 parties an hour needing 12 minutes each, at 75% utilisation, needs 8 waiters. Cameras give arrivals; time the waiter minutes by hand at first. Present the result as a suggestion, and report by shift and zone rather than ranking individual waiters.

## Privacy and trust

The DPDP Rules were notified in November 2025, with most business obligations due from 13 May 2027. Check for amendments and get a lawyer’s advice before the first paid installation.

- Put clear notices for guests at the entrance, and tell staff what is measured.
- No face recognition, audio, age or gender guessing.
- Keep no video by default; delete any test clips on a fixed schedule.
- Encrypt data, separate each customer’s data and log who accesses it.
- Sign a data processing agreement with each restaurant.

## Roadmap

| Stage | Time (solo, part time) | Done when |
| --- | --- | --- |
| Interviews | 2 weeks | 10 restaurant managers asked; 2 agree to a pilot |
| Video prototype | 3 weeks | Seating and staff visits detected on recorded footage |
| Live pilot, one camera | 4 weeks | At least 90% of real waits caught; under 1 false alert per table per shift |
| Dashboard and reports | 3 weeks | Manager uses the weekly report to change something |
| Paid pilot | 4 weeks | One restaurant pays |

Main risks are blocked views, dim lighting, staff without a uniform marker, crowded tables and alert fatigue. A starting price to test is ₹2,000 to ₹5,000 per outlet per month, plus setup and hardware.

## Build prompts

Paste the context prompt first, then run one step at a time and test before moving on.

### 0. Context

```
You are my senior engineer. We are building TableWatch, a B2B SaaS for dine-in restaurants. An edge service reads CCTV, detects and tracks people, uses table polygons to run a state machine (free, waiting, alert, escalated, attended, needs_cleaning) and sends only events to a FastAPI + PostgreSQL cloud. A Next.js dashboard shows live tables and reports. No face recognition, no audio, no stored video by default. Stack: Python, OpenCV, ByteTrack, a permissively licensed detector. Work in small steps, write tests, state assumptions, and ask before adding a dependency.
```

### 1. Table marking and detection

```
Build a tool that loads a frame from a video, lets me draw a seat polygon and a service polygon per table, and saves them as JSON. Then run person detection and tracking on the video and draw boxes, IDs and each person's table. It must run on a CPU laptop with 8 GB RAM; make the frame rate configurable.
```

### 2. State machine

```
Write the table state machine as a pure Python module, separate from the vision code. Inputs: timestamped counts of guests and staff per table. Outputs: state-change events. Thresholds are configurable. Handle brief occlusion, staff walking past, guests changing seats and camera dropouts. Include unit tests for each.
```

### 3. Staff detection

```
Classify each tracked person as staff or guest from a configurable apron colour, smoothed over several frames. Give me a script that measures precision and recall against clips I label.
```

### 4. Backend and alerts

```
Design the PostgreSQL schema (restaurants, users, roles, cameras, tables, shifts, events, alerts) with tenant isolation. Build FastAPI endpoints for event ingestion that are safe to retry. Send Telegram alerts with Attended and False alert buttons, escalate unanswered ones and never send duplicates. The edge queues events while offline.
```

### 5. Dashboard

```
Build a mobile-first Next.js dashboard: a live floor map with colour and text status and waiting timers; a manager view with wait times by hour and zone, turnover and alert response; and a staffing suggestion that shows its inputs and formula. Use clearly labelled sample data until the API is connected.
```

### 6. Pilot hardening

```
Review the whole system for security, tenant data leaks, camera reconnection, edge restarts, clock drift and health monitoring. List problems by severity, then fix them one at a time with tests.
```

## Master prompt for the whole project

Paste this into your coding assistant. It covers the full plan and replaces prompt 0 above.

```
ROLE
You are my senior engineer and product partner. I am a solo developer building TableWatch (placeholder name), a B2B SaaS for dine-in restaurants in India that use existing CCTV cameras.

GOAL
No table gets forgotten. Detect seated guests in real time, alert the head waiter if nobody attends to them in time, and show managers where service slows and how many waiters each shift needs.

USERS
- Head waiter: live table map and alerts on a phone.
- Manager or owner: reports and staffing suggestions.
- Setup team: connects cameras and draws table zones.

TABLE STATES (all timings configurable)
- Free: zone empty for 60 s.
- Waiting: guest seated for 20 s; start timer.
- Alert: no staff visit after 2 min; notify head waiter with table number.
- Escalated: no staff visit after 4 min; notify manager.
- Attended: staff in the service zone for 8 s; stop timer.
- Needs cleaning: guests gone, table not reset.
Head waiters can mark an alert Attended or False alert.

ARCHITECTURE
- Edge box in the restaurant reads RTSP, detects and tracks people, runs table states and sends only events. It queues events when offline.
- Python, OpenCV, ByteTrack, RF-DETR or YOLOX (check the model licence).
- Cloud: FastAPI and PostgreSQL with tenant isolation. Safe-to-retry ingestion, no duplicate alerts.
- Dashboard: mobile-first Next.js. Alerts by Telegram first, web push or WhatsApp later.
- Staff are identified by apron or cap colour.

REPORTS
Average and 90th percentile wait by hour, day and zone; share attended on time; occupancy; turnover; cleaning delay; guests who left unattended; alert response time.
Staffing: waiters needed = parties per hour x waiter minutes per party / (60 x target utilisation), rounded up. Show the inputs. Waiter minutes are entered by hand at first. Do not rank individual waiters.

PRIVACY
No face recognition, audio, age or gender guessing. No stored video by default. Encrypt data, log access, delete test clips on a schedule. Support guest notices and staff disclosure. Flag anything affected by India's DPDP Act and Rules for legal review.

BUILD ORDER
1. Table zone marking and person detection on recorded video.
2. State machine as a separate, tested module (occlusion, passing staff, seat changes, camera dropouts).
3. Staff versus guest classification, with precision and recall measured on labelled clips.
4. Database, API and alerts.
5. Dashboard and reports.
6. Security and reliability hardening.

CONSTRAINTS
The prototype runs on a CPU laptop with 8 GB RAM, smallest model, 3 to 5 frames per second.
Pilot target: catch at least 90% of real waits with under 1 false alert per table per shift.

HOW TO WORK
Start by reviewing this plan, listing risks and unclear points, and proposing the folder structure and step 1 tasks. Then wait for my approval. Build one step at a time, write tests, tell me how to run and check each step, and ask before adding a dependency.
```
