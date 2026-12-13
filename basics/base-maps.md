# 🗺️ Base Nav & Creator Studio

Base Nav is MyBase's live driving map, community reporting system, and spatial event builder. It combines real-time turn-by-turn navigation, hands-free Buddy voice dictation, live community pins, and Creator Studio in one clean dark interface.

---

## Live Navigation & HUD

When you enter a destination or tap a place on the map, Base Nav switches into active driving mode:

- **Zoomed-Out Preview First**: Searching or dictating a place opens a zoomed-out location card with its real street address, distance, and Street View preview before you start routing.
- **Balanced Driving HUD**: Your live vehicle speed and the posted speed limit sit stacked on the left, aligned at eye level with the Report and Recenter controls on the right.
- **Clean Focus**: The Creator Studio hammer button automatically hides while directions or place cards are active so the map stays uncluttered.
- **Explore & Activity Drawer**: Pull up the bottom drawer anytime to browse nearby meets, events, rides, and saved places.

---

## Community Pins & Reporting

Tap the **Report** button to open the pin tray. Base Nav supports two fast ways to drop a pin:

1. **Tap a category** to open its specific sub-pin options (for Police, Hazard, Traffic, Weather, and Crash) or Roadside Help.
2. **Hold and drag** any primary pin out of the tray onto the exact spot on the map, then release to drop it with a precision drop line.

### Primary Map Pins

| Pin | Name | What It Marks |
| :---: | :--- | :--- |
| <img src="../.gitbook/assets/pins/police.png" width="44" /> | **Police** | Active law enforcement spotted on or near the road. |
| <img src="../.gitbook/assets/pins/hazard.png" width="44" /> | **Hazard** | Road obstacles, debris, or sudden dangers ahead. |
| <img src="../.gitbook/assets/pins/traffic.png" width="44" /> | **Traffic** | Slowdowns, heavy congestion, or gridlock. |
| <img src="../.gitbook/assets/pins/crash.png" width="44" /> | **Crash** | Minor or major collisions affecting traffic flow. |
| <img src="../.gitbook/assets/pins/blocked_lane.png" width="44" /> | **Blocked Lane** | Stalled vehicle, cones, or obstruction blocking a lane. |
| <img src="../.gitbook/assets/pins/closure.png" width="44" /> | **Road Closure** | Closed road, detour, or blocked access point. |
| <img src="../.gitbook/assets/pins/bad_weather.png" width="44" /> | **Bad Weather** | Storms, flooding, fog, or icy road conditions. |
| <img src="../.gitbook/assets/pins/animal.png" width="44" /> | **Animal** | Wildlife or animals spotted on or crossing the road. |
| <img src="../.gitbook/assets/pins/roadside_help.png" width="44" /> | **Roadside Help** | Driver requesting tow help, mechanic info, or nearby community support. |
| <img src="../.gitbook/assets/pins/flock_cams.png" width="44" /> | **Flock / ALPR Camera** | Fixed traffic or license-plate reader camera. |
| <img src="../.gitbook/assets/pins/meet.png" width="44" /> | **Car Meet / Event** | Active community meet, cruise, or crew event. |

---

### Sub-Pin Extensions (Tap to Expand)

Tapping **Police**, **Hazard**, **Traffic**, or **Bad Weather** opens concise sub-pins with their own distinct map artwork:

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
| Equipped MotoPal Buddy | **Cars & Trucks** |
| <img src="../.gitbook/assets/pins/driver_apex.png" width="40" /> | **Motorcycles** |
| <img src="../.gitbook/assets/pins/driver_atv.png" width="40" /> | **ATVs & Off-Road** |
| <img src="../.gitbook/assets/pins/driver_watercraft.png" width="40" /> | **Boats & Jet Skis** (only displayed on verified bodies of water) |

Tap any nearby driver icon to see their anonymous tenure on MyBase and current speed band.

---

## Buddy AI & Voice Dictation in Base Nav

Your equipped MotoPal Buddy is built directly into the Base Nav search bar:

- **Voice Search & Navigation**: Tap Buddy and say a destination, business, or address to preview it on the map.
- **Live Map Pin Awareness**: Ask Buddy *"What pins are around me?"* or *"Any speed traps ahead?"* and Buddy reads every active pin, distance, and user note on the map.
- **Hands-Free Pin Dropping & Notes**: Tell Buddy to drop any pin with a spoken note, including directional keywords:
  - *"Drop a police pin on the other side note hiding behind the overpass"*
  - *"Report a deep pothole in the right lane"*
  - *"Report standstill traffic ahead"*
  - While any pin card is open, say *"Add note..."* to attach a new note directly to that pin.

---

## Creator Studio

Tap the **Hammer** button on Base Nav to open **Creator Studio**, MyBase's spatial map builder for car meets, cruise routes, and venue staging.

### What You Can Build
- **Staging Zones & Polygons**: Mark VIP parking, spectator areas, vendor rows, and show-car zones.
- **Custom Routes & Checkpoints**: Draw cruise paths, arrival lanes, and exit routes.
- **Labels, Entrances & Barriers**: Place clean map markers so attendees know exactly where to pull in.

### Build Slots, Sharing & Event Push
- **Build Slots**: Save multiple layouts across slots. Tap a slot once to preview it, and tap again to enter editing mode.
- **Share Builds**: Share a deep link to any build slot so friends or crew admins can copy it to their own slot or preview it in Base Nav.
- **Push to Event**: Crew founders, admins, and event creators can map out a venue directly from an event page and push the finished layout live to that event.
- **Smart Base Nav Visibility**: Personal Creator Studio marks stay hidden during everyday driving. They only appear when you are inside Creator Studio, previewing a shared build, or viewing/navigating to an in-app event that has a pushed venue layout.
