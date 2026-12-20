# Profile Card

A responsive personal profile card webpage built for the AveFold Software Engineer practical assignment. The code was generated and iterated on with OpenAI Codex.

**Live demo:** https://koushkidubey.github.io/profile-card/

## Features

- Name, professional role and three technical skills
- Light/dark mode toggle. It follows the system theme on first load and remembers your choice (localStorage)
- Live GitHub section: fetches public repo count and recently updated repos from the GitHub REST API, with loading and error states
- Copy email button with a "Copied!" confirmation
- Save contact button that downloads a .vcf file
- Responsive layout for desktop and mobile

## Tech

HTML, CSS and vanilla JavaScript in a single `index.html` file. No build step or dependencies.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

## How Codex was used

Codex generated the initial page, then I iterated with follow-up prompts to add the theme persistence, the GitHub API section, the contact features and the personalised intro, and tested each change in the browser at desktop and mobile widths.

## Author

Koushki Dubey
[GitHub](https://github.com/KoushkiDubey) · [LinkedIn](https://www.linkedin.com/in/koushki-dubey-11271436a)
