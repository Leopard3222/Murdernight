# Murscape

**A cozy-creepy pixel-art murder mystery you play in your browser.** Up to 12 guests are invited somewhere strange for the night, and one of them is a murderer. Explore, finish your tasks, watch each other closely, and vote out the killer before it's too late. Or be the killer, and lie your way to the end.

**▶ Play free:** https://leopard3222.github.io/Murscape/

No download or account needed. Play online with friends using a room code, or practice on your own against bots.

---

## How a game works

1. **You're invited.** Every round opens with a short story everyone sees together: a mysterious package at your door, a strange text message, a letter or a voicemail with a location.
2. **Pick your character.** Choose a role with a special ability, dress them up in the wardrobe, and vote for the map.
3. **Explore and do tasks.** Guests run around the map finishing small tasks. Finishing every task wins the game for the guests.
4. **The murderer strikes.** One secret player hunts in the shadows, cuts the lights, locks doors and sneaks through vents.
5. **Call a meeting.** Find a body or ring the bell, and everyone gathers at the dinner table to argue, accuse and vote someone out.
6. **Ghosts stay in the game.** Dead players float through walls, chat with other ghosts and keep watching, but they can't do tasks.

## Characters

| Character | Ability |
|---|---|
| **Detective** | Inspect a guest to see if they have blood on their hands. Also carries a revolver with one bullet: shoot the murderer and they're gone, shoot an innocent and you die instead. |
| **Doctor** | Shield a guest (or yourself) from one attack for 30 seconds. |
| **Medium** | Sees ghosts and hears their whispers. A séance reveals every body for 10 seconds. |
| **Scout** | Sprint at double speed for 5 seconds, to escape or to chase. |
| **Engineer** | Sees farther in the dark and can flip the breaker to bring the lights back. |
| **Butler** | Rings the dinner bell to call a meeting from anywhere, once per game. |
| **Guest** | No ability, but any number of players can pick it, and every Guest gets a random look. |

**Secret roles** can be switched on for extra twists:
- **Jester:** wins only if the others vote them out.
- **Sheriff:** gets one shot at the murderer.
- **Bodyguard:** takes a hit to protect someone.

## Maps

Seven maps, each with its own intro scene, weather, sounds and ending:

- **Marrow Castle:** an abandoned castle in a thunderstorm
- **Frostpeak Lodge:** a ski lodge snowed in on a mountain
- **The Black Marlin:** a ghost ship lost in a storm at sea
- **Gravewood Carnival:** an abandoned carnival in a thunderstorm
- **Orbital Station Nyx:** a lonely space station drifting in orbit
- **The Midnight Express:** a night train stuck in a snowstorm
- **Hallowmere Museum:** a grand museum after hours in a storm

## Game modes

- **Classic:** one hidden murderer. Find them, vote them out, or finish every task.
- **Hide and Seek:** everyone knows who the murderer is and there are no meetings. Survive the timer or finish every task.
- **No Meetings:** a hidden murderer with no meetings or votes. Finish every task in time.
- **Task Race:** no murderer. Race to finish your tasks first, just for fun.

## Make it your own

The host can change all of these before the game starts:
- **Time of day:** night, evening, morning, afternoon or random. Each has its own lighting.
- **Murderers:** one, or two with 7+ players.
- **Timings:** kill cooldown, meeting length and player speed.
- **Tasks:** how many tasks are in each batch.
- **Rules:** vents and sabotage, secret roles, whether the ejected player's role is revealed, and whether votes are shown.
- **Bots:** how hard the bots play (easy, normal or hard).

## Wardrobe & Shop

Everyone starts with a plain outfit. Unlock **45 items**: 15 hats, 15 coats and 12 pets, including party hats, a wizard hat, a viking helmet, a crown, a black cat, an owl, a fox and a floating skull.

- **Earn them** by doing things in the game, like winning on different maps, shooting a murderer or surviving.
- **Or buy them** with 🪙 **coins** earned from online games. Some items are only sold in the shop.

## Leaderboard & trophies

Sign in with Google to save your progress. Your wins go on the **monthly** and **all-time** leaderboards, and you can collect **41 achievements**: win on every map, win with every character, shoot a murderer, survive a perfect game, win in under 3 minutes and more. Your stats, coins and items follow you to any device.

## Smart bots

Not enough friends online? Fill the room with bots. They walk the map, do tasks, report bodies, accuse each other and **chat like real players**, reacting to what's said and what they've seen. They even lie when they're the murderer. You can choose Easy, Normal or Hard bots.

## Fair play

Murscape takes cheating seriously:
- **Hidden roles stay hidden.** Players never receive the murderer's identity or other secrets until the game ends.
- **Every move is checked.** Teleporting, running through walls, or killing and doing tasks from across the map is blocked and automatically reported to the game's moderators.
- **Results are verified.** Firebase's servers only count leaderboard results and coins for real games that are backed up by a game receipt.
- **Names and chat are filtered.** Offensive words are blocked, including disguised spellings.
- **Moderators can step in.** They can ban cheaters, who are removed from games and can't play online.
- **Report and block.** Report a player to the moderators, or block them to hide their chat.

## Controls

| Action | Keyboard |
|---|---|
| Move | WASD or arrow keys |
| Use / do a task | Space |
| Ability | E |
| Report a body | R |
| Chat | Enter |
| Murderer: kill / lights out / vent / lock doors | Q / F / V / X |
| Detective or Sheriff: shoot | G |

On phones and tablets you get an on-screen joystick and buttons instead. The game detects your device automatically.

## Atmosphere

- Pixel art and portraits for every character
- Thunder, rain and snow, flickering lights and footsteps
- Music: a waltz on the title screen
- Darkness with a light around you, so you never see far
- Panels you can fold away (guest list, wardrobe, settings) to keep the screen clean

---

## How it's built

Murscape is a single `index.html` file with no game engine, made with HTML, CSS and JavaScript, and everything drawn on a canvas.

- **Online play:** Firebase Realtime Database
- **Leaderboard, coins and moderation:** Cloud Firestore
- **Sign-in:** Firebase Authentication (play as a guest, or sign in with Google)
- **Security:** server-side Firebase Security Rules check every result, coin and purchase
- **Hosting:** GitHub Pages

[Privacy policy](https://leopard3222.github.io/Murscape/privacy.html) · Made with Claude.
