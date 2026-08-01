# 🐙 Octopussy — Key West Bar Crawl Trivia

Crawl Duval Street. Drink like a spy. Answer to advance.

**Octopussy** is a bar-crawl trivia game. You move bar to bar through a real
route of legendary spots, answer trivia at each stop to bank points, and earn a
final rank. The first city is **Key West, Florida**.

## What's here

A single, self-contained `index.html` — no build step, no dependencies, no
tracking. Open it in any browser and play. Everything (styles, questions,
game logic) lives in that one file.

### The Key West route (v1)

1. **Captain Tony's Saloon** — the original 1930s Sloppy Joe's
2. **Sloppy Joe's Bar** — Hemingway's haunt
3. **Irish Kevin's** — Duval singalongs
4. **Willie T's** — the dollar-bill bar
5. **The Green Parrot** — open since 1890
6. **Schooner Wharf Bar** — waterfront sunset finish

12 questions (2 per bar) mixing Key West lore, each bar's own story, and a
nod to the 1983 Bond film the app is named after.

## Run it locally

```bash
# just open the file
open octopussy/index.html          # macOS
xdg-open octopussy/index.html      # Linux

# or serve it
python3 -m http.server -d octopussy 8080   # then visit http://localhost:8080
```

## Deploy free (GitHub Pages)

Because it's a static file, it hosts anywhere for free. To publish via GitHub
Pages from a repo where `octopussy/index.html` is the site root:

1. In the repo, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Pick the branch and the `/octopussy` folder (or move `index.html` to the
   repo root and pick `/`), then **Save**.
4. Your site goes live at `https://<user>.github.io/<repo>/`.

Or drag `index.html` onto [Netlify Drop](https://app.netlify.com/drop) for an
instant free URL — no account setup required beyond a login.

## Roadmap

- More cities after Key West
- Geolocation check-ins at each bar
- Timed rounds and shareable scorecards
- A leaderboard for crawl crews

---

Built as a preview. Key West Edition.
