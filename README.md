# ShiftLink

**Smart Shift Handover & Workplace Communication Platform**

ShiftLink is an independent prototype exploring a simple problem: important information can get lost when one work shift hands over to the next.

> This is a demonstration project. It is not affiliated with, approved by, or connected to GTT, Gonser Group, or any other company. All sample records are fictional. Do not add real employee, production, or confidential company information.

## Prototype features

- Overview of open, in-progress, and completed notes.
- Shift handover log with status filters.
- Add a note with an area and priority.
- Supervisor/management demo actions to update a note's status.
- Activity log.
- Arabic and English interface.
- Responsive layout for desktop and mobile.
- Local demo interactions; no account or server is connected.

## Run it

Open `index.html` in a browser, or publish the repository with GitHub Pages / another static hosting provider.

## Important limitations

This first version is a front-end prototype. Notes are held in browser memory and are not shared between devices or users. It does not yet include authentication, a database, real-time updates, access control, or production integrations. Those features need a secure backend and proper authorization before any real workplace use.

## Suggested next milestone

Design the backend data model and permissions for three roles:
- **Worker:** create and view relevant handover notes.
- **Supervisor:** review notes and update their status.
- **Management:** view high-level operational summaries.

Build and test with fictional data first. Obtain explicit company approval before any pilot involving a real workplace.

## Deployment

This project is published with Cloudflare Pages from the `main` branch.
