# Upside Down Seat Assigner

A Stranger Things–themed random seat assignment tool. Add users and PC numbers, spin to get a random PC, then lock the assignment. The UI includes animated effects, a live assignments table, and an optional sound system powered by the Web Audio API.

## Features
- **Random seat assignment** with a spin animation and dramatic reveal.
- **Assign & lock** removes the selected user and PC from the available lists.
- **Add/remove entries** for users and PC numbers on the fly.
- **Assignments table** showing finalized user → PC mappings.
- **Sound system** with toggle + test sequence (requires user interaction in most browsers).
- **Stranger Things inspired UI** with glitch effects, neon styling, and themed typography.

## How to use
1. Open index.html in a modern browser.
2. Add users and/or PC numbers using the input fields and the **Add** button (or press Enter).
3. Click a user in the list to select them.
4. Click **Spin for PC Number** to randomize a PC selection.
5. Click **Assign & Lock Seat** to finalize the pairing.
6. Repeat until all users/PCs are assigned.

## Controls & UI notes
- **User selection:** click a name in the user list to set the current user.
- **Remove items:** click the ✕ button next to any user or PC to remove it.
- **Sound system:** use the sound toggle to enable/disable audio; the test button plays all sounds.
- **Audio requirement:** browsers typically require a user click before audio can play.

## Tech stack
- HTML, CSS, and vanilla JavaScript (single-file app)
- Web Audio API for synthesized sounds
- Google Fonts + Font Awesome icons via CDN

## Project structure
- index.html — all markup, styles, and scripts

## Customization tips
- Update the default users/PCs in the script section to match your class or lab.
- Adjust colors, fonts, and animations in the CSS to fit your theme.

## License
This project is provided as-is for personal or educational use.
