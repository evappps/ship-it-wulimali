# Frosted Glass | Light theme

## Implementation brief

Apply this visual system to the existing interface. Read the current theme, shared components and layout styles first. Map the visual roles below onto existing components. Implement the theme in the current styling system and reuse existing dependencies.

Preserve content, navigation, ordering, routes, data, permissions, event handlers, keyboard behavior and test selectors. Keep existing responsive behavior and dark theme. Scope the new styles to the light theme. Do not add sample content, invent screens or introduce a theme switcher. The reference selectors below describe roles and can be renamed freely.

## Visual target

Aim for a calm, bright workspace. At first glance the page should read as white with navy type. At second glance, two soft blue curves should be visible through the frosted surfaces. Use roughly 70% quiet neutral space and 30% visible glass detail. This ratio describes visual emphasis, not opacity.

1. Keep the center almost white. Sweep a translucent periwinkle ribbon in from the upper right and a smaller icy blue arc from the lower left. Anchor both to the viewport so they continue across gaps between panels.
2. Let the background soften as it crosses a surface. Use a fine white rim, a brighter top edge and a diffuse cool shadow below. Keep straight text edges perfectly sharp.
3. Reserve saturated cobalt for the primary action, active navigation, focus and small accents. Use existing semantic colors for status and destructive actions.
4. Keep dense content on a quieter surface. Use one glass layer around a group. Separate its children with spacing and fine rules. Avoid repeated glass boxes inside boxes.

## Reference CSS

Use these values as a coherent starting point. Attach the theme scope to a common ancestor of the page and any overlays. Apply the canvas once to the scrolling shell. Keep the shell background visible behind transparent layout wrappers. The gradients provide the entire backdrop without external assets.

```css
.frost {
  color-scheme: light;
  --ink: #0b1d43;
  --muted: #425777;
  --accent: #104fc5;
  --accent-hover: #0c41ab;
  --accent-pressed: #0a358c;
  --link: #093f9d;
  --rim: rgb(255 255 255 / 84%);
  --rule: rgb(39 74 134 / 16%);
  --glass: rgb(255 255 255 / 48%);
  --chrome: rgb(239 246 255 / 54%);
  --dense: rgb(255 255 255 / 76%);
  --solid: #f5f8ff;
  --depth: inset 0 1px 0 rgb(255 255 255 / 76%),
           0 6px 20px rgb(32 70 143 / 8%);
  --radius: 20px;
  --gap: 16px;
  color: var(--ink);
  font: 400 15px/1.5 system-ui, sans-serif;
}

.frost .canvas {
  min-height: 100dvh;
  background-color: #eaf1ff;
  background-image:
    radial-gradient(ellipse 78% 90% at 112% 94%,
      transparent 64%, #ffffffa8 64.25%, #a9c8ff80 64.7%,
      transparent 74%),
    radial-gradient(ellipse 88% 103% at 119% 111%,
      #dce9ff00 78%, #b0ccff88 91%, #ffffffbd 91.25%,
      transparent 91.6%),
    radial-gradient(ellipse 68% 58% at -14% 137%,
      #9bc2ff 77%, #c1d8ff 92%, #ffffffc9 92.5%, transparent 93%),
    radial-gradient(ellipse at 42% 32%, #fafcff, transparent 68%),
    linear-gradient(135deg, #dce7fc, #edf3ff 52%, #cbdfff);
  background-attachment: fixed;
  background-repeat: no-repeat;
}

.frost :is(.panel, .chrome, .dense) {
  box-sizing: border-box;
  min-width: 0;
  border: 1px solid var(--rim);
  border-radius: var(--radius);
  background: var(--solid);
  box-shadow: var(--depth);
}
.frost :is(.panel, .dense) { padding: 20px; }
.frost .chrome { --tint: var(--chrome); --blur: 24px; }
.frost .dense { --tint: var(--dense); --blur: 12px; }

@supports ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .frost :is(.panel, .chrome, .dense) {
    background: var(--tint, var(--glass));
    -webkit-backdrop-filter: blur(var(--blur, 18px)) saturate(115%);
    backdrop-filter: blur(var(--blur, 18px)) saturate(115%);
  }
}

.frost .nav-item[aria-current="page"] {
  background: rgb(137 186 255 / 36%);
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
  background: linear-gradient(#ffffffda, #dce9ffda);
  color: var(--ink);
  font: 600 14px/1.4 system-ui, sans-serif;
  box-shadow: inset 0 1px 0 #ffffff80, 0 3px 8px #183f881c;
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
  .frost .canvas { background-attachment: scroll; background-size: 100% 100svh; }
  .frost :is(.panel, .dense) { padding: 16px; }
  .frost .action { min-height: 44px; }
}
@media (prefers-reduced-motion: reduce) {
  .frost .action { transition: none; }
}
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more), (forced-colors: active) {
  .frost .canvas { background: #edf3ff; }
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
| Top bar and sidebar | Use chrome as a single continuous surface per region. Allow 12 to 16 px outer clearance where the layout permits. Use 18 px outline icons and 40 px navigation rows. |
| Page heading | Place directly on the canvas with 24 to 32 px breathing room. Use 28 px bold type and 14 px secondary text. |
| Summary panel | Use panel with 16 px gaps. Set key numbers in 32 px bold tabular figures. Use 14 px labels and keep actions visually secondary. |
| Lists and tables | Use dense on the container. Keep rows transparent with 1 px rules and 12 to 16 px vertical padding. Use a subtle blue wash on hover. Use an opaque sticky header over moving text. |
| Forms | Use white fields with a visible slate border, 10 px corners and persistent labels. Keep validation beside the field with text and an icon. |
| Actions | Give the main action in a group a cobalt fill. Use the pale secondary style for peers. Underline inline links. Keep destructive actions distinct. |
| Menus and dialogs | Use nearly opaque white at 94% or higher and a deeper shadow. Keep menus clear of clipped ancestors. Preserve focus management. |
| Empty and loading states | Reuse the final surface dimensions. Keep placeholders quiet and static when reduced motion is enabled. |

Use 17 to 18 px semibold section headings, 14 to 16 px body type and 13 px minimum metadata. Retain the current typeface if it has comparable proportions. Allow text to wrap and controls to grow. Never lower the opacity of an entire panel to create transparency.

## Integration and review

1. Capture a baseline of a dense view and a sparse view. Apply the canvas and one shared surface first. Confirm that each curve is sharper in the gaps than beneath the glass.
2. If the result looks flat, inspect opaque wrappers before increasing saturation. If the page looks too blue, reduce the ribbon alpha before changing text or brand colors. If text competes with the background, increase the local surface opacity.
3. Apply shared roles across the remaining views. Keep blur off individual rows, icons and scrolling cells. Never animate blur or the background. Check sticky elements, menus and dialogs because backdrop filters can change stacking behavior.
4. Review at 1440, 1024 and 390 CSS pixels and at 200% zoom. Preserve existing compact navigation. Allow action groups to wrap. Keep necessary horizontal scrolling inside wide tables.
5. Check default, hover, pressed, selected, focused, disabled, loading and error states. Verify contrast against the composited background at its darkest point. Target at least 4.5:1 for ordinary text and 3:1 for large text and essential control boundaries.
6. Test keyboard traversal, reduced transparency, reduced motion and a browser without backdrop blur. Confirm that content stays legible and all existing interactions still work. Run available regression checks.
7. Return a brief summary of changed files, any adaptations, screenshots at desktop and mobile widths, checks completed and anything unverified.
