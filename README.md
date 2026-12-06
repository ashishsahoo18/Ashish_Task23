# Greenwood Public Library Website

A minimal, editorial-style landing page built with HTML and the Tailwind CSS CDN only.
No external CSS frameworks and no custom fonts (system fonts are used).

## Features
- Sticky navbar with `backdrop-blur-md`, "Open Sat" badge and animated underline links (`after:w-0 hover:after:w-full`)
- Hero with light-weight headline, solid and outlined CTAs, hover-zoom image and 4-column stats row
- Six interactive section cards with per-card hover background and text colour transitions
- 2x2 gallery with `group-hover:scale-105` zoom and floor tags
- Asymmetric bento grid for the values section
- Newspaper-style text columns (`columns-1 sm:columns-2`)
- Membership cards (Basic, Student, Family) with `brightness-95` images and an absolute "Popular" badge
- Testimonial with grayscale-to-colour avatar hover
- Tinted contact block, 4-column events grid and multi-column footer
- Staggered entry animations using custom keyframes in `tailwind.config` (`fadeUp`, `fadeIn`, `slideDown`)

## Files
- `index.html`: the whole site
- `Readme.md`: this file

## Run
Open `index.html` in a browser. An internet connection is needed for the Tailwind CDN and the placeholder images (picsum.photos).