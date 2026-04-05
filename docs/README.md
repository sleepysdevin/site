# Sleepy Studio

A Ruby on Rails website for Sleepy Studio - a creative studio/booking service.

## Contact
- Email: booking@sleepystudio.xyz

## Tech Stack
- Ruby on Rails 8.1
- TypeScript (vanilla)
- Tailwind CSS 4.x
- esbuild for JS bundling

## Development

### Prerequisites
- Ruby 3.2+
- Node.js & npm
- SQLite3

### Setup
```bash
cd /home/yepyep/sleepysite
bundle install
npm install
```

### Running
```bash
bin/dev
```

### Building
```bash
npm run build:css
npm run build:js
```

## Project Structure
- `app/controllers/` - Rails controllers
- `app/views/` - Rails views
- `app/javascript/` - TypeScript files
- `app/assets/stylesheets/` - Tailwind CSS
- `public/` - Static assets (logo, etc)