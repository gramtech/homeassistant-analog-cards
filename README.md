# homeassistant-analog-cards

A family of Home Assistant Lovelace custom cards styled as realistic analog
instruments — dial gauges, a mercury-tube thermometer, and a clock face —
sharing a consistent set of configurable "face styles" (`classic`, `silver`,
`dark`, `light`, `led-backlit`, `fluorescent`, `futuristic`) across the whole
family.

## Screenshots

Every card supports 7 face styles (`classic`, `silver`, `dark`, `light`,
`led-backlit`, `fluorescent`, `futuristic`) on both light and dark Home
Assistant themes. The full set for each card is below (also viewable via
`dev/gallery.html`, which isn't rendered by GitHub — see
[Development](#development)).

### Barometer

On a light Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/barometer-card/screenshots/theme-classic.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/barometer-card/screenshots/theme-silver.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/barometer-card/screenshots/theme-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/barometer-card/screenshots/theme-light.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/barometer-card/screenshots/theme-led-backlit.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/barometer-card/screenshots/theme-fluorescent.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/barometer-card/screenshots/theme-futuristic.png" width="140"></td>
<td></td>
</tr>
</table>

On a dark Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/barometer-card/screenshots/theme-classic-on-dark.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/barometer-card/screenshots/theme-silver-on-dark.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/barometer-card/screenshots/theme-dark-on-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/barometer-card/screenshots/theme-light-on-dark.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/barometer-card/screenshots/theme-led-backlit-on-dark.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/barometer-card/screenshots/theme-fluorescent-on-dark.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/barometer-card/screenshots/theme-futuristic-on-dark.png" width="140"></td>
<td></td>
</tr>
</table>

### Thermometer (Radial)

On a light Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/thermometer-radial-card/screenshots/theme-classic.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/thermometer-radial-card/screenshots/theme-silver.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/thermometer-radial-card/screenshots/theme-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/thermometer-radial-card/screenshots/theme-light.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/thermometer-radial-card/screenshots/theme-led-backlit.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/thermometer-radial-card/screenshots/theme-fluorescent.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/thermometer-radial-card/screenshots/theme-futuristic.png" width="140"></td>
<td></td>
</tr>
</table>

On a dark Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/thermometer-radial-card/screenshots/theme-classic-on-dark.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/thermometer-radial-card/screenshots/theme-silver-on-dark.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/thermometer-radial-card/screenshots/theme-dark-on-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/thermometer-radial-card/screenshots/theme-light-on-dark.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/thermometer-radial-card/screenshots/theme-led-backlit-on-dark.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/thermometer-radial-card/screenshots/theme-fluorescent-on-dark.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/thermometer-radial-card/screenshots/theme-futuristic-on-dark.png" width="140"></td>
<td></td>
</tr>
</table>

### Thermometer (Mercury)

On a light Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-classic.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-silver.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-light.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-led-backlit.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-fluorescent.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-futuristic.png" width="140"></td>
<td></td>
</tr>
</table>

On a dark Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-classic-on-dark.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-silver-on-dark.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-dark-on-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-light-on-dark.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-led-backlit-on-dark.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-fluorescent-on-dark.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/thermometer-mercury-card/screenshots/theme-futuristic-on-dark.png" width="140"></td>
<td></td>
</tr>
</table>

### Humidity (Radial)

On a light Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/humidity-radial-card/screenshots/theme-classic.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/humidity-radial-card/screenshots/theme-silver.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/humidity-radial-card/screenshots/theme-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/humidity-radial-card/screenshots/theme-light.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/humidity-radial-card/screenshots/theme-led-backlit.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/humidity-radial-card/screenshots/theme-fluorescent.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/humidity-radial-card/screenshots/theme-futuristic.png" width="140"></td>
<td></td>
</tr>
</table>

On a dark Home Assistant theme:

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/humidity-radial-card/screenshots/theme-classic-on-dark.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/humidity-radial-card/screenshots/theme-silver-on-dark.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/humidity-radial-card/screenshots/theme-dark-on-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/humidity-radial-card/screenshots/theme-light-on-dark.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/humidity-radial-card/screenshots/theme-led-backlit-on-dark.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/humidity-radial-card/screenshots/theme-fluorescent-on-dark.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/humidity-radial-card/screenshots/theme-futuristic-on-dark.png" width="140"></td>
<td></td>
</tr>
</table>

### Clock

<table>
<tr>
<td align="center"><code>classic</code><br><img src="packages/clock-card/screenshots/theme-classic.png" width="140"></td>
<td align="center"><code>silver</code><br><img src="packages/clock-card/screenshots/theme-silver.png" width="140"></td>
<td align="center"><code>dark</code><br><img src="packages/clock-card/screenshots/theme-dark.png" width="140"></td>
<td align="center"><code>light</code><br><img src="packages/clock-card/screenshots/theme-light.png" width="140"></td>
</tr>
<tr>
<td align="center"><code>led-backlit</code><br><img src="packages/clock-card/screenshots/theme-led-backlit-on-dark.png" width="140"></td>
<td align="center"><code>fluorescent</code><br><img src="packages/clock-card/screenshots/theme-fluorescent-on-dark.png" width="140"></td>
<td align="center"><code>futuristic</code><br><img src="packages/clock-card/screenshots/theme-futuristic-on-dark.png" width="140"></td>
<td></td>
</tr>
</table>

Each card's own README under `packages/<card>/README.md` covers its
configuration options in full.

## Cards in this repo

| Card | Custom element | Form | Notes |
| --- | --- | --- | --- |
| Barometer | `analog-barometer-card` | radial dial + needle | Pressure trend tracking (rising/falling/steady) |
| Thermometer (Radial) | `analog-thermometer-radial-card` | radial dial + needle | °C/°F, cold/comfortable/hot zone bands, trend tracking |
| Thermometer (Mercury) | `analog-thermometer-mercury-card` | vertical glass tube + liquid column | °C/°F, classic mercury-thermometer look, trend tracking |
| Humidity (Radial) | `analog-humidity-radial-card` | radial dial + needle | Dry/comfortable/humid/very-humid zone bands, trend tracking |
| Clock | `analog-clock-card` | radial face, 3 hands | Time-driven (not tied to an entity); optional time zone, tick or sweep second hand |

## Installation

### HACS (recommended)

1. Open **HACS** from the Home Assistant sidebar, then select **⋮** →
   **Custom repositories**.
2. Enter `https://github.com/gramtech/homeassistant-analog-cards` as the repository
   URL, choose **Dashboard** as the category, and click **Add**.
3. Back in HACS, search for **Awesome Analogue Cards**. Open it, click
   **Download**, and confirm. Adding the repository only adds it to the list;
   downloading it installs all the cards in one JavaScript bundle.

If you manage dashboard resources through the Home Assistant UI, HACS adds
the JavaScript resource automatically. There is no separate prompt.
If you use `lovelace.resource_mode: yaml` instead, add the following entry to
your existing `lovelace.resources` list if it isn't already there:

```yaml
- url: /hacsfiles/homeassistant-analog-cards/analog-cards.js
  type: module
```

### Manual

You can install the combined bundle, or just the individual card(s) you want:

1. Copy either `dist/analog-cards.js` (all cards) or one of the per-card
   bundles under `packages/<card>/dist/*.js` into your Home Assistant
   `config/www/` directory.
2. In **Settings → Dashboards → Resources**, add a resource pointing at
   `/local/<file-you-copied>.js` with resource type **JavaScript Module**.

## Configuration

Add a card via the dashboard UI ("Add Card" → search by name) and use its
visual editor, or configure it directly in YAML. All cards accept a
`face_style` option; most also accept `min`/`max`/`trend_hours`/
`trend_threshold` to tune the dial scale and trend sensitivity.

```yaml
type: custom:analog-barometer-card
entity: sensor.outdoor_pressure
face_style: classic
```

```yaml
type: custom:analog-thermometer-radial-card
entity: sensor.living_room_temperature
face_style: futuristic
```

```yaml
type: custom:analog-thermometer-mercury-card
entity: sensor.outdoor_temperature
face_style: silver
```

```yaml
type: custom:analog-humidity-radial-card
entity: sensor.basement_humidity
face_style: dark
```

```yaml
type: custom:analog-clock-card
face_style: led-backlit
time_zone: America/New_York
second_hand_motion: sweep
```

See each card's own README under `packages/<card>/README.md` for its full
option table (where present) and screenshots.

## Future ideas

Cards not built yet, but that fit naturally into the two existing rendering
forms (radial dial, or vertical tube) without needing new core primitives:

- **Wind direction compass** — radial dial with a compass rose face and a
  needle driven by a 0–360° wind-direction sensor
- **Power / energy VU-style gauge** — radial dial with zone-arc coloring,
  reusing the barometer's zone-band pattern, for live power draw
- **UV index gauge** — radial dial
- **Air quality / CO2 gauge** — radial dial
- **Rain gauge** — vertical tube, reusing the mercury thermometer's tube form
- **Battery-level tube** — vertical tube

## Repo structure

This is an npm-workspaces monorepo. `packages/core` holds shared, generic
code used by every card — angle/arc/tick math for radial dials, the linear
math for tube gauges, the 7 face-style CSS token sets, Home Assistant glue
types, and the `<ha-form>` editor-schema helpers — so adding a new card means
composing existing building blocks rather than re-deriving them.

```
packages/
├── core/                        # shared math, theming tokens, HA glue (no card of its own)
├── barometer-card/
├── thermometer-radial-card/
├── thermometer-mercury-card/
├── humidity-radial-card/
├── clock-card/
└── all-cards-bundle/             # combined dist/analog-cards.js used by the root hacs.json
```

## Development

```bash
npm install
npm run build       # builds core, then every card, then the combined bundle
npm run typecheck
npm run lint
```

`dev/gallery.html` is a standalone browser test page (mocked `hass` object,
no real Home Assistant instance required) that renders every card in every
face style, with live sliders/controls, for visual verification while
developing — open it via a local static server, e.g. `python3 -m http.server`
from the repo root, then browse to `/dev/gallery.html`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
