# Glass surfaces | Light and dark themes

## Implementation brief

Use the CSS below as the visual reference for both themes. Replace earlier rules for flat white panels and a light only scope. Read the existing theme provider, shared components and layout before editing. Map selectors to equivalent roles. Keep the application's content, routes, permissions, state, keyboard behavior and test selectors intact. Use the existing icon set and theme control. Keep demo data, preview controls and sample labels out of the application.

The priority is a clear page hierarchy with one continuous field of diffuse blue light. Dark cards have visible blue reflections at opposite corners. Light cards have quiet white highlights and soft shadows. Keep the center legible in both modes.

## Material values

| Property | Dark | Light |
| --- | --- | --- |
| Canvas | `#080e19` | `#eef2f8` |
| Primary text | `#f5f9ff` | `#101d36` |
| Secondary text | `#b5c6df` | `#475974` |
| Icon color | `#85d1ff` | `#075fe7` |
| Glass control | 78% | 62% |
| Base fill at default strength | 64.12% opaque navy | 75.82% opaque white |
| Backdrop blur | 18 px on cards, 24 px on navigation | 18 px on cards, 24 px on navigation |
| Card and sidebar radii | 17 px and 24 px | 17 px and 24 px |

The glass control sets `--g` between 0 and 1. It controls edge intensity and fill transparency together. Dark fill alpha equals `1 − 0.46 × g`. Light fill alpha equals `1 − 0.39 × g`. The gradient layers add their own color on top. Leave text and icon opacity at full strength.

## Applying the styles

1. Put `data-mode="dark"` or `data-mode="light"` on the root before the first paint. Honor the user's existing preference. The preview starts in dark mode. The CSS includes the light default that the preview sets through JavaScript. If a slider sets an inline value, update or clear it when changing themes.
2. Apply the backdrop once. Its two largest color pools sit at the upper left and lower right. A quieter third pool lifts the center. Keep the content wrapper transparent. Do not add waves, lines, wallpaper or a separate glow behind each panel.
3. Port the card fill, both pseudo elements, border, shadow, isolation and backdrop blur together. The first pseudo element supplies the soft reflection. The second masks the gradient into a narrow rim. Preserve the light overrides. Avoid clipping the outer pixel of the rim. This is a CSS simulation of reflected light.
4. Scope the generic selectors to the appropriate layout and component classes. The stylesheet is standalone reference code. Avoid global overrides of unrelated buttons, forms, dialogs, typography or navigation. Reuse an existing layout wrapper if the page already has one.
5. Keep dense tables and long text on the solid surface token. Apply glass to the surrounding panel only. Use a single set of separators within each group. Keep overlays readable over scrolling content.

## Layout contract

| Viewport width in CSS pixels | Columns for repeated cards | Navigation |
| --- | --- | --- |
| 1191 and above | 4 | 215 px sidebar |
| 981 to 1190 | 3 | 215 px sidebar |
| 761 to 980 | 2 | 184 px sidebar |
| 521 to 760 | 2 | Compact top navigation |
| 520 and below | 1 | Compact top navigation |

Keep short final rows aligned to the first column. Leave the remaining grid tracks empty. Align the heading and primary action, then place search and filters on a single row whenever space allows. Group cards under clear section headings. Each card uses an icon row, a title, a short status and a separated metadata area. Preserve meaningful existing fields. Avoid adding placeholders to fill unused space.

| Reference selector | Role |
| --- | --- |
| `aside`, `.logo`, `.on` | Navigation container, identity and active item |
| `main`, `header`, `.title` | Content area, utility row and page heading |
| `.tools`, `.search`, `.tabs`, `.tab` | Search and filtering |
| `.grid`, `.card`, `.top` | Collection layout, glass surface and icon row |
| `.status`, `.planned`, `.meta.first`, `.meta` | Status variants and supporting information |
| `.controls`, `output`, range input | Optional preview tuning only |

## Reference stylesheet

The following block contains the complete styles for the reference layout. Keep both the standard and prefixed mask declarations. In a component system, adapt the selectors and retain the cascade order.

