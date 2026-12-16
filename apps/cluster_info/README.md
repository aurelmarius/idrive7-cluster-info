# Cluster Info

A small panel of live values over the Waze map in the instrument cluster or on the HUD (with
[Waze on cluster](https://github.com/robertnisipeanu/idrive-apps)), and turn signal arrows on the HUD. For any car.

- **Its own values from the car:** engine oil and coolant temperature, boost (the car's sport display signal),
  engine speed and torque, the turn signals, day / night (the HUD
  panel and arrows are dimmer at night), the driver profile (each driver keeps their own settings).
- **Values from other apps:** eDrive Live provides the battery's power (the kW meter and its bar) and the
  battery temperature. eDrive in [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps)
  provides the power, the battery's charge and its temperature too (it reads the battery on cars eDrive Live
  doesn't, a G20 330e among them); it answers only while the power is asked for, so the panel asks for it
  whenever the battery's charge or temperature is chosen, with or without the kW meter. Any app can add values the same way.
- **Following distance** (GAP), from the car's own radar / camera (the gap to the car ahead, as the ACC uses it):
  seconds behind it from 12 km/h, else feet (°F) or metres (°C); amber under 1.5 s, red under 1 s, `---` with
  nobody ahead. Listened to only once it is chosen and the car is on.
- **Following distance widget**, in its own spot (Settings > Following distance: its own widget; on the HUD by
  default, or where the Waze map is, or both): the rear of a car, the seconds behind it (or, slow, the distance)
  large, and below the distance and the closing speed (`-6 mph` closing in: amber, red from 10 mph; `+4 mph`
  pulling away: blue; Settings > closing speed off hides it). On the HUD at the top right of the map, right of
  the turn signal arrows; on the cluster at the map's top right, 1.4 times the HUD size (bottom right with the panel at the top).
  Shown only while there is a car ahead.
  Its size is set apart on the HUD and on the cluster (Settings > Following distance widget: size: 60-115 % on the HUD, 50-200 % on the cluster);
  on the HUD it grows only as far as the room right of the turn signal arrows (about 115 %).
- **Up to four items** on the panel (Settings > Panel: first to fourth item). Optionally (Settings > Thin kW bar along the
  bottom) a slim centre-zero kW bar runs just under the panel, clear of its values, the width of all the
  slots (whether or not one of them is the kW meter): use to the right, recuperation to the left in green.
- **Look** (Settings > Panel: corners, background opacity): rounded corners (the default), square at the top,
  at the bottom or all round; on the cluster a square side is attached to the edge it is at (square at the top:
  at the very top of the cluster, or of the map; square at the bottom: the map's bottom; the up / down setting
  still moves it down from there), the backdrop then reaching over the thin kW bar's strip too. The HUD keeps its
  place. The background from none (the values alone) to solid, 75 % as before.
- **Size** (Settings > Panel: size on the cluster, 60-200 %; size on the HUD, 60-120 %), 100 % as before. A panel
  that would be wider than the map is made smaller to fit; on the HUD it grows only as far as the room right of the
  speed readout (the kW with its bar and two values already fill it there).
- **Where:** where the Waze map is (cluster or HUD), always on the HUD, or always on the cluster (on the whole
  cluster, with Waze's map there or not, while the car is on); at the bottom or top of the map, or
  at the top middle of the cluster, where a hybrid's eDrive logo is (on the whole cluster, as below).
  On the cluster it can be moved further, up (to 160 px) / down (to 64 px) and left / right (to 160 px)
  (Settings > Panel on the cluster: up / down, left / right). Drawn in the map's area (the default) it stays
  inside the map; drawn on the whole cluster (Settings > Panel on the cluster: drawn on) it can go above the map,
  to the top middle of the cluster where eDrive's logo is: a layer on cluster-render's `panel` target (1920x720,
  over the gauges, transparent around the panel), as the TVH card is. The HUD keeps its own place.
  While anything is shown on the whole cluster (slot 0x203), the cluster itself takes the car's media widget
  (slot 0x200) off screen and puts it back once it goes (cluster-render README, "Arbitration"; no way around it
  is known). So always on the cluster draws on the map's own area whenever Waze's map is on the cluster and the
  panel stays in it (drawn in the map's area, not at the top middle): the media widget stays. It goes to the
  whole cluster only without the map there, or when the panel is drawn on it or placed above the map.
  It follows Robert's Waze on cluster (robertnisipeanu/idrive-apps), with the map on the cluster, the HUD or
  both (then on the cluster), and the HUD map's size and position as set there.
  Shown only while the map is (or, on the HUD, while there is something to show), so it never holds the
  cluster or HUD on its own.
- **Its page** shows the panel as it is now, larger, and whether each source works (turn signals, day / night,
  driver profile, the apps providing, the cluster renderer, the Waze map).

## Providing values from your app

Write `/dev/shm/cluster-info/<your app id>.json` a few times a second while you have fresh values, replacing
it whole (write a temporary file, then rename it over it):

```json
{ "v": 1, "t": 1793560000000, "app": "My app",
  "power": { "kw": -1.2, "outMax": 100, "inMax": 60, "old": false },
  "values": { "battery": { "c": 24.5 }, "oil": { "c": 81 } } }
```

`t` is `Date.now()` when written; a file older than 3 s counts as gone. `power` is optional (the kW meter);
`values` are temperatures in °C under the names the settings offer (`battery`, `oil`, `coolant`), or
`{ "text": "...", "label": "...", "level": "warn" }` (`level`, optional: `warn` or `crit` colours the text). The car's own oil and coolant temperatures win over a provider's.

While its panel is up, Cluster Info writes `wanted.json` in the same folder: `{ "t": ..., "power": true,
"values": ["battery", "oil"] }` - only while the car is switched on (`kit/awake.js`: told it is off, the panel asks
nothing). Read it to know when to read fast and write (and let the car sleep otherwise); eDrive Live does (`apps/edrive2/provider.js` in
[eroobeeroo/idrive7-apps](https://github.com/eroobeeroo/idrive7-apps)).
