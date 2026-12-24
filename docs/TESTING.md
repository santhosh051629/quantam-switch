# Testing Guide

No build process is required. Open `index.html` in Chrome, Edge or Firefox, preferably through VS Code Live Server.

For each change, run through the QA checklist in `docs/QA-CHECKLIST.md`. Test both keyboard and touch input. Resize the browser to a narrow mobile-like width and verify that the canvas remains visible and controls remain reachable.

For movement changes, compare player travel over a fixed real-time interval at different frame rates. Movement should remain time-based rather than depending on the number of rendered frames.
