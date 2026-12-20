# Aditya Kadam — Developer Profile Card

A responsive, minimal and interactive digital profile card built with **HTML5, CSS3 and vanilla JavaScript**. Designed to present a professional developer identity through thoughtful typography, refined visual hierarchy, accessible interactions and a clean, responsive interface.

<p align="center">
  <strong>Clean Design · Responsive Layout · Accessible Themes · Zero Dependencies</strong>
</p>

---

## Overview

This project is a personal developer profile card that brings professional identity and essential contact information together in a compact, polished interface.

The experience features an editorial-inspired layout, carefully defined light and dark colour palettes, responsive layouts and a browser-native contact download feature.

The implementation prioritizes simplicity, usability, accessibility and maintainability without relying on external frameworks or dependencies.

## Features

### 1. Responsive Design
- Adapts to mobile, tablet and desktop screen sizes.
- Flexible layouts with carefully considered responsive breakpoints.
- Consistent spacing, typography and alignment across devices.
- Designed to prevent horizontal overflow and content clipping.

### 2. Light and Dark Themes
- Dedicated light and dark colour palettes.
- Automatically detects the operating system's preferred theme.
- Allows users to switch themes manually.
- Remembers manually selected preferences using local storage.
- Follows system theme changes until a manual preference is selected.
- Handles unavailable browser storage gracefully.
- Synchronizes browser theme-colour metadata.

### 3. Interactive Developer Profile
- Personal introduction and professional role.
- Exactly three technical skill highlights.
- Initial-based profile avatar.
- Direct GitHub profile navigation.
- Refined hover, active and keyboard-focus states.

### 4. Downloadable Contact Card
- Generates a downloadable `.vcf` contact file.
- Uses the vCard 3.0 format.
- Includes the name, professional title and GitHub profile URL.
- Generates the file directly in the browser using the Blob API.
- Uses UTF-8 encoding and CRLF line endings.
- Provides accessible download feedback.

### 5. Accessibility and Usability
- Semantic HTML5 structure.
- Keyboard-accessible interactions.
- Visible focus indicators.
- Accessible theme-toggle state.
- Screen-reader-friendly status announcements.
- Colour contrast considerations for both themes.
- Respects the `prefers-reduced-motion` setting.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling, responsive layouts and theme design |
| Vanilla JavaScript | Theme management and interactive functionality |
| CSS Custom Properties | Reusable design tokens |
| Browser Storage API | Theme preference persistence |
| Blob API | Client-side vCard generation |

**No external frameworks, packages, build tools, CDNs or third-party services are required.**

---

## Getting Started

The project is completely self-contained.

### Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/AdityaKadam2902/avefold-profile-card.git
```

**2. Navigate to the project directory**

```bash
cd avefold-profile-card
```

**3. Open the webpage**

Open `index.html` directly in your preferred modern web browser.

Alternatively, start a local development server:

```bash
python -m http.server 8000
```

Visit:

```text
http://localhost:8000
```

No installation or build process is necessary.

---

## Project Structure

```text
avefold-profile-card/
│
├── index.html       # Complete application
└── README.md        # Project documentation
```

All HTML, CSS and JavaScript are contained in a single `index.html` file, keeping the project lightweight and straightforward to run.

---

## Implementation Highlights

### Theme Management

The theme system combines operating-system preference detection with persistent manual selection.

The implementation:
- Checks for an existing theme preference.
- Falls back to `prefers-color-scheme` when no valid preference exists.
- Updates the interface dynamically.
- Persists manual selection where browser storage is available.
- Continues functioning when storage access fails.

### Contact Generation

The contact feature creates a vCard directly in the browser without requiring an external API or backend service.

The generated contact includes:

- **Name:** Aditya Kadam
- **Professional Title:** Software Engineer | AI & Backend Systems
- **Website:** GitHub Profile

The file is generated dynamically and downloaded as `aditya-kadam.vcf`.

### Responsive Layout

The interface uses CSS Grid, Flexbox, fluid sizing and media queries to maintain a consistent experience across different screen sizes.

The responsive design includes:
- A single-column layout for smaller screens.
- A two-column composition for wider screens.
- Adjustments for narrow mobile devices.
- Responsive action buttons and content spacing.

---

## Quality Checks

The implementation was reviewed for functional correctness, responsive behaviour and accessibility.

| Check | Coverage |
|---|---|
| Responsive layouts | 320px–1440px |
| Theme switching | Light and dark |
| Theme preference | System and manual selection |
| Storage handling | Available and unavailable storage |
| Contact generation | vCard 3.0 |
| Keyboard interaction | Buttons and links |
| Accessibility | Focus indicators and reduced motion |
| External dependencies | None required |

---

## Design Philosophy

The design follows a simple principle:

**Make the essential information clear, the interactions intuitive and the interface memorable without unnecessary complexity.**

Rather than introducing excessive visual effects or third-party libraries, the implementation focuses on:

- Purposeful visual hierarchy.
- Restrained colour usage.
- Consistent spacing.
- Functional simplicity.
- Accessible interaction patterns.
- Maintainable code.

---

## Author

**Aditya Kadam**

Software Engineer | AI & Backend Systems

Building practical AI-enabled applications and reliable backend systems.

- **GitHub:** [AdityaKadam2902](https://github.com/AdityaKadam2902)

---

<p align="center">
  Built with care using HTML, CSS and JavaScript.
</p>
