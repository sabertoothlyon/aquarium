# Paleo Seas

![Paleo Seas](https://raw.githubusercontent.com/sabertoothlyon/portfolio/master/images/aquarium.jpg)

A procedural prehistoric sea where Paleozoic, Triassic, Jurassic, and Cretaceous animals share one reef. Everything is generated from code — zero assets.

- Drag to orbit, scroll to zoom
- Cinema Mode, quality settings, and a field guide
- Drop a carcass and see who shows up

Live: https://sabertoothlyon.github.io/aquarium/

## Submarine mode

Tap **Submarine** to drive a yellow research sub through the reef: touch joystick or WASD/arrows, ▲▼ or R/F for depth,
Shift for boost, V switches cockpit/chase view, drag to look around. The
**Wildlife** control sets creature density (Sparse / Normal / Teeming).

The clamped drag look-around camera is adapted from Andy's fork of
[junho3713/aquarium-3d](https://github.com/junho3713/aquarium-3d)
(github.com/sabertoothlyon/aquarium-3d). Animals are fully procedural:
lofted muscle masses with silhouette breakup and asymmetry, Voronoi scale
colour/bump/roughness, SSS-approx fresnel, layered eyes, embedded teeth,
and secondary motion on fins, flukes, heads and jaws. Animation pass: heads counter-rotate
against the body wave so the gaze stays level, jaw/fluke/fin/limb motion runs on overlapping
springs (lag + settle instead of pure sines), swimmers and schools bank into turns, and the
carcass feed blends in with an anticipation coil before the surge (inertialized state change).
