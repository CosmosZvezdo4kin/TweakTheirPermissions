<img src="https://github.com/CosmosZvezdo4kin/TweakTheirPermissions/blob/master/.github/img/tweak_their_permissions_logo.png?raw=true" width="30%">

# TweakTheirPermissions
Plugin for LabAPI that tweaks default LabAPI permissions provider (changes the way the player's group is defined)

# Installation
Put plugin dll from [releases](https://github.com/CosmosZvezdo4kin/TweakTheirPermissions/releases/latest) in `LabAPI/plugins/...`

Put `0Harmony.dll` version `>= 2.2.0` from [Harmony releases](https://github.com/pardeike/Harmony/releases) or [my releases](https://github.com/CosmosZvezdo4kin/TweakTheirPermissions/releases/latest) (the archive will contain 2 folders; choose the version you need) in `LabAPI/dependencies/...`

> [!WARNING]
> If you encounter an error related to an incorrect version of `Harmony` when attempting to launch a server with multiple plugins, please use any version of `Harmony` that is `2.2.0` or higher - as required by the other plugins

# FAQ
> **Why does this plugin even exist ?**
>
> By default LabAPI checks permissions via `PermissionsGroupName` (the group given to the player via the `config_remoteadmin.txt` file) because of which when using other methods of giving permissions to the player (for example, synchronization via Discord or using the setgroup command) the player does not have the appropriate permissions. This plugin checks player permissions via `UserGroup`
