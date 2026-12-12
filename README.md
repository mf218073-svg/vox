🎟️ VOX Premium Ticket Monitor

An automated Python bot designed to monitor Premium seat availability on VOX Cinemas Egypt.

🎬 Booking Details

* Movie: Dune: Part Three
* Cinema: City Centre Almaza
* Format: IMAX
* Date: Friday, December 18, 2026
* Showtime: 4:00 PM
* Seat Category: Premium

⚙️ Features

* Checks ticket availability every 5 minutes.
* Starts a fresh booking session for each check.
* Monitors Premium seats only.
* Sends email notifications when potential available seats are detected.
* Uses Playwright for browser automation.
* Runs automatically through GitHub Actions.

🛠️ Requirements

* Python 3.11+
* Playwright
* Chromium browser
* Gmail account for notifications

📦 Installation

Install dependencies:

pip install -r requirements.txt
playwright install chromium

🔐 GitHub Secrets

Configure the following secrets in:

Settings → Secrets and variables → Actions

Secret	Description
EMAIL_FROM	Sender Gmail address
EMAIL_PASSWORD	Gmail App Password
EMAIL_TO	Notification recipient

🚀 Automated Monitoring

GitHub Actions is configured to run the monitoring script every 5 minutes.

Workflow file:

.github/workflows/monitor.yml

📧 Notifications

When potential Premium seat availability is detected, the bot sends an email containing the booking link.

⚠️ Important Notes

* Booking sessions may expire and must be restarted.
* Seat availability detection must be verified against the actual VOX seat-map page.
* GitHub Actions schedules may be delayed during high server load.
* This project does not automatically purchase or reserve tickets.

📌 Project Status

Under development and testing.

⸻

VOX Premium Monitor | Python + Playwright + GitHub Actions