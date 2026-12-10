# LeadBack

LeadBack is a lightweight CRM for managing enquiries, sales stages, customer follow-ups and team activity.

## Live website

- Russian: https://leadback-ochre.vercel.app/
- English: https://leadback-ochre.vercel.app/en/

## Stack

- Static HTML, CSS and JavaScript frontend
- Supabase Auth and Postgres database
- Supabase Row Level Security for organization-scoped data access
- Vercel hosting with GitHub deployment integration

## Main files

- `index.html` — Russian landing page and CRM workspace
- `en/index.html` — English landing page and contact form
- `favicon.svg` — site icon
- `404.html` — branded not-found page
- `robots.txt` and `sitemap.xml` — search engine discovery

## CRM capabilities in the current frontend

- Email/password registration and login
- Password recovery
- Organization-scoped lead list
- Lead creation and editing
- Lead source, estimated value and currency
- Sales stages: new, in progress, thinking, returned, won and lost
- Customer notes and activity history
- Follow-up tasks and due dates
- Basic sales analytics
- Organization member visibility

## Deployment

The `main` branch is connected to the Vercel project `leadback`. Merges to `main` are deployed by the Vercel Git integration.

## Configuration notes

The frontend uses the Supabase project URL and a publishable key. Publishable keys are intended for browser use; never place a Supabase service-role or secret key in frontend code.

Authentication, database access and organization isolation must be enforced by Supabase policies and server-side functions, not by frontend checks alone.

## Before commercial launch

- Complete and review the privacy notice and terms with the operator's legal details.
- Confirm the final commercial pricing and subscription/payment workflow.
- Run end-to-end tests with at least two separate customer accounts.
- Verify email confirmation, password recovery redirect URLs and production email delivery.
- Verify the Telegram webhook and notification path independently.
