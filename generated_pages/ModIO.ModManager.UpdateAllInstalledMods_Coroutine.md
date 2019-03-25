# [ModManager](ModIO.ModManager).UpdateAllInstalledMods_Coroutine

public static System.Collections.IEnumerator UpdateAllInstalledMods_Coroutine();


## Returns

**System.Collections.IEnumerator**: A Unity coroutine that needs to be run using [StartCoroutine](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/MonoBehaviour.StartCoroutine.html) on a Game Object component.

## Description

Downloads and installs any new mods binaries.

This complex coroutine fetches collects the list of currently installed mods, fetches all of the corresponding mod profiles from the server, then sequentially attempts to download and install any mod binaries that don't match the [ModProfile.currentBuild](ModIO.ModProfile.currentBuild) value.

Errors (other than an unresolvable request, or failed validation) will trigger a delay and reattempt. (Max 2 attempts per mod.)

