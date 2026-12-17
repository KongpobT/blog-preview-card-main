# Frontend Mentor - Blog preview card solution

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
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Solution screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/blog-preview-card-main)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/blog-preview-card-main/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- Google Fonts ([Figtree](https://fonts.google.com/specimen/Figtree) - weights 500 & 800)
- CSS hover states and `box-shadow`

### What I learned

In this challenge, I practiced loading multiple font weights from Google Fonts, using Flexbox with `gap` to manage card spacing, and styling interactive hover states across a parent container. I also learned how to reset default link styling with `text-decoration: none` and `color: inherit`.

```css
.card a {
  color: inherit;
  text-decoration: none;
}

.card:hover a {
  color: hsl(47, 88%, 63%);
}