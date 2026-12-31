# Radar Alert Mapper

**A camera-based road-safety research project** by Benjamin Kaminski, mechanical engineering student at the University of Detroit Mercy.

[**Live interactive map**](https://benjaminkaminski.github.io/radar-map/) · [LinkedIn research post](https://www.linkedin.com/feed/update/urn:li:activity:7544275543853293569/)

![Radar Alert Mapper dashboard showing the map and alert statistics](preview.png)

## Overview

Conventional radar alerts disappear when they end. This project explores whether a camera can reliably read the display of a radar detector, record its alerts with GPS data, and visualize those observations alongside historical crash records. The objective is to study road-safety patterns and encourage compliance with posted speed limits everywhere, not to evade enforcement.

## How it works

1. A Raspberry Pi High Quality Camera observes the display of a Uniden R7 radar detector.
2. Python computer-vision processing extracts the radar band, frequency and signal strength.
3. A USB GPS receiver supplies the vehicle location and timestamp; the system also records a photo of the alert display.
4. Filtering removes false alerts before the remaining observations are mapped.
5. Records are exported to a spreadsheet and a web dashboard that updates when the Raspberry Pi is online. A separate layer overlays approximately 45,000 Detroit crash reports for comparison.

**Mechanical design:** An adjustable three-part camera mount (detector cradle, link and camera plate) was modeled in SolidWorks, 3D-printed and calibrated in the vehicle.

## Hardware and software

| Component | Specification |
| --- | --- |
| Computer | Raspberry Pi 5, Active Cooler and case |
| Radar detector | Uniden R7 |
| Camera | Raspberry Pi HQ Camera, 6 mm CS-mount lens |
| Camera connection | 500 mm, 22-pin to 15-pin cable |
| GPS | VK-162 G-Mouse USB receiver (u-blox) |
| Storage | SanDisk High Endurance 64 GB microSD |
| Power | SUPERONE car adapter, USB-C PD |
| Mount | Custom 3D-printed assembly, M2.5/M3 screws and M3 wing nuts |
| Software | Python, computer vision, GPS data processing, HTML, JavaScript, GitHub Pages |

The physical build uses plug-in connections; no soldering was required.

## Research results

Snapshot as of **November 19, 2026**:

| Metric | Value |
| --- | ---: |
| Logged alerts | 82 |
| Classified as real after filtering | 22 |
| K-band among real alerts | 12 |
| Ka-band among real alerts | 10 |
| Detroit crash records in comparison layer | ~45,000 |

The earlier October poster reported a different testing snapshot (77 logged alerts; 52 filtered as false). These counts are time-specific rather than interchangeable.

## Demo and setup

Open the [live map](https://benjaminkaminski.github.io/radar-map/) to explore the dashboard and recorded observations. To run the public web portion locally, clone the repository and serve the static files using Python 3:

```bash
git clone https://github.com/benjaminkaminski/radar-map.git
cd radar-map
python -m http.server 8000
```

Then visit http://localhost:8000 in a browser. Map tiles or other external resources may require an internet connection.

This repository contains the public web dashboard and its published data, not the Raspberry Pi capture and filtering source code. The local setup above does not start the in-car logger.

## Repository structure

| Path | Purpose |
| --- | --- |
| `index.html` | Interactive map and dashboard |
| `data.js` | Published alert data |
| `crashes.js` | Crash comparison layer |
| `health.js` | System status data |
| `photos/` | Associated alert photographs |
| `vendor/` | Front-end dependencies |
| `preview.png` | Dashboard preview |
| `manifest.webmanifest`, `sw.js` | Web app support files |

## Limitations

- GPS records the vehicle's location at the time an alert is observed, not the exact radar source location.
- The initial dataset is limited; filtering can make errors.
- Spatial proximity between alerts and crash records does not establish causation.
- The map is an experimental visualization, not guidance about where it is permissible to exceed speed limits.

## Research context

Abstract accepted and poster submitted for the University of Detroit Mercy College of Engineering & Science Research Symposium, November 20, 2026. Research mentor: Dr. Mohammad Alsmadi.

**Contact:** [Benjamin Kaminski on LinkedIn](https://www.linkedin.com/in/kaminskib/) · [GitHub profile](https://github.com/benjaminkaminski)
