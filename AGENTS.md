# Repository Guidelines

## Project Structure & Module Organization

Jacobi Lie's Blog is an Astro 7 site (Firefly theme, Svelte islands, TypeScript) in the repository root. Main source code lives in `src/`: always-on routes in `src/pages`, toggleable feature routes in `src/feature-pages` (injected by the `featurePages` integration in `astro.config.mjs` based on `siteConfig.pages`, so a disabled feature emits neither a page nor a redirect stub), layouts in `src/layouts`, reusable UI in `src/components`, styles in `src/styles`, content in `src/content`, helpers in `src/utils`, and Markdown/HTML plugins in `src/plugins`. Site configuration is split across `src/config` with matching type definitions in `src/types`; prefer imports from `@/config` when available. Static files served directly belong in `public`, source-managed images in `src/assets`, and build automation in `scripts`.

## Build, Test, and Development Commands

Use `pnpm`; the `preinstall` script enforces it.

- `pnpm dev` or `pnpm start`: run the local Astro dev server.
- `pnpm check`: run Astro diagnostics.
- `pnpm type-check`: run `astro sync` and TypeScript with `--noEmit --isolatedDeclarations`.
- `pnpm format`: format `src` and `scripts` with Biome.
- `pnpm lint`: run Biome checks and safe fixes on `src` and `scripts`.
- `pnpm build`: fetch GitHub card data, generate LQIPs, run the Astro build, subset fonts, minify inline scripts, and generate Pagefind search output in `dist`.
- `pnpm preview`: preview the production build locally.
- `pnpm new-post <filename>`: scaffold a new content post.
- `pnpm new-d <content>`: scaffold a new dynamic entry.
- `pnpm lqips`: regenerate `src/constants/lqips.json` after changing images.

## Coding Style & Naming Conventions

Biome is the formatter and linter. It uses tabs for indentation and double quotes for JavaScript/TypeScript strings. Keep Astro and Svelte components in `PascalCase` (`PostCard.astro`, `Search.svelte`), config modules in `camelCase` ending with `Config.ts` (except `siteConfig.ts` and a few existing modules), and utilities in descriptive kebab case such as `date-utils.ts`. Keep `src/types` aligned with `src/config`. Avoid unrelated formatting churn.

## Testing Guidelines

There is no dedicated unit-test framework configured. Before submitting changes, run `pnpm exec biome ci ./src ./scripts`, `pnpm check`, `pnpm type-check`, and `pnpm build` for rendering, content, or generated asset work. For visual or interactive changes, verify with `pnpm dev` or `pnpm preview`.

## Commit & Pull Request Guidelines

Use Conventional Commits, matching the current history: `feat: ...`, `fix: ...`, and `chore: ...`. Keep commits focused on one concern. PRs should include a concise summary, validation commands run, and screenshots for UI changes.

## Security & Configuration Tips

Do not commit secrets, tokens, or service keys in config files. Keep deployment-specific settings in the target platform environment, and review generated files such as `dist`, `src/constants/lqips.json`, and `src/constants/github-card-data.json` before committing them.
