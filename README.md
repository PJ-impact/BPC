
This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page (like the card header link).
- View the optimal layout depending on their device's screen size (Responsive design from 320px up to desktop viewports).

### Screenshot

![Solution Preview](./assets/images/screenshot.png)

### Links

- Solution URL: [Github Repository](https://github.com/PJ-impact/BPC)
- Live Site URL: [Vercel Deployment](https://blog-preview-card-wine-three.vercel.app/)
## My process

### Built with

- Semantic HTML5 markup
- CSS Custom Properties (Variables)
- Flexbox layout engine
- Mobile-first web design approach

### What I learned

During this mentor challenge, I practiced centering layout blocks cleanly using CSS Flexbox on the `body` element while keeping an absolute positioned footer layout responsive. 

Example CSS trick used to keep text hover responsive:
```css
.course {
    font-size: 22px;
    font-weight: 800;
    cursor: pointer;
    transition: color 0.2s ease;
}

.course:hover {
    color: hsl(47, 88%, 63%);
}
```

### Continued development

In future Frontend Mentor solutions, I plan to focus on integrating layout grids (CSS Grid) for multi-column dashboards and fine-tuning responsive breakpoint transitions.

## Author

- Frontend Mentor - [@PJ-impact](https://www.frontendmentor.io/profile/PJ-impact)
- GitHub Profile - [PJ-impact](https://github.com/PJ-impact)
