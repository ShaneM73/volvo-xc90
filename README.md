# Volvo XC90 3D Cutaway

A see-through, take-apart 3D model of the Volvo XC90 that runs in the browser.

**[Launch the model](https://shanem73.github.io/volvo-xc90/)**

## What it shows

Two model years, switched from the top-left of the page:

- **2016 Inscription, T6 AWD** (default). A 2.0 L supercharged and turbocharged four-cylinder, 8-speed automatic, angle gear, propeller shaft, rear coupling and differential.
- **2026 T8 plug-in hybrid.** A turbo petrol engine on the front axle, an electric motor on the rear axle, and the battery in the centre tunnel where the 2016 car has its propeller shaft.

For either year you can:

- switch the body between **solid, X-ray and hidden**
- drag the **explode** slider to pull the panels, drivetrain, suspension and cabin apart
- click any of the 50-plus parts for a plain-language note on what it does
- turn whole systems on and off (body, engine, driveline, high voltage, 12 V electrics, cooling, chassis, cabin)
- play **power-flow** animations of fuel, torque and electricity
- repaint the car in that year's **factory colours** (Luminous Sand Metallic is the 2016 default, Bright Dusk the 2026 default)
- **load your own body model** (`.glb`, `.gltf`, `.fbx` or `.obj`) with the Body model button, or by dropping the file on the view

## Accuracy

The body is sized to published figures for the 2016 car: 4,950 mm long, 2,984 mm wheelbase, 1,776 mm tall, 238 mm ground clearance, 275/45 R20 tyres. Outputs, capacities and colour names come from Volvo press material, owner's-manual dimension tables and published spec sheets.

Both years use the same optimized 2016 FBX-derived exterior (the 2026 exterior is a proxy, not the facelift). Internal mechanical parts remain procedural teaching schematics, not manufacturer CAD. Imported wheels spin about individually measured lateral axle centers. Paint swatches are on-screen approximations of the factory colours. The model carries no badges.

## Using your own body model

The Body model button swaps the generated body for a model file from your own computer. The page scales it to the 4,950 mm body length, sets it on the ground over the generated mechanicals, and gives you Turn and Tip buttons in case it faces the wrong way or lies on its side. Solid, X-ray, the explode slider and the paint swatches all work on it.

The file is read in your browser only. It is not uploaded, not saved, and not part of this repository, so use any model you have the right to use. A single uncompressed `.glb` works best; textures stored in separate files will not load.

## How it is built

Static `index.html` plus 9 ordered geometry scripts in `assets/`, with no build step. It loads [three.js](https://threejs.org/) r128 and OrbitControls from a CDN, decodes the quantized detailed geometry and generates the remaining mechanical components at load time.

To run it locally, serve the folder and open it in a browser:

```
python3 -m http.server
```

## Notes

This is an independent educational project. It is not affiliated with or endorsed by Volvo Cars.

Code is released under the [MIT License](LICENSE).
