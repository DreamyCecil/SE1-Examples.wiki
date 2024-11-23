This tutorial will guide you through commits of the example under the [`classics-patch-check`](https://github.com/DreamyCecil/SE1-Examples/tree/classics-patch-check) branch.

This branch is based on the main branch, meaning that the commits are layered over pure vanilla code.

# Project types

This example is applicable to the following project types:
- [X] Mod for The First Encounter
- [X] Mod for The Second Encounter
- [X] Mod for Revolution
- [ ] Serious Engine 1.10

# Description

[Classics Patch](https://github.com/SamClassicPatch) is a custom patch for classic Serious Sam games (TFE and TSE) that implements many new features and modernizes the game as a whole. As a result, some of its features may get in the way of your mod, most notably the widescreen resolution support.

The purpose of this example is to show how to detect whether or not your mod is being ran with Classics Patch installed and utilize it to toggle specific features in favor of the patch.

If you'd like more information about **Classics Patch** and to know about more thorough interactions with it, check out its documentation here: https://github.com/SamClassicPatch/SuperProject/wiki

# Commits

Description and purpose of each commit in the branch. Click on the title to visit the commit on GitHub and see all of its changes.

## 1. [Check if Classics Patch is present while playing the mod](https://github.com/DreamyCecil/SE1-Examples/commit/36ae41a96eb372e902d7898fb396737848d75b7c)

This commit adds a few lines to three files.

### EntitiesMP/Common/GameInterface.h

At the very end of the header file (before the closing `#endif` directive) a new variable is declared in global scope:
```cpp
// [Cecil] Check if Classics Patch is used with this mod
// Check out Classics Patch: https://github.com/SamClassicPatch
DECL_DLL extern BOOL _bClassicsPatch;
```

This variable will monitor the presence of Classics Patch and it should never be modified by the user.

### EntitiesMP/Common/Common.cpp

Near the beginning of the source file (after all the includes) the variable declared earlier is now defined.
```cpp
// [Cecil] Classics Patch isn't used by default
BOOL _bClassicsPatch = FALSE;
```

It is set to `FALSE` by default because it needs to behave properly without Classics Patch first and foremost.

The definition might look odd due to the lack of the `extern` keyword preceding it but that's because `extern` is purely optional in this case. Any variable defined this way in global scope is external by default.

### GameMP/Game.cpp

This is where the check itself happens, which is at the very beginning of the `CGame::InitInternal` method.

In order to see if Classics Patch is present or not, you can simply check for the existence of a shell symbol that the patch defines, which contains a pointer to its API.
```cpp
// [Cecil] Check if Classics Patch is present
_bClassicsPatch = (_pShell->GetSymbol("CoreAPI", TRUE) != NULL);
```

The second argument in `CShell::GetSymbol` is set to `TRUE` to make sure that it only returns a pointer to an existing symbol instead of creating a new one if it doesn't. This means that if the symbol actually exists, the Classics Patch API is available, confirming its presence.

After that you may utilize `_bClassicsPatch` variable in checks.
