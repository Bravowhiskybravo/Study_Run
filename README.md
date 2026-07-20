# StudyRun 🎓
https://bravowhiskybravo.github.io/Study_Run/

A Mario-style platformer where the ? blocks are flashcards, the enemies give you lives, and every coin you collect buys hints on hard questions. One HTML file. No login. No tracking. Works offline.

---

## How to Play

Run through the level, jump into **? blocks** to answer flashcard questions, stomp **Goombas** for extra lives, and collect **coins** to buy hints. Reach the finish flag to clear the level.

| Control | Keyboard | Mobile |
|---|---|---|
| Move | Arrow Keys / WASD | ◀ ▶ buttons |
| Jump | Space / ↑ / W | ▲ button |
| Punch ? block | F | ✊ button |
| Pause | Escape / P | ⏸ in HUD |

**Punch** lets you hit a ? block without jumping — useful when blocks are slightly out of reach.

---

## Quiz System

When you hit a ? block a multiple-choice quiz appears.

- **Correct** → points + score multiplier, block is cleared
- **Wrong (first time)** → lose a life, see the correct answer briefly, then get another attempt at no cost
- **Wrong (second+ attempt)** → no life lost, keep trying until you get it right
- **Timer runs out** → lose a life, question moves on
- **Hint (🪙 10 coins)** → eliminates one wrong answer. One hint per question

The quiz question is always shown at the top. Answers scroll if they're long.

---

## Spaced Repetition (SRS)

StudyRun tracks how well you know each card using an SM-2-style spaced repetition system, persisted to `localStorage` across sessions.

- Cards you struggle with appear **more often** in the level (up to 4× more blocks)
- Cards you know well appear **less often**
- The corner dot on each ? block shows memory strength:
  - 🔴 Red — weak (seen recently, got it wrong)
  - 🟡 Yellow — mid
  - 🟢 Green — strong
  - 🔵 Cyan — mastered

The session summary shows which cards need the most review.

---

## Lives & Coins

- Start with **3 lives** ♥
- Stomp a Goomba → **+1 life** (1UP fanfare plays)
- Fall into a pit → lose a life, respawn
- Wrong answer or timeout → lose a life
- **0 lives** → death screen: answer one question correctly to respawn, wrong = game over

**Coins** bob between ? blocks throughout the level. Collect 10 coins to afford a hint.

---

## Loading Study Material

Hit **▶ PLAY** with an empty box to instantly play a CS demo. Or load your own material — zero barrier.

### 📋 Paste Tab
Paste anything — StudyRun's parser handles most formats automatically:

```
Term      Definition          (Quizlet export — tab separated)
Term - Definition
Term: Definition
Q: What is photosynthesis?
A: Converting light into glucose
1. Term
   Definition on next line
```

Drag and drop `.txt`, `.csv`, or `.pdf` files directly onto the text area. Or tap **📁 Upload File**.

### ✨ AI Generate Tab
Type any topic and Claude generates flashcards instantly.

- Requires internet connection
- Uses the Anthropic Claude API
- Choose card count (8 / 12 / 20 / 30) and difficulty level
- Generated cards load into the Paste tab for review before playing

### 🔗 URL Tab
Paste a URL to import directly:

- **Wikipedia** — fetches article sections and generates Q&A cards automatically. Free, no API key needed
- **Quizlet** — paste a public set URL to import all terms and definitions. Requires a public set (not private)

### 📷 Camera Tab
Take a photo of handwritten notes, a textbook page, or any printed material. Tesseract.js reads the text and sends it to the parser.

- ~4MB download on first use, cached offline after
- Works best on clearly printed text with good lighting
- Handwritten notes work but accuracy varies — always review in the preview screen

**PDF notes:**
PDF.js is loaded on demand when a PDF is detected. Works on PDFs with a real text layer (exported from Google Docs, Word, Notion, etc.). Scanned/image PDFs return no text — copy-paste from those instead.

### 💾 Saved Decks Tab
Name and save any loaded deck to `localStorage`. Reload it anytime without re-pasting. Tap a deck name to load, ✕ to delete. Up to 20 saved decks.

### Quick-Start Demo Pills
Tap any subject pill on the start screen to load a pre-built deck instantly:

