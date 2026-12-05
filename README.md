# Warfarin Tracker

**Work in progress.** This repository is a v1.2 preview of a single-patient Windows desktop app for recording daily warfarin doses, INR results, and regimen changes. A downloadable build is not available yet.

This software is for **records and reminders only**. It does **not** provide dosing advice. Always follow your doctor's instructions.

## Features

- **Home overview**: latest INR compared with the target range, total dose taken in the last 7 days, whether today has been logged, the current regimen, and an anticoagulant emergency card.
- **Daily log**: date, taken or missed, dose (including tablet-count shortcuts that convert to mg), time taken, vitamin K foods, alcohol, newly added medications, bleeding or other symptoms, and notes. Saving again on the same date overwrites that day's record.
- **INR records**: lab date, INR, optional PT, lab name, next test date, and the clinician's note. Each reading is flagged as below, within, or above the target range, and a trend chart draws the values against a green target band.
- **Regimen history**: each clinician-directed change is stored as a new entry (description, weekly dose, reason, and prescriber), so adjustments stay visible over time.
- **Follow-up report**: export a printable HTML report for a clinic visit, export all records as CSV, or back up the local database.

## Data

All data stays on this computer, in a `warfarin_data.db` file next to the program. The app does not connect to the network or upload records. This is a single-patient edition (one profile on one computer).

## Medical disclaimer

This software is for records and reminders only. It does not provide dosing advice. Any dose change must follow your doctor's instructions. In-range / low / high INR flags only compare a reading with the target range you entered from your clinician. If you have heavy bleeding, vomiting blood, black stools, a severe headache, or other urgent symptoms, seek medical care immediately; do not wait for an in-app prompt.

Screenshots in this repository use clearly labeled **demo data**, not a real patient's records.

## Screenshots

Home overview (`首页概览`):

![Home overview](docs/screenshots/home-overview.png)

Daily log (`每日记录`):

![Daily log](docs/screenshots/daily-log.png)

INR records and trend chart (`INR 记录`):

![INR trend](docs/screenshots/inr-trend.png)

Regimen history (`服药方案`):

![Regimen](docs/screenshots/regimen.png)

Follow-up report export (`复诊报告`):

![Follow-up report](docs/screenshots/followup-report.png)

Patient profile dialog:

![Patient profile](docs/screenshots/profile-dialog.png)

## What's next

A WeChat mini-program and an iOS version are planned, using the same data model.

## Source

This project is closed source. The repository provides a product description and screenshots only; it does **not** include program source.

## License / 版权

Copyright © 2026 lrz199911-coder. All rights reserved. 版权所有，保留所有权利。

Free for personal, non-commercial evaluation only. Redistribution, modification, reverse engineering and commercial use are prohibited without written permission. See [LICENSE](LICENSE).
