As of Lootr 0.1.15.49 for 1.18, the way data is stored has changed significantly.

While this has been tested and has been found to be reliable, there are potentially edge-case issues that haven't been properly explored. 

In light of this, the first time you load a world (either through single-player or as a server) with 0.1.15.49, a **back-up of all Lootr-*.dat files in the `data` folder** is created.

You may wish to keep a copy of the `latest.log` file from first time you launched a world for reference.

Regression
==========

If you suffer issues with Lootr after updating, you can [regress to the previous version of 0.1.14.48 found on CurseForge](https://www.curseforge.com/minecraft/mc-mods/lootr/files/3632374). 

***Please be aware that regression will revert any chests that have been opened since the update***. 

In order to do this, please perform the following steps **before the game is launched**:

1) Identify the **backup file**. This will be a `.zip` file starting with `LootrMigrationBackup`, followed by the date and time that the backup occurred. This is found in the `data` folder. For single-player worlds, this is `saves/World Name/data`. For servers, this is `world/data`.
2) Identify and remove the `data/lootr` folder. You may wish to simply move this folder into another directory.
3) Unzip the backup into the `data` directory, or open the zip and copy the files out.

