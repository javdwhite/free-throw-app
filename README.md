# Swish Street

A self-contained basketball typing arcade game. Type NBA teams, players, moves, venues, and basketball moments to shoot. Choose a 30-second, 1-minute, or 2-minute run. The game avoids repeating prompts until you have worked through the full word bank.

## How to play

1. Select a nickname if you want it shown on your local score history or in an online duel.
2. Choose **30 SEC**, **1 MIN**, or **2 MIN**. Your choice is remembered in this browser.
3. Press **Step on Court** to begin.
4. Type the basketball prompt shown in the letter tiles. Spaces are part of prompts; apostrophes can be typed with the regular apostrophe key. Correct letters light up as you type.
5. Finish the prompt to shoot automatically. You do not need to press Enter. Press **Backspace** to fix a typo.
6. Keep going until the buzzer. The player jumps and shoots on each completed word; each ball travels to the hoop and returns to the player's hand.

### Scoring and stats

- A fast, typo-free word earns **3 points** and a swish. Other completed words earn **2 points**.
- The top bar shows points, time, streak, and WPM. WPM uses the standard five characters per word. Its timer starts with the first character of a prompt and stops when the last character is entered, so pauses between prompts do not count.
- The final score screen shows points, words completed, swishes, best streak, active WPM, and personal best. Choose **Restart Game** to start another run, or **Menu** to return to the opening screen.
- Prompts come from the basketball word bank and do not repeat until the full bank has been used.

### Sound, music, and saved runs

- Music is on by default and starts from the beginning when you press **Step on Court**. It stops and rewinds at the buzzer or when you return to the menu. Browsers require that first click before they allow audio playback. Use **Music** to toggle it off or back on; use **SFX** to toggle sound effects.
- Recent runs and your personal best are saved in this browser on this device. They do not sync to other devices.
- Select **Help** in the game controls to open this guide.

## Music

Optional local background music is included as `M4ke4RunF0rOn3Gr4m.mp3`, so it can play without a network connection. **“M4ke4RunF0rOn3Gr4m” by DrainWanderer** is from the [Free Music Archive](https://freemusicarchive.org/music/drainwanderer/contact) and is used under the **CC BY** license. Please credit the song title, artist, source, and license when sharing or adapting the track. [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

Each completed prompt triggers a jump-shot animation. The ball arcs to the rim, scores, then returns to the shooter’s hand.

## Online duels

Use **Create Room** and send the invite link to a friend, or enter a room code with **Join**. Two browsers can compare live scores using PeerJS and its public signaling service; the gameplay data goes peer-to-peer. Both players need the hosted site and an internet connection. If a network blocks peer connections, the room may fail to connect.

Run history is local. A permanent, shared leaderboard across devices would need a separate hosted database and abuse-resistant score validation; this static GitHub Pages game does not provide that service.

## Hosting

The game is a static site with no build step. The MP3 ships beside the HTML file. PeerJS is loaded from its public CDN for online duels; core solo play and the included music do not rely on that library.
