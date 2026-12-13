# 🗺️ Base Nav & Creator Studio

Base Nav is MyBase's live driving map, community reporting system, and spatial event builder. It combines real-time turn-by-turn navigation, hands-free Buddy voice dictation, live community pins, and Creator Studio in one dark, distraction-free interface.

---

## Live Navigation & HUD

When you enter a destination or tap a place on the map, Base Nav switches into active driving mode:

- **Zoomed-Out Preview First**: Searching or dictating a place opens a zoomed-out location card with its real street address, distance, and Street View preview before you start routing.
- **Balanced Driving HUD**: Your live vehicle speed and the posted speed limit sit stacked on the left, aligned at eye level with the Report and Recenter controls on the right.
- **Automatic Event Detection**: When your directions lead to an active in-app MyBase event, Base Nav automatically detects the event and reveals its published Creator Studio layout on the map.
- **Clean Focus**: The Creator Studio hammer button automatically hides while directions or place cards are active so the map stays uncluttered.
- **Explore & Activity Drawer**: Pull up the bottom drawer anytime to browse nearby meets, events, rides, and saved places.

---

## Community Pins & Reporting

Tap the **Report** button to open the pin tray. Base Nav supports two fast ways to drop a pin:

1. **Tap a category** to open its specific sub-pin options (for Police, Hazard, Traffic, Weather, and Crash) or Roadside Help.
2. **Hold and drag** any primary pin out of the tray onto the exact spot on the map, then release to drop it with a precision drop line.

### All Primary Map Pins

| Pin | Name | What It Marks |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/police.png" width="44" /> | **Police** | Active law enforcement spotted on or near the road. |
| <img src="../.gitbook/assets/pins/hazard.png" width="44" /> | **Hazard** | Road obstacles, debris, or sudden dangers ahead. |
| <img src="../.gitbook/assets/pins/scrape_hazard.png" width="44" /> | **Scrape Hazard** | Steep driveway, deep dip, speed bump, or lip that can scrape lowered vehicles. |
| <img src="../.gitbook/assets/pins/traffic.png" width="44" /> | **Traffic** | Slowdowns, heavy congestion, or gridlock. |
| <img src="../.gitbook/assets/pins/crash.png" width="44" /> | **Crash** | Minor or major collisions affecting traffic flow. |
| <img src="../.gitbook/assets/pins/blocked_lane.png" width="44" /> | **Blocked Lane** | Stalled vehicle, cones, or obstruction blocking a lane. |
| <img src="../.gitbook/assets/pins/closure.png" width="44" /> | **Road Closure** | Closed road, detour, or blocked access point. |
| <img src="../.gitbook/assets/pins/bad_weather.png" width="44" /> | **Bad Weather** | Storms, flooding, fog, or icy road conditions. |
| <img src="../.gitbook/assets/pins/animal.png" width="44" /> | **Animal** | Wildlife or animals spotted on or crossing the road. |
| <img src="../.gitbook/assets/pins/roadside_help.png" width="44" /> | **Roadside Help** | Driver requesting tow help, mechanic info, or nearby community support. |
| <img src="../.gitbook/assets/pins/gas_prices.png" width="44" /> | **Gas Prices** | Live community-reported fuel station pricing (91/93/E85/Diesel). |
| <img src="../.gitbook/assets/pins/flock_cams.png" width="44" /> | **Flock / ALPR Camera** | Active fixed traffic or license-plate reader camera. |
| <img src="../.gitbook/assets/pins/flock_cams_muted.png" width="44" /> | **Muted Flock Camera** | Dimmed or muted ALPR camera marker when camera alerts are silenced. |
| <img src="../.gitbook/assets/pins/meet.png" width="44" /> | **Car Meet / Event** | Active community meet, cruise, or crew event. |
| <img src="../.gitbook/assets/pins/technical_error.png" width="44" /> | **Map Issue** | Report a missing road, incorrect turn, or map data error. |

---

### Sub-Pin Extensions (Tap to Expand)

Tapping **Police**, **Hazard**, **Traffic**, or **Bad Weather** opens sub-pins with their own distinct borderless 3D artwork:

#### Police
| Pin | Sub-Type | Description |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/police.png" width="40" /> | **Visible** | Patrol car clearly visible on your side of the road. |
| <img src="../.gitbook/assets/pins/police_hidden.png" width="40" /> | **Hidden / Trap** | Concealed patrol or active speed trap. |
| <img src="../.gitbook/assets/pins/police_other_side.png" width="40" /> | **Other Side** | Patrol spotted on the opposite side of the median. |

#### Hazard
| Pin | Sub-Type | Description |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/hazard_construction.png" width="40" /> | **Construction** | Active road work, cones, or lane shifts. |
| <img src="../.gitbook/assets/pins/hazard_car_shoulder.png" width="40" /> | **Car on Shoulder** | Vehicle stopped or pulled over on the shoulder. |
| <img src="../.gitbook/assets/pins/hazard_pothole.png" width="40" /> | **Pothole** | Deep pothole or rough asphalt hazard. |

