# Mechanic Mitra — production-oriented website foundation

This is the first professional website codebase for Mechanic Mitra, built with Next.js 14, React and TypeScript.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this ZIP and open the project folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Run `npm run dev` and open http://localhost:3000.

## Included
- Responsive branded homepage.
- Service discovery page with location, vehicle and service inputs.
- Customer sign-in and account-type selection pages.
- Mechanic/workshop partner information page.
- Responsive mobile layout and reusable visual system.
- Environment-variable template for database, OAuth, maps, AI, storage and payments.

## Important current boundaries
This is a real source-code foundation, not a deployed or fully integrated marketplace. It intentionally does not show fake mechanics or pretend that Google login, AI photo analysis, global search, live GPS, payments or booking APIs are already working. Those require backend services, provider credentials, database migrations, and deployment configuration.

## Next engineering milestones
1. PostgreSQL schema + migrations and secure customer/mechanic authentication (Google OAuth).
2. Mechanic onboarding, document verification and service catalog APIs.
3. Global geocoding/place correction and real mechanic search using coordinates.
4. Booking lifecycle, quote approval, notifications and customer reviews.
5. Photo upload storage and server-side vision AI workflow.
6. Maps routing + consent-based mechanic GPS updates and live customer tracking.
7. Country-aware payments, admin tools, security hardening and deployment.

Never commit `.env.local` or provider secrets to source control.
