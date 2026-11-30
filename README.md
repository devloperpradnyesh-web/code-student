# Codeforge Student Coding Platform

Codeforge is a MERN coding practice platform with JWT authentication, an admin problem editor, a student leaderboard, and Judge0-backed execution. Submitted code is sent to Judge0; it is never evaluated directly by the Express server.

## Requirements

- Node.js 20 or newer and npm
- MongoDB running locally, or a MongoDB connection string
- Internet access to Judge0 CE for code execution (the public endpoint works without an API key)

## Configure the server

From the workspace root, copy the example environment file and edit it:

```powershell
Copy-Item server\.env.example server\.env
```

Set `MONGODB_URI`, a random `JWT_SECRET` of at least 32 characters, and `CLIENT_URL`. Set `FIREBASE_PROJECT_ID` to your Firebase project's ID to enable Google sign-in; leave it empty to keep the rest of the API usable without Google authentication.

### Configure password-reset email

Forgot-password requests remain unavailable until SMTP is configured. Set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, and `SMTP_SECURE=false|true` in `server/.env`. Set `APP_URL` (recommended) or `CLIENT_URL` to the public frontend origin used to build reset links. A `SMTP_SECURE=true` connection uses implicit TLS; otherwise Nodemailer uses the configured SMTP port and STARTTLS when supported. Keep every value server-side. The app never claims an email was sent unless Nodemailer accepts the delivery; without SMTP configuration it returns HTTP 503.

Google-linked accounts can also request a reset email to set a Codeforge password. This adds email/password sign-in without changing their Google sign-in.

### Configure Firebase Google sign-in

1. Create a Firebase project and register a Web app in the Firebase console.
2. In **Authentication → Sign-in method**, enable the **Google** provider. In **Authentication → Settings → Authorized domains**, ensure `localhost` is present for local development.
3. Copy `client\.env.example` to `client\.env.local`, then fill in the web app's `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, and `VITE_FIREBASE_APP_ID`.
4. Set the same project ID as `FIREBASE_PROJECT_ID` in `server\.env`.
5. Restart the Vite client and API after changing either `.env` file.

The client signs in through Firebase's Google popup and sends the Firebase ID token to the API. The API verifies its signature, expiration, Google provider, and verified email using Firebase Admin before issuing the platform JWT. No service-account private key or Google OAuth client secret is needed by this app.

The online compiler loads every executable language offered by the configured Judge0 service. The default `https://ce.judge0.com` endpoint needs no key; for RapidAPI or a private Judge0 instance, set `JUDGE0_API_URL` and any required `JUDGE0_API_KEY` / `JUDGE0_API_HOST` values.

The AI mentor is available in rule-based fallback mode without an AI key. For Gemini, set `AI_PROVIDER=gemini` and `GEMINI_API_KEY` in `server\.env`; for OpenAI, set `AI_PROVIDER=openai` and `OPENAI_API_KEY`. Keep these keys server-side—do not put them in a `VITE_` variable.

The local API defaults to port `5001` and the Vite client runs on port `5174`, avoiding the ports used by the existing project. `CLIENT_URL` accepts a comma-separated list; the example allows both `localhost` and `127.0.0.1` during development.

## Install, seed, and run

Open three PowerShell terminals at the workspace root.

**Terminal 1 — install and seed once:**

```powershell
Set-Location server
npm install
Set-Location ..\client
npm install
Set-Location ..\server
npm run seed
```

The seeder clears the users, problems, and submissions in the configured platform database before adding the demo data. Do not run it against a database containing data you need.

**Terminal 2 — API:**

```powershell
Set-Location server
npm run dev
```

**Terminal 3 — web app:**

```powershell
Set-Location client
npm run dev
```

Open `http://localhost:5174`. The API health check is at `http://localhost:5001/api/health`.

## Demo accounts

- Admin: `admin@codeplatform.com` / `Admin@123`
- Student: `student@codeplatform.com` / `Student@123`

These are development-only credentials. Change them or remove the demo accounts before deploying.

## Features

- Student registration and sign-in with hashed passwords and signed JWTs
- Problem practice, compiler, leaderboard, profile, and project pages require signing in; unauthenticated visitors are sent to the login page
- Firebase Google sign-in with server-verified ID tokens and verified-email account linking
- Browser-based compiler with live Judge0 language catalog, standard input, and output console
- AI coding mentor with editor-aware hints, error explanations, complexity guidance, and student doubt chat
- Admin-only problem creation with stdin/stdout templates for C++, Java, Python, and JavaScript
- Three seeded DSA challenges with sample and hidden test cases
- Sample-only Run Code and full-case Submit flows, with execution rate limiting
- Hidden test data is never returned by problem endpoints or submission responses
- Problem search and difficulty filters, points, solved progress, streaks, and leaderboard
- Monaco editor with per-problem/per-language local drafts

