The main idea of the system is:
* We have a list of scenes, `minigameScenes`
* We call `GetRandomMinigame()` when the player wants to play a rest game
  * This will get a random scene in that list and async. load them (using delegates to call `OnMinigameSceneLoaded` after it is fully loaded).
    * Note: This is an "Additive" scene load, so it basically loads everything from that scene into the current scene (so the current level), so we can revert this later.
  * It will then disable all the GameObjects in the main level, and then the player can play the minigame.
    * `persistentGameObjectRoots` is a list of GameObjects that will not be disabled (like important managers and stuff).
* Eventually when the game is over, the opposite of above happens and the minigame is unloaded and then the current level is reactivated.

There is also `SceneField.cs` (which I got from a Unity forum post) which essentially helps us work around the issue where we cannot drag .unity scene files into the inspector.