# Portfolio Code Documentation

This document explains the codebase for Sakshi Patil's portfolio website, built with **HTML5**, **CSS3**, and **Vanilla JavaScript**.

## 1. HTML Structure (`index.html`)

The HTML file uses semantic tags for better accessibility and SEO.

-   **`<nav>`**: Contains the logo, navigation links, and the dark/light mode toggle button.
-   **`<section id="home">`**: The Hero section.
    -   Uses a flexbox layout (`div.hero-wrapper`) to position text on the left and the profile image on the right.
    -   The Profile Image uses `object-fit: cover` and `object-position: center` to ensure the photo stays centered within the circular frame.
-   **`<section id="projects">`**: Displays projects using a grid layout. Each project is a `.project-card`.
-   **`<section id="contact">`**: Contains a form with IDs (`#name`, `#email`, `#message`) that are targeted by JavaScript for validation.

## 2. CSS Styling (`style.css`)

The styling relies heavily on **CSS Custom Properties (Variables)** for theming and consistency.

### Theming System
We use CSS variables to define colors. The default theme is **Dark**, and we override these variables for **Light** mode using the `[data-theme="light"]` selector.

```css
/* Default Variables (Dark Mode) */
:root {
    --primary-color: #fb7185; /* Crimson Light */
    --bg-color: #111827;      /* Dark Background */
    /* ... */
}

/* Light Mode Overrides */
[data-theme="light"] {
    --primary-color: #dc143c; /* Crimson Dark */
    --bg-color: #ffffff;      /* White Background */
    /* ... */
}
```

### Layouts
-   **Flexbox**: Used for the Navbar (`.nav-container`) and Hero section (`.hero-wrapper`) for alignment.
-   **CSS Grid**: Used for Skills (`.skills-grid`) and Projects (`.projects-grid`) to create responsive, column-based layouts that adjust automatically based on screen size (`repeat(auto-fit, minmax(...))`).

### Animations
-   **`.fade-in`**: A utility class initially set to `opacity: 0` and pushed down (`translateY(30px)`).
-   **`.appear`**: Added by JavaScript and sets `opacity: 1` and `translateY(0)` to trigger a smooth entry animation.

## 3. JavaScript Logic (`script.js`)

The JavaScript file handles interactivity and logic.

### Theme Toggle
1.  Checks `localStorage` for a saved theme preference. Defaults to `'dark'` if none is found.
2.  Sets the `data-theme` attribute on the `<html>` tag.
3.  Listens for clicks on `#theme-toggle` to swap the theme and save the new preference.

### Scroll Animations (Intersection Observer)
Instead of listening to the heavy `scroll` event, we use the efficient `IntersectionObserver` API.
-   It watches all elements with the class `.fade-in`.
-   When an element enters the viewport (`entry.isIntersecting`), it adds the class `.appear`, which triggers the CSS transition.

### Form Validation
-   Listens for the `submit` event on `#contactForm`.
-   Prevents default submission (`e.preventDefault()`).
-   Checks if fields are empty and uses a Regex pattern (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`) to validate the email format.

