# Hollowbrook: a village run by AI agents

A small browser game where villagers decide for themselves what to do. Each one weighs its energy, hunger, and the village's stock, then picks a job: gather wood, pick berries, eat, rest, or deliver goods. A planner spends the wood to build houses, upgrade to brick, and add warehouses, so the village grows only if the agents do their jobs well.

The buildings come from the free CraftPix *Fantasy Medieval Village Buildings Asset Pack*.

## Files

```
index.html          the whole game (open it in a browser)
assets/             put the four building PNGs here
README.md           this file
```

## Add your building art

1. Download and unzip the pack from CraftPix.
2. Copy the four PNGs into the `assets` folder and rename them:
   - `wooden-house.png`
   - `brick-house.png`
   - `wooden-warehouse.png`
   - `brick-warehouse.png`

Without the PNGs the game still runs with simple drawn placeholder buildings.

To try it on your computer, double-click `index.html`.

## Put it on GitHub

1. Create a new repository at github.com.
2. Click **Add file**, then **Upload files**, and drag in `index.html`, `README.md`, and the `assets` folder with your four PNGs.
3. Click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
5. After a minute or two, your game is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Things to change

All settings are at the top of the script in `index.html`:

- `FILES`: the image file names
- `MAXV`: the maximum number of villagers
- `NAMES`: villager names
- The `decide()` function holds each villager's decision rules. The `plan()` function holds the building rules.

## Licence note

CraftPix free assets can be used in your projects, but check their [file licence](https://craftpix.net/file-licenses/) before publishing the original image files in a public repository. If the licence doesn't allow it, keep the repo private or leave the PNGs out and let players see the placeholders.

## Next step: a real language-model agent

These agents follow rules you can read and edit. To let a language model make the choices, you would send each villager's state to a model and get its decision back. That needs a small server to keep your API key secret, because a key placed in a GitHub Pages site would be public.
