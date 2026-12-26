# MZANSI LIFE — Open World

A mobile-friendly, browser-playable **3D third-person prototype** set in a fictional South African city inspired by Johannesburg.

## Play
Open the GitHub Pages site after deployment.

### Controls
- **WASD / Arrow keys** — move
- **Shift** — run
- **E** — enter or exit the red car (stand close to it)
- **Space** — interact with the taxi-rank mission / nearby shop
- **Touchscreen** — use the on-screen joystick and ACTION / CAR buttons

## Build 0.2 features
- Third-person 3D city scene with roads, low-rise buildings and a Johannesburg-inspired taxi rank
- Player character and drivable red car
- Yellow minibus taxi landmark and moving street traffic
- Pedestrians wandering around the city
- Taxi-rank parcel pickup and delivery mission
- Spaza-shop interaction
- Starting balance of R1,250 and R750 delivery reward
- Mobile touch controls and responsive camera

## Technology
- HTML, CSS, JavaScript and Three.js loaded from jsDelivr CDN
- No build step required; GitHub Pages serves the root index.html

## Run locally
Open index.html in a modern browser with an internet connection (Three.js is loaded from a CDN).

## GitHub Pages
The workflow in .github/workflows/deploy.yml publishes the root directory to GitHub Pages when changes are pushed to main.

## Roadmap
This is an early 3D prototype, not a finished commercial-scale open-world game. Future work can add vehicle handling and collision, more detailed township and CBD districts, more missions and jobs, interiors, saving, sound, character customisation and performance testing on Android/iPhone. Locations and characters are fictional.
