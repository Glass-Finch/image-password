# Code Style: how the code is allowed to look

The Glass Finch house conventions, applied to image-password. Canonical version lives in the [King Maki Lisk hub](https://github.com/makijurowski/KingMakiLisk/blob/main/CODE-STYLE.md).

## The two commandments

1. **No tech debt.** If a feature needs persistence, logging or error handling, build it now. No "v2," no `TODO` graveyards.
2. **Ask first, do not fix later.** Unclear scope gets one sharp question before a hundred wrong lines.

## The rule that matters most here

**No theme content in code.** This is a theme-agnostic engine. Colours, images, round labels and every on-screen word live in `src/config/collection-configs.ts`, `public/config/text/en.json` and `public/images/items/`. If you find yourself typing "Yu-Gi-Oh" or `#ae81ff` into a component, stop: it belongs in config. The test suite and the whole architecture depend on this holding.

## TypeScript

- `camelCase` for variables and functions, `PascalCase` for types and components, `SCREAMING_SNAKE_CASE` for constants.
- No `any`. Use `unknown` and narrow.
- Early returns over nested pyramids.
- Booleans read as questions: `isStudyPhase`, `hasCompletedRound`.

## Lean

- No dead code. Unused means deleted.
- Comments explain _why_, not _what_.
- One source of truth per concept. Import it, do not copy it.

## Tests

- Jest + Testing Library. Test real logic and real edge cases, not that a constant exists.
- Mock only at the edges (analytics writes, network). Pure game logic runs for real.
- Specific assertions. `toBe(3)`, not `not.toBe(0)`.

## Errors

- Error boundaries catch render failures and show a friendly fallback. Analytics failures are non-blocking and never break gameplay. Both are already wired; keep them that way.

## Git

- **Never commit without being asked.**
- Branch, PR, checks, then a human merges. No direct pushes to `main`.

## The look

Follows [BRAND-KIT.md](BRAND-KIT.md): the active theme's palette, system fonts, mobile first, 48px tap targets, 16px minimum font so iOS does not zoom. Labels tied to inputs, visible focus, reduced motion respected.
