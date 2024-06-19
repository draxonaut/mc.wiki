# Server Overview

The following is an overview of the features of our server.

# Mods
Several performance and quality-of-life mods are included.

### [BlueMap](https://bluemap.bluecolored.de/)

View the BlueMap in your browser by adding `:8880` to the server address.

### [Cycle Paintings](https://modrinth.com/mod/cycle-paintings)

Easily cycle through placed paintings by right-clicking them with another painting in hand.

### [Set Home](https://modrinth.com/mod/cyansethome)

Set a home with `/sethome <name>`, and teleport to your home with `/home <name>` (you need to type the name in order for it to work). The maximum number of homes per player is 1.

### [Silence Mobs](https://modrinth.com/mod/silence-mobs)

With a stick in your hand, use the `/silencestick` command to create the Silence Stick, and **LEFT**-click on mobs to silence them.

### [Toggle Item Frames](https://modrinth.com/mod/toggle-item-frames/)

**Sneak + Right Click** with an _empty hand_ to toggle the visibility of an item frame.

### [Tree Harvester](https://modrinth.com/mod/tree-harvester/version/1.21.0-8.9-fabric+forge+neo)

Shift + mine to harvest the entire tree.

### Server Performance Mods and Features
* [Chunky](https://modrinth.com/plugin/chunky)
* [Discord Integration](https://modrinth.com/plugin/dcintegration)
* [Ferrite Core](https://modrinth.com/mod/ferrite-core)
* [Head Name Fix](https://modrinth.com/mod/headfix)
* [Lithium](https://modrinth.com/mod/lithium)
* [Mob Heads](https://modrinth.com/mod/just-mob-heads)

### Libraries/API
* [Cloth Config](https://modrinth.com/mod/cloth-config)
* [Collective](https://modrinth.com/mod/collective)
* [CyanLib](https://modrinth.com/mod/cyanlib)
* [Fabric API](https://modrinth.com/mod/fabric-api)

# Custom Features
There are some additions, outside of mods, included to enhance the Vanilla experience.

## Resource Packs

We are using a server resource pack to support [CustomModelData](#custom-roleplay-data). You will be prompted to download the pack when joining the server, however for reference, the most up-to-date Resource Pack will be contained in [this](https://github.com/draxonaut/mc/blob/main/ServerTweaks-1.0.0.zip) repository, and can be downloaded by clicking `View raw`.

![image](https://github.com/draxonaut/mc/assets/172828391/029e3168-a92b-4eb6-8acb-9b30a92a688c)

I can also add custom paintings to the pack. Please send me directly any images you would like added.


## Data Packs

### [Armor Statues](https://www.curseforge.com/minecraft/customization/armor-statues-datapack)

This datapack allows you to manipulate armor stands in lots of creative ways!

![image](https://github.com/draxonaut/mc/assets/172828391/0ba91df1-e5f2-48eb-be6b-a304dd2ce876)

To do this, obtain a **book and quill**, write whatever you want to in it, click _Sign_, and type `Statues` as the title. Then, click _Sign and Close_ and you should obtain an enchanted book called "Statues v2.12". This process is also shown [in this video](https://www.youtube.com/watch?v=nV9-_RacnoI&t=144s).

You can also check out a comprehensive [tutorial video](https://www.youtube.com/watch?v=nV9-_RacnoI) for more information.

### [Player Heads](https://modrinth.com/datapack/players-drop-heads)

Players will drop their head when killed by another player. Mob heads drop too.



### [Custom Roleplay Data](https://www.curseforge.com/minecraft/customization/custom-roleplay-data-datapack)

With this, you are able to create and use custom models on the server! This includes blocks, items, armour and more.

![image](https://github.com/draxonaut/mc/assets/172828391/fa0888da-ed94-4eaa-9076-703114b86ba4)

You can view a list of the current CustomModelData variants [on this page](https://github.com/draxonaut/mc/wiki/CustomModelData-Index).

You can create your own models using [Blockbench](https://www.blockbench.net/) in their web app or desktop program. Check out a [tutorial video here](https://www.youtube.com/watch?v=Cw8PPPEl_IQ) for more information. Once you have created and textured your model, send me the corresponding `model.json` and `model.png` files, and I will add them to the server.

To use this feature, hold the item you wish to modify and use the following command (replacing **#** with the number you want):

```
trigger CustomModelData set #
```