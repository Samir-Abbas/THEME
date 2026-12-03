
# THEME. — Web Design Studio

THEME. is an independently developed website prototype for a Brisbane-based digital design and web development studio.

The project explores modern web design through interactive visual elements, custom scroll-driven animations, asymmetric layouts and a premium minimalist aesthetic.

Built using vanilla HTML, CSS and JavaScript, the website demonstrates how an interactive digital experience can be created without relying on frontend frameworks or external animation libraries.

## Key Features

- Custom three-prism wireframe sculpture with scroll-controlled movement and rotation.
- Scroll-driven parallax animations.
- Reversible animations that respond to scrolling direction.
- Asymmetric layouts with diagonal sections and layered shadows.
- Interactive portfolio carousel with circular navigation.
- Expandable services accordion.
- Scroll-triggered slide-and-fade animations.
- Dedicated studio and contact sections.
- Project enquiry page prototype.
- Premium dark-themed visual design.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling, layouts and visual effects |
| JavaScript | Interactive components and scroll-driven animations |
| Git | Version control |
| GitHub Pages | Static website hosting support |

The project requires no external dependencies, package managers or build tools.

## Technical Highlights

### Scroll-Driven Wireframe Sculpture

The homepage features a custom three-prism wireframe sculpture that responds dynamically to the user's scroll position.

The sculpture is designed to:

- Begin moving immediately when the user starts scrolling.
- Move vertically at a significantly slower rate than the page.
- Rotate progressively as the user scrolls.
- Reverse its movement naturally when scrolling upwards.
- Remain visible throughout most of the homepage.
- Move completely outside the viewport at the bottom of the page.

This behaviour was refined through multiple iterations to create a smooth and continuous visual experience.

### Interactive Portfolio Carousel

The portfolio section displays individual project concepts through an interactive carousel.

Users can navigate between projects using directional controls, with circular navigation allowing continuous movement between the first and last projects.

### Services Accordion

The services section uses interactive expandable panels to present information while maintaining a clean and uncluttered layout.

### Scroll Reveal Animations

Page elements progressively slide and fade into view as users navigate through the website, creating a more engaging browsing experience.

## Repository Structure

```text
THEME/
├── assets/
│   └── theme-wordmark.png
├── index.html
├── contact.html
├── .nojekyll
└── README.md
```

- `index.html` — Main website, including styling, animations and interactive functionality.
- `contact.html` — Dedicated project enquiry page prototype.
- `assets/` — Branding and visual assets.
- `.nojekyll` — Configuration for GitHub Pages hosting.

## Running Locally

No installation or build process is required.

1. Clone this repository or download it as a ZIP file.
2. Extract the files if necessary.
3. Open `index.html` in a web browser.

Alternatively, serve the project using a local development server.

Using Python:

```bash
python -m http.server 8000
```

Then navigate to:

`http://localhost:8000`

## Project Motivation

THEME. was developed as a personal project to explore the possibility of establishing an independent web development and digital design studio.

The goal was to create a distinctive website that moves beyond conventional business website templates by combining visual design, interactive development and a commercially focused user experience.

The project provided an opportunity to experiment with custom animation logic, interactive components, scroll-based behaviour and frontend design outside of university coursework.

## Current Development Status

THEME. is currently a functional frontend prototype and remains under development.

The following limitations apply:

- Portfolio projects are fictional design concepts rather than completed client projects.
- The enquiry form is a visual prototype and does not currently send or store submissions.
- Business contact information and selected content require finalisation before commercial launch.

## Future Improvements

- Backend integration for project enquiries.
- Development of functional portfolio demonstration websites.
- Further mobile optimisation.
- Accessibility improvements.
- Performance optimisation for animations.
- Additional interactive elements.
- Production deployment with a custom domain.

## Design Considerations

The scroll behaviour of the wireframe sculpture is a central element of the website's visual identity.

Its movement, rotation and relationship with the user's scroll position have been intentionally calibrated. Future development should preserve this behaviour while improving performance and compatibility across devices.

## Author

Samir Abbas

Computer Science student at Queensland University of Technology.

Developed as an independent personal project exploring frontend development, interactive web design and digital entrepreneurship.
