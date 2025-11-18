# MSI Campus First Aid Locator

A modern, animated web application for locating first aid stations and emergency services on the MSI campus.

## Technologies Used

- **React 18** - UI Framework
- **Tailwind CSS** - Styling with utility-first CSS
- **Framer Motion** - Smooth animations and transitions
- **Vite** - Fast build tool and dev server
- **Leaflet** - Interactive maps (optional)
- **Lucide Icons** - Beautiful SVG icons

## Features

✨ **Modern UI with Glassmorphism** - Beautiful frosted glass effect
🎨 **Smooth Animations** - Framer Motion for delightful interactions
📍 **Location Finder** - Search for nearest first aid stations
☎️ **Emergency Contacts** - Quick access to emergency numbers
📋 **First Aid Guide** - Quick reference guide for common emergencies
🎯 **Responsive Design** - Works perfectly on all devices
⚡ **Fast Performance** - Vite for instant feedback

## Installation

1. Install Node.js from [nodejs.org](https://nodejs.org)

2. Install dependencies:

```bash
npm install
```

3. Start development server:

```bash
npm run dev
```

The app will open at `http://localhost:3000`

## Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
src/
├── components/
│   ├── Header.jsx       - Navigation bar
│   ├── Hero.jsx         - Hero section
│   ├── Locator.jsx      - First aid search
│   ├── Emergency.jsx    - Emergency contacts
│   ├── Guide.jsx        - First aid guide
│   └── Footer.jsx       - Footer
├── App.jsx              - Main component
├── main.jsx             - Entry point
└── index.css            - Global styles
```

## Configuration

Update the following files for your campus:

- `src/components/Locator.jsx` - First aid locations
- `src/components/Emergency.jsx` - Emergency numbers
- `tailwind.config.js` - Colors and branding

## License

MIT © 2025 MSI Health Services
