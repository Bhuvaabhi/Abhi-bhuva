# Salon Website - Source Code (src/)

This directory contains the source code for the Salon Website, a React-based web application built with Vite. The project showcases a modern salon website with pages for home, about, services, bridal services, contact, and sign-in functionality.

## Project Overview

- **Framework**: React 19.2.0
- **Build Tool**: Vite 7.2.4
- **Routing**: React Router DOM 7.10.1
- **Styling**: Custom CSS with responsive design
- **Deployment**: Ready for static site hosting

## Folder Structure

### Root Files
- `App.jsx` - Main application component with routing setup
- `App.css` - Global styles for the app layout
- `main.jsx` - Entry point that renders the React app
- `index.css` - Base CSS reset and global styles

### `assets/`
Contains static assets for the application:
- `images.js` - Image imports and exports
- `react.svg` - React logo SVG

### `components/`
Reusable UI components:
- `Header.jsx` & `Header.css` - Navigation header
- `Footer.jsx` & `Footer.css` - Site footer
- `Card.jsx` & `Card.css` - Generic card component for displaying content

### `pages/`
Page components for different routes:
- `Home.jsx` & `Home.css` - Landing page
- `About.jsx` & `About.css` - About the salon page
- `Services.jsx` & `Services.css` - Services offered page
- `Bridal.jsx` & `Bridal.css` - Bridal services page
- `Contact.jsx` & `Contact.css` - Contact information page
- `SignIn.jsx` & `SignIn.css` - User sign-in page

## Getting Started

To run the development server:
1. Navigate to the project root directory
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open `http://localhost:5173` in your browser

## Build for Production

Run `npm run build` to create an optimized production build in the `dist/` folder.

## Features

- Responsive design for mobile and desktop
- Client-side routing with React Router
- Modular component architecture
- Clean CSS styling with custom properties
- Fast development with Vite's hot module replacement

## Contributing

When adding new features:
1. Create components in the appropriate folder (`components/` or `pages/`)
2. Follow the existing naming convention (ComponentName.jsx and ComponentName.css)
3. Update routing in `App.jsx` if adding new pages
4. Ensure responsive design in CSS files
