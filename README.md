# CodePulse

A small floating icon that tracks how long you actually code, gives you a score at the end of each session, and lets you ask coding doubts right from the same widget.

- Drag the bubble anywhere on screen. Click it to open the panel.
- Time counts only while your editor (VS Code, IntelliJ, PyCharm, Sublime, etc.) is focused and you are not idle.
- End a session (or let it auto-end after 15 min of inactivity) to see your score, focus run, streak and level.
- "Ask AI" uses the Anthropic API with your own key (Settings tab). The key is stored encrypted on your PC.

## Score

```
score = active minutes + focus bonus (3 pts per 5 min of your longest unbroken run) + streak bonus (2 pts per streak day, max 30)
```

A streak day means at least 5 minutes of coding that day.

## Run from source

```
npm install
npm start
```

## Build the Windows .exe

Locally on Windows: `npm run dist` (output in `dist/`).

On GitHub (no local setup): push this repo, open the Actions tab, run **Build Windows EXE**, and download the artifact. Pushing a tag like `v1.0.0` also attaches the .exe files to a GitHub Release.

## Notes

- Editor detection uses a small hidden PowerShell process (Windows only). On macOS/Linux it counts any activity.
- Data is stored locally in your user data folder. Nothing is sent anywhere except your questions to the Anthropic API.
- Add your own editor names in Settings if yours is not in the default list.

Made by ClasherPriyash, Tsoonami Studios.