```css
* {
  box-sizing:border-box;
}

:root {
  color-scheme:dark;
  --base:#080e19;
  --sky:#16447877;
  --pool:#104d9570;
  --ink:#f5f9ff;
  --sub:#b5c6df;
  --blue:#85d1ff;
  --accent:#458aff;
  --selected:#1668dd40;
  --rule:#a7cfff30;
  --nav:#121f347a;
  --fill:14 32 55;
  --surface:#101e33;
  --rim:#7cbbff85;
  --shine:#c5f1ff;
  --edge:#389bff;
  --shadow:#0005;
  --g:.78;
  --white:#96d6ff;
  --green:#5fddbf;
  --field:#05132740;
}

:root[data-mode=light] {
  color-scheme:light;
  --g:.62;
  --base:#eef2f8;
  --sky:#8bbaff69;
  --pool:#a4bee688;
  --ink:#101d36;
  --sub:#475974;
  --blue:#075fe7;
  --accent:#1263ee;
  --selected:#2079ff1c;
  --rule:#2e548622;
  --nav:#ffffff66;
  --fill:255 255 255;
  --surface:#fbfdff;
  --rim:#a1b8d878;
  --shine:white;
  --edge:#7cafe9;
  --shadow:#1d406a18;
  --white:#fff;
  --green:#10785e;
  --field:#ffffff73;
}

body {
  margin:0;
  font:14px/1.45 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
  color:var(--ink);
  background:var(--base);
}

body:before {
  content:'';
  position:fixed;
  inset:0;
  z-index:-1;
  background:radial-gradient(ellipse 58% 70% at 7% 1%,var(--sky),transparent),radial-gradient(ellipse 57% 69% at 94% 91%,var(--pool),transparent),radial-gradient(ellipse 34% 40% at 59% 43%,color-mix(in srgb,var(--sky) 38%,transparent),transparent);
}

button,input,select {
  font:inherit;
  color:inherit;
}

button {
  background:none;
  border:0;
  cursor:pointer;
  padding:0;
  display:flex;
  align-items:center;
  justify-content:center;
  gap:9px;
}

button:focus-visible,input:focus-visible,select:focus-visible {
  outline:3px solid var(--accent);
  outline-offset:3px;
}

svg {
  width:18px;
  height:18px;
  flex:none;
  display:block;
}

aside {
  position:fixed;
  inset:14px auto 14px 14px;
  width:215px;
  border-radius:24px;
  display:flex;
  flex-direction:column;
  padding:23px 12px 18px;
  background:var(--nav);
  border:1px solid var(--rule);
  box-shadow:inset 0 1px 1px #ffffff42,0 10px 30px -10px var(--shadow);
  backdrop-filter:blur(24px);
  -webkit-backdrop-filter:blur(24px);
}

.logo {
  display:flex;
  align-items:center;
  gap:10px;
  font-weight:700;
  font-size:18px;
  letter-spacing:-.5px;
  padding:0 10px;
  margin-bottom:37px;
}

.logo svg {
  width:29px;
  height:29px;
  color:var(--blue);
}

aside button {
  justify-content:start;
  width:100%;
  padding:12px 14px;
  border-radius:11px;
  color:var(--sub);
  margin-bottom:5px;
}

aside button:hover,.round:hover,.tab:hover {
  background:var(--selected);
}

aside .on {
  color:var(--blue);
  font-weight:600;
  background:var(--selected);
}

.controls {
  margin-top:auto;
  padding:16px 11px 3px;
  border-top:1px solid var(--rule);
}

label,.line,header,.title,.tools,.tabs,.meta,.top {
  display:flex;
  align-items:center;
  gap:10px;
}

.line,.title,.top,header {
  justify-content:space-between;
}

.line {
  font-size:13px;
  color:var(--sub);
}

output {
  font-variant-numeric:tabular-nums;
}

input[type=range] {
  display:block;
  width:100%;
  margin:14px 0 3px;
  accent-color:var(--accent);
  cursor:pointer;
}

main {
  margin-left:243px;
  padding:0 clamp(22px,2.5vw,48px) 60px;
}

header {
  height:69px;
  color:var(--sub);
  border-bottom:1px solid var(--rule);
}

header strong {
  color:var(--ink);
}

header .line {
  gap:14px;
}

header .line>svg {
  width:14px;
}

.round,.avatar {
  width:35px;
  height:35px;
  border-radius:50%;
}

.avatar {
  display:grid;
  place-items:center;
  background:#195cd7;
  color:white;
  font-weight:600;
  font-size:12px;
}

.title {
  margin:31px 0 24px;
}

h1,h2,p {
  margin:0;
}

h1 {
  font-size:32px;
  letter-spacing:-1.15px;
}

h2 {
  font-size:20px;
  letter-spacing:-.45px;
  margin:34px 0 16px;
}

h2 span {
  font-size:15px;
  color:var(--sub);
  font-weight:500;
  margin-left:6px;
}

.primary {
  padding:11px 17px;
  color:white;
  background:linear-gradient(#2178ff,#0854db);
  border-radius:10px;
  box-shadow:inset 0 1px 1px #ffffff6b,0 3px 9px #0657de20;
  font-weight:600;
}

.primary:hover {
  filter:brightness(1.08);
}

.tools {
  gap:24px;
  flex-wrap:wrap;
}

.search {
  border:1px solid var(--rule);
  background:var(--field);
  color:var(--sub);
  padding:0 13px;
  border-radius:10px;
  height:42px;
  width:min(340px,100%);
}

.search:focus-within {
  border-color:var(--accent);
}

.search input {
  color:var(--ink);
  width:100%;
  min-width:0;
  border:none;
  outline:none;
  background:none;
}

.search input::placeholder {
  color:var(--sub);
}

.tabs {
  gap:14px;
}

.tab {
  border-radius:6px;
  color:var(--sub);
  position:relative;
  padding:10px 6px;
  gap:6px;
}

.tab span {
  font-size:12px;
}

.tab.on {
  color:var(--ink);
  font-weight:600;
}

.tab.on:after {
  content:'';
  position:absolute;
  bottom:0;
  left:3px;
  right:3px;
  height:3px;
  border-radius:8px;
  background:var(--accent);
}

.grid {
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:17px;
}

.card {
  position:relative;
  isolation:isolate;
  display:flex;
  flex-direction:column;
  align-items:stretch;
  justify-content:start;
  text-align:left;
  gap:0;
  min-width:0;
  padding:21px;
  border-radius:17px;
  border:1px solid var(--rim);
  background:linear-gradient(147deg,rgb(100 178 255 / calc(.16 * var(--g))),transparent 48%),rgb(var(--fill) / calc(1 - .46 * var(--g)));
  box-shadow:0 9px 22px -7px var(--shadow),inset 0 1px 1px #ffffff47;
  backdrop-filter:blur(18px);
  -webkit-backdrop-filter:blur(18px);
  transition:transform .17s;
}

.card:before,.card:after {
  content:'';
  position:absolute;
  inset:-1px;
  border-radius:inherit;
  pointer-events:none;
  opacity:var(--g);
  z-index:-1;
}

.card:before {
  background:radial-gradient(ellipse 78% 19% at 9% 0%,#3d9bff66,transparent),radial-gradient(ellipse 49% 29% at 98% 101%,#267dee65,transparent);
  box-shadow:inset 1px 2px 5px #9bdeff4a,inset -2px -2px 4px #51afff45;
}

.card:after {
  padding:1.7px;
  background:linear-gradient(145deg,var(--shine),var(--edge) 12%,transparent 32%,transparent 72%,var(--edge) 93%,var(--shine) 99%);
  -webkit-mask:linear-gradient(white 0 0) content-box,linear-gradient(white 0 0);
  -webkit-mask-composite:xor;
  mask-composite:exclude;
}

[data-mode=light] .card {
  background:linear-gradient(140deg,#ffffff61,transparent 64%),rgb(var(--fill) / calc(1 - .39 * var(--g)));
  box-shadow:0 7px 18px -5px var(--shadow),inset 0 1px 0 #fff;
}

[data-mode=light] .card:before {
  background:linear-gradient(155deg,#ffffff77,transparent 50%,#a8ceff26);
  box-shadow:inset 2px 2px 4px #fff9,inset -1px -1px 3px #89aed020;
}

[data-mode=light] .card:after {
  background:linear-gradient(145deg,white,transparent 47%,transparent 74%,#92bff076);
}

@media(hover:hover) {
  .card:hover {
    transform:translateY(-3px);
    border-color:var(--blue);
  }
}

.top {
  margin-bottom:16px;
  color:var(--sub);
}

.top svg:first-child {
  width:29px;
  height:29px;
  color:var(--blue);
}

.card strong {
  font-size:17px;
  letter-spacing:-.35px;
  overflow-wrap:anywhere;
}

.status {
  color:var(--sub);
  font-size:13px;
  margin:5px 0 16px;
  display:flex;
  align-items:center;
  gap:7px;
}

.status:before {
  content:'';
  width:6px;
  height:6px;
  border-radius:50%;
  background:var(--green);
}

.planned:before {
  background:#8fa0b6;
}

.meta {
  color:var(--sub);
  font-size:13px;
  gap:8px;
}

.meta svg {
  width:15px;
  height:15px;
}

.meta.first {
  margin-top:auto;
  padding:12px 0 5px;
  border-top:1px solid var(--rule);
}

dialog {
  width:min(390px,92vw);
  background:var(--surface);
  color:var(--ink);
  border:1px solid var(--rule);
  padding:23px;
  border-radius:20px;
}

dialog::backdrop {
  background:#060d205c;
  backdrop-filter:blur(5px);
}

dialog h2 {
  margin:0;
  overflow-wrap:anywhere;
}

dialog p {
  margin:16px 0;
}

form {
  display:grid;
  gap:16px;
  margin-top:16px;
}

form label {
  display:grid;
}

form input,select {
  background:var(--base);
  border:1px solid var(--rule);
  border-radius:8px;
  padding:10px;
  width:100%;
}

[hidden] {
  display:none!important;
}

@media(max-width:1190px) {
  .grid {
    grid-template-columns:repeat(3,minmax(0,1fr));
  }
}

@media(max-width:980px) {
  .grid {
    grid-template-columns:repeat(2,minmax(0,1fr));
  }
  aside {
    width:184px;
  }
  main {
    margin-left:202px;
  }
  .tools {
    gap:10px;
  }
}

@media(max-width:760px) {
  aside {
    position:static;
    margin:12px;
    width:auto;
    padding:10px;
    flex-direction:row;
    align-items:center;
    gap:4px;
    border-radius:16px;
  }
  .logo {
    font-size:0;
    margin:0;
    padding:0;
    gap:0;
  }
  .controls {
    width:100px;
    margin:0 4px 0 auto;
    padding:0;
    border:0;
  }
  .controls .line {
    font-size:11px;
  }
  .controls label svg {
    display:none;
  }
  input[type=range] {
    margin:5px 0 0;
  }
  aside button {
    font-size:0;
    gap:0;
    width:auto;
    margin:0;
    padding:10px;
  }
  main {
    margin:0;
    padding:0 17px 34px;
  }
  header {
    display:none;
  }
  .title {
    margin:24px 0 18px;
  }
  h1 {
    font-size:26px;
  }
  h2 {
    margin-top:23px;
  }
  .search {
    width:100%;
  }
  .card {
    padding:17px;
  }
  .grid {
    gap:12px;
  }
  .primary {
    padding:10px 13px;
  }
}

@media(max-width:520px) {
  .grid {
    grid-template-columns:1fr;
  }
  .card {
    padding:17px 20px;
  }
  .top {
    margin-bottom:9px;
  }
  .meta.first {
    padding-top:9px;
  }
  .status {
    margin-bottom:12px;
  }
  .title:before {
    display:none;
  }
  header {
    display:flex;
    height:42px;
    border:none;
  }
  header .avatar {
    display:none;
  }
  .title {
    margin-top:10px;
  }
}

@media(min-width:521px) and (max-width:760px) {
  header {
    display:flex;
    height:42px;
    border:none;
  }
}

@media(prefers-reduced-motion:reduce) {
  .card {
    transition:none;
  }
  .card:hover {
    transform:none;
  }
}
```

## Acceptance checks

1. Render the same content in both modes at 1440, 1024 and 390 CSS pixels. Confirm four, three and one columns respectively. Check the intermediate widths, long labels and browser zoom before release.
2. Inspect computed styles on the rendered card and its pseudo elements. At rest the two pseudo elements should have opacity 0.78 in dark mode and 0.62 in light mode. The card should have an 18 px backdrop blur. A 94% opaque white fill indicates an obsolete override.
3. If the page looks flat, inspect opaque parent backgrounds, competing background shorthands, missing pseudo elements and clipping first. If a card looks plastic, reduce the rim intensity locally. Keep the light theme free of cyan glow.
4. Check visible focus, text contrast, selected states, disabled controls, loading, empty results and keyboard navigation. Use text alongside status colors. Honor reduced motion. Where backdrop filtering or masking is unavailable, use a solid readable surface and suppress any unmasked rim overlay.
5. Compare browser screenshots at equal viewport dimensions and zoom. Inspect the top left and bottom right card edges, sidebar tint, background pools and spacing. Record any differences caused by fonts, browser support or the host layout. Report the files changed, screenshots, checks completed and any unverified behavior.
