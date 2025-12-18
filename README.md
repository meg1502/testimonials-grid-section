# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [https://testimonials-grid-section-eight-ecru.vercel.app/](https://testimonials-grid-section-eight-ecru.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

I learned how to use CSS Grid to create complex layouts that adapt to different screen sizes. Specifically, using `grid-template-areas` or defining column spans for specific items was very useful.

```css
.testimonials-grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: var(--spacing-400);
}

#testimonial-1 {
    grid-column: 1 / span 6;
}
```

### Continued development

I want to continue focusing on mastering CSS Grid and Flexbox, especially combining them to build robust responsive layouts.

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org/en-US/) - A great resource for CSS Grid and Flexbox documentation.

## Author

- Website - [yalla / meg 1502](https://meg1502.github.io)
- Frontend Mentor - [@meg1502](https://www.frontendmentor.io/profile/meg1502)
