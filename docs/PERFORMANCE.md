# Performance Guidelines

The game targets a single 1000×600 logical Canvas scene. Keep per-frame allocations low, prune expired particles, and cap delta time after tab suspension. Prefer drawing repeated background geometry from predictable loops. Avoid loading large external assets without a measured benefit.
