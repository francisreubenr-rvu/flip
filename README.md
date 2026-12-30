<p align="center">
  <a href="https://francisreubenr-rvu.github.io/flip/"><img src="docs/images/banner.webp" alt="flip, a focus timer that looks like the notebook next to your keyboard. A flip clock reads 25:00 above five pages: Daily, Focus, Sound, Rest and Play." width="100%"></a>
</p>

Flip is a calm focus app made of paper and ink. It is one web page with five notebook spreads, and you scroll through them as the day goes on.

**[Open flip](https://francisreubenr-rvu.github.io/flip/)**

<p align="center">
  <img src="docs/images/focus.webp" alt="The Focus page: a 25-minute timer on graph paper, with tabs for short and long breaks and sea creatures drawn along the bottom." width="100%">
</p>

| Page | What's on it |
|---|---|
| **Daily** | Your intention for the day and a log of what you got done |
| **Focus** | A 25-minute timer with break modes and a session count |
| **Sound** | Rain, binaural beats, a café, a forest or brown noise |
| **Rest** | Box breathing, guided by an orb |
| **Play** | Tic-tac-toe, a slide puzzle and word unscrambling, unlocked once you've worked |

There is also [byox](https://francisreubenr-rvu.github.io/flip/byox), a searchable list of 354 "build your own X" tutorials that keeps track of the ones you've started.

Everything you type stays in your browser. There is no account and no server, and it never nags.

## Run it

You need [Bun](https://bun.sh).

```bash
git clone https://github.com/francisreubenr-rvu/flip.git
cd flip
bun install
bun dev
```

Open `http://localhost:3000/flip`. A push to `main` builds the site and publishes it to GitHub Pages.

## Files

```text
app/page.tsx          the five spreads
app/byox/             the tutorial list
app/components/       timer, sounds, breathing, games and spare clock designs
app/globals.css       paper, ink and every other colour
lib/byox/             the tutorial data
public/audio/         sound loops
scripts/              screenshot and reference-gathering helpers
docs/                 pictures and the move to GitHub Pages
```

Folders under `app/` that start with an underscore are parked. They hold the first versions of [PUMPS](https://github.com/francisreubenr-rvu/pumps) and [Ledger](https://github.com/francisreubenr-rvu/ledger), which now have repos of their own, and they aren't part of the site.

Built with Next.js, React, Framer Motion and Tailwind CSS. [DESIGN.md](DESIGN.md) describes the look, and [PRODUCT.md](PRODUCT.md) the thinking behind it.