#### Traffic
| Pin | Sub-Type | Description |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/traffic_moderate.png" width="40" /> | **Moderate** | Traffic slowing down below normal flow. |
| <img src="../.gitbook/assets/pins/traffic.png" width="40" /> | **Heavy** | Stop-and-go congestion. |
| <img src="../.gitbook/assets/pins/traffic_standstill.png" width="40" /> | **Standstill** | Bumper-to-bumper traffic at a dead stop. |

#### Weather
| Pin | Sub-Type | Description |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/weather_flood.png" width="40" /> | **Flood** | Standing water or flooded roadway. |
| <img src="../.gitbook/assets/pins/weather_fog.png" width="40" /> | **Dense Fog** | Low visibility from heavy fog. |
| <img src="../.gitbook/assets/pins/weather_ice.png" width="40" /> | **Icy Road** | Slick, frozen, or icy road surface. |
| <img src="../.gitbook/assets/pins/bad_weather.png" width="40" /> | **Storm** | Severe rain or storm conditions. |

---

### Pin Cards, Timestamps & Dictation Notes

Tapping any pin on the map opens its detail sheet showing:

- **Distance & Timestamp**: Exact mileage from your location next to when the pin was added (for example, `0.9 mi · Reported 5m ago`).
- **Verified Street Address**: Automatically resolved to the actual street address.
- **User Notes & Flagging**: If a driver attached a note via Buddy dictation, it appears directly under **Address** under `Note:` (or `Notes:`). Tap the small flag icon beside any note to report it for review.

---

### Roadside Help

Tapping **Roadside Help** opens a full-screen Liquid Glass assistance view with three options:

- **Fellow Drivers**: Drops a Roadside Help pin at your location so nearby MyBase drivers can see you need a hand.
- **Ask Buddy**: Launches your AI co-pilot to find the closest 24/7 tow trucks (including flatbed options for lowered cars), mobile mechanics, and tire shops with contact details.
- **Call 911**: Direct emergency dial for injuries, fire, or immediate roadside danger.

> **Disclaimer**: MyBase Roadside Help uses AI search and community pins and is not a substitute for professional emergency services. If your situation is dire or unsafe, call 911 immediately.

---

## Anonymous Nearby Drivers

Base Nav displays nearby active MyBase drivers anonymously on the map with vehicle-accurate icons:

| Icon | Vehicle Category |
| :---: | :--- |
| <img src="../.gitbook/assets/pins/driver_cruiser.png" width="40" /> | **Cars & Trucks** (also displays your equipped MotoPal Buddy) |
| <img src="../.gitbook/assets/pins/driver_apex.png" width="40" /> | **Motorcycles** |
| <img src="../.gitbook/assets/pins/driver_atv.png" width="40" /> | **ATVs & Off-Road** |
| <img src="../.gitbook/assets/pins/driver_watercraft.png" width="40" /> | **Boats & Jet Skis** (only displayed on verified bodies of water) |

Tap any nearby driver icon to see their anonymous tenure on MyBase and current speed band.

---

## Buddy AI & Voice Dictation in Base Nav

Your equipped MotoPal Buddy is built directly into the Base Nav search bar:

- **Voice Search & Navigation**: Tap Buddy and say a destination, business, or address to preview it on the map.
- **Live Map Pin Awareness**: Ask Buddy *"What pins are around me?"* or *"Any speed traps ahead?"* and Buddy reads every active pin, distance, and user note on the map.
- **Hands-Free Pin Dropping with Notes**: Say *"Drop a hidden police pin by the overpass"* or *"Report standstill traffic on the bridge"* and Buddy automatically drops the right sub-pin and attaches your spoken detail as a pin note.

---

## 🛠️ Creator Studio

Creator Studio is MyBase's built-in spatial event designer inside Base Nav. Tap the **Hammer** button on Base Nav to enter the Studio canvas (*"Map out anything. You are in control."*).

### What You Can Build
- **Event & Meet Zones**: Draw custom parking lots, VIP show grids, staging lanes, vendor rows, spectator areas, and drift/track boundaries directly on top of the live satellite or dark map.
- **Cruise Routes & Checkpoints**: Plot multi-stop scenic routes, canyon runs, rally legs, and regroup checkpoints with labeled markers.
- **Custom Map Markers**: Place labeled pins for entrances, exits, photography spots, food trucks, fuel stops, and safety marshals.
- **Tap to Preview, Tap Again to Enter**: Preview your saved blueprints on the map before jumping back into full editing mode.

### Privacy & Publishing to Live Events
- **Scoped Visibility**: Creator Studio marks stay strictly inside Creator Studio while you design. They never clutter normal everyday Base Nav driving.
- **Push to an Event**: Publish your finished layout directly to a MyBase Meet or Crew Event.
- **Automatic Event Reveal**: When any driver opens that event or sets Base Nav directions to the event's location, MyBase automatically detects the event and overlays your Creator Studio zones, parking layout, and checkpoints on their map.
