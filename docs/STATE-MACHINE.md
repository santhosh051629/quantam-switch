# Game State Machine

Expected states are `menu`, `playing`, `paused`, `win` and `lose`.

- Menu → Playing: initialize a new run.
- Playing → Paused: pause input and simulation.
- Paused → Playing: resume the same room.
- Playing → Level 2: complete Level 1 and enter the next room.
- Playing → Win: complete the final room.
- Playing → Lose: fall, collide with a hazard or run out of time.
- Win/Lose → Playing: retry from the beginning.
