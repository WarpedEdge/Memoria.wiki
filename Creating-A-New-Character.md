# Document Purpose
  This document is meant to be the written portion of DV's video for creating a new character
  
  [FF9 Modding - How to create a new character (Memoria/HW)](https://www.youtube.com/watch?v=37wAcss63xQ)

### Note: This guide walks through creating a character and playing Vanilla. If you want to make your character compatible with other mods that add character's you will need to work with other modders.

# Pre-Requisites
1. [Allowing Model Exports](https://github.com/Albeoris/Memoria/wiki/Model-Viewer#exporting-animations)
2. Enabling AllCharacterAvailable under [Hacks] in Memoria.ini

# Creating the folder structure
  Please follow [Creating and publishing a mod](https://github.com/Albeoris/Memoria/wiki/Creating-and-publishing-a-mod) down to the description. You do not have to publish your mod but at least make the structure it requires to be read from Memoria. For now, create the following structure inside of your FFIX folder:
```
MyMod/
├── DictionaryPatch.txt
├── ModDescription.xml

```
# Creating a Character

## Hades Workshop Part 1
First, pick a character you would like to make playable and then find the character you would like that one to imitate. In this example I will be using `Haagen` who will be imitating `Blank`. Launch HadesWorkshop and go to the `Party` -> `Stats` section

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image1.png" alt="PartyStat">
</p>

Make note the last ID is for `Beatrix` which is `11`. `Right Click` on `Blank` and select `Add`. `Base` refers to what base model you want to copy, and the ID is for how the character will be recognized which here is `12`. You can change the `Default Name` if you would like, but it will be later defined in the `DictionaryPatch.txt`. Set some commands and initial equipment for the character to use, and make sure to add those items also to the `Equipments` section so the character can actually use them.

## Advanced Parameters
Select the `Change Advanced Parameters` and you will see the setup Blank has, has been copied over to this new section. For now change the `Model` and `Trance Model` to `Pluto KnightA` which is `Haagen` then hit okay, then relaunch the `Change Advanced Parameters`. You will see the `Battle Animations` on the right is empty. In the image below there are several fields we have to adjust.

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image2.png" alt="ChangeAdvancedParameters">
</p>

`Name Keyword:` `HAGN`  <--- This can be whatever you want it to

`Avatar Sprite:` `face13` <--- Best to choose the latest (12 is used by beatrix) or any higher number

`No Trance:` `🔲` or `✅` <--- Up to you

`Trance Color:` `255` `160` `128` <--- Uses RGB that you can make from https://encycolorpedia.com/ Color Space Conversions section

`Attack Sounds:` `902` `63` <--- Replicates the sound for when Blank hits the target

`Weapon Bone:` `14` <--- Where the weapon will be equipped to (later in Model Viewer section)

`Status Icons:` 5 sets of `3` <--- Uses the face bone for where the status will overlay

`Battle Animations:` `____` <--- Set these to random animations the model should have, just make sure every slot is filled or the game will crash/soft lock

Once set, hit okay go to `File` -> `Save Mod` and save it on your desktop for example as `MyMod_v1`. Every time we go back and save this mod again append a letter to it like `a`, then `b`, etc. until the finished product (helps so if it corrupts you just open the last prev working one).

Next save again as a `Steam Mod`, browse to `MyMod` in the FFIX folder and keep the options `Spreadsheets (Memoria)` and `Raw Assets`. If you happen to get an error about `ItemEquipPatch.txt`, in HWS go to Inventory and change for example `Hammer` description to remove the period and re-add it, then try saving again.

Your `MyMod` should now look like this

```
MyMod
├── FF9_Data
├── StreamingAssets
├── DictionaryPatch.txt
└── ModDescription.xml
```

## Face Atlas

Next is to create the Atlas directory where we will need to grab the `Face Atlas` file and `Face Atlas.tpsheet` (Easy one to grab is from the `PlayableCharacterPack` mod).

Portrait size is `132x190` (For this put the Picture over the first one) and in the tpsheet if using the PCP mod it already will be set to `face13`.

```
MyMod
├── FF9_Data
│   └── embeddedasset
│       └── UI
│           └── Atlas
│               ├── Face Atlas
│               └── Face Atlas.tpsheet
├── StreamingAssets
├── DictionaryPatch.txt
└── ModDescription.xml
```

## Dictionary Patch Part 1
In your `DictionaryPatch.txt` add the following lines and save it.
```
CharacterDefaultName 12 US Haagen
CharacterDefaultName 12 UK Haagen
CharacterDefaultName 12 JP Haagen
CharacterDefaultName 12 GR Haagen
CharacterDefaultName 12 FR Haagen
CharacterDefaultName 12 IT Haagen
CharacterDefaultName 12 ES Haagen
```
Enable your mod and when you load into your save and either go into `Form Party` in the menu or hit `Alt + F2` you should see the character appear.

## Model Viewer Part 1

  1. Launch `FF9_Launcher.exe`
  2. Select `Advanced` then `Model Viewer`

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image3.png" alt="BoneStructure">
</p>

  3. Find your two models

    Haagen (Pluto Knight)
    Category: ACTORS
    Model#: 25/43
    Model Name: GEO_SUB_F0_SSB
    AnimationFolder: (5488)
    
    Blank
    Category: ACTORS (MAIN)
    Model#: 16/83
    Model Name: GEO_MAIN_B0_015
    AnimationFolder: (42)

  4. On Haagen's model Anim 1/24 (T-Pose), Press `B` to show the bones and zoom in/out to where you can see all the bones properly and take a screenshot for later use, then press `E` and your Text Editor should open providing you with the `Bone hierarchy` and the `ExportPath`

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image2.png" alt="BoneStructure">
</p>

  5. Make sure to copy the `Bone hierarchy` to a separate notepad with the characters name; Do the same with Blank (T-Pose) and then add a final section called `Haagen into Blank` with `Blank's` `Bone hierarchy` there as well. In the end it should look like below:

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image3.png" alt="BoneStructure">
</p>

## Identifying Bones 
  The next step is to now identify the bones. If you read carefully the paths of both Haagen and Blank's bones, they seem to be going deeper into a path like how you do with folder structures. Now look at each of their bones in the screenshots you took before and you see they have a pattern.
For Example 
```
bone000/bone001/bone002
bone000/bone001/bone002/bone003
bone000/bone001/bone002/bone003/bone004
bone000/bone001/bone002/bone003/bone004/bone005
```
These lead up to Haagen's left arm. For Blank
```
bone000/bone001/bone005
bone000/bone001/bone005/bone006
bone000/bone001/bone005/bone006/bone007
bone000/bone001/bone005/bone006/bone007/bone008 
bone000/bone001/bone005/bone006/bone007/bone008/bone009 
```
He has more bones but ultimately it also leads to his left arm. We will talk more about extra bones later.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image4.png">
</p>

It is good to then label the sections of where the `Left Arm`, `Right Arm`, `Left Leg`, `Right Leg`, and `Head` ends for each character. Some characters also have additional bones, like weapon bones, Zidane's `Tail`, Garnets' `Ponytail` and/or `Pendant`. for Blank and a lot of main cast characters, he also has weapon bones `bone009` & `bone014` and a head bone `bone004`. Example below of Labeling the bones.

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image5.png" alt="BoneStructure">
</p>

What is next is to copy over the same paths of Haagen's bones into Blank'. For example Haagen's bone path for his `Right Arm` needs to be pasted over the same path as Blank' `Right Arm`, but since Blank' `Right Arm` has 5 paths starting at `bone002` to the ending `bone006` compared to Haagen's 4 paths starting at `bone008` to the ending `bone011` we will need to delete 1 lines from there, keeping the line breaks in there (This is very important).
What you end up with is below. The reason why blank line breaks are needed are to follow the same path, but you are telling Haagen to not use that bone path. Deleting the line break will warp results.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image6.png">
</p>


## Exporting the Animation & Configuring the DictionaryPatch  <--- WIP
Create the folder structure below using the Animation folder specified earlier

```
MyMod/
├── FF9_Data/
│   ├── embeddedasset/
│   │   ├── UI/
│   │   │   ├── Atlas/
│   │   │   │   ├── Face Atlas
│   │   │   │   └── Face Atlas.tpsheet
├── StreamingAssets/
│   ├── Assets/
│   │   ├── Resources/
│   │   │   ├── Animations/
│   │   │   │   └── 5488/
├── DictionaryPatch.txt
├── ModDescription.xml

```
For the `DictionaryPatch.txt` We will be using the template below. 
```
CharacterDefaultName {ID} US {Name}
CharacterDefaultName {ID} UK {Name}
CharacterDefaultName {ID} JP {Name}
CharacterDefaultName {ID} GR {Name}
CharacterDefaultName {ID} FR {Name}
CharacterDefaultName {ID} IT {Name}
CharacterDefaultName {ID} ES {Name}

3DModelAnimation {Anim#} {ModelName}_BTL_IDLE
3DModelAnimation {Anim#} {ModelName}_BTL_STAND_READY
3DModelAnimation {Anim#} {ModelName}_BTL_STAND_WEAK
3DModelAnimation {Anim#} {ModelName}_BTL_READY_STAND
3DModelAnimation {Anim#} {ModelName}_BTL_IDLEREADY
3DModelAnimation {Anim#} {ModelName}_BTL_WEAK_STAND
3DModelAnimation {Anim#} {ModelName}_BTL_WEAK_READY
3DModelAnimation {Anim#} {ModelName}_BTL_IDLEWEAK
3DModelAnimation {Anim#} {ModelName}_BTL_WEAK_KO
3DModelAnimation {Anim#} {ModelName}_BTL_KO_WEAK
3DModelAnimation {Anim#} {ModelName}_BTL_IDLEKO
3DModelAnimation {Anim#} {ModelName}_BTL_MOVEFORWARD
3DModelAnimation {Anim#} {ModelName}_BTL_MOVEBACKWARD
3DModelAnimation {Anim#} {ModelName}_BTL_READY_ATTACK
3DModelAnimation {Anim#} {ModelName}_BTL_ATTACKRUN
3DModelAnimation {Anim#} {ModelName}_BTL_ATTACK1
3DModelAnimation {Anim#} {ModelName}_BTL_ATTACK2
3DModelAnimation {Anim#} {ModelName}_BTL_JUMPBACK1
3DModelAnimation {Anim#} {ModelName}_BTL_JUMPBACK2
3DModelAnimation {Anim#} {ModelName}_BTL_READY_CAST
3DModelAnimation {Anim#} {ModelName}_BTL_IDLE_CAST
3DModelAnimation {Anim#} {ModelName}_BTL_CAST_STAND
3DModelAnimation {Anim#} {ModelName}_BTL_ITEM
3DModelAnimation {Anim#} {ModelName}_BTL_HIT
3DModelAnimation {Anim#} {ModelName}_BTL_HITSTRONG
3DModelAnimation {Anim#} {ModelName}_BTL_READY_DEFEND
3DModelAnimation {Anim#} {ModelName}_BTL_IDLEDEFEND
3DModelAnimation {Anim#} {ModelName}_BTL_DEFEND_STAND
3DModelAnimation {Anim#} {ModelName}_BTL_COVER
3DModelAnimation {Anim#} {ModelName}_BTL_DODGE
3DModelAnimation {Anim#} {ModelName}_BTL_FLEE
3DModelAnimation {Anim#} {ModelName}_BTL_VICTORY
3DModelAnimation {Anim#} {ModelName}_BTL_VICTORYLOOP
3DModelAnimation {Anim#} {ModelName}_BTL_SPECIAL_CAST
```
This order of Animation follows `Hades Workshop's` order to avoid confusion (seen earlier). Let's start with one animation and confirm everything works, the `3DModelAnimation {Anim#} {ModelName}_BTL_IDLE` which is stance the character will have in battle.

Relaunch Model Viewer and go to `Blank` model again and find his idle battle stance you would see in game which is `ANH_MAIN_B0_015_000` and Press `E` which should open your text editor with his `bone hierarchy` like we did earlier, except this time we want to take our new bone pattern that we did earlier and paste it over his bones and also change the Export path to our new location. Be sure to change the animation to a different number to make it unique and not cause crashes for copying the name that Blank actually uses. An example to do is if the animation is 4 numbers long like this one `5466`, I append a # to it and make it something like `25466`. If it was 5 digits long like `15466` then I would change the first number to something else like `35466`.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Examples/Image8.png">
</p>

Save the file, then go back to the model viewer and press `E` again and it should save the animation file to the location `MyMod\StreamingAssets\Assets\Resources\Animations\5488\25466.anim`. You then open your `DictionaryPatch.txt` file and adjust 
`3DModelAnimation {Anim#} {ModelName}_BTL_IDLE` to `3DModelAnimation 25466 ANH_SUB_F0_SSB_BTL_IDLE` and save.

## Hades Workshop Part 2
Re-open your mod in HWS and go to Haagen's `Change Advanced Parameters`. Add the `ANH_SUB_F0_SSB_BTL_IDLE` into the field where `Stand` is and hit `Ok`. Save as a "Steam Mod" again and confirm in battle that your character is now copying Blank's animation. Now repeat those steps for each animation. Don't forget to also change the weapon bone to the correct position `Bone011` and adjust the `Status Icons` from `3` to `7` (Haagen's face). All that is left is to now set the weapon to the proper location

## Model Viewer Part 2
Due to the `3DModelAnimation` added in the `DictionaryPatch.txt`, you should see the new animations appear for Haagen. Refer to the [Model Viewer](https://github.com/Albeoris/Memoria/wiki/Model-Viewer) Wiki for keyboard shortcuts. When getting the weapon to the proper placement, on your NUMPAD (Not the top row keys), press `5` and inside your memoria.log should appear the weapon position which looks something like this

`29.11.2024 08:34:57 |M| [WEAPON] GEO_WEP_B1_027.offset = (-10.200000000, -10.600000000, 31.000000000, 285.076600000, 113.683500000, 244.101400000)`