# Blueprint Studio - Smart Home Layout Designer

A React-based application for designing and sharing home automation blueprints with contractors, specializing in smart device placement and electrical planning.

## Quick Start

Install project dependencies:

```bash
npm install
```

Launch development server:

```bash
npm run dev
```

Access at [http://localhost:3000](http://localhost:3000)

## Core Features

- **Interactive Blueprint Designer**: Visual room layout with wall placement and dimension tracking
- **Smart Device Catalog**: Comprehensive home automation components:
  - Smart power outlets and USB charging ports
  - Intelligent lighting controls and dimmers
  - Environmental sensors (motion, temperature, humidity)
  - Overhead and accent lighting fixtures
  - Network ports, media connectors, and climate controls
- **Device Configuration**:
  - Drag-and-drop placement
  - Orientation adjustment
  - Multiple mounting positions
  - Selection and removal tools
- **Project Management**:
  - Export project data as JSON
  - Import existing configurations
  - Automatic browser storage

## Sharing with Contractors

Generate portable website:

```bash
npm run build
```

Creates `dist` folder with static files.

## Netlify Deployment

Automatic deployment configured via Netlify CI/CD.

### Manual Deployment

Use Netlify CLI or dashboard.

### Live Site

Accessible at `https://[your-project].netlify.app`

### Production Preview

```bash
NODE_ENV=production npm run build
npx serve dist
```

# PR Merge: 2026-07-27 15:46:17

# PR Update: 2026-07-27 15:46:37
