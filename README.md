# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Running it locally](#running-it-locally)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive grid of five graduate testimonials that stacks on phones, pairs up the two short cards on tablets and becomes a four-column, two-row layout on desktop; the only interactive elements are the footer links, which have hover and keyboard focus styles.

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Five testimonial cards in a four-column grid, with one tall card on the right](./screenshot.jpg)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/testimonials-grid-with-css-grid-auto-placement-and-sass-theme-map-jRoMPWO7U4)
- Repository URL: [github.com/Avi-E-Koenig/testimonials-grid-section](https://github.com/Avi-E-Koenig/testimonials-grid-section)
- Live Site URL: [avi-e-koenig.github.io/testimonials-grid-section](https://avi-e-koenig.github.io/testimonials-grid-section/)

## My process

Colors and fonts come from the style guide; text sizes, spacing and the tablet layout come from the Figma file. The layout was checked at widths from 320px to 1920px in Chromium, WebKit and Firefox.

### Built with

- Semantic HTML5 markup (`main`, `article`, `header`, `blockquote`, a visually hidden `h1` and each graduate's name as an `h2`)
- Sass (modules, a theme map and `@each`)
- CSS Grid for the layout, Flexbox inside the cards
- Mobile-first layout with two `em` breakpoints
- GitHub Actions to compile the Sass and deploy to GitHub Pages
- Google Fonts (Barlow Semi Condensed 500, 600)

### Running it locally

The compiled CSS is not committed, so build it once before opening `index.html`:

```bash
npm ci
npm run build # or: npm run dev, to watch
```

### What I learned

**One explicit placement is enough.** On desktop only Kira's card has a fixed position. Daniel's and Patrick's cards span two columns, and auto-placement puts everything else in HTML order:

```scss
.card--kira {
  @media (min-width: $bp-desktop) {
    grid-area: 1 / 4 / span 2;
  }
}
```

**A theme map instead of five color blocks.** Each card is an entry in a Sass map, and `@each` generates the modifiers. The avatar ring is optional, so it is only output for the cards that define it.

### What tripped me up

**Figma's shadow token and its render disagree.** The token lists a -47px spread, but Figma's render shows none. With the token value my shadow was clearly too faint, so I matched the render.

**The quotation mark moves between sources.** On tablet, Figma's layer data puts it 483px from the card's left edge, while the render shows it at 376px, the same as on desktop. I used 376px for both. It is hidden on mobile.

**Contrast.** The mobile design uses a lighter grey for some "Verified Graduate" labels, which is only 2.34:1 on white. I used the desktop colors at every size (5.17:1 or better). In the design, Daniel's white title also crosses the quotation mark, at 3.25:1. I first kept that, then moved the mark up by 1.2rem so it clears the letters.

**Feedback from the community.** [Esteban Rodriguez](https://www.frontendmentor.io/profile/estebanrodriguez28) suggested moving the mark, and also using the names as headings with both parts of each testimonial inside the `blockquote`. Screen-reader users can now jump from person to person.

**200% text on phones.** With a 32px browser default font, the rem insets doubled and the page scrolled sideways by 81px at 320px. The side insets are now in px, and a cap keeps the card titles narrow enough for the screen. Nothing changes at the normal text size.

I also fixed a typo in the supplied copy ("developent").

### Continued development

- Try container queries, so the layout follows the width of the section rather than the viewport.
- Self-host the fonts (subset WOFF2) instead of using Google Fonts, to drop the third-party request.

### Useful resources

- [MDN – Grid auto-placement](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Auto-placement_in_grid_layout) - How items fill the cells around explicitly placed ones.
- [Sass – `@each`](https://sass-lang.com/documentation/at-rules/control/each/) - Looping over maps.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the work, chose Sass and the deployment approach, and decided to apply the community feedback. Claude drafted the markup, Sass, workflow and this README, and read the exact values from the Figma file.
- Verification was tool-driven: a width sweep in Chromium, WebKit and Firefox (including 20px and 32px default fonts), screenshots compared with the Figma renders, automated hover and keyboard focus checks, and WCAG contrast calculations.
- The screenshot comparison caught the shadow and quotation mark mismatches.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
