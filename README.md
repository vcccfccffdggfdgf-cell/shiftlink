# ShiftLink

**Smart shift handover & workplace communication platform**

ShiftLink is an independent prototype for documenting workplace issues and making shift handovers clearer. It is not affiliated with, approved by, or connected to any company. All sample records are fictional.

## Current demo capabilities

- Overview with calculated open, in-progress, completed, and handover-readiness metrics.
- Handover center with search, status, priority, department, and sort controls.
- Record details modal with metadata and activity history.
- Create and validate new handover records.
- Supervisor and management demo roles can change status; worker demo role is read-only for status changes.
- Chronological activity log for record creation and status changes.
- Arabic, English, and French interface with RTL/LTR layout switching.
- Responsive desktop, tablet, and Android-friendly mobile layouts.
- Local persistence using `localStorage`, including language and demo-role preferences.
- Escaped user-generated text and reduced-motion support.

## Run it

Open `index.html` directly, or serve the folder with any static server:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Important limitations

This remains a front-end demonstration. Records are stored only in the current browser and are not shared between devices or users. There is no real authentication, server-side authorization, database, real-time synchronization, audit-grade history, or production integration. The role switcher is explicitly a demo control and must not be treated as security.

Before any real workplace pilot, add a secure backend, server-enforced permissions, authenticated users, a database, backups, and an approved data-retention policy. Do not enter confidential company or employee information into this demo.

## Deployment

The project is configured as a static site and is published through Cloudflare Pages from the `main` branch. Any backend or authentication work should be introduced server-side without exposing credentials in frontend files.
