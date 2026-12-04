# B$P Constraction ERP — Project Folder

## Folder Structure
```text
bp-constraction-erp/
├── index.html
├── manifest.webmanifest
├── sw.js
├── README.md
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── apple-touch-icon.png
```

## Quick Deployment Steps
1. Extract this ZIP folder to your local machine or hosting provider.
2. Host over **HTTPS** (e.g., Vercel, Netlify, Cloudflare Pages, or GitHub Pages).
3. Ensure the `bp_app_state` table exists in Supabase and the `manage-supervisor-auth` Edge Function is deployed.
4. Sign in with Owner credentials first to seed the shared cloud state.
