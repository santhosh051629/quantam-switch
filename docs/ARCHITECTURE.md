# Architecture Notes

The playable implementation currently lives in `index.html` so the project remains easy to run and share. Its main responsibilities are separated into logical sections: runtime state, level construction, keyboard/touch input, player movement and platform collision, quantum pair state, hazards, particles, Canvas rendering, HUD and game-state transitions.

When the game grows, these sections can be extracted into ES modules without changing the public controls or level rules.
