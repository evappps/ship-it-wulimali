# Light theme | Soft ambient color and frosted navigation

## Implementation brief

Apply this visual system to the existing interface. Read the current theme, shared components and layout styles first. Map the visual roles below onto existing components. Implement the theme in the current styling system and reuse existing dependencies.

Preserve content, navigation, ordering, routes, data, permissions, event handlers, keyboard behavior and test selectors. Keep existing responsive behavior and dark theme. Scope the new styles to the light theme. Do not add sample content, invent screens or introduce a theme switcher. The reference selectors below describe roles and can be renamed freely.

## Visual target

Start with a cool gray canvas, a translucent navigation surface and nearly opaque white content. The eye should land on the page heading, the main action and the content. Blue is strongest on interactive elements. Keep typography and icons crisp.

## Material hierarchy

| Role | Appearance | Implementation |
| --- | --- | --- |
| Canvas | Two broad pools of diffuse color fading into neutral gray | Base #EEF1F5. Pale blue at 6% across and 2% down with 12% peak opacity. Slate blue at 95% across and 90% down with 19% peak opacity. |
| Navigation | The most translucent surface | White at 55% opacity, 24 px backdrop blur, 24 px radius and a faint white inner highlight |
| Controls | A quiet white tint | White at 60% opacity, 8 to 12 px radius, no raised edges |
| Content | Almost white even over the strongest background tint | White at 94% opacity, 16 px radius, a neutral 1 px border at 10% opacity and a soft shadow at 8% opacity |
| Dense content | Stable contrast for long reading | Solid white with subtle internal dividers |

Keep the background continuous behind the navigation and content. Both pools fade smoothly to zero without a visible contour. Exclude ribbons, lines, waves, luminous outlines, beveled corners and lens distortion. Use no decorative imagery. A flat white center on a card is intentional.

## Reference CSS

Map these selectors to existing roles. Place `.frost` on a light theme ancestor and `.canvas` on one descendant containing the full layout. Use `.chrome` for the sidebar only. Use `.panel` for ordinary cards and `.dense` for data surfaces. Keep the top bar transparent unless scrolling content passes beneath it. Replace previous material styles at the source so old pseudo elements and shadows cannot bleed through.

```css
.frost {
  color-scheme: light;
  --ink: #111827;
  --muted: #475569;
  --accent: #075be5;
  --accent-hover: #064bc0;
  --accent-pressed: #073b94;
  --link: #0649b8;
  --base: #eef1f5;
  --solid: #fff;
  --rim: rgb(22 24 29 / 10%);
  --rule: #e1e4e9;
  --highlight: inset 0 1px 0 rgb(255 255 255 / 90%);
  --shadow: rgb(27 39 64 / 8%);
  --gap: 16px;
  --radius: 16px;
  color: var(--ink);
  font: 400 15px/1.5 system-ui, sans-serif;
}
.frost .canvas {
  min-height: 100dvh;
  background-color: var(--base);
  background-image:
    radial-gradient(ellipse 55% 65% at 6% 2%,
      rgb(78 151 255 / 12%), rgb(78 151 255 / 0%) 100%),
    radial-gradient(ellipse 65% 75% at 95% 90%,
      rgb(110 139 176 / 19%), rgb(110 139 176 / 0%) 100%);
  background-attachment: fixed;
  background-repeat: no-repeat;
}
.frost :is(.panel, .dense, .chrome) {
  box-sizing: border-box;
  min-width: 0;
  border: 1px solid var(--rim);
  border-radius: var(--radius);
  background: var(--solid);
  box-shadow: var(--highlight), 0 8px 24px var(--shadow);
  -webkit-backdrop-filter: none;
  backdrop-filter: none;
}
.frost .panel { background: rgb(255 255 255 / 94%); }
.frost :is(.panel, .dense) { padding: 20px; }
.frost .chrome {
  border-radius: 24px;
  padding: 24px 12px;
  box-shadow: var(--highlight), 0 12px 32px var(--shadow);
}
@supports ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .frost .chrome {
    background: rgb(255 255 255 / 55%);
    -webkit-backdrop-filter: blur(24px);
    backdrop-filter: blur(24px);
  }
}
.frost .toolbar { display: flex; align-items: center; gap: var(--gap); flex-wrap: wrap; }
.frost .field {
  min-height: 40px;
  background: rgb(255 255 255 / 60%);
  border: 1px solid #78869a;
  color: var(--ink);
  border-radius: 8px;
  padding: 8px 12px;
  max-width: 100%;
  box-sizing: border-box;
}
.frost [role="tab"][aria-selected="true"] {
  color: var(--ink);
  box-shadow: inset 0 -3px var(--accent);
  font-weight: 600;
}
.frost .nav-item[aria-current="page"] {
  background: rgb(30 115 255 / 13%);
  box-shadow: inset 0 1px 1px #ffffffad;
  color: var(--link);
  border-radius: 12px;
  font-weight: 600;
}
.frost .action {
  min-height: 36px;
  padding: 7px 16px;
  border-radius: 11px;
  border: 1px solid var(--rim);
  background: rgb(255 255 255 / 60%);
  color: var(--ink);
  font: 600 14px/1.4 system-ui, sans-serif;
  box-shadow: none;
  transition: background-color 150ms ease, box-shadow 150ms ease;
}
.frost .action.primary {
  color: white;
  background: var(--accent);
  border-color: transparent;
}
@media (hover: hover) {
  .frost .action:enabled:hover { background: #fff; }
  .frost .action.primary:enabled:hover { background: var(--accent-hover); }
}
.frost .action:enabled:active { background: #d4e4ff; }
.frost .action.primary:enabled:active { background: var(--accent-pressed); }
.frost .action:disabled {
  background: #e5ebf5;
  color: #53647e;
  box-shadow: none;
  cursor: not-allowed;
}
.frost :focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 3px;
}
@media (max-width: 720px) {
  .frost { --gap: 12px; --radius: 16px; }
  .frost .canvas { background-attachment: scroll; background-size: 100% 100%; }
  .frost :is(.panel, .dense) { padding: 16px; }
  .frost .action { min-height: 44px; }
}
@media (prefers-reduced-motion: reduce) {
  .frost .action { transition: none; }
}
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more), (forced-colors: active) {
  .frost .canvas { background: var(--base); }
  .frost :is(.panel, .chrome, .dense) {
    background: var(--solid);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    border-color: #7384a2;
    box-shadow: none;
  }
}
@media (forced-colors: active) {
  .frost .nav-item[aria-current="page"] { outline: 2px solid Highlight; }
  .frost :focus-visible { outline-color: Highlight; }
}
```