The Judge0 language IDs are C++ `54`, Java `62`, Python `71`, and JavaScript `63`.

## Student Vercel hosting and deployment

The student project area is available at **My projects** after sign-in. The website builder automatically saves edits to the student's MongoDB project and to a server-side folder at `server/storage/projects/<project-id>`. **Choose folder** accepts static HTML/CSS/JavaScript sites and source folders for Vite, Create React App, and Next.js (root `index.html` for Vite, `public/index.html` for Create React App, and the normal `app/` or `pages/` tree for Next.js; `node_modules` and environment files are excluded). Projects are limited to 250 imported files / 8 MB. The backend uploads actual file bytes to Vercel's file API, then creates a production deployment referencing those uploaded files. Vercel performs supported React builds in its own build environment; the API does not install student packages or execute project code. Each project is isolated in its own Vercel project. Deployment status, errors, and logs come from Vercel; the app only marks a project live after Vercel reports `READY`. Students can deploy or update from the dashboard, preview static projects in the sandbox (React previews use the published Vercel URL), copy and share live HTTPS URLs, or unpublish.

Signed-in compiler and problem-workspace drafts are automatically synchronized to the student's account and restored across devices. Each saved task also gets its own source folder under `server/storage/student-work/<student-id>/` (compiler language drafts and problem/language drafts are kept separate). Signed-out drafts remain in browser storage. These programming-language drafts are saved work, not deployable websites; only a static website project can be published.

To enable real publishing, create a Vercel access token with permission to create projects, upload deployment files, create deployments, read deployment status/logs, manage domains, and delete projects. Set `VERCEL_TOKEN` in `server/.env`; for a team account, also set `VERCEL_TEAM_ID`. Keep both values on the server and restart the API after configuration. If no Vercel token is present, project saving and local preview remain available and publish requests return a configuration error; no live URL or success state is fabricated. A successful Vercel deployment receives its real HTTPS URL from Vercel. Custom domains additionally require ownership and DNS setup.

Students can enter a custom domain in the project editor before publishing or connect one after the first publish. The domain must belong to the student, be accepted by the configured Vercel account, and have the DNS records Vercel displays configured at its registrar. Use **Check DNS** after making those changes. The platform only reports the custom domain as ready when Vercel's domain configuration confirms it; otherwise the generated Vercel deployment URL remains the public URL.

Admin deployment controls are at **Deployments**. The default student policy allows up to three published projects and can be changed per student there. The usage total shown is the deployment payload bytes recorded by this app, not Vercel account billing or bandwidth usage. Administrators can suspend publication, view Vercel deployment events, change student limits, and remove provider projects.

Published projects receive a title, description, Google verification meta tag when supplied, a crawlable `robots.txt`, and a sitemap when Vercel returns a verified project domain. Google Search Console ownership verification and sitemap submission remain actions in Search Console; search indexing is subject to Google's eligibility and crawl decisions. The platform does not promise indexing or ranking.

## Student Netlify website deployment

Students can open **Deploy My Website** in the existing dashboard to upload HTML, CSS, JavaScript, or one ZIP archive. Uploads are restricted to static website files, 250 files, and 8 MB total after ZIP extraction. ZIP paths are validated, symbolic links and unsafe entries are rejected, and a root `index.html` is required. Each student is assigned a separate Netlify site; a redeploy updates only that student's site. The app saves the latest validated files privately for redeployment and stores deployment status/history in MongoDB.

To enable real publishing, create a Netlify personal access token with permission to manage sites and deployments, then set `NETLIFY_AUTH_TOKEN` in `server/.env` and restart the API. The token is used only by the backend and must never be placed in a `VITE_` variable or browser code. Students can upload and validate files before the token is configured, but the app will not report a deployment or show a live URL unless Netlify reports that deployment as ready and returns a valid HTTPS `*.netlify.app` URL. Deployments use Netlify's official file-digest API. Netlify's API rate limits also apply.

Administrators can review each student's latest status, live URL, failed deployment details, and recent history from the existing **Deployments** panel. They can set per-student Netlify deployment limits (per rolling 30 days), retry the latest failed deployment, or delete a Netlify site after confirmation; deletion retains the app's deployment history. Websites open in a new browser tab and use normal HTTPS web standards, including Google Chrome compatibility.
