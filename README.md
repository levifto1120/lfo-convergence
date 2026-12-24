# lfo-convergence

Convergence utility - ESP, radar, aimbot, triggerbot, and visuals.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-convergence/main/convergence.lua"))()
```

## Features

- ESP tab: ESP Master with Boxes, Names, Health Bars, Distance, Weapon Tag (equipped tool and magazine), Tracers, Visibility Check, Max Distance, Box / Tracer Thickness, Enemy / Visible Color, Radar + Radar Range, FOV Circle + FOV Opacity
- Aim tab: Aimbot with Aim Key (click the row, then press any key or mouse button), Aim Mode (Hold / Toggle / Always), Target Bone (Head / Torso / Nearest), Aim FOV, Smoothing, Prediction, Max Distance, Visibility Check, Auto Shoot + Auto Shoot Angle; Triggerbot with Trigger Key, Trigger Radius, Fire Interval, Max Distance, Visibility Check; Warning: shooting through walls gets you kicked
- No Spread toggle: patches gun module configs to zero weapon spread (no hooks), restores originals on disable / cleanup
- Visuals tab: Fullbright, FOV Changer + Camera FOV slider, Freecam + Freecam Speed slider, No Viewmodel
- Config tab: Config Name, Auto Load Config, Saved Configs dropdown, Save / Load / Delete / Refresh List, Unload Script
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Config -> Unload Script - unloads from the menu
