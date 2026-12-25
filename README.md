# VISION CREATION CRM — Vercel Deployment

## Deploy
1. Extract this ZIP.
2. In Vercel, choose **Add New → Project** and import the extracted folder/repository.
3. Select **Other** as the framework preset.
4. Leave Build Command and Output Directory blank (or use `.` as the output directory).
5. Deploy.

The application entry point is `index.html` in the project root.

## Important
This is the single-file browser demo version. It uses browser LocalStorage for data and demo-only front-end login. It is not a production multi-user system and does not include a live Supabase backend/auth integration. Avoid storing confidential business/customer data until a secure backend and server-side access controls are implemented.

External libraries are loaded from CDNs, so an internet connection is required for the Excel and chart features.
