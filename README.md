# FL450 flight simulator — desktop downloads

FL450 is a free flight simulator for Windows, macOS, Linux and the browser. Fly 35 business jets and airliners
from any of **5,600+ real airports on every continent**: runways from published data, real taxiways, gates and
terminals from OpenStreetMap, satellite scenery and 3D buildings everywhere, live weather, air traffic control
and AI airline traffic.

**[Download the latest version](https://github.com/junaidekram/fl450-releases/releases/latest)** ·
**[Website](https://fl450.shamsai.app)** · **[Fly in the browser](https://fl450.shamsai.app/sim/)**

## Fly anywhere
- Search any airport by ICAO / IATA code, name or city. The simulator builds the region around it: nearby
  airports, real VORs and NDBs with airways, published radio frequencies, the local time zone and live METARs.
- 240+ of the world's busiest airports ship with their real layout: every taxiway and taxilane, high-speed exit,
  hold-short point, apron, numbered stand with jet bridges, terminal and tower. Other airports are surveyed live
  from OpenStreetMap the first time you start there.
- Satellite imagery down to 0.25 m per pixel and OpenStreetMap buildings in 3D, with real heights and roofs.
- AI traffic from the airlines that really fly there, in 85 real liveries.

## The aircraft
- **Business jets:** CJ4, HondaJet, Phenom 300, Learjet 75, Challenger 350, G650ER, Global 7500
- **Airbus:** A319 / A320 / A321 (ceo and neo), A350-900, -900ULR, -1000, -1000ULR, ACJ350, A350F
- **Boeing:** 737-700 / -800 / -900ER, 737 MAX 7 / 8 / 9 / 10, 787-8 / -9 / -10, 777-200ER / -200LR / -300ER,
  777F, 777-8 and 777-9

Each type has its own 6-DOF flight model, glass cockpit, autopilot (Airbus FMGC, Boeing AFDS, Garmin-style
bizjet) with VNAV and CAT III autoland, and systems: at the Study level electrics, hydraulics, fuel, bleed air,
pressurisation and fire protection run at component level, with EICAS / ECAM messages and failures.

## Also inside
- ATC you talk to by typing or by voice, from clearance delivery to approach, with SIDs, STARs and readbacks
- Real gates by airline, jet bridges, ground services that drive the airside roads, pushback on the interphone
- Live or historic weather, clouds, turbulence and icing
- Simulated crashes and emergency services

## Installing
| System | Files |
| --- | --- |
| Windows 10 / 11 (x64, ARM64) | `FL450-Setup-<version>-<arch>.exe` installer, or the portable `.zip` |
| macOS 11+ (Apple silicon, Intel) | `.dmg` (or `.zip`) |
| Linux (x64, ARM64) | `.AppImage`, `.deb`, `.tar.gz` |

The builds aren't code-signed yet. On Windows, choose **More info → Run anyway** the first time. On macOS,
right-click the app and choose **Open** (or run `xattr -cr /Applications/FL450.app`).

FL450 is for entertainment and procedure familiarisation only, not for real-world navigation or flight training.
Airport data: OurAirports and OpenStreetMap contributors (ODbL). Imagery © Esri, Maxar, Earthstar Geographics.

This repository holds the release builds only.
