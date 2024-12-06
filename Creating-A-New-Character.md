# Document Purpose
  This document is meant to be the written portion of DV's video for creating a new character
  
  [FF9 Modding - How to create a new character (Memoria/HW)](https://www.youtube.com/watch?v=37wAcss63xQ)

***

# Pre-Requisites
1. [Allowing Model Exports](https://github.com/Albeoris/Memoria/wiki/Model-Viewer#exporting-animations)
2. Hades Workshop installed
3. Folder Setup - These will be referred to as `Main`, `Memoria`, & `Vanilla`. `Main` is where you have Memoria and your mods, while `Memoria` is just the base game with Memoria patched for Hades Workshop Usage. Download the Base game, nothing else and make these 3 folders, then patch two of them with Memoria.

  ![image](https://github.com/user-attachments/assets/9699488e-77fc-432e-9007-a0a80bd97310)



3. Enabling AllCharacterAvailable under [Hacks] in Memoria.ini

***
# Creating the folder structure
  Please follow [Creating and publishing a mod](https://github.com/Albeoris/Memoria/wiki/Creating-and-publishing-a-mod) down to the description. You do not have to publish your mod, but at least make the structure it requires to be read from Memoria. For now create the following structure inside of your `Main` FFIX folder:
```
KohelPlayableCharacter/
├── DictionaryPatch.txt
├── ModDescription.xml

```

# Picking a Character
First, pick a character you would like to make playable and then find the character you would like that one to imitate. In this example I will be using `Kohel` who will be imitating `Marcus`.

  1. Launch `FF9_Launcher.exe` from `Main`
  2. Select `Advanced` then `Model Viewer`
    ![image](https://github.com/user-attachments/assets/508e1572-8a7d-4265-b2cb-ff62a2b54175)
  3. Find your two models

    Kohel
    Category: ACTORS
    Model#: 37/43
    Model Name: GEO_SUB_F2_SSB
    AnimationFolder: (5509)
    
    Marcus
    Category: ACTORS (MAIN)
    Model#: 15/83
    Model Name: GEO_MAIN_B0_014
    AnimationFolder: (45)

  4. On Kohel's model Anim 1/24 (T-Pose), Press `B` to show the bones and zoom in/out to where you can see all the bones properly and take a screenshot for later use, then press `E` and your Text Editor should open providing you with the `Bone hierarchy` and the `ExportPath`

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/Marcus_Bone_Hierarchy_Example.png" alt="BoneStructure">
</p>

  5. Make sure to copy the `Bone hierarchy` to a separate notepad with the characters name; Do the same with Marcus (T-Pose) and then add a final section called `Kohel into Marcus` with Marcus' `Bone hierarchy` there as well. In the end it should look like below:

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/Kohel_Into_Marcus.gif" alt="BoneStructure">
</p>

# Identifying Bones 
  The next step is to now identify the bones. If you read carefully the paths of both Kohel and Marcus's bones, they seem to be going deeper into a path like how you do with folder structures. Now look at each of their bones in the screenshots you took before and you see they have a pattern.
For Example 
```
bone000/bone001/bone002
bone000/bone001/bone002/bone003
bone000/bone001/bone002/bone003/bone004
bone000/bone001/bone002/bone003/bone004/bone005
```
These lead up to Kohel's left arm. For Marcus
```
bone000/bone001/bone002
bone000/bone001/bone002/bone003
bone000/bone001/bone002/bone003/bone004
bone000/bone001/bone002/bone003/bone004/bone005
bone000/bone001/bone002/bone003/bone004/bone005/bone006
```
He has more bones but ultimately it also leads to his left arm. We will talk more about extra bones later.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/KohelMarcusModel.png">
</p>

It is good to then label the sections of where the `Left Arm`, `Right Arm`, `Left Leg`, `Right Leg`, and `Head` ends for each character. Some characters also have additional bones, like Zidane's `Tail`, Garnets' `Ponytail` and/or `Pendant`, and now for Marcus it is his `Bandana` and `Sword` on his hip.

<p align="center">
  <img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/Kohel_Into_Marcus_Labeled.gif" alt="BoneStructure">
</p>

What is next is to copy over the same paths of Kohel's bones into Marcus'. For example Kohel's bone path for his `Right Arm` needs to be pasted over the same path as Marcus' `Right Arm`, but since Marcus' `Right Arm` has 5 paths starting at `bone002` to the ending `bone006` compared to Kohel's 4 paths starting at `bone008` to the ending `bone011` we will need to delete 1 lines from there, keeping the line breaks in there (This is very important).
What you end up with is below. The reason why blank line breaks are needed are to follow the same path, but you are telling Kohel to not use that bone path. Deleting the line break will warp results.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/Kohel_Into_MarcusTXT_Before_After.png">
</p>

***
# Exporting the Animation & Configuring the DictionaryPatch

Before continuing, lets do some prep work. Create some further paths, but for the `Face Atlas` and the `Face Atlas.tpsheet` You can grab a template from the `PlayableCharacterPack` mod and we will overwrite those later
```
KohelPlayableCharacter/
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
│   │   │   │   └── 5509/
├── DictionaryPatch.txt
├── ModDescription.xml

```
For the `DictionaryPatch.txt` We will be using this template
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
3DModelAnimation {Anim#} {ModelName}_BTL_SPECIAL_CAST1  // Not really used, can be dummy animation from model
3DModelAnimation {Anim#} {ModelName}_BTL_SPECIAL_CAST2 // Not really used, can be dummy animation from model
3DModelAnimation {Anim#} {ModelName}_BTL_SPECIAL_CAST3 // Not really used, can be dummy animation from model
```
This order of Animation follows `Hades Workshop's` order to avoid confusion (this will be shown later on). Let's start with one animation and confirm everything works, the `3DModelAnimation {Anim#} {ModelName}_BTL_IDLE` which is stance the character will have in battle.

Relaunch Model Viewer and go to `Marcus` model again and find his idle battle stance you would see in game which is `ANH_MAIN_B0_014_000` and Press `E` which should open your text editor with his `bone hierarchy` like we did earlier, except this time we want to take our new bone pattern that we did earlier and paste it over his bones and also change the Export path to our new location. Be sure to change the animation to a different number to make it unique and not cause crashes for copying the name that Marcus actually uses. What I do is if the animation is 4 numbers long like this one `5544`, I append a # to it and make it something like `12056`. If it was 5 digits long like `15544` then I would change the first number to something else like `22056`.

<p align="center">
<img src="https://gitlab.com/warpededge-game-projects/ffix-mod-stuff/-/raw/main/Images/Kohel_Into_Marcus_BTL_IDLE.png">
</p>

Save the file, then go back to the model viewer and press `E` again and it should save the animation file to the location `KohelPlayableCharacter\StreamingAssets\Assets\Resources\Animations\5509\25544.anim`. You then open your `DictionaryPatch.txt` file and adjust 
`3DModelAnimation {Anim#} {ModelName}_BTL_IDLE` to `3DModelAnimation 25544 ANH_SUB_F2_SSB_BTL_IDLE` and save 