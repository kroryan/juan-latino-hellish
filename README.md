# Juan Latino: exclusive custom skin for Marta (Hellish Quart)

A fan-made skin that works only for Marta. It runs on Marta's native 68-joint skeleton (Mafra5/Marfa), with her original moves and rapier. Juan Latino (c. 1518-1596), the Granada humanist and the first Black African to teach at a European university, appears here as a scholar: a red tunic with a leather belt and a corded pendant, slit at the back and reaching mid-thigh, red sleeves with linen cuffs, full breeches, dark stockings, a red cap with a gold badge and a full beard.

- **Elbow at Marta's proportions.** The elbow is placed at Marta's own upper-arm/forearm split, so both segments stretch evenly.
- **Breeches and tunic skirt that follow the legs.** As on the Juan de Pareja skin, below the hip joint each side follows its own thigh, blending back to the source weights above the knee; the tunic is slit at the back, so each half moves with its leg without tearing.
- **Soft waist, stiff chest.** The chest above the belt moves as one piece (Spine1); the waist blends Hips → Spine → Spine1 as on the Felipe II skin.
- **Shoulders without gaps or folds.** Everything past the shoulder joint belongs to the arm. Under the armpit the cloth is shared half and half between arm and torso: enough to keep the arms close to the body (as on the Ana María de Soto skin) without the sleeve folding over the armpit when the sword arm goes forward.
- **Relaxed shoulders.** His shoulders slope 5 cm from collar to shoulder joint, Marta's are almost flat. The upper body is aligned at the arm joints, so the shoulders stay low and the neck and collar show, instead of the shoulders riding up to his chin. The model is scaled to Marta's shoulder height (x0.972).
- **Limbs and hips fitted to Marta's skeleton.** The game snaps every skin bone onto Marta's bone, so her joint positions rule. Each collarbone, upper arm and forearm (x1.45), thigh (x0.97) and shin (x1.14) is stretched evenly along its own bone while binding, and the lower trunk is fitted so the hip joint lands on Marta's.
- **Rigid head and cap.** Face, beard, hair and cap form one rigid part on the head bone.
- **No ghost body when hit.** Marta's 17 wound overlay meshes (`DecalBloody`, `DecalSpine1`, ...) are shaped like her own body. The visibility controller keeps them hidden under the skin, together with her stock face.
- **Sharp textures within the game budget.** The 1M-triangle source is reduced to 80k triangles after welding its UV seams; each part stays under the 65k vertices the game's wound decal builder supports.
- **Fingers weighted from the geometry.** Every finger vertex follows its two nearest finger chains, blended by distance, so the hand closes cleanly on the grip.

## Release

The zip contains only the four bundles (`skin_marta_juanlatino`, `pic_marta_juanlatino` and their `.manifest` files) and `README.txt`. There are no scripts. Install by copying the four files into `Hellish Quart_Data/StreamingAssets/`. `README.txt` also documents the optional manual first-person (FPP) adjustment for Marta's skin loader (4 bytes of `resources.assets`, game version of November 2026).

## Layout

- `model/JuanLatino_Marta.blend`: the fitted result on Marta's skeleton, editable in Blender 5.3.
- `model/references/`: the four reference views.
- `model/selector_portrait.png`: the selector picture (the supplied period portrait).
- `model/JuanLatino_source.glb` is not in the repository because of its size (91 MB). Place it there to rebuild from scratch.
- `blender_work/`:
  - `step1_prepare.py` welds, decimates and cleans the source, transfers its rig weights and exports the textures;
  - `step3_rig_marta.py` places the elbow, fits Marta's limbs and hands, rebuilds the waist, breeches, arm, shoulder and armpit weights, stretches the limb segments and fits the hips while carrying the mesh into Marta's bind pose, and splits off the rigid head, with QA renders;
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
