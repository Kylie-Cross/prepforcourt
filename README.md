# PrepForCourt

**Your case, organized.** A court-prep web app that helps self-represented people organize and prepare for family and civil court.

**Live site:** [prepforcourt.com](https://prepforcourt.com)

![PrepForCourt home page](screenshots/home-desktop.png)

## About

People handling their own family or civil court case often end up with court papers, dates, and notes scattered across folders, emails, and phones. PrepForCourt gives them one private place to keep court papers, dates, tasks, and people together, and to prepare questions for their attorney.

PrepForCourt is built for people carrying dependency, CPS, family court, and custody records. It is an organizer, not a lawyer, and it does not provide legal advice.

## Key features

- **One private place for your case.** Keep court papers, dates, tasks, and people together. Cases include a timeline, tasks, notes, and a list of people.
- **PDF upload and text search.** Upload PDFs, which stay in your account, and search the text. Suggestions from PDFs are shown for you to review before anything is saved.
- **Ask, with sources.** Ask answers from the current case's records only and is instructed to cite your documents, so you can open the cited file and page to check. If the records don't support an answer, it should say it cannot find one. AI answers are included on the Plus and Pro plans.
- **Facts labeled by source.** Information is labeled document verified, user reported, system generated, or unknown, so you can see what is known and what is not.
- **Local labels for six states.** Arizona, California, Kentucky, Nevada, Oregon, and Texas have local labels. Other states can still store your records.
- **Hearing preparation.** Plus and Pro include a hearing preparation pack assembled from the records you saved. Pro also pulls dates and possible contradiction flags from PDFs.
- **You own your records.** Export your data (a JSON download) and delete your records from Settings.
- **Privacy and security controls.** Private file storage and Postgres row-level security scoped to your account, downloads through an authenticated route, and optional authenticator-app sign-in.

## Plans

| Plan | Price | Highlights |
| --- | --- | --- |
| Free | $0 | 1 saved case, 100 PDFs, Ask lists excerpts from your records |
| Plus | $19/month | 5 saved cases, 1,000 PDFs, 100 AI answers/month, hearing preparation pack |
| Pro | $39/month | Unlimited cases and PDFs, 500 AI answers/month, hearing preparation pack, dates and possible contradiction flags from PDFs |

Paid plans can also be billed yearly. See [pricing](https://prepforcourt.com/pricing) for current details.

## Tech stack

- **Next.js** and **TypeScript** for the web app
- **Vercel** for hosting
- **Supabase** for Postgres, authentication, and private file storage, with row-level security
- **Stripe** for subscriptions
- **Resend** for email
- **OpenAI API** for AI answers

## My role

**Kylie Cross**, Founder & Product Lead, MCE Creations.

I lead PrepForCourt's product vision, feature design, user experience, pricing, and launch, and I built the app with AI-assisted development tools.

## Screenshots

| Home (desktop) | Home (mobile) |
| --- | --- |
| ![Home page on desktop](screenshots/home-desktop.png) | ![Home page on mobile](screenshots/home-mobile.png) |

| Plans (desktop) | Why Trust PrepForCourt (mobile) |
| --- | --- |
| ![Pricing page on desktop](screenshots/pricing-desktop.png) | ![Why Trust PrepForCourt page on mobile](screenshots/why-trust-mobile.png) |

![Security page on desktop](screenshots/security-desktop.png)

## Source code

The source code is private because PrepForCourt is a commercial product. I'm happy to give a walkthrough or demo on request.

## Disclaimer

PrepForCourt is not a lawyer, law firm, or legal service. It does not provide legal advice, legal strategy, or representation, and it cannot guarantee outcomes. Use it to organize information and prepare questions for your attorney.

---

© 2026 Kylie Cross / MCE Creations. All rights reserved.
