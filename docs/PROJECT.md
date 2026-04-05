# Sleepy Studio - Project Documentation

## Overview

Sleepy Studio is a creative studio website built with Ruby on Rails. The site serves as a landing page with contact information for booking inquiries.

## Contact
- Email: booking@sleepystudio.xyz

## Tech Stack Philosophy

### Why Ruby on Rails (No React)

We are committed to **Ruby on Rails only** - no React in this project.

**Our Principles:**
1. **Server-side rendering** - Rails handles all view rendering
2. **No JavaScript frameworks** - No React, Vue, Angular, or Svelte
3. **Progressive enhancement** - JavaScript enhances UX, not required for core functionality
4. **Convention over configuration** - Rails conventions over custom setups

**What's Included:**
- Ruby on Rails 8.1
- TypeScript (vanilla, no React)
- Turbo/Stimulus/Hotwire for interactivity
- Tailwind CSS 4.x for styling
- esbuild for JS bundling

### Why No React?

1. **Complexity** - React adds build complexity, state management, and client-side routing
2. **SEO** - Server-rendered Rails pages are better for SEO
3. **Performance** - Less JavaScript means faster load times
4. **Simplicity** - Fewer files, less tooling, easier debugging
5. **Team size** - Small team doesn't need SPA complexity

## Development

### Prerequisites
- Ruby 3.2+
- Node.js & npm
- SQLite3

### Commands
```bash
# Install dependencies
bundle install
npm install

# Run development server
bin/dev

# Build assets
npm run build:css
npm run build:js
```

## Project Structure

```
app/
├── controllers/     # Rails controllers
├── views/          # ERB templates
├── javascript/     # TypeScript files
└── assets/         # Stylesheets and builds

public/
├── assets/         # Precompiled assets
└── sleepylogo2.png # Logo image

docs/
└── README.md       # This file
```

## Design

### Black Theme
- Background: `zinc-950` (very dark)
- Card: `zinc-900` with border
- Text: `gray-400` for links, `white` for main text
- Shadow: `shadow-lg shadow-black/50`

### Layout
- Centered content
- Logo at top
- Contact card below
