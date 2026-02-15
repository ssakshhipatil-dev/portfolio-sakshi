# Project Developer Guide

This document provides a technical deep-dive into the portfolio website codebase. It is intended for developers who want to understand, modify, or extend the project.

## 1. Project Architecture

The project is a **Static Single-Page Application (SPA)**.
-   **Core Technologies**: HTML5, CSS3, JavaScript (ES6+).
-   **UI Framework**: Bootstrap 5.3.0 (CDN).
-   **Iconography**: Font Awesome 6.4.0 (CDN).
-   **Fonts**: Google Fonts (via CDN) and System Fonts.

## 2. File System Breakdown

### `index.html` (The Skeleton)
This file defines the semantic structure of the website.
-   **`<head>`**:
    -   Loads Bootstrap CSS and FontAwesome libraries via CDN.
    -   Loads custom `style.css` last to ensure it overrides framework defaults.
-   **`<body>`**:
    -   **Navbar**: Uses `fixed-top` to remain visible while scrolling. The `navbar-toggler` enables the hamburger menu on mobile.
    -   **Sections**: The page is divided into logical `<section>` elements with unique IDs (`#home`, `#about`, `#skills`, `#projects`, `#education`, `#contact`). These IDs are used by the Javascript for navigation.
    -   **Modals/Popups**: (Currently none, but this is where they would go).
    -   **Scripts**: Loads Bootstrap JS bundle and custom `script.js` at the end of the body for performance.

### `style.css` (The Skin)
This file handles the visual design and responsiveness.
-   **CSS Variables (`:root`)**:
    -   `--primary-color`: Controls the main theme color (buttons, icons, highlights).
    -   `--secondary-color`: Used for subtitles and muted text.
    -   `--dark-bg` / `--light-bg`: Used for section backgrounds to create visual separation.
-   **Component Styling**:
    -   `.section-title`: Uses a pseudo-element (`::after`) to create a decorative underline.
    -   `.card`: Custom hover effects are applied to `.skill-card` and `.project-card` using `transform: translateY(-5px)` for a 3D lifting effect.
-   **Responsiveness**:
    -   Media queries (`@media`) adjust font sizes and image dimensions for screens smaller than 768px.

### `script.js` (The Brains)
This file handles client-side interactivity.
-   **Navigation Highlighting**:
    -   The `updateActiveLink()` function runs on scroll. It calculates which section is currently in the viewport and adds the `.active` class to the corresponding navbar link.
-   **Scroll-to-Top**:
    -   The `scrollFunction()` toggles the visibility of the `#scrollTopBtn` button. It appears only after the user scrolls down 20px.
-   **Form Validation**:
    -   An event listener intercepts the `submit` event of `#contactForm`.
    -   It performs a check (`if (name === '' || ...)`) and a Regex validation for the email.
    -   `e.preventDefault()` prevents the actual page reload, simulating a successful submission with an alert.

## 3. Key Workflows & Customization

### How to Change the Theme Color
1.  Open `style.css`.
2.  Locate the `:root` block at the top.
3.  Change the value of `--primary-color`.
    ```css
    :root {
        --primary-color: #ff5722; /* Example: Changing to Orange */
    }
    ```

### How to Add a New Project
1.  Open `index.html`.
2.  Find the `#projects` section.
3.  Copy an existing `col-lg-6` block containing a `.project-card`.
4.  Paste it inside the `.row` container and update the text/links.

### How to Add a New Skill
1.  Open `index.html`.
2.  Find the `#skills` section.
3.  Copy an existing `col-md-4` block.
4.  Update the icon class (search for icons on [FontAwesome](https://fontawesome.com/search)) and the text.

## 4. Deployment

Since this is a static site, it can be deployed instantly to:
-   **GitHub Pages**: Push code to a repo and enable Pages in settings.
-   **Netlify / Vercel**: Drag and drop the folder into their dashboard.
