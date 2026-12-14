# Front-end design rules

Apply these checks to interface changes before release. Use [the developer guide](docs/DEVELOPMENT.md) to build the Pages artifact and run the design and accessibility browser checks.

1. Align nearby headings, labels, rows and actions on shared edges.
2. Give public pages a title, description, canonical URL and a social preview with descriptive image alt text.
3. Use frame-synchronised movement for continuous animation. Aim for at least 24 frames per second on supported devices and honour reduced motion.
4. Keep shades in each palette family on the same hue. Keep map and status colours distinguishable where they carry meaning.
5. Keep each action label on one line at supported widths. Let action groups reflow and allow longer descriptive text to wrap.
6. Ease the opacity stops of visual gradients so the fade ends smoothly.
7. Use slashed zero glyphs where the distinction between `0` and `O` matters in code and machine-readable values.
8. Fade overlapping graphics through a shared layer so their internal overlaps stay consistent.
9. Extend selection backgrounds or borders around aligned content so the icon and label stay in place when selected.
10. Reuse the existing theme tokens, controls, spacing and typography. Check light, dark and high-contrast themes.
11. Keep the keyboard focus indicator visible on every interactive control, including within clipped or scrolling panels.
12. Fit controls and content to the available width. Check at 320 CSS pixels and with enlarged text. Preserve intentional map panning.
13. Keep small text readable with sufficient size, weight and contrast.
14. State urgent conditions and the next action in words. Use icons and colour as reinforcement.
15. Use `svh` for full-screen browser layouts with a fallback. Respect the installed iOS safe-area handling and the visual viewport for keyboard-sensitive panels.
16. Tint shadows to suit the coloured surface around the element.
17. Hang opening quotation marks outside the text edge where display quotations are used.
