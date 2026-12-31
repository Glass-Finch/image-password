<h1 align="center">image-password</h1>

<p align="center">
  <strong>A door that opens for the people who were there.</strong>
</p>

<p align="center">
  <a href="https://image-password.vercel.app"><strong>Live demo: image-password.vercel.app</strong></a>
</p>

<p align="center">
  <img alt="Next.js 14" src="https://img.shields.io/badge/Next.js-14-000?style=flat-square">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-5fe3d6?style=flat-square">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.9-a78bfa?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-ffd86b?style=flat-square">
</p>

<p align="center">
  <a href="https://yugioh.shubadub.com"><img src="docs/site/trials-of-the-fairies.webp" alt="Yu-Gi-Oh! Trials of the Fairies: a reference deck of cards beside the button that starts the challenge" width="640"></a>
</p>

---

Passwords make you remember something meaningless. This makes you remember something you already know: pick the right pictures, answer what only the invited could know, and you are in. It is a Next.js app with themeable challenges and analytics, built for family pages, invitations, memorials, and anything meant for a known circle instead of the entire internet.

The theme it ships with is **Yu-Gi-Oh! Trials of the Fairies**, a fairy-deck building challenge. You study fifteen Fairy-type cards, then prove you belong by completing the deck across three rounds of Monster, Spell and Trap cards. The whole Yu-Gi-Oh system is content, not code, so the same engine runs any theme you drop in. See [Current Theme: Yu-Gi-Oh Fairy Deck](#current-theme-yu-gi-oh-fairy-deck) for how it is wired.

## Who this is for

- **Someone who wants to let the right people in without a password.** A family page, a party invitation, a memorial: the visitors already know the answers, because they were there.
- **A person who cannot manage passwords well,** for reasons of age, disability or stress, and can recognise a picture.
- **A builder** who wants a themeable knowledge-challenge gate with analytics to drop in front of their own content.

## Why contribute

- **Accessibility.** Image challenges need solid alternatives for people who cannot see the images. That work is not finished.
- **Security review.** A shared-knowledge gate is only as strong as the knowledge is private. Clear guidance and rate limiting are welcome.
- **Themes.** The architecture is theme-agnostic. A new theme is the easiest way to start. See [CONTRIBUTING.md](CONTRIBUTING.md).

## The larger idea

Passwords ask people to remember something meaningless. This asks what they already remember. The same idea, memories as keys, got carried much further in **[Deception Pass](https://github.com/Glass-Finch/DeceptionPass)**, where five remembered answers unlock an encrypted vault for someone in danger. This repo is where that idea first learned to walk.

## Core features

- **Study phase**: pre-challenge image examination with progressive loading.
- **Multi-round challenge**: configurable difficulty (default: 3 rounds).
- **Mobile optimized**: double-tap zoom, responsive design.
- **Theme system**: JSON-based content configuration, shipping the Yu-Gi-Oh Trials of the Fairies deck by default.
- **Analytics**: user behavior, geographic, and device tracking.
- **Error recovery**: error boundaries with friendly fallbacks.

## Tech stack

- Next.js 14 + React 18 + TypeScript 5.9
- TailwindCSS + Framer Motion
- Supabase (PostgreSQL analytics)
- Jest + Testing Library

## Quick start

```bash
git clone <repository>
cd image-password
npm install
cp .env.example .env.local
# Edit .env.local with your configuration
npm run dev
```

## Environment configuration

```bash
# Required
DEFAULT_SUCCESS_URL=https://your-destination.com
NEXT_PUBLIC_SUCCESS_URL=https://your-destination.com
NEXT_PUBLIC_LOSS_REDIRECT_URL=https://your-study-url.com

# Optional Analytics
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-key
NEXT_PUBLIC_ANALYTICS_ENABLED=true
```

## Project structure

```
src/
├── app/
│   ├── api/analytics/          # Analytics endpoints
│   ├── page.tsx                # Main game interface
│   └── success/page.tsx        # Success redirect
├── components/
│   ├── game/                   # Game mechanics
│   ├── collection/             # Image display
│   ├── providers/              # React context
│   └── ui/                     # Reusable components
├── config/
│   └── collection-configs.ts   # The deck: the fifteen fairy cards, theme colours
├── hooks/
│   ├── useAnalytics.ts
│   ├── useGameState.ts
│   └── useText.ts
├── utils/
│   ├── gameErrors.ts           # Error constants and validation
│   ├── analyticsUtils.ts       # Analytics helpers
│   └── gameLogic.ts            # Round generation
└── types/game.ts

public/
├── images/items/               # Theme assets
│   ├── reference/              # Study collection (exactly 15 items)
│   ├── correct/                # Valid answers (15+ per category)
│   └── distractors/            # Wrong answers (70+ items)
├── items.json                  # Image metadata
└── config/text/en.json         # Theme text: title, round labels, every on-screen line
```

## Current Theme: Yu-Gi-Oh Fairy Deck

The shipped theme is **Yu-Gi-Oh! Trials of the Fairies**, a fairy-deck building challenge. A visitor who grew up on the game recognises the cards; a stranger does not, and that is the gate.

**How the round plays:**

1. **Study phase.** Fifteen Fairy-type reference cards are laid out to examine. These are the deck you are proving you know.
2. **Three challenge rounds**, in order:
   - **Monster Cards**: pick the Fairy monster that belongs in the deck, not the impostor.
   - **Spell Cards**: pick the Spell that supports the deck.
   - **Trap Cards**: pick the Trap that protects it.
3. **Deck complete.** Clear all three rounds and the door opens to the destination behind the gate.

**Where it is wired:**

- **Deck and visuals**: File: `src/config/collection-configs.ts` · What it sets: The fifteen `fairy-1` … `fairy-15` reference cards, theme colours, success message
- **Round order and copy**: File: `public/config/text/en.json` · What it sets: Title (`Yu-Gi-Oh! Trials of the Fairies`), the `monster` / `spell` / `trap` round types and their card labels, every line of text
- **Card images**: File: `public/images/items/` · What it sets: `reference/` (the fifteen Fairy cards), `correct/` (valid cards per round), `distractors/` (wrong cards)

To build a different theme, replace the JSON configuration, the image assets and the metadata. No code changes needed: the Yu-Gi-Oh deck is data the engine reads, not logic baked into it.

## Development

```bash
npm run dev          # Start server
npm run build        # Production build
npm run lint         # ESLint
npm run type-check   # TypeScript
npm test             # Test suite
```

See [CODE-STYLE.md](CODE-STYLE.md) for conventions, [BRAND-KIT.md](BRAND-KIT.md) for the Monokai palette, and [STYLE-GUIDE.md](STYLE-GUIDE.md) for how the copy is allowed to sound.

## Building a new theme

The engine is theme-agnostic. A new theme is three things, no code:

**Text (`public/config/text/en.json`):**

```json
{
  "game": { "title": "Your Challenge Title", "subtitle": "Prove your expertise" },
  "rounds": {
    "types": ["category1", "category2", "category3"],
    "labels": { "category1": "Category 1", "category2": "Category 2", "category3": "Category 3" }
  }
}
```

**Images (`public/images/items/`):** `reference/` (exactly 15 study items), `correct/` (15+ valid choices per category), `distractors/` (70+ wrong choices).

**Metadata (`public/items.json`):**

```json
[
  { "id": "item-001", "image": "/images/items/reference/item-001.jpg", "item_type": "reference", "tags": ["reference"] }
]
```

Swap those three and the Yu-Gi-Oh deck becomes anything you want.

## Analytics

Optional, via Supabase. Run `supabase-schema.sql` in your Supabase project to create `game_sessions` and `round_attempts` with indexes and views.

**Tracked per session:** geographic (IP-based), device (browser, OS, screen), traffic attribution (referrer, UTM), new vs returning. **Per round:** performance, timing, selection accuracy by category.

```sql
-- Geographic performance
SELECT country, COUNT(*) AS sessions, ROUND(AVG(total_duration)/1000) AS avg_seconds
FROM game_sessions WHERE country IS NOT NULL GROUP BY country;
```

Analytics is non-blocking: if it fails, gameplay is unaffected.

## Deployment

**Vercel:** connect the repo, add the environment variables in the dashboard, deploy on push to `main`. **Database:** create a Supabase project, run `supabase-schema.sql` in the SQL editor, add the connection details to the environment.

## Testing

43 tests cover game logic and round generation, analytics tracking, error-boundary behavior, and the pure utility functions. Run with `npm test`, or `npm test -- --watch` during development.

## Projects that used to live here

Deception Pass and the King Maki Lisk hub were once kept on branches of this repo. They have their own homes now: [Glass-Finch/DeceptionPass](https://github.com/Glass-Finch/DeceptionPass) and [makijurowski/KingMakiLisk](https://github.com/makijurowski/KingMakiLisk). Any `deception-pass` or `maki-hub` branch still listed here is a stale copy and can be deleted.

## Licence

The code is **MIT**. The Yu-Gi-Oh card images are Konami's and are used here only as challenge content for a non-commercial demo; they are not part of the MIT grant.

## Who makes this

We are **Maki Lisk** (King Maki Lisk), a software and data engineer who came up through Apprenti at Microsoft and went on to Northwestern Mutual. We are also an author, an artist, a mother of eight, and a write-in candidate for president. We design and direct everything in this repository.

Glass Finch Development Studios and Cerebral Magic are ours too. Who we are, and how everything we build fits together, is told once, on [the King Maki Lisk README](https://github.com/makijurowski/KingMakiLisk#the-family).

<!-- The same footer closes every README we have. -->
---

**Use it.** Tap a picture to see it full size, or a name to open the site.

<table>
  <tr>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/starwoven.webp"><img src="https://maki-lisk.vercel.app/img/sites/starwoven.webp" alt="Starwoven, a picture of the site" width="220"></a><br><a href="https://starwoven.app"><strong>Starwoven</strong></a></td>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/deception-pass.webp"><img src="https://maki-lisk.vercel.app/img/sites/deception-pass.webp" alt="Deception Pass, a picture of the site" width="220"></a><br><a href="https://deception-pass.vercel.app"><strong>Deception Pass</strong></a></td>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/transtrackr.webp"><img src="https://maki-lisk.vercel.app/img/sites/transtrackr.webp" alt="TransTrackr, a picture of the site" width="220"></a><br><a href="https://transtrackr.vercel.app"><strong>TransTrackr</strong></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/transcribe-me.webp"><img src="https://maki-lisk.vercel.app/img/sites/transcribe-me.webp" alt="TranscribeMe, a picture of the site" width="220"></a><br><a href="https://transcribe-me-site.vercel.app"><strong>TranscribeMe</strong></a></td>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/audio-queendom.webp"><img src="https://maki-lisk.vercel.app/img/sites/audio-queendom.webp" alt="Audio Queendom, a picture of the site" width="220"></a><br><a href="https://fl-server-site.vercel.app"><strong>Audio Queendom</strong></a></td>
    <td align="center"><a href="https://maki-lisk.vercel.app/img/sites/trials-of-the-fairies.webp"><img src="https://maki-lisk.vercel.app/img/sites/trials-of-the-fairies.webp" alt="Trials of the Fairies, a picture of the site" width="220"></a><br><a href="https://yugioh.shubadub.com"><strong>Trials of the Fairies</strong></a></td>
  </tr>
</table>

**Read it:** [King Maki Lisk](https://maki-lisk.vercel.app) | [The Book of Maki](https://maki-lisk.vercel.app/#read) | [Short stories](https://maki-lisk.vercel.app/stories/) | [The Mother on Paper](https://maki-lisk.vercel.app/receipts/the-mother-on-paper.html) | [The Giving Ledger](https://maki-lisk.vercel.app/giving/) | [Letters from a Ghost](https://lettersfromaghost.com)

**Watch it:** [Hotel Deadland](https://maki-lisk.vercel.app/hotel-deadland/) | [YouTube](https://www.youtube.com/@MakiLisk77) | [TikTok](https://www.tiktok.com/@makijane0)

**Find us:** [LinkedIn](https://www.linkedin.com/in/makijurowski) | [Instagram](https://www.instagram.com/makimotherfuckinglisk) | [Reddit](https://www.reddit.com/user/Qthulu) | [makijurowski](https://github.com/makijurowski) | [Glass Finch](https://github.com/Glass-Finch)
