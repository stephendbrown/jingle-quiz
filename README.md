# Jingle Quiz

A 16-bit Christmas quiz in the style of a game show. One screen hosts, and everyone plays on their phone. The whole game is the single file `docs/index.html`.

## Publish on GitHub Pages (about 5 minutes)

1. Sign in to GitHub with your **personal** account and create a new **public** repository, e.g. `jingle-quiz`.
2. On the empty repo page, click **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/jingle-quiz/`.

## Running the game

- **Host:** open the site on the laptop connected to the TV and click **Start hosting**. Keep that tab open and the laptop awake the whole game: the host's browser *is* the game server.
- **Players:** scan the QR code, or open the site and type the 4-letter code. They pick a name and a character, then tap a symbol (tree, star, bell, gift) to answer.
- **Controls:** the host clicks the big button, or presses Space or Enter, to move on. Questions end early once everyone has answered.
- **Scoring:** a correct answer earns 500–1000 points (faster scores more), plus an answer-streak bonus. Question 15 is worth double.
- If a phone refreshes or drops off Wi-Fi, it rejoins automatically and keeps its score. If the host tab reloads, choose **Resume game** on the start screen.

## Good to know

- Phones connect directly to the host's browser. The free public PeerJS service is used only to introduce them, so there are no accounts, servers or stored data.
- Very locked-down guest or corporate Wi-Fi can block these direct connections (a fallback relay is built in). Do a two-phone test on the party Wi-Fi beforehand. If it's flaky, players can switch to mobile data.
- Up to 60 players.

## Editing

- Questions live in `src/questions.js`. Look and logic are in `src/index.src.html` and `src/app.js`.
- Run `python3 build.py` to rebuild `index.html` (the source lives in the local project).
