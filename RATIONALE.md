# Design Rationale

## Website
[View the live site here](https://iltstudent01.github.io/HTML-CSS-/)

## HTML Structure
I used semantic HTML5 elements such as `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` to ensure the content is logically organized and accessible. Each page has a clear structure, with navigation links for easy movement between pages. The heading hierarchy is consistent and meaningful, supporting both accessibility and SEO.

## CSS Layout & Organization
All styles are placed in a single, well-organized stylesheet (`css/style.css`). I used Flexbox for navigation and layout, grouping related styles by component (e.g., navigation, forms, main content). The naming is consistent and clear, making the CSS easy to maintain and extend.

## Accessibility
Accessibility is addressed by providing meaningful `alt` text for images (to be added if images are used), associating `<label>` elements with all form inputs, and maintaining a logical heading structure. The form on the Contact page is fully labeled and keyboard accessible.

## Responsive Design
I adopted a mobile-first approach, using media queries to adjust layout for larger screens. Flexbox ensures the navigation and main content adapt smoothly to different screen sizes. The site is tested at two breakpoints: mobile (≤600px) and desktop (>600px), ensuring usability across devices.