## Component mapping

Apply each role only where an equivalent already exists. Use the existing spacing scale when it is close to the following values.

| Role | Treatment |
| --- | --- |
| Top bar and sidebar | Inset the sidebar by 12 px where space permits. Aim for a 216 px sidebar and a 64 px top bar. Keep breadcrumbs on the canvas. Use 18 px outline icons and 40 px navigation rows. |
| Page heading | Place directly on the canvas with 24 to 32 px breathing room. Use 28 px bold type and 14 px secondary text. |
| Summary panel | Use panel with 16 px gaps. Set key numbers in 32 px bold tabular figures. Use 14 px labels and keep actions visually secondary. |
| Lists and tables | Use dense on the container. Keep rows transparent with 1 px rules and 12 to 16 px vertical padding. Use a subtle blue wash on hover. Use an opaque sticky header over moving text. |
| Forms | Use lightly tinted fields with a visible slate border, 10 px corners and persistent labels. Keep validation beside the field with text and an icon. |
| Actions | Give the main action in a group a cobalt fill. Use the pale secondary style for peers. Underline inline links. Keep destructive actions distinct. |
| Menus and dialogs | Use nearly opaque white at 94% or higher and a deeper shadow. Keep menus clear of clipped ancestors. Preserve focus management. |
| Empty and loading states | Reuse the final surface dimensions. Keep placeholders quiet and static when reduced motion is enabled. |

Use 17 to 18 px semibold section headings, 14 to 16 px body type and 13 px minimum metadata. Retain the current typeface if it has comparable proportions. Allow text to wrap and controls to grow. Never lower the opacity of an entire panel to create transparency.

For an existing search toolbar, keep the field around 320 to 360 px wide on desktop. Align adjacent filters on the same baseline. Let the field fill the available width on narrow screens. Allow 32 px main padding on desktop, 16 px on mobile and 24 px between groups. Keep card heights driven by content. Avoid forcing a fixed number of columns.

## Integration and review

1. Capture a baseline of a dense view and a sparse view. Apply the canvas and one shared surface first. Check that the sidebar picks up more background color than the cards. The two soft pools should be easiest to see in the outer margins.
2. If a hard curve appears, remove any remaining decorative layer. If the tint disappears, inspect opaque layout wrappers. If cards look glossy, check for inherited filters, bright border gradients and extra shadows. Keep the neutral border and the single diffuse shadow.
3. Apply shared roles across the remaining views. Keep blur off individual rows, icons and scrolling cells. Never animate blur or the background. Check sticky elements, menus and dialogs because backdrop filters can change stacking behavior.
4. Review at 1440, 1024 and 390 CSS pixels and at 200% zoom. Preserve existing compact navigation. Allow action groups to wrap. Keep necessary horizontal scrolling inside wide tables.
5. Check default, hover, pressed, selected, focused, disabled, loading and error states. Verify contrast against the composited background at its darkest point. Target at least 4.5:1 for ordinary text and 3:1 for large text and essential control boundaries.
6. Test keyboard traversal, reduced transparency, reduced motion and a browser without backdrop blur. Confirm that content stays legible and all existing interactions still work. Run available regression checks.
7. Return a brief summary of changed files, any adaptations, screenshots at desktop and mobile widths, checks completed and anything unverified.
