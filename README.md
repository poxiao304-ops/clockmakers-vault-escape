# The Clockmaker's Vault — Escape Room

A complete offline escape room game in one HTML file. Open `game/index.html`
in a desktop browser — no network, no libraries.

## How to play
- **3 rooms**: The Study → The Workshop → The Vault, each filling one frame.
- **Click hotspots** to examine paintings, clocks, machines and locks.
- **Inventory bar**: pick up the Brass Key, Screwdriver, Fuse, Oil Can, Gear,
  Crank and Gem; items are used automatically when you click the right target.
- **Locks**: a 4-digit keypad on the grandfather clock (the year is hidden in
  the room), a fuse box, a rusted gear machine, a crank door, and a 3-dial
  vault wheel (moon/star/sun combination etched on the workbench).
- **15-minute timer**, 3 hints, win screen with your escape time and rating,
  time-up ending, restart button.

Every puzzle is clued inside the room — no guessing. Serve locally with
`node serve.ts`, then open http://localhost:8080.
