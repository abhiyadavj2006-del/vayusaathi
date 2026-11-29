# VayuSaathi — Ward-Level Smog Response System for Gurugram

**SustainX Track-2 (Great Lakes Gurgaon) · Team abhiyadavj2006**

VayuSaathi is a working prototype of an AI-powered smog response system that tells
civic bodies where air pollution will spike next, what is driving it locally, and
what to do about it — ward by ward, instead of one blanket ban for the whole region.

## Live demo

Open `index.html` in any browser — no build step, no backend, no install.
(Publish this repo with GitHub Pages from the `main` branch and the same file is
the live demo.)

## What the dashboard does

- **Forecast** — pick one of 8 Gurugram zones and see the 24h / 48h / 72h AQI
  forecast with a chart, the likely dominant local source and a confidence level.
- **Civic Action Plan** — a daily SOP checklist auto-generated from the forecast
  GRAP stage (water sprinkling, mechanised sweeping, anti-smog guns, inspections),
  with ward, timings and responsible department. Tick a task when the field team
  closes it — the log records it (session only, nothing is saved or sent).
- **Citizen Alerts** — ward alert cards with a health advisory per CPCB category,
  plus a Hindi SMS / IVR alert preview for people without smartphones.
- **Data Inputs** — the 8 inputs the system needs (official stations, low-cost
  sensors, IITM forecasts, IMD weather, satellite fire data, traffic speeds,
  construction permits, citizen complaints).

## Honesty note — please read

**Every AQI / forecast number in this prototype is DEMO / SAMPLE data**, typed in
by hand for this student prototype. There is **no live data source** connected —
these are NOT real measurements. The CPCB AQI categories and GRAP stages used to
classify the numbers are the real, official scales:

- CPCB AQI: Good 0–50, Satisfactory 51–100, Moderate 101–200, Poor 201–300,
  Very Poor 301–400, Severe 401–500.
- GRAP (CAQM): Stage I Poor 201–300, Stage II Very Poor 301–400,
  Stage III Severe 401–450, Stage IV Severe+ above 450.

No users, no traction and no results are claimed anywhere in this project.

## Tech

Plain HTML, CSS and JavaScript in a single file. No frameworks, no server,
no data leaves the browser.

## Team abhiyadavj2006

- Abhi Yadav (leader)
- Piyush Giri
- Himratna Patel
- Tejasvi Yadav

Built with help from Muse (AI assistant) for drafting and building. The design
decisions, the Gurugram diagnosis and the cost estimate are the team's own work.
