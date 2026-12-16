# Checkmate Arena — Chess FPS

Chess where every capture is a first-person gunfight. Single file: open `index.html` in a browser (needs internet for three.js from unpkg).

- **Board:** normal chess movement (no check rule, no castling or en passant; pawns auto-promote to Queen). Moving onto an enemy piece starts a duel.
- **Duel:** 1v1 FPS in a mirrored arena. If the attacker wins, it takes the square. If the defender wins (or survives 90 s), the attacker is destroyed. Kill the King to win.
- **Pieces:** Pawn (Sidearm, Sprint) · Knight (Scattergun, Leap) · Bishop (Rail Rifle, Blink) · Rook (LMG, Fortify) · Queen (Rifle, Heal) · King (Hand Cannon, Shield).
- **Modes:** vs Bot (Easy/Normal/Hard) or Online peer-to-peer via PeerJS room code (host = White).
- **Controls:** WASD, mouse, LMB shoot, RMB aim/scope, Space jump, R reload, E ability, Esc pause.
