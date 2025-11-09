# Expo Template

This repository hosts an Expo project generated from the official blank TypeScript template.
It is intended to serve as a starting point for mobile or web applications that share a
React Native codebase.

## Requirements

- Node.js 18 or newer (Expo SDK 54 requires an active LTS release)
- npm 9 or newer (bundled with Node.js)
- Expo CLI (installed automatically when running the npm scripts)

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server with Expo Go support:
   ```bash
   npm start
   ```
3. Follow the prompts in the terminal to open the project in Expo Go, an Android emulator,
   the iOS simulator, or the web preview.

## Available Scripts

- `npm start` – launches the Expo development server.
- `npm run android` – opens the project on a connected Android device or emulator.
- `npm run ios` – opens the project in the iOS simulator (macOS only).
- `npm run web` – runs the Expo application in a web browser.

## Project Structure

- `App.tsx` – entry point for the React Native application.
- `index.ts` – Expo entry shim that registers the root component.
- `assets/` – static assets such as fonts and images.
- `docs/` – supplemental project documentation.

## Additional Documentation

See [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) for environment details and recommended
workflows when extending the template.
