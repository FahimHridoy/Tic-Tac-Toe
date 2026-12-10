🎮 TIC TAC TOE // 3D Studio Edition

A Next-Gen 3D Isometric Glassmorphic Tic-Tac-Toe Arena with Worldwide Real-Time Multiplayer, Live Spectator Mode, Infinity Rules & Procedural Web Audio.

✨ Key Highlights & Features

🧊 Interactive 3D Isometric Glass Board: Built with hardware-accelerated CSS 3D perspective transforms, mouse-tracking tilt physics, extruded SVG tokens (X & O), and animated laser strike lines.

🌍 Worldwide Real-Time Multiplayer (Dual-Relay MQTT):

Global Quick Match: Instant worldwide matchmaking over secure WebSockets (EMQX + HiveMQ dual-relay redundancy) with a 10-second live countdown and smart AI fallback.

Private 1-on-1 Rooms: Generate a 5-character room code or shareable one-click invite link with automatic room locking.

👁️ Live Spectator Mode & Crowd Cheers: Share a dedicated Watch Link so friends can spectate matches live in real time, monitor network ping (ms), and trigger floating board emoji cheers (🔥, 😱, 😂, 👏, 🎉).

♾️ Infinity Mode & Match Series:

Classic & Infinity Variants: In Infinity Mode, each player can only hold 3 marks on the board—placing a 4th automatically fades out the oldest mark, eliminating draws!

Tournament Formats: Play Free Play, 3-Match Series (First to 2), or 5-Match Series (First to 3).

🤖 Unbeatable Minimax AI: Alpha-beta pruned Minimax engine with Easy, Medium, and Hard difficulty levels—fully adapted for both Classic and Infinity rules.

💬 Live In-Game Chat & Floating Reactions: Built-in real-time chat drawer with quick reaction chips and instant floating emoji overlays.

🎨 5 Dynamic Studio Themes: Switch seamlessly between Crimson Red, Royal Gold, Cyber Cyan, Neon Violet, and Emerald Pulse—complete with matching particle confetti and sad-rain VFX.

🔊 Zero-Asset Procedural Audio & Haptics: Custom Web Audio API synthesizer for lobby ambient arpeggios, move pops, chat pings, and victory fanfares, paired with mobile haptic vibrations and PWA app installation support.

🎯 Game Modes

Mode

Description

🤖 VS AI

Challenge the Minimax AI across Easy, Medium, or Hard difficulties.

👥 2P Local

Pass-and-play on the same device with custom player names.

🌐 Online Global

Get matched with online players worldwide in 10 seconds.

🔑 Invite Friend

Host a private 1-on-1 room with an instant shareable invite link.

👁️ Watch Live

Join any active room as a live spectator and cheer on the players.

🛠️ Tech Stack

Frontend & 3D Rendering: Semantic HTML5, CSS3 3D Transforms (perspective, preserve-3d), Vanilla ES6+ JavaScript, Tailwind CSS

Networking & Real-Time Sync: MQTT over Secure WebSockets (mqtt.js) with Dual-Broker Failover, Heartbeat Watchdog, and Live RTT Ping HUD

Audio & Visual FX: HTML5 Canvas 2D Particle Engine & Web Audio API Oscillator Synthesizer

Progressive Web App: Dynamic inline Web App Manifest for mobile & desktop home-screen installation

🚀 Quick Start

Play Online Instantly: Visit https://fahimhridoy.github.io/Tic-Tac-Toe/

Run Locally:

git clone https://github.com/FahimHridoy/Tic-Tac-Toe.git
cd Tic-Tac-Toe
# Open index.html in any modern browser


Crafted with ❤️ by Fahim Hridoy

⭐ If you enjoyed playing this 3D edition, consider giving the repository a star!
