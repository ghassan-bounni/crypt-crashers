# Crypt Crashers

A dungeon-crawl card game for phones. Kick open doors, fight monsters, loot gear, curse your friends and race to level 10.

**Play:** https://ghassan-bounni.github.io/crypt-crashers/

## The 3D table

The middle of the screen is a torch-lit stone table drawn with [Three.js](https://threejs.org/). Cards fly from the decks and flip over, monsters stand up when a fight starts, and a real die tumbles when someone runs away. Tap any card on the table to read it. Your hand, buttons and menus stay flat so they are easy to read and tap on a phone.

The **2D** button at the top switches to the flat table (handy on older phones), and **3D** switches back. Phones without WebGL get the flat table automatically. The 3D scene only redraws while something is moving, to save battery.

## Ways to play

- **Online with friends.** Tap *Create an online game* and share the 4-letter code. Friends open the same page and join with it. Add bots to fill empty seats (up to 6 players).
- **Solo.** Play against 1 to 5 bots on your own device. A solo game is saved and can be continued later.

## How online play works

There is no server. Players connect directly to each other in the browser with [PeerJS](https://peerjs.com/) (WebRTC). The public PeerJS server is only used to introduce players to each other.

- The player who creates the game hosts it: their browser runs the rules and the bots, so they should keep the page open.
- Every player keeps a copy of the game. If the host leaves, another player's browser takes over within about 10 seconds.
- Anyone can close the page and come back with the same code.
- If a friend drops out, tap their name and let a bot play for them. They take their seat back by rejoining with the code.
- Some strict networks (corporate Wi-Fi, a few mobile carriers) block direct connections. If players can't connect, try a different network.

## Custom cards

Open *Custom cards* to add your own monsters, curses, gear, one-shots and more. Custom cards are saved on the device that made them and are sent to everyone when that player starts a game. Turn them on in the lobby. Custom kins and callings have no automatic effect, so apply their rules by agreement.

## Rules in short

1. **Open a door.** A monster means a fight. A curse hits you. Anything else goes to your hand.
2. **No monster?** Loot the room, or fight a monster from your hand.
3. **Fight.** Your power is your level plus your gear. Beat the monster's level to gain its levels and treasure. Rivals can make it tougher, you can ask for help, or you can run (roll 5+).
4. **End your turn.** Equip gear and sell items (1,000 gold buys a level). If you hold more than 5 cards, give the extras to the lowest-level player.

The first to reach level 10 wins. The winning level must come from defeating a monster.

## Running it yourself

It's one static file, `index.html`. To deploy on GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.

All card names, art and rules text in the base set are original to this project.