- 💻 CS Basics
- 🧬 Biology
- 📜 History
- 📐 Math
- 🗣 Spanish

### URL Parameters
Share a pre-loaded deck via URL:

```
# Load a built-in demo set
studyrun.html?deck=bio

# Encode up to 20 cards inline (Term|Definition, comma separated)
studyrun.html?cards=CPU|Processor,RAM|Memory,DNS|Name+system
```

---

## Card Preview Screen

Before every game, the preview screen shows all detected cards with their current SRS memory status (NEW / WEAK / MID / STRONG / MASTERED). Review here to catch any parser errors before playing.

---

## Levels & Difficulty

Each level uses the same deck but difficulty increases:

| Level | Enemies | Timer speed | Score multiplier |
|---|---|---|---|
| 1 | 3 | Slowest | ×1 |
| 2 | 5 | Slightly faster | ×2 |
| 3+ | +2 per level (max 12) | Increases | ×level |

? block positions are **shuffled randomly** each level so the same card doesn't always appear in the same place.

A **"GET READY"** countdown plays before each level starts. Level themes change the sky colour each level (day → sunset → night → dusk → bright).

---

## Zen Mode

Toggle before starting. Slower fall speed, no streak reset on wrong answers. Good for learning new material without the pressure.

---

## Session Summary

At the end of each session (tap **End** or finish all levels):

- ⭐ Star rating (accuracy-based)
- Time played, accuracy %, score, best streak, cards seen, level reached
- **Needs review** — the weakest cards from this session, prioritised for next time
- Share button — copies a session summary to clipboard or native share sheet
- QR code — encodes the deck as a URL (up to 20 cards) for easy sharing

---

## Scoreboard

Top 5 all-time scores saved to `localStorage`, shown on the game over screen with level and date.

---

## Deployment (GitHub Pages)

1. Create a new GitHub repository
2. Upload `studyrun.html` (rename to `index.html` if you want a clean URL)
3. Go to **Settings → Pages → Source → main branch**
4. Your game is live at `https://yourusername.github.io/your-repo/`

No build step. No dependencies. No server. The file is ~85KB.

---

## PWA — Install as an App

StudyRun registers a service worker on load, making it installable as a Progressive Web App on iOS and Android:

- **iOS**: Share → Add to Home Screen
- **Android**: browser menu → Install App / Add to Home Screen

Once installed it works fully offline (demo sets and previously loaded cards only — AI generation and URL import require internet).

---

## Technical Notes

- **Single file** — all HTML, CSS, and JS in one `studyrun.html`. No external dependencies at runtime except Google Fonts (optional) and on-demand CDN loads for PDF.js and Tesseract.js
- **Canvas rendering** — the game world is drawn on an HTML5 canvas. Pixel art character with walking animation, punch mechanic, power state palettes
- **No tracking** — zero analytics, no cookies, no external calls except the ones you explicitly trigger (AI, URL import, OCR, QR)
- **SRS storage key** — `sr5_srs` in localStorage. Clear this to reset all memory progress
- **Scores storage key** — `sr5_scores`
- **Saved decks key** — `sr5_decks`
- **Last paste key** — `sr5_lastpaste` (restored automatically on next visit)

---

## Known Limitations

- Quizlet URL import uses an unofficial API endpoint and may break if Quizlet changes their structure. The CSV export path in the Paste tab is the reliable fallback
- AI card generation requires an Anthropic API key — if the API returns a 401/403, direct users to [console.anthropic.com](https://console.anthropic.com)
- OCR accuracy on handwritten notes is variable. Printed text works well; cursive handwriting may need manual correction in the Paste tab
- PDF support requires a real text layer. Scanned documents return no extractable text
- QR code sharing encodes up to 20 cards in the URL. Larger decks fall back to the plain page URL
- The service worker uses `URL.createObjectURL` for inline registration, which does not work on `file://` protocol — open via a local server or GitHub Pages for PWA features

---

## Credits

Built as a single-file study tool. Uses:
- [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla) — PDF text extraction
- [Tesseract.js](https://tesseract.projectnaptha.com/) — in-browser OCR
- [QR Server API](https://goqr.me/api/) — QR code generation
- [Google Fonts](https://fonts.google.com/) — Press Start 2P
- [Anthropic Claude API](https://www.anthropic.com/) — AI card generation
