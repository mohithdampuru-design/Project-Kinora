# Project-Kinora

Kinora is a personal and family organising app for tasks, reminders, documents, expenses and shared plans. It includes a unified dashboard, family collaboration and a guest mode with three uses per feature. Built by **Team Phoenix Forge**.

## Try the working prototype

- **[Open Kinora](https://kinora-family-life-hub.mohithdampuru.chatgpt.site/)**
- **[Explore the guest dashboard](https://kinora-family-life-hub.mohithdampuru.chatgpt.site/guest)** — no registration required.

From the home page, select **Get Started**, watch the introduction, then choose **Continue as a Guest**, **Create Account** or **Login**. The direct guest link opens the dashboard immediately.

## Download the complete source code

**[Download Kinora source code — ZIP](https://github.com/mohithdampuru-design/Project-Kinora/raw/refs/heads/main/Kinora-Complete-Source-2026-11-28.zip)**

The archive contains the HTML, CSS, browser JavaScript, backend APIs, database migrations, images and video assets, tests, and setup instructions. Extract it and open its `README.md`. The source is currently supplied as a ZIP rather than unpacked repository folders.

The exported package built successfully and passed **139 automated tests**. Real API keys, private environment settings and live user data are excluded. Keep the third-party notices in `web/vendor/`.

## Main features

- Overview dashboard with highlighted navigation, a live local clock and a guided walkthrough.
- Daily tasks, completion tracking, streaks, goals and habits.
- Personal reminders with acknowledgement and calendar export.
- Family plans with owners, deadlines and progress status.
- Document uploads, organisation, supported document-text search and sharing controls.
- Income and expense tracking, monthly savings targets and visual reports.
- Invitation-based family space, chat, reminder requests and expense splitting.
- Journals, memories, time capsules, camera diary and selected offline functions.
- Email-and-password accounts and email password recovery through Brevo.

## Guest mode

Guests can explore the same dashboard with three uses per feature. Remaining uses are displayed; further changes prompt account creation. Guest changes stay in that browser. Family interactions are simulated and do not send information to other people. Guest uploads last until reload, and guest records do not automatically transfer to a registered account. Use sample information while trying it.

## Run the source locally

Use **Node.js 22.13 or newer**; Node 24 is recommended. After extracting the source ZIP, open a terminal in its folder and run:

```sh
node scripts/build.mjs
node scripts/dev-family.mjs --anonymous
```

Open **http://127.0.0.1:8774/guest** for the guest dashboard, or **http://127.0.0.1:8774/** for the introduction. Stop the preview with Ctrl+C. No package installation is needed for this bundled preview.

If npm is installed, run the tests with `npm test`. The local server uses synthetic fixtures and disposable in-memory database and upload storage. Restarting it removes those preview accounts and records; guest browser data is separate and may persist. Do not use this preview server for production.

A separate production deployment needs a Worker-compatible runtime, its own database and object storage, hosting identity and private service configuration. The ZIP includes setup notes and empty `.env.example` fields. GitHub Pages alone cannot run the backend. Never commit real API keys or private environment files.

## Current limitations

- Kinora’s own reminder sound requires the page to remain running. Calendar alerts depend on setup in the user’s calendar app. A powered-off phone cannot ring.
- Offline support covers selected local functions, not the complete cloud application.
- Camera and location features depend on device permissions and browser support.
- SMS verification needs a separate provider connection. A new deployment also needs its own Brevo key and verified sender for email recovery.
- Documents and plans are separate records; documents are not automatically attached to plans.

## Development and licence

ChatGPT/Codex assisted with development. The team should explain its contributions, dependencies, working features and limitations during review. See [LICENSE](LICENSE) for the repository licence and retain the included third-party attribution notices.
