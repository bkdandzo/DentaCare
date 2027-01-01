# DentaCare (HTML version)

A clone of a dental clinic website, which I built as a single page while learning HTML and Tailwind CSS.

**This is the first version.** I later [rebuilt it in React](https://github.com/bkdandzo/React/tree/React-JS-Week-4-Class-Exercise/DentaCare), splitting the page into 10 components.

> This is a learning project. The clinic, doctors and reviews are sample content, and the original design is not mine.
>
> It is one of my early projects. I have kept the code as I first wrote it, to show my progress.

## What's on the page

- Header that stays at the top of the screen as you scroll
- Hero banner with a background image
- Services, opening hours and a booking form
- Treatments on offer
- The dental team
- Patient reviews
- Blog posts
- Frequently asked questions that open and close
- Contact form and clinic details
- Footer with quick links

## Built with

- HTML
- Tailwind CSS 4, loaded from a CDN
- Font Awesome icons

## Run it on your computer

There is nothing to install, but you need an internet connection for the styles and icons.

```bash
git clone https://github.com/bkdandzo/DentaCare.git
```

Then open `DentaCare.html` in your browser.

## What I practised

- Recreating a long, multi-section design in code
- Keeping a header fixed in place
- Lining up content with Flexbox
- Adding gradients, shadows and hover effects
- Making questions open and close with the HTML `details` tag, without JavaScript

## Current limitations

- The forms are for display only and don't send or save anything.
- The layout is designed for desktop and isn't adapted for phones.
- The menu links are placeholders.

## What changed in the React version

This page is one file of about 380 lines. In React, each section has its own file, which makes it easier to find and change one part without touching the rest.

## Author

Bless Kojo Dandzo · [GitHub](https://github.com/bkdandzo)
