# ChanakyaDesk (free, static site)

Mock tests for English, Reasoning, GS, CSAT, Quantitative Aptitude, Current Affairs & GK and Mathematical Abilities.
50 questions • 90 minutes • 100% free • Google-only sign-in • no server needed.

## Your logo
`logo.png` is the full ChanakyaDesk logo (emblem + wordmark) and `logo-mark.png` is the emblem only, used for small spots. To change the logo, overwrite these two files (keep the names).
It is used in: browser tab icon, loading splash, top bar, home hero, login card, dashboard header, exam bar, result page, popups, footer, and as a faint watermark on Home, Dashboard, Exam and Results pages.

## Host it
Upload the whole folder (index.html + logo.png) to GitHub Pages, Netlify, Cloudflare Pages or Vercel.

## Google sign-in (required – there is no demo login)
1. Google Cloud Console -> Credentials -> Create OAuth client ID -> Web application.
2. Add your site URL (for example https://yourname.github.io) under Authorized JavaScript origins.
3. Paste the Client ID into `GOOGLE_CLIENT_ID` near the top of the script in `index.html`.
Until then, the Google button shows a "not set up yet" message. Accounts and history are stored in each user's browser.

## No-repeat questions
Every question a user has seen is remembered (per Google account, per subject, in the browser) and never served again.
Tested pool sizes (50 questions per test): Current Affairs & GK 18+ tests, General Studies 16+, English 12+, Reasoning 35+, and 60+ for CSAT, Quant and Maths (generated from random numbers).
Clearing browser data resets the memory.
