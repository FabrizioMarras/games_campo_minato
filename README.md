# Campo Minato

Minesweeper for the phone, in plain HTML with no dependencies. Every board can be solved by logic, so you never have to guess.

| Touch | Mouse and keyboard | Action |
| --- | --- | --- |
| Tap | Click or Enter | Uncover |
| Hold | Right click or F | Place or remove a flag |
| Tap a number | Click a number | Open the squares around it, once its mines are flagged |

The switch at the bottom makes a tap place flags instead. The game pauses and saves itself when you leave it. Best times are kept on the device.

## Offline

Open the game once with internet, then it works without. `sw.js` keeps the copy on the device and updates it in the background, so a new version shows the second time you open the game after a deploy. On a phone, add it to the home screen and open it from there once while online.

## Run and deploy

Open `index.html` to play locally. On Vercel, import the repo with the framework preset "Other" and no build command.
