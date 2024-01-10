This tutorial will guide you through commits of the example under the [`mod-widescreen-support`](https://github.com/DreamyCecil/SE1-Examples/tree/mod-widescreen-support) branch.

This branch is based on [`classics-patch-check`](https://github.com/DreamyCecil/SE1-Examples/tree/classics-patch-check) because it utilizes its features for proper functioning.

# Project types

This example is applicable to the following project types:
- [X] Mod for The First Encounter
- [X] Mod for The Second Encounter
- [ ] Mod for Revolution
- [X] Serious Engine 1.10

# Description

Serious Sam does not provide proper widescreen support out of the box. There is an option that turns 4:3 resolution into a 16:9 one but it's far from perfect. Steam patches for Serious Sam games provide some sort of widescreen support but it has its own downsides due to being poorly implemented.

Another project that provides a better widescreen support is [Classics Patch](https://github.com/SamClassicPatch) but you may want to implement native widescreen support in your mod that runs on a vanilla game with no additional patches.
> The reason why this example is based on the [`classics-patch-check`](https://github.com/DreamyCecil/SE1-Examples/tree/classics-patch-check) branch is so the mod is able to detect Classics Patch and skip its own widescreen adjustments in favor of the patch.

> This isn't the ideal way of implementing widescreen support into Serious Engine 1.10 but if you really intend to implement it this way, you can ignore the code related to Classics Patch detection (by removing `if (!_bClassicsPatch)` checks).

The purpose of this example is to demonstrate a clever implementation of widescreen support into your mod without direct modifications of the engine or the executable code.

# Commits

Description and purpose of each commit in the branch. Click on the title to visit the commit on GitHub and see all of its changes.

## 1. [Dynamically adjust aspect ratio for all drawports](https://github.com/DreamyCecil/SE1-Examples/commit/1a6833014d5814c1524bcbf007c1800907483d8e)

Very simple implementation of widescreen support for proper scaling of the user interface.

### GameMP/Game.cpp

1. Define this new method somewhere in global scope of this source file (preferably at the beginning):
```cpp
// [Cecil] Dynamically adjust aspect ratio for a drawport in vanilla game
static void AdjustAspectRatio(CDrawPort *pdp) {
  if (!_bClassicsPatch) {
    // Get inverse aspect ratio (e.g. 0.5625 for 16:9) and multiply it by 4:3 ratio
    pdp->dp_fWideAdjustment = ((FLOAT)pdp->GetHeight() / (FLOAT)pdp->GetWidth()) * (4.0f / 3.0f);
  }
};
```

This method will dynamically adjust an internal variable of any drawport that is typically used for scaling elements under aspect ratios other than 4:3.

2. Find the following lines under the `CGame::GameRedrawView` method:
```cpp
{for (INDEX i=0; i<ctViewers; i++) {
  CDrawPort *pdp = apdpDrawPorts[i];
  if (pdp!=NULL && pdp->Lock()) {
```

And add a call to the newly added method right after it:
```cpp
// [Cecil] Dynamically adjust aspect ratio
AdjustAspectRatio(pdp);
```

This will dynamically adjust the aspect ratio of a drawport right before drawing any player view on it. It mainly affects the HUD, the elements of which normally start overlapping the wider the aspect ratio becomes.

3. Insert the same call at the very end of `CGame::LCDSetDrawport` method:
```cpp
// [Cecil] Dynamically adjust aspect ratio
AdjustAspectRatio(pdp);
```

This will dynamically adjust the aspect ratio of a drawport right before drawing the in-game menu on it. It mainly affects the scale of text and certain graphical elements, such as logos and Serious Sam in the background (in The Second Encounter).

## 2. [Adjust FOV of player's view & weapons according to aspect ratio](https://github.com/DreamyCecil/SE1-Examples/commit/272786ef2bc43cbbe0b1fe256418bc81686a390b)

Now, for a more tricky task: FOV adjustment.
> Serious Engine perspective projections always rely on horizontal FOV (HFOV) instead of vertical FOV (VFOV), which is typical for modern games. Because of it, when the aspect ratio becomes wider, it gives an illusion of the FOV becoming smaller, which is only partially true.

> If you look at the sides of the screen, you will see the same exact things that you would on a 4:3 resolution, meanwhile vertically you will see less because the screen is now cut off. This becomes worse the wider the aspect ratio is.

> This can be resolved by manually adjusting player view FOV using `plr_fFOV` command, but it doesn't affect weapon viewmodels and it doesn't work in deathmatch modes.

### EntitiesMP/Common/Common.h

Navigate to the very end of the header and add a new method:
```cpp
// [Cecil] Calculate horizontal FOV according to the aspect ratio
inline void AdjustHFOV(FLOAT fScreenW, FLOAT fScreenH, FLOAT &fHFOV) {
  // Get square ratio based off 4:3 resolution (4:3 = 1.0 ratio; 16:9 = 1.333 etc.)
  FLOAT fSquareRatio = (fScreenW / fScreenH) * (3.0f / 4.0f);

  // Take current FOV angle and apply square ratio to it
  FLOAT fVerticalAngle = Tan(fHFOV * 0.5f) * fSquareRatio;

  // 90 FOV on 16:9 resolution will become 106.26...
  fHFOV = 2.0f * ATan(fVerticalAngle);
};
```

This method will be used to calculate a proper HFOV depending on the aspect ratio, while preserving the VFOV.

### EntitiesMP/Player.es

Find the following block under the `SetupView` method:
```cpp
if (iViewState == PVT_SCENECAMERA) {
  CCamera *pcm = (CCamera*)&*m_penCamera;
  prPerspectiveProjection.FOVL() = 
    Lerp(pcm->m_fLastFOV, pcm->m_fFOV, _pTimer->GetLerpFactor());
  if (pcm->m_tmDelta>0.001f) {
    FLOAT fFactor = (_pTimer->GetLerpedCurrentTick()-pcm->m_tmAtMarker)/pcm->m_tmDelta;
    fFactor = Clamp( fFactor, 0.0f, 1.0f);
    colBlend = LerpColor( pcm->m_colFade0, pcm->m_colFade1, fFactor);
  } else {
    colBlend = pcm->m_colFade0;
  }
} else {
  prPerspectiveProjection.FOVL() = aFOV;
}
```

And add a call to the newly added method right after it:
```cpp
// [Cecil] Adjust FOV for any aspect ratio
if (!_bClassicsPatch) {
  AdjustHFOV(pdp->GetWidth(), pdp->GetHeight(), prPerspectiveProjection.FOVL());
}
```

This will adjust FOV for the player view regardless of the gamemode, making it wider with wider aspect ratios.

### EntitiesMP/PlayerWeapons.es

Weapon viewmodel FOV is fixed the exact same way as the player view FOV.

1. Find the following line under the `RenderWeaponModel` method:
```cpp
((CPerspectiveProjection3D &)prMirror).FOVL() = AngleDeg(wpn_fFOV[iWeaponData]);
```

And add this code right after it:
```cpp
// [Cecil] Adjust FOV for any aspect ratio
if (!_bClassicsPatch) {
  AdjustHFOV(pdp->GetWidth(), pdp->GetHeight(), ((CPerspectiveProjection3D &)prMirror).FOVL());
}
```

This will adjust FOV for the second weapon viewmodel (e.g. left Colt or hand with ammo for Double Shotgun).

2. Then find the following line further into the method:
```cpp
((CPerspectiveProjection3D &)prProjection).FOVL() = AngleDeg(wpn_fFOV[iWeaponData]);
```

And add this code right after it:
```cpp
// [Cecil] Adjust FOV for any aspect ratio
if (!_bClassicsPatch) {
  AdjustHFOV(pdp->GetWidth(), pdp->GetHeight(), ((CPerspectiveProjection3D &)prProjection).FOVL());
}
```

This will adjust FOV for the main weapon viewmodel.

## 3. [Adjust HUD scaling according to the aspect ratio](https://github.com/DreamyCecil/SE1-Examples/commit/343c034e705a1c158bb6c6f2342d1e0b993aa676)

Additional rescaling of the HUD to keep its relative vertical size.

### EntitiesMP/Common/HUD.cpp

1. Find the following line under the `DrawHUD` method close to its beginning:
```cpp
_fCustomScaling     = hud_fScaling;
```

And replace it with:
```cpp
// [Cecil] Adjust scaling based on aspect ratio
_fCustomScaling = hud_fScaling * _pDP->dp_fWideAdjustment;
```

This will additionally rescale the HUD using the aspect ratio adjustments for the drawport from the `Game` library.

2. Find the following lines further into the method:
```cpp
// if weapon change is in progress
_fCustomScaling = hud_fScaling;
hud_tmWeaponsOnScreen = Clamp( hud_tmWeaponsOnScreen, 0.0f, 10.0f);
```

And apply the same multiplier to the `_fCustomScaling` variable, like in the previous step:
```cpp
// [Cecil] Readjust scaling based on aspect ratio
_fCustomScaling = hud_fScaling * _pDP->dp_fWideAdjustment;
```

This is required because `_fCustomScaling` value is being rescaled for drawing the ammo row right before this code.

## 4. [Add custom resolution options under "Rendering options"](https://github.com/DreamyCecil/SE1-Examples/commit/b85cc082b394757138ff9f2a21b5e7e02ed78651)

Finally, let's add extended screen resolution customization.

This step is completely optional but it's still here for the convenience of selecting between predefined values instead of manually entering them in the console.

### Scripts/menu/RenderingOptions.cfg

Copy this config into your mod folder under the same path and insert these options at the very beginning of it:
```
//
Gadget: TTRS Resolution width
Tip: TTRS set custom resolution width (sam_iScreenSizeI)
Type: Toggle
Var: sam_iScreenSizeI
Slider: Ratio
Schedule: TFNM Scripts\menu\ApplyVideo.ini

String: 320
Value:  320
String: 480
Value:  480
String: 512
Value:  512
String: 640
Value:  640
String: 720
Value:  720
String: 800
Value:  800
String: 854
Value:  854
String: 960
Value:  960
String: 1024
Value:  1024
String: 1152
Value:  1152
String: 1280
Value:  1280
String: 1366
Value:  1366
String: 1440
Value:  1440
String: 1600
Value:  1600
String: 1680
Value:  1680
String: 1920
Value:  1920
String: 2048
Value:  2048
String: 2160
Value:  2160
String: 2560
Value:  2560
String: 3200
Value:  3200
String: 3440
Value:  3440
String: 3840
Value:  3840

//
Gadget: TTRS Resolution height
Tip: TTRS set custom resolution height (sam_iScreenSizeJ)
Type: Toggle
Var: sam_iScreenSizeJ
Slider: Ratio
Schedule: TFNM Scripts\menu\ApplyVideo.ini

String: 240
Value:  240
String: 320
Value:  320
String: 360
Value:  360
String: 480
Value:  480
String: 540
Value:  540
String: 576
Value:  576
String: 600
Value:  600
String: 720
Value:  720
String: 768
Value:  768
String: 800
Value:  800
String: 864
Value:  864
String: 900
Value:  900
String: 960
Value:  960
String: 1024
Value:  1024
String: 1050
Value:  1050
String: 1080
Value:  1080
String: 1200
Value:  1200
String: 1440
Value:  1440
String: 1536
Value:  1536
String: 1600
Value:  1600
String: 1920
Value:  1920
String: 2048
Value:  2048
String: 2160
Value:  2160

//
Gadget:
Type: Separator
```

This adds two new options: custom resolution width and custom resolution height, as well as a separator from the rest of the rendering options.

With these options you can set any kind of resolution you want, even the ones that aren't traditionally used. You should prioritize the use of these options over "RESOLUTION" in video options.

You can add more of your own values to it by adding name-value pairs like this:
```
String: 1000
Value:  1000
```

# Result

![Result](mod-widescreen-support.jpg)
