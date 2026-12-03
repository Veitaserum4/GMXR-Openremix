# GMXR for OpenRemix (Garry's Mod RTX in VR)

This fork of [Welp111's GMXR](https://github.com/Welp111/GMXR) adds an **OpenRemix mode**.
In it, Garry's Mod RTX renders to an OpenXR headset through
[OpenRemix](https://github.com/OpenRenderCollective/OpenRemix)'s own XR session instead of
GMXR's D3D11 path. That path can't work under RTX, because the RTX renderer never draws the
game's render targets.

OpenRemix path-traces one view that covers both eyes, then builds each eye from it. For the
strips one eye sees around nearby objects, it traces each eye's own visibility rays. So VR
costs much less than tracing two views. Everything else is GMXR: hands, weapons, input,
menus and networking.

## Download

Get `GMXR-OpenRemix-win64.zip` from [Releases](../../releases), or the latest build from
[Actions](../../actions). It is laid out like the game folder:

| Path in the zip | What |
|---|---|
| `garrysmod/addons/gmxr-openremix/` | GMXR's Lua with the OpenRemix mode (a folder addon over the Workshop addon) |
| `garrysmod/lua/bin/gmcl_vrmod_win64.dll` | The binary module, x64 |
| `bin/win64/openxr_loader.dll` | The OpenXR loader (Khronos 1.1.65) |

## Setup (Garry's Mod RTX, x64)

1. **Subscribe to [GMXR on the Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3846308416).**
   It has files this repo doesn't: the ARC9, TacRP and TFA weapon-base support, fonts, a
   model and sounds. The folder addon from the zip overrides the Lua files they share.
2. **Back up first:** keep a copy of `garrysmod/lua/bin/gmcl_vrmod_win64.dll` if you have one.
   Then extract the zip over the `GarrysModRTX` folder.
3. **OpenRemix with OpenXR support:** you need a build with OpenXR stereo
   ([docs/features/openxr.md](https://github.com/OpenRenderCollective/OpenRemix/blob/main/docs/features/openxr.md)).
   In `GarrysModRTX/openremix/profiles/Default.conf`, add:
   ```
   rtx.native.xr.enable = 1
   ```
4. **Headset:** start your OpenXR runtime (SteamVR, Meta Quest Link, ...) before the game.
   OpenRemix creates the XR session at startup and logs why if it can't.
5. **Start VR:** run `vrmod_start` in the console, or use the VRMod menu, as with GMXR.

**Spawn-menu and mirror panels:** the menus GMXR draws into render targets need a SourcePT
build that reads 2D render targets before anything requests them
([sambow23/SourcePT#151](https://github.com/sambow23/SourcePT/pull/151)). Without it, those panels
show as plain white.

**Check the stereo:** `rtx.native.xr.mirror = 1` shows both eyes side by side on the
desktop. `rtx.native.xr.mirror = 2` also tints the pixels each eye fills in (magenta) or
marches (cyan).

## What OpenRemix mode changes

- **Module (`gmcl_vrmod`):** when `remix.dll` exports the XR extension, the module:
  - borrows OpenRemix's instance and session instead of creating its own;
  - claims a fresh session each time VR starts, because OpenXR action sets attach only once
    per session;
  - begins each frame through OpenRemix;
  - creates no D3D11 device, render-target hooks or swapchains.
- **Lua:**
  - Renders one view at the head into the back buffer, and passes the world scale to
    OpenRemix.
  - In OpenRemix mode, each step of a frame's update runs protected. A Lua error shows in
    the Problems menu instead of leaving a sky-only view.
  - Also fixes some upstream Lua bugs: the pose net message, the weapon menu's style and
    hand settings, and the muzzle refresh.

## Building

[.github/workflows/build.yml](.github/workflows/build.yml) builds the module with MSVC against
the Khronos OpenXR SDK 1.1.65 release, and packages it with the addon. A pushed `v*` tag
publishes a release. To build locally, see
[Module and all the stuff to compile yourself](Module%20and%20all%20the%20stuff%20to%20compile%20yourself).

---

# GMXR Git Repo

First time writing one of these, bear with me.

This repo is a overhauled ver of (g)VRmod *before April 4*. (aka, the license doesn't apply, it also doesn't apply as you ***can't license code published to the workshop***, which in itself is a fork of VRmod by Catse, taking code from VRmod Semi-Unofficial by Prescorr and XRmod by Wheatly126. 

To Install, download the workshop addon, and run the .bat (if windows) or the .sh (if Linux)

* ### The main benefits of this over other VRmod Branches are:

* OpenXR Rendering (Done on gVRmod for Linux only, XRmod aswell)
* Multicore rendering (XRmod aswell)|
* Linux and Windows Support
* Dual Weilding
* Left Handed Support (Kind of in Semi-Unofficial, but broken)
* HAI-IK Implementation
* Physical Melee System
* Better Networking
* Better Prop Grabbing
* Better Ragdoll Grabbing
* Universal Manual Reload System
* OSC Support for FBT and Face Tracking
* Hull Adjuster
* Climbing 
* Stable Holster System
* Better Weapon Compadiblity
* Spectator Camera Built in
* C_Hand Support for Hands Only
* Forearms for Hands Only
* and a more detailed API.

The license here is do whatever you want. just lend credit to my name, and don't just copy and paste the code in your favorite slop bot.
Actually, I can't even control that!
I do ask for credit atleast, das it.
