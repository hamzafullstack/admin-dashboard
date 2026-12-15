# Admin Dashboard

A full-page admin dashboard layout built with HTML5 and CSS Grid as the capstone project for [The Odin Project](https://www.theodinproject.com/)'s **Intermediate HTML and CSS** course.

**[Live Demo →](https://admin-dashboard-eight-bice-12.vercel.app/)**

## Previews

### Firefox View
![Admin Dashboard - Firefox View](./screenshots/firefox.png)

### Chrome View
![Admin Dashboard - Chrome View](./screenshots/chrome.png)

## Layout & Architecture

- **Nested CSS Grid Structure:** Built using nested CSS Grid containers (`grid-template-columns`, `grid-template-rows`, `fr` units, `minmax()`, and explicit line spans) to organize the sidebar, two-row header, 2×3 projects grid, announcements panel, and trending card.
- **Window-Reactive Sizing:** While not a 100% mobile-first responsive layout, the grid tracks and flexible units (`fr` and `minmax()`) adapt smoothly to varying desktop window sizes without horizontal overflow.
- **Custom Typography:** Pairs [VALORANT](https://www.dafont.com/valorant.font) for primary dashboard and section headings with [Relationship of Mélodrame](https://www.dafont.com/relationship-of-melodrame.font) for card titles and user handles, hosted locally in `.woff2` format via `@font-face`.

## Built With

- HTML5
- CSS3 (CSS Grid, Custom Properties, `@font-face`)

## Credits & Assets

- **Curriculum:** [The Odin Project : Intermediate HTML and CSS](https://www.theodinproject.com/paths/full-stack-javascript/courses/intermediate-html-and-css)
- **Icons:** [Pictogrammers (Material Design Icons)](https://pictogrammers.com/)
- **Fonts:**
  - [VALORANT Font](https://www.dafont.com/valorant.font) via [DaFont](https://www.dafont.com/)
  - [Relationship of Mélodrame Font](https://www.dafont.com/relationship-of-melodrame.font) via [DaFont](https://www.dafont.com/)
- **Avatars:** Personal profile photo used for the main user avatar; custom avatar images for trending profiles.

## Font Licensing

All custom fonts are used strictly for personal and educational purposes. See [FONT_LICENSE.md](./FONT_LICENSE.md) for full details and removal requests.