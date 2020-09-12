# The Witcher 3 Modding Workflow

***
### [Previous: Adding game assets to your mod](https://github.com/Traderain/Wolven-kit/wiki/Asset-Browser)
***

## Contents
* [Raw-Uncooked-Cooked](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#raw-uncooked-cooked)
* [Creating a WolvenKit Mod](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#creating-a-wolvenkit-mod-from-the-ground-up)
* [Creating a WolvenKit DLC](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#creating-a-wolvenkit-dlc-from-the-ground-up)
* [Installing a WolvenKit Mod](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#packing-a-mod-in-wolvenkit)

***

## Raw-Uncooked-Cooked
The Witcher 3 modding workflow can sometimes be complicated, but here is a quick rundown of the major concepts. 
> The most important thing to understand is that the game's engine in most cases uses **custom file formats** that first have to be created ("imported into the engine") from more well-known file types. 
1. **Raw files** are all files that first need to be imported into a Witcher 3 RedEngine file format. See here for more information: [Import Utility](https://github.com/Traderain/Wolven-kit/wiki/Import-Utility) Files in this category include:
    * Textures: .tga, .png, .dds etc
    * Meshes: .fbx
    * Apex cloth files: .apb
2. **Uncooked files** are all files that are *converted* from raw file types into Witcher 3's special file formats or otherwise specifically created from the engine: Uncooked files have a number of features, the most important being that they are often large in size and contain *raw* data, such as the raw pixels of the texture.
    * Textures: .xbm, .w2cube, .texarray
    * Meshes: .w2mesh
    * Apex cloth files: .redcloth, reddest
    * And many more uncooked files that are created by the Engine
3. **Cooked files** are created from uncooked files via the *cook* operation of wcc_lite (the command line Witcher 3 official modding tools, which WolvenKit utilizes). See here for more information: [wcc_lite commands](https://github.com/Traderain/Wolven-kit/wiki/wcc_lite-command-reference). Cooked files have the same ending as uncooked files and it can be confusing to keep them apart. Cooked files are *usually* smaller in size than uncooked files. 
    * Textures: .xbm, .w2cube, .texarray
    * Meshes: .w2mesh
    * Apex cloth files: .redcloth, reddest
    * And many more cooked files that are created by wcc_lite

> WolvenKit mirrors these steps in the Witcher 3 modding workflow in the Project structure to the left: DLC and Mods have **Cooked** and **Uncooked** folders for manual placement of files if you are already familiar with the process,. Otherwise WolvenKit's modding workflow does this for you.

## Creating a WolvenKit MOD from the ground-up
0. Getting Started
> Full guide: [Creating a Witcher 3 Mod-Project](https://github.com/Traderain/Wolven-kit/wiki/T2_Creating-a-Witcher-3-Mod-Project)
1. Adding files to your Mod Project
> Full guide: [Asset Browser](https://github.com/Traderain/Wolven-kit/wiki/Asset-Browser)
2. Edit the file in WolvenKit
> Full guide: [Editing Files](https://github.com/Traderain/Wolven-kit/wiki/Editing-Files)
3. Packing the Mod
> Full guide: [The Modding Workflow](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#packing-a-mod-in-wolvenkit) 

## Creating a WolvenKit DLC from the ground-up
0. Getting Started
> Full guide: [Creating a Witcher 3 Mod-Project](https://github.com/Traderain/Wolven-kit/wiki/T2_Creating-a-Witcher-3-Mod-Project)
1. Adding files to your DLC Project
> Full guide: [Asset Browser](https://github.com/Traderain/Wolven-kit/wiki/Asset-Browser)
2. Edit the file in WolvenKit
> Full guide: [Editing Files](https://github.com/Traderain/Wolven-kit/wiki/Editing-Files)
3. Creating a .reddlc in WolvenKit
> Full guide: [Creating Reddlc](https://github.com/Traderain/Wolven-kit/wiki/Creating-reddlc)
4. Packing the Mod
> Full guide: [The Modding Workflow](https://github.com/Traderain/Wolven-kit/wiki/T5_Project-structure#packing-a-mod-in-wolvenkit) 


## Packing a Mod in WolvenKit

