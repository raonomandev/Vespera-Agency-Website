# Vespera — AI Automation Agency Website

A modern, responsive marketing website for **Vespera**, an AI automation agency focused on med spas and aesthetic clinics.

The website presents Vespera's services, automation solutions, portfolio, booking options, and contact information through a premium visual experience using the Slate & Copper design theme.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Design and Theme](#design-and-theme)
- [Project Structure](#project-structure)
- [Integrations](#integrations)
- [Configuration](#configuration)
- [Installation and Local Setup](#installation-and-local-setup)
- [Deployment](#deployment)
- [Security](#security)
- [Customization](#customization)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Project Overview

Vespera's website is designed to introduce potential clients to AI-powered automation services for med spas and aesthetic businesses.

It serves as a digital agency portfolio and lead-generation platform, allowing visitors to:

- Understand Vespera's services and solutions.
- Explore website content and demonstrations.
- Schedule a consultation.
- Submit inquiries through the contact form.
- Learn how automation can improve business operations.

The website uses a premium dark visual identity with copper accents to create a consistent and professional brand experience.

## Features

### Website and User Interface
- Responsive website layout.
- Premium Slate & Copper color theme.
- Modern typography and visual styling.
- Structured navigation.
- Interactive buttons and navigation elements.
- Hover effects and transitions.
- Optimized layouts for different screen sizes.

### Hero Section
- Background video presentation.
- Poster image fallback.
- Main headline and supporting content.
- Primary calls to action.

### Services and Content
- Agency introduction.
- Automation service presentation.
- Demonstration and portfolio sections.
- Consultation booking options.
- Contact information and inquiry section.

### Lead Generation
- Cal.com booking integration.
- Formspree contact form integration.
- Direct visitor-to-agency inquiry flow.

### Media Assets
- Locally stored website images.
- Hero background video.
- Poster and supporting visual assets.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling, layouts, animations and responsiveness |
| JavaScript | Interactive functionality |
| Cal.com | Appointment scheduling |
| Formspree | Contact form submissions |
| Git | Version control |
| GitHub | Source code hosting |

No frontend framework or backend server is required for the current static website implementation.

## Design and Theme

**Slate & Copper**

The website uses a dark, premium visual identity.

| Color | Hex Code | Usage |
|---|---|---|
| Dark Slate | `#151E26` | Main background |
| Deep Slate | `#202D37` | Secondary surfaces |
| Slate | `#293A47` | Cards and sections |
| Copper | `#B97848` | Primary accent |
| Light Copper | `#DDA47F` | Highlights |
| Off White | `#F4F1EC` | Primary text |

## Project Structure

```text
vespera-website/
│
├── index.html
├── config.js
├── config.example.js
├── README.md
├── .gitignore
│
└── assets/
    ├── README.md
    ├── vespera-hero-background.mp4
    ├── vespera-hero-poster.jpg
    ├── portrait.jpg
    ├── about-portrait.jpg
    ├── trial-background.jpg
    ├── booking-background.jpg
    └── contact-background.jpg
```

### Main Files

**index.html**

Contains the main website structure, content, styling references and frontend functionality.

**config.js**

Contains public frontend integration settings, such as the booking URL and contact form endpoint, where supported by the implementation.

**config.example.js**

Provides an example configuration file without private credentials.

**assets/**

Contains the website's images, background video, poster image and other visual resources.

**.gitignore**

Specifies files and folders that should not be tracked by Git, including local environment files and potential secret files.

## Integrations

### Cal.com — Appointment Booking

Cal.com provides appointment scheduling functionality.

Visitors can use the booking link to select an available consultation slot.

Configuration:
- Public booking URL.
- Appointment type and availability managed through Cal.com.

Official website: https://cal.com/

### Formspree — Contact Form

Formspree handles contact form submissions without requiring a custom backend.

Visitors can submit inquiries through the website.

Configuration:
- Public Formspree form endpoint.
- Form submissions are managed through the Formspree account.

Official website: https://formspree.io/

## Configuration

Before deploying, verify the public integration settings.

1. Open the frontend configuration file.
2. Set the correct Cal.com booking URL.
3. Set the correct Formspree form endpoint.
4. Verify that the website uses the configured values.
5. Test both integrations before publishing.

Do not place private API keys, account passwords, SMTP credentials or private tokens in frontend files.

## Installation and Local Setup

This project is a static website and does not require Node.js, npm or a backend server.

### Option 1: Open Directly

1. Clone or download the repository.
2. Open the project folder.
3. Open `index.html` in a browser.

### Option 2: Run with VS Code

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if needed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

The website should open in your browser.

## Deployment

The website can be hosted using GitHub Pages or another static hosting provider.

### GitHub Pages

1. Open the repository on GitHub.
2. Navigate to **Settings**.
3. Select **Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select the `main` branch.
6. Select `/ (root)` as the deployment folder.
7. Save the configuration.

GitHub Pages will publish the website using the repository's `index.html`.

## Security

This repository contains frontend website code.

Public configuration values:
- Cal.com booking URL.
- Formspree form endpoint.

These values are intended to be accessible from the browser.

Never commit:
- Private API keys.
- Access tokens.
- Account passwords.
- Database credentials.
- SMTP credentials.
- Private webhook tokens.
- `.env` files containing secrets.

The `.gitignore` file helps prevent sensitive local files from being committed. It does not remove credentials that have already been pushed to GitHub.

If a secret is accidentally exposed, revoke or rotate it immediately.

## Customization

The website can be customized by modifying:

- Website text and headings in `index.html`.
- Visual styles and colors in the CSS.
- Interactive behavior in JavaScript.
- Public integration settings in the configuration file.
- Images and video inside the `assets/` directory.

When replacing media assets, preserve the filenames referenced by the website or update the corresponding paths.

## Future Improvements

Potential enhancements include:

- Additional portfolio case studies.
- Performance and media optimization.
- Advanced analytics integration.
- SEO improvements.
- Additional automation demonstrations.
- Backend-powered lead management.
- Enhanced form validation and spam protection.

## License

No open-source license has been assigned to this project yet.

Unless a license is added, all rights remain with the respective copyright holder. Do not assume that public availability on GitHub grants permission to reuse the website or its assets.
