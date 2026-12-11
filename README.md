# Sky Courier

![Sky Courier](cover.png)

A playable 3D browser platformer. Guide a little robot courier across 14 floating islands above the clouds, collect all 12 parcels and deliver them to the mailbox on the last island.

All three 3D models (the robot, the floating island and the clouds) were generated with [Meshy](https://www.meshy.ai). Built with Three.js. Entry for the Meshy Z-Axis Awards, Gaming track. #ZAxisAwards

## Play

**▶ Play in your browser:** enable GitHub Pages for this repository (Settings → Pages → Branch: `main`, folder `/root`) and open `https://<your-username>.github.io/<repo-name>/`.

## Controls

| Action | Keyboard | Phone |
|---|---|---|
| Move | WASD / arrow keys | On-screen arrows |
| Jump | Space | JUMP |
| Run | Shift | RUN |

English and Indonesian interface (ID | EN switch on the start screen).

## Run locally

Browsers block loading the models from `file://`, so serve the folder:

```
python -m http.server 8765
```

Then open http://localhost:8765/

## Files

- `index.html`: the whole game (HTML, CSS, JavaScript)
- `three-bundle.js`: Three.js with GLTFLoader
- `Sky_Courier_Character.glb`, `Sky_Courier_Island.glb`, `Sky_Courier_Clouds.glb`: Meshy models, optimised in Blender (47 MB → 4.7 MB)
