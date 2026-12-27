# Noël · Santa costume for humanoid robots

A rigged Santa outfit with a red coat, gold trim, a curled wool pom-pom, a full beard, spectacles, trousers and boots. Bring your own robot.

**[Download the complete outfit · ZIP, 304 MB](https://github.com/robotsimguy/santa_costume/releases/download/v1.0.0/Noel-1.0-CC0.zip)**

[OpenUSD](https://github.com/robotsimguy/santa_costume/releases/download/v1.0.0/Noel.usd) · [Blender source](https://github.com/robotsimguy/santa_costume/releases/download/v1.0.0/Noel.blend) · [Simulation data](https://github.com/robotsimguy/santa_costume/releases/download/v1.0.0/simulation.npz) · [Checksums](SHA256SUMS.txt)

[CC0 1.0 Universal](LICENSE.txt) · Use, modify, share or sell the outfit. No attribution required.

<p align="center">
  <img src="Preview.jpg" width="440" alt="Noël outfit shown without a robot, with curled white wool, a red coat, gold spectacles and boots">
</p>

## Quick start

1. **[Download the outfit ZIP](https://github.com/robotsimguy/santa_costume/releases/download/v1.0.0/Noel-1.0-CC0.zip)** and unzip it.
2. Open **Noel/Noel.blend** in Blender 5.3, or **Noel/Noel.usd** in an OpenUSD viewer.
3. In Blender, select the **Noel** armature, switch to **Pose Mode** and rotate the head bone. The glasses, beard and hat follow it.

No Python package, Git or GPU solver is needed to open the outfit. For live cloth and hair, see [Optional simulation](#optional-simulation).

Choose the named ZIP in [Releases](https://github.com/robotsimguy/santa_costume/releases/tag/v1.0.0). GitHub’s automatic source archives can omit the model files.

### Optional Git checkout

To work from a clone, [install Git LFS](https://git-lfs.com/) and run

```sh
git lfs install
git clone https://github.com/robotsimguy/santa_costume.git
cd santa_costume
git lfs pull
```

If you already cloned this repository and the models look like small text files, run `git lfs install` and `git lfs pull` inside the clone.

## Choose a starting point

| File | Use |
| --- | --- |
| **Noel.usd** | Open directly or reference the default prim `/Noel`. The single binary OpenUSD file contains meshes, hair curves, materials, a 13-joint skeleton and particle bindings. It has no external file references. |
| **Noel.blend** | Open in Blender 5.3 for the detailed materials, editable hair, Geometry Nodes and native rig. Select the armature named `Noel` and enter Pose Mode. Add your own lights and camera for rendering. |
| **simulation.npz** | Optional data for building a solver integration. Read with NumPy using `allow_pickle=False`. |
| **Preview.jpg** | A Cycles render of the outfit alone. |

The suit leaves openings for the hands and knees. Supply your own robot and controller. The package contains no robot mesh, locomotion, motion clips, solver software, neural network weights, studio scene or gifts.

## Fit and pose

The reference humanoid is **1.323 m** tall. The hat extends above that height. Coordinates are in metres, with +Z up, +X forward and +Y to the wearer's left. The floor is at Z = 0.

1. Align the outfit with a standing robot. Start with a uniform scale equal to the robot's standing height in metres divided by 1.323.
2. Check the head, shoulder width, elbows, cuffs, hip and knee spacing, and boots. Scaling alone cannot compensate for different proportions.
3. Retarget or constrain the joints to your robot's links. Use each file's own bind transforms. The head can turn independently of the chest.
4. Test an arm lift, an elbow bend, a crouch and a step. Adjust the skin weights, pins and collisions as needed. Recompute physical dimensions, mass and rest lengths after resizing.

The 13 joint names are `pelvis`, `chest`, `head` and five pairs with `left_` or `right_` prefixes on `upper_arm`, `forearm`, `thigh`, `shin` and `foot`.

## OpenUSD

The default prim is a SkelRoot with `Rig`, `Render`, `Looks` and a hidden `Simulation` group. A USD reader displays a settled static pose. It needs BasisCurves support for hair and UsdSkel support for posing. The asset has 37 render meshes and seven groups with 396,270 curves, including 48,310 in the pom-pom. USD Preview Surface approximates the Cycles materials. Two transparent optical covers are exclusive to Blender.

To reference the outfit, save this as a .usda file beside Noel.usd.

```usda
#usda 1.0
(
    defaultPrim = "World"
    metersPerUnit = 1
    upAxis = "Z"
)
def Xform "World" {
    def "Outfit" (
        prepend references = @./Noel.usd@
    ) {}
}
```

**In Blender, open Noel.blend directly.** The Blender 5.3 USD importer loaded all meshes, strands and joints in our test, but skipped the four-component particle attributes and left the hair curves unbound. The native Blender file includes those bindings. Choose one file per scene.

## Optional simulation

The outfit opens without Newton, NeDO, an RTX card or a running physics engine. Live simulation requires an external solver, moving attachments and collision setup. The original setup used Newton with SolverNeDO from [newton-neural](https://github.com/AnkaChan/newton-neural/tree/c810b382e1151e0834ed2abfe5d3de81e566df05), NVIDIA Warp and CUDA. The reference solve used a 1/300 s timestep, seven iterations and FP32. Physical parameters are estimates without fabric swatch calibration.

- `rest`, `settled`, `pins`, `particle_mass` and `particle_radius` share a 2,732-particle order with 440 fixed points. `regions` gives half-open intervals for the eight `region_names`.
- The data contains 4,012 cloth triangles and 1,188 spring links. Boundary edges can have a negative opposite-vertex index. The `body_spheres` array holds reference proxies in XYZ-radius order.
- `settings` columns specify shape support, velocity damping, drag and a reserved value. Facial-hair damping uses the refined settings. Re-settle the garment after changing attachments or contacts.
- The beard, sideburns and moustache follow 32 guide bundles. The hat uses a deformable panel. The pom-pom follows particles 2716, 2720, 2724 and 2728 with equal weights. Individual fibres do not collide independently.

For each bound USD point, start with `primvars:noel:rest`. Use the four `primvars:noel:particleIds` and `primvars:noel:weights` to add the weighted sum of current particle positions minus particle rest positions in local metres. Apply skinning after the local displacement. Adding offsets to the already settled display points will double the deformation.

In Blender, write the 2,732 local particle offsets into the hidden `NeDO offsets` mesh in the same order. Keep the attachment helpers and modifiers intact.

## Provenance

Procedural Python, NumPy, SciPy and Blender Geometry Nodes were used to make the outfit. Reference sizing used the Unitree G1 from MuJoCo Menagerie. Blender Cycles with NVIDIA OptiX produced the preview. CC0 applies to the original asset files here. External software, robot models, trademarks and policies retain their own terms.
