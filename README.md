<div align="center">
<a name="readme-top"></a>

![ILRKSY Editorial Studio](./cover.png)

<img src="./logo.svg" width="60" height="60" alt="">

# ILRKSY Editorial Studio

A typography-led studio portfolio. Visitors can scan the project grid, open a case study and move into an inquiry without leaving the page.

[Quick start](#quick-start)  ·  [Walkthrough](#walkthrough)  ·  [Source guide](#source-guide)  ·  [Production build](#production-build)

[Visit website](https://ilrksy-ilrks-ystudio-landingpage.vercel.app) · [Portfolio](https://ilrksy.com/)

<kbd>Next.js</kbd> <kbd>React</kbd> <kbd>TypeScript</kbd> <kbd>Motion</kbd>

</div>

<!-- tour -->
## Preview

[![ILRKSY Editorial Studio](./tour.png)](./sample.mp4)

[Watch the sample video](./sample.mp4) · [Open the full preview](./tour.png)

Local preview with external requests blocked. Remote media and account data may be absent.

### How to use this project

1. Open the project grid and choose a case study.
2. Close the detail view and choose a second project.
3. Open the inquiry drawer, then dismiss it and confirm the grid remains in place.

<!-- /tour -->

---

## Quick start

Use Node.js 22 and npm from the repository root.

```sh
npm install
npm run dev
```

Open the URL printed in the terminal.

## Walkthrough

Open two projects in succession, then check that the inquiry drawer can be dismissed on mobile.

## Source guide

| File | Responsibility |
| :--- | :--- |
| [`app/page.tsx`](app/page.tsx) | Home page composition |
| [`components/ProjectGrid.tsx`](components/ProjectGrid.tsx) | Project index |
| [`components/ProjectModal.tsx`](components/ProjectModal.tsx) | Project detail view |
| [`components/InquiryDrawer.tsx`](components/InquiryDrawer.tsx) | Inquiry interface |

## Production build

Run `npm run build` to create the Next.js production build, then `npm start` to serve it.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>
