# Alumni Connect

Responsive React/Vite alumni community portal.

## Features
- Public searchable **synthetic** alumni directory (100 demo entries) across all 11 headings, including serial number and non-dialable dummy contact numbers. Batch, profession and location filters.
- News & achievements, planned meetings/activities, notices, membership application preview, management contact placeholder.
- Mobile-responsive interface with accessible labels and navigation.

## Privacy and production readiness
- All member profiles are **fictional**, loaded from the original synthetic CSV and stored in `src/alumni.json`.
- Only clearly marked non-dialable synthetic contact numbers are exposed. Never replace them with real contact numbers in this public data file. Real member contact information must require login, explicit consent and appropriate access controls.
- Membership form currently performs **client-side validation only**. It does not transmit/store data or send messages. Add a managed database, spam protection, privacy policy, consent records, authentication, audit logs and admin approval workflow before using for actual membership applications.
- Achievements/events/notices are **clearly labelled sample/planned**, not real events or verified member accomplishments.
- Management details are placeholders pending confirmation.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

Deploy on Vercel using framework preset Vite, build command `npm run build`, output directory `dist`.
