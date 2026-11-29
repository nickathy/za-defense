# Za Defense: I-80

A 16-bit tower defense game for the drive from NYC to Ann Arbor. One file (`index.html`), no assets, no CDNs, works offline once it's loaded. Built phone-first.

## The game

Feins want your za. Each level is a real stop on the drive: Upper East Side, Fort Lee, Delaware Water Gap, State College, Clarion, Youngstown, Cleveland, Toledo, Ann Arbor. Feins walk curvy roads toward your stash at the bottom. You place defenders (Bodega Cat, Box Fan, Sprinkler, LED Zapper, Trim Bot, Security Drone) anywhere on the grass, upgrade them to 3 stars, and use the Hotbox power to couch-lock crowds. Every town ends with a boss. Later towns add flyers, armored puffer jackets, healing munchie feins, and two entrances. They're tuned so a strong player wins with plants to spare, while a sloppy layout loses.

Also included: chiptune music for every town, weather and night lighting, critters, 16 trophies, a fein collection book, Hard mode after Ann Arbor, and a note that shows once right before the last level.

## Balance check

`node tools/balance.js index.html all` runs a skilled and a sloppy bot through every town and prints how much za each keeps.

## Add your inside jokes

Open `index.html` and find the block that starts with `CUSTOMIZE HERE` near the top of the script. Every tower, fein, boss, speech bubble, win/lose line, and the final message can be renamed there. Keep the quotes and commas.

## Publish on GitHub Pages

1. On github.com, create a new public repo (for example `za-defense`).
2. Click "Add file" > "Upload files", drag in `index.html`, then commit.
3. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. Wait about a minute, then open `https://<your-username>.github.io/za-defense/`.
5. Have her open it once on Wi-Fi before you leave. On iPhone, Share > Add to Home Screen gives it a full-screen icon. Progress saves on that phone.
