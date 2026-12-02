# Mistbound

**A dark-fantasy puzzle adventure that runs entirely offline in a single HTML file.**
**مغامرة ألغاز في عالمٍ سحريّ مظلم، تعمل دون إنترنت من ملف HTML واحد.**

Ashgrave, a sorcerer who feared death and forgetting, has covered six isles in an enchanted mist, turned their people to stone and sealed their castles with locks that only a mind can open. You are the Wayfarer. Cross the isles by boat, break the locks, defeat his followers one by one, take their powers, and find out what lies beyond the mist.

> 🇸🇦 العربية الفصحى · 🇬🇧 English · 🇹🇷 Türkçe. You can switch language at any time from inside the game.

---

## Features

- **Story campaign:** 6 isles with 54 levels. Each isle is a different kind of experience: puzzles, an investigation, a race against melting ice, and riddle gates.
- **6 villains with backstories:** Caspian the Drowned, Thessaly Thorne, Silas Vane the Two-Faced, Isolde Rime the Frost Queen, Hadrik the Cinder Smith, and Ashgrave himself.
- **5 powers taken from defeated villains**, usable in later levels:
  - reveal a correct step
  - highlight mistakes
  - strike out wrong answers
  - freeze time
  - double your charges
- **Book of Secrets:** 16 pages that you unlock by defeating guardians and decoding cipher messages. The last page holds the companion Wick's secret.
- **18 puzzle types**, every one generated fresh on each play:

  | Category | Games |
  |---|---|
  | Arcane trials | Mirrors of Light (laser), Rune Memory, Break the Cipher (Caesar wheel), Lighthouse Signals (Morse code), The Abjad Lock (Arabic abjad numerals), The Merchant's Scales (counterfeit coin), Vault Lamps (binary numbers) |
  | Mobile favourites | Potion Vials (water sort), Spell Threads (Flow), Spirit Path (Zip), The Sealed Vault (Rush Hour) |
  | Logic puzzles | Queens, Seal Square (Sudoku), Sun & Moon (Takuzu), Hidden Glyph (Nonogram), Bridges (Hashi) |
  | Classics | 2048, Gem Lock (Mastermind) |
  | Story only | Investigations and riddles: *The Golden Key* case and the Volcano Gates |

- **Progression:** stars, gold, a daily reward streak, chests, and buildings that you rebuild on each isle.
- **Training Hall:** play any game freely, at any difficulty, outside the story.
- **No dependencies:** plain HTML, CSS and JavaScript. It needs no build step and no network. Progress is saved in the browser with `localStorage`.

---

## How to play

1. Download `index.html`.
2. Open it in a browser: Chrome, Safari, Firefox or Edge.

That's it. The game works offline on both mobile and desktop.

> **iPhone users:** WhatsApp and the Files app preview may not run the game properly. Open the file in Safari or Chrome instead.

### Play online with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
4. After a minute the game will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Project structure

```
.
├── index.html   # the whole game: markup, styles, scripts, art (inline SVG), and all three languages
└── README.md
```

All art is inline SVG, and sound effects are generated with the Web Audio API. No external assets are loaded.

---

## Roadmap

- [ ] More cipher and science puzzles (star maps, gears, tower clock, Pigpen cipher)
- [ ] Split the single file into modules (games, story, i18n, styles) as the project grows
- [ ] Native-speaker review of the Turkish translation
- [ ] PWA support (install to home screen, offline cache)
- [ ] More chapters after Ashgrave's tower

---

## نبذة بالعربية

**Mistbound** لعبة ألغاز بقصة غامضة، تجري في مملكة من ست جزر غطّاها ضباب الساحر «آشغريف». تعبر الجزر بقاربك وتحلّ الألغاز لتفكّ السحر عن أهلها، وفي آخر كل جزيرة تهزم أحد أتباع الساحر بعد أن تعرف قصته، فتأخذ قوّته وتستعملها في المستويات التالية.

- ٥٤ مستوى موزّعة على ٦ جزر، ولكل جزيرة تجربة مختلفة: ألغاز، وتحقيق في جريمة، وسباق مع الوقت، وبوابات حزازير.
- ١٨ نوعًا من الألغاز، منها شيفرة مورس وحساب الجُمَّل والنظام الثنائي والميزان، ويُولَّد كل لغز من جديد في كل مرة.
- دفتر أسرار من ١٦ صفحة، يكشف قصص الأشرار وسرّ «ويك».
- ثلاث لغات: العربية الفصحى والإنجليزية والتركية.
- ملف واحد يعمل دون إنترنت، ويُحفظ التقدّم في المتصفح.

**للعب:** نزّل ملف `index.html` وافتحه في المتصفح.
