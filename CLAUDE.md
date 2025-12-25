# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Standard React + Vite application using React 19.2.0 with Hot Module Replacement (HMR). This is a minimal setup for learning React with Vite as the build tool.

## Development Commands

```bash
# Start development server with HMR
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint
npm run lint
```

## Architecture

- **Build Tool**: Vite 7.2.4 with @vitejs/plugin-react (uses Babel for Fast Refresh)
- **Entry Point**: [src/main.jsx](src/main.jsx) - renders the root App component with React StrictMode
- **Main Component**: [src/App.jsx](src/App.jsx) - simple counter example demonstrating React hooks
- **Configuration**:
  - [vite.config.js](vite.config.js) - minimal Vite configuration with React plugin
  - [eslint.config.js](eslint.config.js) - ESLint flat config with React Hooks and React Refresh plugins

## ESLint Configuration

Uses ESLint 9+ flat config format with:
- React Hooks plugin (recommended rules)
- React Refresh plugin for Vite
- Custom rule: `no-unused-vars` allows uppercase variables (pattern: `^[A-Z_]`)
- Target: ES2020 with browser globals
- Files: `**/*.{js,jsx}`
- Ignores: `dist/` directory

## File Structure

```
src/
├── main.jsx       # Application entry point
├── App.jsx        # Main App component
├── App.css        # App component styles
├── index.css      # Global styles
└── assets/        # Static assets (SVGs, images)
```
