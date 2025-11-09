# Development Guide

This guide describes the recommended workflow for working with the Expo template in this
repository.

## Tooling

- **Node.js** – target version 18.17 or later. Use a version manager such as `nvm` to align
  with project requirements.
- **npm** – use the version bundled with Node.js. npm 9+ is recommended for compatibility
  with Expo SDK 54.
- **Expo CLI** – installed automatically through the provided npm scripts. You do not need to
  install it globally.

## Running the App

```bash
npm start
```

After the Metro bundler starts you can press the on-screen shortcuts to launch Android, iOS,
or web previews. Alternatively run the platform-specific scripts directly:

- `npm run android`
- `npm run ios`
- `npm run web`

## Project Conventions

- Keep the root component in `App.tsx`. Create additional screens or components inside a
  `src/` directory if the project grows beyond a single file.
- Store images and other static files inside the `assets/` directory.
- When adding native modules, follow the Expo documentation to ensure they are compatible
  with the managed workflow.

## Testing and Quality

The blank template does not ship with automated tests or linters. Add your preferred tools
(Jest, React Native Testing Library, ESLint, Prettier, etc.) as the project requirements grow.
Be sure to document any new commands in the root `README.md` to keep the setup instructions
up to date.
