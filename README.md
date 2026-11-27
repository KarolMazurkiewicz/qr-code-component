# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Links

- Solution URL: [solution URL here](https://github.com/KarolMazurkiewicz/qr-code-component)
- Live Site URL: [live site URL here](https://km-qr.netlify.app)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<footer>`)
- CSS Grid & Flexbox layout
- Mobile-first workflow
- Google Fonts (`Outfit`, weights `400` and `700`)

### What I learned

While building this component, I structured the page with a `<main>` container holding the `.card` element and a `<footer>` attribution block at the bottom using `display: flex; flex-direction: column;` on `body` and `display: grid; place-items: center;` inside `main`:

To see how you can add code snippets, see below:

```css
main {
  flex: 1;
  width: 100%;
  display: grid;
  place-items: center;
}

.card {
  background-color: hsl(0, 0%, 100%);
  border-radius: 20px;
  box-shadow: 0 25px 25px hsla(218, 44%, 22%, 0.05);
  display: flex;
  flex-direction: column;
  width: 100%;
  max-width: 320px;
  padding: 16px 16px 40px;
  text-align: center;
}
```

### Continued development

In future challenges, I want to keep testing layouts across different screen sizes—especially narrow mobile viewports—and pay extra attention to details like white-space: nowrap on small text elements so nothing overflows or wraps unexpectedly.

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io) - Challenge requirements, color palette, and typography specs.
- [MDN Web Docs - padding-inline](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/padding-inline) - Reference for setting horizontal inline padding cleanly.

### AI Collaboration

Describe how you used AI tools (if any) during this project. This helps demonstrate your ability to work effectively with AI assistants.

- Tools used: AI assistant for reviewing HTML/CSS structure, layout spacing, responsive behavior, and drafting documentation.

- How it helped: Checking element spacing, refining vertical/horizontal rhythm, debugging mobile spacing differences, and tailoring this README.md to the final code.

- What worked well: Rapidly testing layout adjustments and verifying visual spacing around the card.

## Author

- GitHub - [Karol Mazurkiewicz](https://github.com/KarolMazurkiewicz)
- Frontend Mentor - [@KarolMazurkiewicz](https://www.frontendmentor.io/profile/KarolMazurkiewicz)
