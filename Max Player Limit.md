This tutorial will guide you through commits of the example under the [`max-player-limit`](https://github.com/DreamyCecil/SE1-Examples/tree/max-player-limit) branch.

This branch is based on the main branch, meaning that the commits are layered over pure vanilla code.

# Project types

This example is applicable to the following project types:
- [ ] Mod for The First Encounter
- [ ] Mod for The Second Encounter
- [ ] Mod for Revolution
- [X] Serious Engine 1.10

# Description

Serious Sam games only allow up to 16 individual players in multiplayer games. This is somewhat restricting compared to modern games that allow many more players at once.

The purpose of this example is to show how to expand maximum player limit and make selection in the menu dynamic depending on the player limit in the engine.

# Commits

Description and purpose of each commit in the branch. Click on the title to visit the commit on GitHub and see all of its changes.

## 1. [Create list of maximum players dynamically for network options](https://github.com/DreamyCecil/SE1-Examples/commit/4cba1531cd75ee1a8cd25aaf701d95787d7fafb6)

This commit focuses exclusively on `SeriousSam` project, which is the main game executable.

### SeriousSam/GUI/Menus/MenuStuff.h

In order to make a dynamic list with different player amounts, the hardcoded static array needs to be replaced with a dynamic one. For that, find the following variable in the header:
```cpp
extern CTString astrMaxPlayersRadioTexts[15];
```

And replace it with:
```cpp
extern CTString *astrMaxPlayersRadioTexts; // [Cecil] Dynamic array
```

### SeriousSam/GUI/Menus/MenuStuff.cpp

Since the array is now dynamic, it cannot be initialized at runtime, so the following code needs to be removed:
```cpp
extern CTString astrMaxPlayersRadioTexts[] = {
  RADIOTRANS("2"),
  RADIOTRANS("3"),
  RADIOTRANS("4"),
  RADIOTRANS("5"),
  RADIOTRANS("6"),
  RADIOTRANS("7"),
  RADIOTRANS("8"),
  RADIOTRANS("9"),
  RADIOTRANS("10"),
  RADIOTRANS("11"),
  RADIOTRANS("12"),
  RADIOTRANS("13"),
  RADIOTRANS("14"),
  RADIOTRANS("15"),
  RADIOTRANS("16"),
};
```

And in its place a pointer to the array is defined:
```cpp
// [Cecil] Dynamic array, created and filled later
CTString *astrMaxPlayersRadioTexts = NULL;
```

### SeriousSam/GUI/Menus/Menu.cpp

All array values are translated upon initializing all game menus for the first time. Since our array is now dynamic, it isn't even created until the network menu initialization. And then, there's no point in translating simple integers anyway.

The following line inside the `InitializeMenus` method should be removed (or commented out) to avoid undefined behavior (a crash) at launch:
```cpp
TRANSLATERADIOARRAY(astrMaxPlayersRadioTexts);
```

### SeriousSam/GUI/Menus/MNetworkStart.cpp

Finally, it's time to create and fill the array.

1. The following piece of code needs to be added inside `CNetworkStartMenu::Initialize_t` method at the very beginning:
```cpp
// [Cecil] Create entries for each player count option (other than "1")
const INDEX ctMaxPlayersEntries = NET_MAXGAMEPLAYERS - 1;

if (astrMaxPlayersRadioTexts == NULL) {
  astrMaxPlayersRadioTexts = new CTString[ctMaxPlayersEntries];

  // [Cecil] Just print numbers, no need to translate them like before
  for (INDEX i = 0; i < ctMaxPlayersEntries; i++) {
    astrMaxPlayersRadioTexts[i].PrintF("%d", i + 2);
  }
}
```

This will create an array of player count entries from `2` to maximum amount (defined in `NET_MAXGAMEPLAYERS`) just once.

2. Then, find this piece of code:
```cpp
// max players trigger
TRIGGER_MG(gm_mgMaxPlayers, 5,
  gm_mgLevel, gm_mgWaitAllPlayers, TRANS("Max players:"), astrMaxPlayersRadioTexts);
gm_mgMaxPlayers.mg_strTip = TRANS("choose maximum allowed number of players");
```

And override amount of entries that the max players setting has right after it by reusing a prevously defined variable:
```cpp
// [Cecil] Set amount of entries in the dynamic array
gm_mgMaxPlayers.mg_ctTexts = ctMaxPlayersEntries;
```

3. The last thing that needs to be done is to allow preservation of max player counts higher than 16 when switching between menus.

Find the following check inside `CNetworkStartMenu::StartMenu` method:
```cpp
if (ctMaxPlayers<2 || ctMaxPlayers>16) {
```

And simply replace `16` with `NET_MAXGAMEPLAYERS`, like this:
```cpp
// [Cecil] Use macro value for the upper player limit
if (ctMaxPlayers<2 || ctMaxPlayers>NET_MAXGAMEPLAYERS) {
```

## 2. [Expand maximum amount of individual clients/players to 32](https://github.com/DreamyCecil/SE1-Examples/commit/40fa1335f6221b53ca70cfcca265211c3f78a78d)

This is where the player limit is actually changed in the `Engine` project.

### Engine/Network/CommunicationInterface.h

This file defines the maximum amount of clients that the server can handle. This macro isn't accessible from everywhere, so it needs to be moved.

Find the following line and remove it:
```cpp
#define SERVER_CLIENTS 16
```

### Engine/Network/Network.h

This is where the new macro will reside.

1. Find the following line:
```cpp
#define NET_MAXGAMECOMPUTERS SERVER_CLIENTS    // max overall computers in game
```

And define a new macro right above it with the desired player limit:
```cpp
#define SERVER_CLIENTS 32 // [Cecil] 16 -> 32
```

`32` is used as an example because this is the most players that the standard game logic can handle. Higher values require modification of `Entities` and `Game` logic, such as expansion of pickup masks for items (they can only handle up to 32 players due to only being 32 bits wide).

2. Then, find the following macro on the next line:
```cpp
#define NET_MAXGAMEPLAYERS   16                // max overall players in game
```

And replace its value with `NET_MAXGAMECOMPUTERS`, like this:
```cpp
#define NET_MAXGAMEPLAYERS NET_MAXGAMECOMPUTERS // [Cecil] 16 -> NET_MAXGAMECOMPUTERS
```

This is to ensure consistency between maximum client limit and maximum player limit. This value can be higher than `NET_MAXGAMECOMPUTERS` to allow more players but not clients (e.g. when 1 connected client plays in splitscreen mode with 4 local players).

## 3. [Fit player indices higher than 15 into MSG_ACTION packets](https://github.com/DreamyCecil/SE1-Examples/commit/be5eb9f056428a2efb2e22f3410c4bf5f370c141)

An important step to make sure that players over the standard limit can control their own characters.

If this step is skipped, then players, whose indices exceed `15`, will be rounded to `16` different players. If player's index ends up being equal to, for example, `18`, then this player's actions will be applied to the third player under index `2` instead (because `18 % 16 == 2`).

### Engine/Network/Network.h

1. Define a new macro before `SERVER_CLIENTS`:
```cpp
#define NET_MAXPLAYERS_EXP 5 // 2^5 = 32 max players
```

This defines an exponent for the maximum amount of players in base 2. For 16 standard players, it would be `4` because `2^4 = 16`. So, for 32 players in this example, it will have to be `5`.

2. Replace value in the `SERVER_CLIENTS` macro with a binary expression for calculating actual client limit:
```cpp
#define SERVER_CLIENTS (1 << NET_MAXPLAYERS_EXP) // [Cecil] 16 -> (1 << NET_MAXPLAYERS_EXP)
```

Now, instead of using a direct value for the limit, it will be calculated by shifting the first bit `NET_MAXPLAYERS_EXP` amount of times to the left, resulting in 32. Shifting `1` to the left `N` amount of times is equal to raising `2` to the `N`th power (only positive integers).

### Engine/Network/PlayerSource.cpp

Find the following line in the `CPlayerSource::WriteActionPacket` method:
```cpp
nm.WriteBits(&pls_Index, 4);  // your index
```

And replace constant `4` with the new macro with the player limit exponent, like this:
```cpp
nm.WriteBits(&pls_Index, NET_MAXPLAYERS_EXP);  // your index
```

This will ensure that the player index of `CPlayerSource` that's being written in the action packet can be up to the desired player limit (in this example, from `0` to `31`) instead of always being rounded to `16`.

### Engine/Network/Server.cpp

Now, after writing appropriate player index, it needs to be received by the server as such.

For that, find the following line in the `CServer::Handle` method inside the `case MSG_ACTION: {` block:
```cpp
nmMessage.ReadBits(&iPlayer, 4);
```

And replace constant `4` with the new macro, similarly to the previous step:
```cpp
nmMessage.ReadBits(&iPlayer, NET_MAXPLAYERS_EXP);
```
