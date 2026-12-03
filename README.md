# Swish Street

A self-contained basketball typing arcade game. Type NBA teams, players, moves, venues, and basketball moments to shoot. Each run lasts 45 seconds. The game avoids repeating prompts until you have worked through the full word bank.

## Play

Open `index.html` in a modern browser. Press **Step on Court**, then type the displayed prompt. Fast, mistake-free words earn three points; other completed words earn two. Enter a nickname to tag your local scores and online duel.

At the buzzer, the final card shows points, completed words, swishes, best streak, active typing WPM, and your personal best. Recent runs are saved in this browser with `localStorage`, so they stay on this device and browser profile.

WPM uses the conventional five characters per word. Its clock starts on the first character of each prompt and stops on the last; time between prompts does not count.

## Music

Optional local background music is included as `funked-up.mp3`, so it can play without a network connection. **“Funked Up” by Joth** is dedicated to the public domain under CC0; attribution is optional and appreciated. [Original OpenGameArt listing](https://opengameart.org/content/funked-up).

## Online duels

Use **Create Room** and send the invite link to a friend, or enter a room code with **Join**. Two browsers can compare live scores using PeerJS and its public signaling service; the gameplay data goes peer-to-peer. Both players need the hosted site and an internet connection. If a network blocks peer connections, the room may fail to connect.

Run history is local. A permanent, shared leaderboard across devices would need a separate hosted database and abuse-resistant score validation; this static GitHub Pages game does not provide that service.

## Hosting

The game is a static site with no build step. The MP3 ships beside the HTML file. PeerJS is loaded from its public CDN for online duels; core solo play and the included music do not rely on that library.
