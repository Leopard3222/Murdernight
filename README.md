# Murdernight

A cozy-creepy pixel-art murder mystery you play in your browser. Find the murderer among the dinner guests before they find you, with friends online or against bots.

**Play:** https://YOUR-GITHUB-USERNAME.github.io/murdernight/

Up to 12 players gather in a stormy castle, a snowed-in ski lodge, a pirate ship, a carnival, a space station, a night train or a museum, and one of them is secretly the murderer. Guests explore, finish tasks and watch each other. When a body is found or the bell rings, everyone meets at the dinner table to argue, accuse and vote someone out. The murderer kills in the shadows, cuts the lights, crawls through vents and lies through every meeting.

Every character has an ability: the Detective inspects suspects and carries a one-bullet revolver, the Doctor shields a guest, the Medium hears the dead, the Scout dashes, the Engineer fixes the lights and the Butler rings the bell. Secret roles like the Sheriff, Bodyguard and Jester add twists.

## Features
- Online play with a room code, or solo practice against bots that chat, accuse and lie
- Four modes: Classic, Hide and Seek, No Meetings and Task Race
- Seven maps with weather, thunder, footsteps and lighting
- Unlockable wardrobe, trophies and a monthly leaderboard (sign in with Google to save wins)
- Works on computers and phones, with keyboard or touch controls

## How it's built
One self-contained `index.html`. Online rooms run on Firebase Realtime Database, the leaderboard on Cloud Firestore, and sign-in on Firebase Authentication (anonymous guests plus optional Google). Security rules are in `database.rules.json` and `firestore.rules`.
