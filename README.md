# ILRKSY Editorial Studio

A typography-led studio portfolio. Visitors can scan the project grid, open a case study and move into an inquiry without leaving the page.

**Next.js · React · TypeScript · Motion**

## Run locally

Use Node.js 22 and npm from the repository root.

```sh
npm install
npm run dev
```

Open the local URL printed in the terminal. Open two projects in succession, then check that the inquiry drawer can be dismissed on mobile.

## Where to make changes

| File | Responsibility |
| :--- | :--- |
| [`app/page.tsx`](app/page.tsx) | Home page composition |
| [`components/ProjectGrid.tsx`](components/ProjectGrid.tsx) | Project index |
| [`components/ProjectModal.tsx`](components/ProjectModal.tsx) | Project detail view |
| [`components/InquiryDrawer.tsx`](components/InquiryDrawer.tsx) | Inquiry interface |

Run `npm run build` to create the Next.js production build, then `npm start` to serve it.
