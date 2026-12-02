# SchoolStarter


**One form. Every school. A fair chance to every child.**

SchoolStarter is a unified admission platform (website and mobile-ready app) for **Nursery to Class 1**. Parents register once, rank the government and private schools they want in a preference list, and every application is scored on the same open **100-point scale**, so each child gets an equal chance.

> **Status:** working prototype for demonstration. It is not an official Government of NCT of Delhi website, and all school data, distances, cut-offs and applicant lists are simulated.

## The problem

- Parents fill a separate form for every school.
- Each school sets its own criteria and points, so chances can't be compared.
- Factors such as distance, siblings and alumni links can outweigh a child's need.
- Parents often don't know their child's rank until lists are released.
- Several rounds of merit lists and waiting lists drag on for weeks.
- Fake and duplicate applications make it harder for genuine families.
- School details (fees, curriculum, seats) are scattered across many sites.

## The solution

- **Register once:** one profile for the child and parent, reused for every school.
- **Find schools:** search and filter all government and private schools by type, curriculum, fee and area, with a detail page for each.
- **Siblings:** add more than one child, each with their own profile, documents and preference list.
- **Documents:** upload the child's Aadhaar card, birth certificate and address proof. Every claimed eligibility point needs a supporting document.
- **Rank choices:** build a preference list and reorder it.
- **Fair result:** a 100-point score with a breakdown, the child's rank in each school, and a downloadable-style provisional merit list with anonymised applicant IDs. Ties at the cut-off are settled by a public lottery.
- **Notices:** an "Admissions start 1 December" banner on every page, and a result timeline before results are published.

## The 100-point system

Points reward need and fairness only. **Sibling-in-school and alumni-parent points are intentionally excluded.**

| Criterion | Points | Proof required |
|---|---|---|
| Distance from home | 30 | Address proof |
| EWS / Disadvantaged Group | 20 | Income or caste certificate |
| Child with special needs (CWSN) | 15 | Disability certificate |
| Girl child | 10 | Birth certificate |
| Single parent / orphan | 10 | Death certificate, court order or orphan certificate |
| Ward of armed forces / police martyr | 5 | Service or martyr certificate |
| Parent with disability | 5 | Parent's disability certificate |
| First-generation learner | 5 | Self-declaration affidavit |

The weights are a proposal. Check them against the admission rules and the Right to Education Act for your state before real use.

## How it works

1. Log in with a mobile number (OTP).
2. Register the child and upload documents.
3. Tick the eligibility criteria that apply and upload proof for each.
4. Choose and rank schools.
5. Applications close, then documents and points are verified.
6. A public lottery settles ties.
7. Results and merit lists are published, and parents confirm the seat or stay on the waitlist.

## Prototype notes

- Single-file HTML app (HTML, CSS and JavaScript). It works on phone and desktop browsers.
- Demo OTP is **`123456`**. A real build would send an SMS.
- Uploaded files are not stored. Only file names are kept in the browser (localStorage).
- Result dates (applications close 15 Jan 2027, lottery 25 Jan 2027, results 10 Feb 2027) are placeholders.
- **Demo: preview result day** on the Result tab shows the published-result view.
- The page uses a white, blue government-portal style in both light and dark mode.

## What a production version needs

- Backend with a database, real OTP login and address geocoding for distance.
- Secure document storage, Aadhaar and document verification.
- A school portal to manage seats, fees, curriculum and applicant verification.
- A transparent allotment engine with an auditable public lottery.
- Hindi and regional languages, accessibility review, and a helpline.
- Mobile apps or an installable Progressive Web App.

## Roadmap

1. **Pilot:** one district with a few government and private schools, approved by the education department.
2. **Delhi:** all schools, with a state licence and school subscriptions.
3. **More states and classes:** per-state points and categories, then Class 6 and 9 admissions.

## Business model

The customers are state education departments and schools (licence, subscription and services).

## Project files

| File | Description |
|---|---|
| `school-admission-platform.html` | Working prototype |
| `SchoolStarter-Pitch-Deck.pptx` | 8-slide pitch deck |
