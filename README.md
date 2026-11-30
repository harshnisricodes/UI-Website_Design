# Website UI Redesign: Anjali Bakehouse

A UI redesign case study for a simple small-business website. The project audits a typical bakery site, identifies layout, colour and navigation problems, and rebuilds it as a clean, responsive, accessible page using core UI principles.

> **Note:** "Anjali Bakehouse" is a fictional business. The "before" page is a stand-in I wrote to represent common problems on simple small-business sites. The address, phone number, prices and links are placeholders.

## Before and after

### Desktop

| Before | After |
|---|---|
| ![Before, desktop](screenshots/before_d.png) | ![After, desktop](screenshots/after_d.png) |


## What was wrong

| Area | Issue |
|---|---|
| Navigation | Seven equal-weight links and no clear primary action |
| Layout | One long centred column with no grouping or hierarchy |
| Colour | Many unrelated colours, low-contrast grey text |
| Typography | Three fonts, weak hierarchy, very long lines |
| Content | Menu was an image; hours and address hidden in the footer |
| Mobile | Fixed 960 px layout that forces sideways scrolling |
| Accessibility | No visible focus, poor contrast, text inside images |

## What changed

- **Task-first structure:** Today → Menu → How to order → Visit.
- **One primary action:** "Order for pickup" in the hero, with a highlighted Order button in the header.
- **"Today" card:** opening hours and pickup times shown at the top, with no scrolling.
- **Real text menu:** grouped into Breads, Pastries and Cakes, with prices aligned.
- **Clear ordering steps:** a three-step sequence (choose, send, pick up and pay).
- **Consistent visual system:** deep teal, saffron and berry plus neutrals; two fonts; an 8 px spacing base.
- **Specific button labels:** "Order on WhatsApp" and "Get directions" instead of "Click here" and "Submit".
- **Accessibility:** semantic landmarks, visible keyboard focus, text contrast above 4.5:1, reduced-motion support.
- **Responsive:** single-column layout on phones with large tap targets.

## Design system

| Token | Value | Use |
|---|---|---|
| Teal | `#12343B` | Brand, header, hero |
| Saffron | `#F2B134` | Primary buttons, accents |
| Berry | `#A8325A` | Tags, step numbers, focus ring |
| Mist | `#F5F8F7` | Page background |
| Ink | `#16252A` | Body text |

**Fonts:** [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) for headings and [Literata](https://fonts.google.com/specimen/Literata) for body text, both loaded from Google Fonts with system-font fallbacks.

## Project structure

```
.
├── index.html                    # Redesigned page (HTML + CSS, no JavaScript)
├── before.html                   # Baseline page used for the comparison
├── UI_Redesign_Case_Study.pdf    # Full case study
├── screenshots/
│   ├── before_d.png
│   ├── after_d.png
│
└── README.md
```

## Run it locally

No build step or dependencies are needed.

1. Clone or download this repository.
2. Open `index.html` in a browser. Open `before.html` to see the original.

## Publish with GitHub Pages

1. Push the files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Case study

The full write-up covers the audit, design principles, before/after comparison, visual system and next steps: [`UI_Redesign_Case_Study.pdf`](UI_Redesign_Case_Study.pdf).

## Next steps

- Replace placeholder phone, address, prices and WhatsApp link with real ones.
- Add real product photos with descriptive alt text.
- Test with about five people (find the price of a croissant, then start an order) and iterate.
- Track Order button clicks and mobile bounce rate to measure the impact.

## Tech

HTML5 and CSS3 only: CSS custom properties, grid and flexbox, and a media query for mobile.

