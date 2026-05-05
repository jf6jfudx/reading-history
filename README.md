# Reading History

A personal reading log web tool. Single HTML file, no build step.

## Features

- Search books via Google Books API (auto-fill title, author, cover)
- 14-genre keyword-based auto classification
- AI summary generation via Gemini API (with auto-retry on rate limits)
- localStorage persistence (your data stays in your browser)
- Bulk summary generation (with 6.5s rate-limit spacing)
- Switchable Gemini model (2.5 Flash / Flash-Lite / 2.0 Flash)

## Usage

1. Open the deployed site in a browser
2. Set your Gemini API key in the settings (saved in localStorage)
3. Search for a book → fill metadata → generate AI summary

## Stack

- Pure HTML/CSS/JavaScript (single file)
- Chart.js (CDN)
- Google Fonts
- Google Books API (no key required for basic search)
- Gemini API (your own key)

## Privacy

All reading data is stored in your browser's localStorage.
No data is sent to any server other than Google Books API and Gemini API.
