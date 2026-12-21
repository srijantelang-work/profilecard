# Srijan Telang · Developer ID

Open index.html in a browser. The layout, portrait, icons and interactions are embedded in the file. Only external destinations need network access.

For a local preview with a consistent storage origin, run `python3 -m http.server 8271 --bind 127.0.0.1` in this folder and open http://127.0.0.1:8271/.

## How it works

- CSS custom properties define the two palettes. The initial script reads the saved preference before rendering and otherwise follows the system theme. Storage failures leave the switch usable for the current session.
- Three native buttons use aria-pressed to indicate the active skill. A polite live region announces both project links when the selection changes.
- Client Work shows Central and GreenChoice by default. AI Agents shows Charlie AI Assistant and Twitter Agent. Web Apps shows SmartPlaylist and Kahani.
- Copy email writes the public address to the clipboard. If the browser blocks copying, the address appears selected for manual copying.
- The header uses inline SVG curves. The barcode and serial are decorative.

## Browser checks

Tested the standalone file in headless Chrome at 320, 390, 768 and 1440 CSS pixels. Checks covered horizontal fit, keyboard selection, saved theme on reload, clipboard success and the manual fallback. No physical device testing.
