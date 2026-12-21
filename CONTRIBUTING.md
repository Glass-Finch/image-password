# Contributing to image-password

You want to help. Good. Here is how to do it without making anyone's day worse.

## The short version

1. Fork it, branch off `main`, make your change small and focused.
2. Match the house style: [CODE-STYLE.md](CODE-STYLE.md) for code, [STYLE-GUIDE.md](STYLE-GUIDE.md) for words, [BRAND-KIT.md](BRAND-KIT.md) for anything with a colour.
3. Run the checks: `npm run lint`, `npm run type-check`, `npm test`, `npm run build`.
4. Open a pull request that says what changed and why.
5. Wait for a human. Nothing merges to `main` on its own.

## The easiest way to start: a theme

The architecture is theme-agnostic, so a new theme needs **zero code**. Add a palette to `collection-configs.ts`, a text file to `public/config/text/`, and images to `public/images/items/` (reference, correct, distractors). Make it a whole, coherent look. A memorial, a wedding, a fandom, a company onboarding gate: if the right people know the answers and strangers do not, it works.

## What is especially welcome

- **Accessibility.** Image challenges genuinely need alternatives for people who cannot see the images. This is the most valuable thing you could work on.
- **Security review.** A shared-knowledge gate is as strong as the knowledge is private. Rate limiting, guidance on choosing un-guessable questions, and honest docs about what this does and does not protect are all welcome.
- **Fixes that work on a cheap phone.** That is the real test device.

## What makes a change easy to merge

- Small and in scope. One idea per pull request. Do not rename the world while fixing a button.
- Finishes itself. No new tech debt, no "tests later."
- Keeps theme content out of code. See [CODE-STYLE.md](CODE-STYLE.md).

## Be a person about it

Disagreement is useful, cruelty is not. Take the note, fix the thing, move on.

## Licence

Code is **MIT**, so your contribution ships under MIT. Do not add copyrighted images to a theme and present them as freely licensed; the shipped Yu-Gi-Oh art is Konami's and is labelled as demo content.
