# HalvenMotos

A single-page superbike brand concept and interactive website showcase. Built as a static website that can be hosted with GitHub Pages or any standard static hosting provider.

> **Demo concept:** HalvenMotos is a fictional brand. Motorcycle specifications, range, performance figures, and availability shown on the page are illustrative and are not claims about a real production motorcycle.

## Live Demo

https://sahil31032011-hub.github.io/HALVENMOTOS/

## Features

- Full-screen, motorcycle-focused hero layout with the large **RIDE OUT** headline.
- Interactive paint carousel with four concept finishes:
  - Magenta Satin
  - Deep Sapphire
  - Cocoa Copper
  - Violet Pearl
- Previous/next controls and queued carousel navigation.
- Paint selection menu with colour swatches.
- Menu navigation for exploring colours, viewing specifications, learning about the concept, and opening the contact panel.
- Specification modal with the concept's illustrative details.
- Contact/enquiry panel with a demonstration phone number.
- Animated menu and modal transitions.
- Responsive layout and reduced-motion support.
- WebGL rendering with a separate 2D fallback path.

## Concept Specifications

These values are illustrative content for the website demo.

| Specification | Displayed value |
| --- | --- |
| Range (per tank) | 310 km |
| Top speed | 299 km/h |
| Acceleration | 2.9 seconds |
| Cooling | Liquid |
| Engine layout | 1200 cc V4 |
| Seat capacity | 2 seats |

## Run Locally

No build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For a local web server, run:

   ```bash
   python -m http.server 8000
   ```

4. Visit http://localhost:8000.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/(root)` folder, then save.
4. Wait for the deployment to complete. GitHub Pages will show the published URL in the Pages settings.

## Before Using This as a Commercial Website

- Replace the demonstration phone number `+91 827XXXXXXX` with a real business contact number.
- Connect the enquiry panel to a monitored email address, form service, or CRM if you intend to collect customer enquiries.
- Replace fictional brand copy and illustrative specifications with verified business information.
- Confirm that you have the appropriate rights and licences for all images, fonts, and other assets used on the site.
- Test the website on current desktop and mobile browsers, including image loading and carousel interactions, before publishing to customers.

## Project Structure

```text
HALVENMOTOS/
└── index.html
```

The page is designed as a lightweight, single-file static website.

## License

No license is currently specified for this repository. All rights are reserved by default; contact the repository owner before reusing or redistributing the project.
