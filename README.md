# GTA 6 100% tracker

An unofficial, single-page checklist for Grand Theft Auto VI story mode. It covers all 35 requirements on the game's 100% screen, plus secrets, achievements and your own goals.

- **100% list:** counters and item checklists for robberies, races, scan locations, challenges, all 480 collectible cards and more
- **Secrets:** mysteries, easter eggs, random events and Wyman's cars
- **Achievements:** all 54, plus the Strangers & Freaks strands
- **My goals:** your own list

Search an area, such as "Capri", with the filter on **To do** to see what you have left there.

## Use it

Pick whichever is easiest:

1. **Open the hosted page:** https://nickwolf.github.io/gta6-100-tracker/
2. **Download it.** Save `index.html` and open it in any modern browser. There is nothing to install.
3. **Host your own copy.** Fork this repository, then go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save. Your copy appears at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/` after a minute or two.

Any static host works too, since it is one HTML file with no build step or server.

## Your progress

Progress is saved in your browser's local storage. That means:

- Nobody else can see it, and nothing is sent to a server.
- It stays in that browser on that device. It does not sync between your phone and computer.
- Clearing your site data erases it.
- **It survives updates to the page.** New versions read the same saved data.

### Backup codes

Open **Back up or move your progress** near the bottom of the page and choose **Make and copy code**. Paste that code into the same box on another device or browser to restore it. Make one before you clear your browser data, or if the page is moving to a new address.

Codes are plain text and usually a few hundred characters: a finished section is stored as one marker, and a partly finished one lists only what is ticked or what is missing, whichever is shorter. A built-in check rejects a code that was cut off.

The page loads its fonts from Google Fonts. Without a connection it falls back to system fonts.

## Edit the lists

Everything is in `index.html`:

| What | Where |
| --- | --- |
| The 35 requirements | `const R` |
| Items inside each requirement | `const X`, and `Object.assign(X, …)` |
| Secrets and achievements | `const Y` |
| Card sets | `const CARDS` |

Most items are one line: `Name|Hint`.

Ticks are stored by item name, so a renamed item loses its tick unless you add it to `const RENAMED`:

```js
const RENAMED={'x-boost/old-item-name':'new-item-name'};
```

Names there are lowercase with hyphens, and the part before the slash is the group's id. Don't change a group's id or the `gta6-tracker-data` storage key, or everyone loses those ticks.

## Accuracy

The lists were compiled from community guides in December 2026, and guides were still being corrected then. If the game disagrees with this page, trust the game. The percentage is an estimate that gives partial credit inside each requirement.

Corrections are welcome as issues or pull requests. Please include a source or a screenshot.

## Credits

Thanks to PowerPyx, Outputlag, Games.gg, GTA6Info, HundoMaps, GTA6Eggs, GTA6Pocket, GTASide, GTA Playbook, MetaForge, Overgear, VI Field Guide, Leonida Motor Club and The Games Wiki. The page links to them for exact locations. Linked pages may contain story spoilers.

## Legal

This is a fan project. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto and related names are trademarks of their owners. The artwork is original.

The code is released under the [MIT License](LICENSE).
