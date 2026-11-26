# Juan Latino: exclusive custom skin for Marta (Hellish Quart)

A fan-made skin that works only for Marta. It runs on Marta's native 68-joint skeleton (Mafra5/Marfa), with her original moves and rapier. Juan Latino (c. 1518-1596), the Granada humanist and the first Black African to teach at a European university, appears here as a scholar: a long open black gown with a wide yoke, a red tunic with a leather belt and a corded pendant, red sleeves with linen cuffs, full breeches, dark stockings, a red cap with a gold badge and a full beard.

- **A gown that hangs like cloth.** The gown is part of the same fused mesh as the body, so it is found by its colour (near-black, unsaturated wool). It never follows the arms the way the source rig made it: the yoke and the sides hang from the shoulders and chest, so a moving arm no longer drags or tears them. Under the armholes the side panels tuck in between arm and body as the arm drops, so the puffed sleeves never cut through the gown. Below the hips the open front panels follow the thighs (up to 60%), the back panel only gently (30%) with a wide left/right blend, so it never splits between the legs.
- **Elbow where it belongs.** The source rig placed the elbow far too close to the shoulder (upper arm 13 cm, forearm 19 cm); it is moved to Marta's own upper-arm/forearm split, so both segments stretch evenly instead of the upper sleeve alone.
- **Breeches that follow the legs.** Below the hip joint the full breeches follow their own thigh (as on the Catalina de Erauso skin), blending back to the source weights above the knee.
- **Soft waist, stiff chest.** The chest above the belt moves as one piece (Spine1); the waist blends Hips → Spine → Spine1 as on the Felipe II skin.
- **Shoulders without gaps.** Everything past the shoulder joint belongs to the arm; the tunic sides under the armpits belong to the torso (as on the Ana María de Soto skin).
- **Natural neck.** The upper body is aligned at the collarbone roots, so neck, head and collar keep the source proportions. The model is scaled to Marta's shoulder height (x0.963).
- **Limbs and hips fitted to Marta's skeleton.** The game snaps every skin bone onto Marta's bone, so her joint positions rule. Each collarbone, upper arm and forearm (x1.8), thigh and shin (x1.17) is stretched evenly along its own bone while binding, and the lower trunk is fitted so the hip joint lands on Marta's.
- **Rigid head and cap.** Face, beard, hair and cap form one rigid part on the head bone.
- **No ghost body when hit.** Marta's 17 wound overlay meshes (`DecalBloody`, `DecalSpine1`, ...) are shaped like her own body. The visibility controller keeps them hidden under the skin, together with her stock face.
- **Sharp textures within the game budget.** The 1M-triangle source is reduced to 80k triangles after welding its UV seams; each part stays under the 65k vertices the game's wound decal builder supports.
- **Fingers weighted from the geometry.** Every finger vertex follows its two nearest finger chains, blended by distance, so the hand closes cleanly on the grip.

## Release

The zip contains only the four bundles (`skin_marta_juanlatino`, `pic_marta_juanlatino` and their `.manifest` files) and `README.txt`. There are no scripts. Install by copying the four files into `Hellish Quart_Data/StreamingAssets/`. `README.txt` also documents the optional manual first-person (FPP) adjustment for Marta's skin loader (4 bytes of `resources.assets`, game version of November 2026).

## Layout

- `model/JuanLatino_Marta.blend`: the fitted result on Marta's skeleton, editable in Blender 5.3.
- `model/references/`: the four reference views.
- `model/selector_portrait.png`: the selector picture (the supplied period portrait, cropped to portrait format and upscaled 2x).
- `model/JuanLatino_source.glb` is not in the repository because of its size (80 MB). Place it there to rebuild from scratch.
- `blender_work/`:
  - `step1_prepare.py` welds, decimates and cleans the source, transfers its rig weights and exports the textures;
  - `step3_rig_marta.py` moves the elbow, fits Marta's limbs and hands, finds the gown by colour, rebuilds the waist, breeches, arm, shoulder, armpit and gown weights, stretches the limb segments and fits the hips while carrying the mesh into Marta's bind pose, and splits off the rigid head, with QA renders;
  - `verify_skeleton.py` checks the 68 bones and the weights.
- `unity_project/`: Unity 2019.4.0f1 project (menu **JuanLatino → Construir mod**).
- `release/README.txt`: the English text shipped in the zip.

## Rebuild

Copy `Hellish Quart_Data/Managed/PlayMaker.dll` from your own installation to `unity_project/Assets/Plugins/`, then run from the repository folder (absolute paths, so Blender writes into this folder):

```powershell
$blender="C:\Program Files\Blender Foundation\Blender 5.3\blender.exe"
$root=(Get-Location).Path
$skel="$root\unity_project\Assets\JuanLatinoMod\Editor\MartaSkeleton.json"
& $blender -b --factory-startup -P blender_work\step1_prepare.py -- "$root\model\JuanLatino_source.glb" "$root\model\JuanLatino_source.glb" "$root\build"
& $blender -b --factory-startup -P blender_work\step3_rig_marta.py -- "$root\build" $skel
& $blender -b --factory-startup -P blender_work\verify_skeleton.py -- "$root\build\marta\Skin.fbx" $skel
.\build.ps1
```

`build.ps1` is a developer build script and is never part of the release. It runs the Unity batch build, copies the four bundles into `release/` and creates `JuanLatino_Marta.zip`.
