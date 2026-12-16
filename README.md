# Checkmate Arena — Chess FPS

Chess where every capture is a first-person gunfight. One file: open `index.html` in Chrome, Edge or Firefox (needs internet to load three.js from unpkg).

- **Board:** normal chess movement (no check rule, castling or en passant; pawns auto-promote to Queen). Moving onto an enemy piece starts a duel.
- **Duel:** 1v1 FPS in a mirrored marble arena. If the attacker wins, it takes the square. If the defender wins (or survives 90 s), the attacker is destroyed. Kill the King to win.
- **Pieces:** Pawn (Sidearm, Sprint) · Knight (Scattergun, Leap) · Bishop (Rail Rifle, Blink) · Rook (LMG, Fortify) · Queen (Rifle, Heal) · King (Hand Cannon, Shield).
- **Online:** Host → read out the 5-letter code → friend clicks Join with it. Opened as a file or from any web host it uses PeerJS/WebRTC; on the same Wi-Fi the game traffic goes directly over the LAN. Inside a claude.ai artifact it uses the artifact's live room instead (both players signed in, artifact shared with the friend).
- **Graphics:** High (bloom, 4K sun shadows) or Low in the menu.
- **Controls:** WASD, mouse or arrow keys to aim, LMB shoot, RMB aim/scope, Space jump, R reload, E ability, Esc pause.
