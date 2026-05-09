# Product Requirements Document

## Title
Dark / Light Theme Toggle for Memory Game

## Background
The current memory game has a single visual theme. Adding a dark/light theme toggle improves accessibility, user comfort, and modernizes the experience for players who prefer a low-light interface or a bright mode.

## Objective
Enable players to switch seamlessly between dark theme and light theme within the game UI.

## User Stories
1. As a player, I want to switch to dark mode so the game is easier on my eyes in low-light conditions.
2. As a player, I want to switch to light mode so the game looks bright and high-contrast in daylight.
3. As a player, I want my selected theme to apply immediately without reloading the page.

## Requirements
### Functional
- Add a visible theme toggle control on the game screen (for example a button or switch labeled "Dark Mode" / "Light Mode").
- When the user toggles the control, the game should update its colors instantly.
- Both themes should apply to page background, card faces, card backs, text, buttons, and any game UI elements.
- The toggle state should persist while the page remains open.

### Non-functional
- Theme switch should be responsive and perceived instantly.
- Design should maintain readability and sufficient contrast in both themes.
- Implementation should not break existing game logic.

## Acceptance Criteria
- [ ] There is a UI control that toggles between dark and light theme.
- [ ] Dark theme uses a darker page background with lighter text and distinct card styling.
- [ ] Light theme uses a lighter page background with darker text and card styling.
- [ ] Clicking the toggle updates the game appearance immediately.
- [ ] The default theme on page load remains the current theme unless a saved preference is later added.

## UI Behavior
- Default state: current theme preserved as-is.
- Toggle label changes to reflect the active theme mode.
- The theme control can be placed near the game header or score area.
- Color choices should preserve card visibility and avoid overly saturated combinations.

## Implementation Notes
- Use CSS custom properties or separate theme classes on the `body` element.
- Add a small JavaScript toggle that switches the theme class and updates the label.
- Keep the toggle logic separate from game initialization and score handling.

## Future Enhancements
- Persist theme preference in local storage so the chosen theme remains across sessions.
- Add an automatic system preference option that follows the user’s OS theme.
- Add an animated transition between themes for a smoother experience.
