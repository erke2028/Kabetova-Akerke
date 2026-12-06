# AGENTS.md

## What this project is
A simple personal website in 3 languages (Kazakh, Russian, English).
No server, no login, no frameworks.

## Rules
- All texts are in `akerke.js`. Every language must have the same keys.
- `index.html` has only the page structure and `data-i18n` keys.
- Colors and design are in `akerke.css`. The site must look good on a phone.
- Use UTF-8. Use the correct Kazakh letters.

## Commands
- Check the JS file: `node -e "require('./akerke.js')"`
- Open the site: open `index.html`

## The site is OK when
- The language can be changed and no text is missing.
- It works on computer and phone.
- No phone number, address, grades or documents are shown.
- No secrets and no unused code.
