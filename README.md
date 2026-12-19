# Ooty Split 🏔️

A lightweight trip expense splitter for Gaurav, vishal, Yogesh, hemant and suresh.

## Features
- Add expenses, choose payer, category and participants.
- Equal split across selected participants.
- Net balances and simplified settlement suggestions.
- Browser localStorage persistence.
- Responsive mobile-friendly interface.

## Run locally
`npm install`
`npm run dev`

## Deploy to GitHub Pages
The included GitHub Actions workflow builds and deploys automatically on pushes to main. In Settings → Pages, set Source to GitHub Actions.

Note: this initial version stores data in each browser's localStorage. It is not yet synchronized across phones; a shared database is needed for that.