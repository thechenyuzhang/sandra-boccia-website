# Sandra Boccia · Single-page portfolio

This Next.js site brings a profile, current work, projects, speaking, awards and contact links into one document. A visitor looking for speaking engagements can jump directly to that section without stepping through the full biography.

## Local review

Install the locked dependencies with `npm ci` and start the development server with `npm run dev`. Open [localhost:3000](http://localhost:3000/). For a production check, use `npm run build` followed by `npm start`. The font configuration in [layout.tsx](src/app/layout.tsx) uses Google Fonts, which may require network access during a build.

Try **Speaking** and **Work With Me** at a narrow viewport and at desktop width. The small-screen picker and desktop buttons use the same section list. Each destination should clear the fixed header. Enable reduced motion at the system level to check that navigation jumps immediately.

## Editing guide

- Update the ordered section list and the matching section IDs together in [page.tsx](src/app/page.tsx).
- Keep descriptive text, document metadata and the Open Graph summary consistent. The local [portrait](public/images/sandra-profile-photo.jpg) has an inline fallback.
- Review time-sensitive copy in **Now** before a release. Newsletter and social links lead to third-party services. Contact is a mail link, with no form-processing backend in this project.

The active menu selection records the most recent navigation action. Scrolling the document manually does not change that selection.
