# Atomic Particles

An orbital particle system wallpaper with audio reactivity and mouse interaction, designed for [Lively Wallpaper](https://www.rocksdanister.com/lively/).

## Installation

1. Open **Lively Wallpaper**
2. Drag `atomic-wallpaper.zip` directly into the Lively window, or click **Add Wallpaper** and select the zip file
3. The wallpaper appears in your library — double-click to apply

## Controls

| Action | Effect |
|--------|--------|
| Move mouse | Attracts particle cloud to cursor |
| Left click | Radial repulsion burst |
| Right click | Radial attraction burst |

## Customization

Open the wallpaper's **Customize** panel in Lively to adjust:

| Property | Description | Default |
|----------|-------------|---------|
| Audio Sensitivity | How strongly bass energy affects particle noise and radial impulses | 50 |
| Background Color | Canvas and body background color | #ffffff |

> **Note:** `particleCount` is baked in at load time. To change the number of particles, edit `N` in `index.html` and reload the wallpaper.

## Audio Reactivity

Lively passes real-time audio frequency data to the wallpaper via `livelyAudioListener`. Bass frequencies (bands 0–5) drive two effects:

- **Noise scaling** — increases particle jitter proportional to bass energy × sensitivity
- **Radial impulse** — when bass energy exceeds 0.15, all particles receive an outward push from the cursor anchor

## Requirements

- Lively Wallpaper 2.x or later
- Audio permissions enabled in Lively settings for audio reactivity
