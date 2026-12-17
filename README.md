# Sandra Boccia · Seven sections on a small screen

A visitor looking for a talk should be able to reach **Speaking** without scrolling through an entire biography. This Next.js portfolio uses one list of destinations for both the desktop buttons and a compact mobile picker.

| Reader action | Design decision | What to inspect |
| --- | --- | --- |
| Pick a section on a phone | Keep the destinations in the same order. | Does the title clear the fixed header? |
| Enable reduced motion | Jump directly to the destination. | Does the visitor stay oriented? |
| Scroll by hand | Keep the most recent menu choice. | The choice can diverge from the section in view. |

The last case matters for the meaning of the active indicator. Here it remembers a navigation action. Tracking reading position would require an additional rule for when two sections share the screen.

<details>
<summary>Run the site and inspect the responsive navigation</summary>

## Local review

Install the locked dependencies with `npm ci` and start the development server with `npm run dev`. Open [localhost:3000](http://localhost:3000/). For a production check, use `npm run build` followed by `npm start`. The font configuration in [layout.tsx](src/app/layout.tsx) uses Google Fonts, which may require network access during a build.

Try **Speaking** and **Work With Me** at a narrow viewport and at desktop width. The small-screen picker and desktop buttons use the same section list. Each destination should clear the fixed header. Enable reduced motion at the system level to check that navigation jumps immediately.

</details>

## Editing guide

- Update the ordered section list and the matching section IDs together in [page.tsx](src/app/page.tsx).
- Keep descriptive text, document metadata and the Open Graph summary consistent. The local [portrait](public/images/sandra-profile-photo.jpg) has an inline fallback.
- Review time-sensitive copy in **Now** before a release. Newsletter and social links lead to third-party services. Contact is a mail link, with no form-processing backend in this project.
