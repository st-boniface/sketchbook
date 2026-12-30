# Sketchbook agent guidance

## Boundary

- This repository is one Expo app. It owns its product behavior and its data, and it depends on no other app at runtime.
- The rules of the app live in `lib/` as plain TypeScript without React Native, with tests next to them. Screens in `app/` use them and do not repeat them.
- Use an existing library or one of the shared repositories for reusable capabilities such as media, rendering or persistence instead of building them here.

## Product UI

- Screens are tools, not landing pages. Put the primary task, content, search and frequent actions in the first viewport, without slogans or marketing copy.
- Show a count or a metric only when it changes a decision or helps with the current task.
- Every navigation item, icon and action leads to a real, frequent destination or task.
- Prefer compact mobile layouts. Explain only where something is ambiguous, at the point of action.
- Empty states say what is missing and what to do next.

## Work

- `bun install --frozen-lockfile`, then `bun run verify` runs the tests, the type check and the web build.
- `bun run build:pages` builds the site as GitHub Pages serves it, below `/sketchbook/`.
- Upgrade the Expo SDK with `bunx expo install --fix`, which moves React, React Native and the native modules together. Renovate updates the rest.
- Keep the AsyncStorage keys. Changing one loses what people have stored.
