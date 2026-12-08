https://hidinglake.github.io/turns/

# OPTCG Chess Timer

A mobile-browser chess clock for One Piece Card Game matches. It's a plain web page with no build step, made to be hosted on GitHub Pages.

## How it works

1. On the start screen, set the minutes each player gets (default 15) and tap **Start**.
2. The screen turns sideways and splits in two, one side for player 1 and one for player 2.
3. Before the match, tap the Jolly Roger spinner at the bottom. The straw hat stops pointing at the player who goes first, and their side gets a pulsing outline.
4. Tap a side to start its clock. Tap your own side again to end your turn and start your opponent's clock.
5. A boxing-bell ding plays on every tap. In the last 15 seconds the clock beeps once a second, and a triple bell plays when time runs out. That side turns red.

**Controls at the top of the timer screen:**

- **Pause / Play** pauses or resumes the running clock. While paused, the player whose clock was running can also tap their side to resume.
- **Reset** puts both clocks back to the starting minutes and picks new photos.
- **Minutes** goes back to the start screen.

## Photos

Put images (`.jpg`, `.png`, `.webp`, `.gif`) in the `photos` folder.

- Each time you tap **Start** or **Reset**, two different photos are picked for the two sides. Both load first and then appear together.
- The running side shows its photo in full colour. The waiting side shows its photo in black and white at 50% over gray.

On GitHub Pages the app finds the photos in the folder by itself. If you host it somewhere else, list the file names in `photos/photos.json`, for example `["luffy.jpg", "zoro.png"]`. With no photos, the timer uses plain green and gray.

## Files

| File or folder | What it is |
| --- | --- |
| `index.html` | The whole app |
| `photos/` | Your photos, plus `photos.json` |
| `assets/jolly-roger.jpg` | The spinner image. Replace it with the same name to change the spinner |
| `fonts/` | Put the One Piece fan font here as `OnePiece.ttf` (or `.otf`). Without it, the app uses Oranienbaum from Google Fonts |

## Put it on GitHub Pages

1. Create a repository on GitHub (this one is `turns`).
2. Upload everything in this folder to the root of the `main` branch.
3. Go to **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://hidinglake.github.io/turns/`.
5. On your phone, open the link and use **Add to Home Screen** so it opens full screen like an app.

## Notes

- **iPhone:** sound is muted while the silent switch is on. iOS can't lock the screen sideways, so the timer turns itself when the phone is held upright.
- **Android (Chrome):** the app goes full screen and locks sideways when you tap Start.
- The screen stays awake during a match on browsers that support it.
- All sounds are generated in code, so there are no audio files.
