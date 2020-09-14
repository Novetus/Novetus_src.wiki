# Loading custom local assets into Studio
In this tutorial, we will learn how to load custom assets, such as textures, sounds, and meshes into Studio.

## Installing custom assets
First, open your Novetus installation folder. A quick way to access it is by going over to the "MAPS" tab in the Novetus Launcher and clicking the "Open Maps Folder" button, then navigating to the main folder.

![The button.](https://github.com/Novetus/Novetus_src/raw/master/wiki/openmaps.png)

Then, open the "shareddata" folder. You should see these contents.

![The shareddata folder.](https://github.com/Novetus/Novetus_src/raw/master/wiki/shareddata.png)

You can create a new folder and put your contents in that, or you can use one of the provided folders. Copy or cut the contents you wish to add and paste it into the folder you wish.

## Loading custom assets in Studio.

In Studio, create anything you need, be it a Sound, Texture, or Mesh, by going to Insert, then Object.
Please note that in 2007, you have to input the name of the item you wish to insert. In newer clients, this is simplified with a menu that allows you to select the items you want. Then, type in or select/ "Decal", "Texture", "Sound", "or "SpecialMesh". I'm going to insert a Part in 2008M with a SpecialMesh for this tutorial.

![2007 b like.](https://github.com/Novetus/Novetus_src/raw/master/wiki/2007contentloader.png)
![that's better.](https://github.com/Novetus/Novetus_src/raw/master/wiki/newerclientsloader.png)

If you wish to use a SpecialMesh, please note that they require you to set the type to FileMesh. Do this or your mesh will not load.

![SELECT THIS.](https://github.com/Novetus/Novetus_src/raw/master/wiki/SELECTTHIS.png)

With other items, this is mush simpler.

To load up your item, go to the "Id" setting and input the following:
`rbxasset://../../../shareddata/<PATH IN THE FOLDER TO YOUR ITEM>`

For example, here's the Pistol from Rise of the Killbots.
`rbxasset://../../../shareddata/RiseOfTheKillbots/fonts/pistol.mesh`

If you see or hear your item, you are done!

![Compleete](https://github.com/Novetus/Novetus_src/raw/master/wiki/tutorialcomplete.png)