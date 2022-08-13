This page will walk through the entire process of porting a pre-existing weapon model into Monster Hunter Rise. This guide does _not_ go through the processes of creating a model or creating textures, only utilizing pre-existing assets to import into Monster Hunter Rise.

For this example, I will be importing the Gaoren Cleaver from Monster Hunter Online. Credits go to **NackDN** for extracting the model and textures from the game and further credits can be found [here](https://docs.google.com/document/d/1vzqraZ0qZboOCJJLqvnFOvZqNA__KQN_sWF7LT40hhY/edit#heading=h.rpchm0vq3die).

# Importing and Exporting the Model
Begin by downloading [Blender 2.93 LTS](https://www.blender.org/download/lts/2-93/) and [NSACloud's RE-Mesh Blender Wrapper](https://github.com/NSACloud/Blender-RE-Mesh-Noesis-Wrapper), following the instructions on the page to install it and its requirements. Other versions of Blender released since 2.93 can work, but you will need to install the proper FBX patch for that version.

Import a MHR .mesh by clicking the File button in the top left, then hovering over Import, and then selecting RE Mesh.
![](https://i.imgur.com/noupcBF.png)

Once you have the MHR model imported, import your own model and adjust it to match the proportions of the model you are replacing (quick Blender shortcuts-- G to translate/move the model, R to rotate the model, S to scale the model, pressing any of them then pressing X, Y, or Z will lock that transformation to the aforementioned axis).
![](https://i.imgur.com/zn2ZUMt.png)

Now, you will need to give the model weights. Aside from Switch Axe and Charge Blade, weapon weighting is often simple, as it is generally weighted only to one bone. To quickly weight a model, go into Weight Painting mode, select Weight Gradient from the menu on the left side of the screen, and then just begin a gradient in the direction away from your model. This will give the whole model the maximum value for your weight as it is set on the side menu (defaults to 1.0).
![](https://i.imgur.com/Jc7r2td.png)

Now, you will want to rename your mesh to the same name as the Rise mesh, and then delete the Rise mesh (but not the armature!). After that, you will need to parent your mesh to the Rise armature by selecting your mesh, then selecting the Rise armature while holding Control, and pressing Control+P and selecting "Armature Deform".
![](https://i.imgur.com/cuHsspp.png)

At this point, the model is ready for exporting.


FAQ:
* The exporter won't export my model! - Open the console by clicking on Window->Toggle System Console. The exporter will have output an error message detailing what you need to do to fix the issue it has with your model.

# Setting up the Textures

I will be using Photoshop for this guide, but it should not be too hard to follow along using the [MHW Paint.net guide](https://github.com/Ezekial711/MonsterHunterWorldModding/wiki/Textures-with-Paint.NET).

You will need to save your textures in .dds format, either through Paint.net, Photoshop, or Gimp. Additionally, Photoshop users will need to install a [plugin](https://software.intel.com/content/www/us/en/develop/articles/intel-texture-works-plugin.html) to be able to open and save .dds textures.

Monster Hunter Rise uses many different types of textures, but there are two main textures that almost every model has: ALBD and NRMR/NRRT.

ALBD textures are your standard diffuse textures, with dielectric attached. They define the color of the model, while dielectric acts as the inverse of metallic in this game where higher values will lead to less metallic. This is the diffuse of the model I am importing. All (non-Switch) ALBD are saved as BC7 textures, as they have the widest range of transparency among the compression types.

![](https://i.imgur.com/IQLPSMs.png)

NRMR textures are your normal maps. They describe the surface of the model, in a way that doesn't require editing the model itself. NRMR uses a standard 3-channel normal map, while the alpha channel contains the roughness map which controls whether it should be shiny or matte. The higher the value is in the roughness map, the more matte the section becomes. 

NRRT are a variation on NRMR which feature an alternate channel layout. Red becomes the roughness map, green holds the Y-channel of the normal map, and the alpha channel holds the X-channel of the normal map. Blue stores translucency information where higher values will allow light to pass through the model, while lower values will block light. The Z-channel information goes unused within NRRT, as the game will auto-calculate this from the X and Y channels.

Whether or not a material uses NRMR or NRRT can be adjusted within the material parameters, discussed further below.

![NRMR and NRRT examples.](https://i.imgur.com/zJOxOGY.png)

Aside from these two main textures, there are several other types of textures:
* ALP, or alpha maps - these are grayscale textures that handle transparency for meshes, although transparency flags must be enabled on the material for it to work properly
* EMI/DEMI, or emission maps - these show where (and occasionally, how) a model should emit light. It should be noted that in order for emission to fade in and out, an alpha channel with a pattern (usually a simple black-to-white-to-black gradient) must be present on the EMI. Usually saved with BC7
* WEMI/SEM, or weapon emission maps - for weapons only, these show where a Long Sword should apply spirit level colors, show where a Gunlance should emit while on Wyvernfire cooldown, show the indicator for a Charge Blade's current phial charge on the model, and where to emit light based on the Kinsect type on an Insect Glaive. On these three models, WEMI will often also act as an emission map on RGB, and the WEMI control will be in the alpha channel (this can also be adjusted within material parameters). Often saved with BC7
* FVM, or fur maps - these are used by the rendering engine to create a fur-like appearance in-game. The blue channel is the intensity of the fur effect on the area, while red and green are directional-controls.
* FX - this texture is effectively three in one. The red channel controls the application of specular film, which changes how light hits that portion of the model. The green channel controls the application of cubemaps and panorama maps. The blue channel controls wave emission, with darker portions of the texture emitting first then gradually growing up to the white portions of the texture when wave emission is enabled.
* HDR - this is a cubemap, a texture consisting of 6 smaller textures that form a box in order to reflect those images off of the mesh.
* CMM - present only on Rampage weapons, these control the pigmentation of those weapons.

Once you have your textures saved, download [MHR Tex Chopper](https://github.com/AsteriskAmpersand/MHR_Tex_Chopper/releases) and drop all of your textures into it. There should now be an equivalent .tex for each .dds you selected. Make sure to add the appropriate extension to each file (for Rise, .28)

# Materials and Folder Setup

While working on the mod itself, I would recommend the use of the [FirstNatives plugin](https://www.nexusmods.com/monsterhunterrise/mods/848) in order to rapidly prototype changes without having to close the game.

We're going to go ahead and set up our folders before working on the material, as there are some specifics that will save you some headache later.
First, navigate to your mod directory. Then, should it not already be present, make a new folder named "natives". Inside that folder, make another folder named "stm". From there, you will need to make three more folders. First, one for all weapons ("weapon"), then inside it one for the weapon type (in my case, "GreatSword"). Finally inside that one, you need to make a folder for the specific weapon you are replacing ("G_Swd056").

Now, go back to the weapon type folder. You'll want to make another folder. The name for this folder should relate to your mod (in my case, "GaorenCleaver"). This is the folder that is going to house your textures, for reasons I'll discuss later.

Copy your .mod3 into the "mod" folder you made earlier, and then copy your textures into your new texture folder. Then make a copy of the .mrl3 present in the original weapon's files and move it into the "mod" folder.

Download AsteriskAmpersand's [Cras-T Material Editor](https://github.com/AsteriskAmpersand/Material-Editing/releases) and drag the .mrl3 into it. You will be met with a similar screen to this.

![](https://i.imgur.com/m24KCDo.png)

The first thing to talk about is the middle box. These are the actual **materials** present on the mrl3. The Library to the far left makes copies of materials within mrl3 that are added to it. You can then open one of these mrl3 and drag a material to your opened one to add it into your mrl3 (which I will be doing, since I will be using this weapon for another guide).

The box to the left of the materials are the **resources**. They are the paths to the texture files that the mrl3 should load. This is why I recommended you make a separate folder for textures. By moving them out of the weapon folder, weapon mods can be easily moved from one weapon model to another. You can double-click on a resource to rename it, right-click to delete it or add new resources, and you can use the Global Replace to replace all instances of a line of text ("wp/ham/ham031/ham031_") with your own ("wp/ham/ZenobiaGreatAxe/ZenobiaGreataxe"). Right-clicking also gives you the option to repoint a resource, which gets into the next subject.

The box to the right of the materials are the **resource bindings**. They define what texture should be used for what purpose. If you do not want a binding to be used, just bind it to a null texture (normally null_black, but certain bindings require special ones, such as null_RMT and null_NM).

It is very important you **do not mess with the sampler bindings**. Doing so will often lead to the entire file being broken, requiring you to restart the process.

The final major thing to talk about are the material parameters. There are two sets of parameters, the unknown parameters (on top) and the material parameters (on bottom). 

The unknown parameters are not relevant very often, however they are capable of interesting things. The most notable use for them is the fifth parameter from the left on the top row. It controls the ability to use transparency from textures, set it to 7 for best results.

The material parameters often directly influence the bindings in some way. Notable ones:
* fEmissiveMapFactor_uiColor - controls both emission brightness and emission color (use ratios to figure out exact colors if needed)
* fMetallic, fRoughness, fSpecular, fSubSurfaceBlend, fTranslucency - controls whether to apply the aforementioned effects. Normally, keep the first 3 at 1 and the latter 2 at 0
* fAnimEmitMin, fAnimEmitSpeed - the minimum value for animated emission (set to 1 by default, disabling it) and the speed of animated emission
* fAnimEmitWave, bUseWaveEmit - the latter enables wave emission, which reads the blue channel of the XM to make a "moving" emission effect, fAnimEmitWave is a count of how many waves should be sent in one cycle
* fFurParam_uiUNorm - a set of four parameters that affect the application of fur based on the FurMap and FurVelocityMap bindings
* fFilmThickness, fFilmIOR - the former applies the specular film to the areas specified by the red channel of the XM, while the latter determines the index of reflection for the film, changing how it reflects light (normally represented by a change of color in that section).
* fRefraction_uiSNorm - applies refraction to the model based on the green channel of the XM map and the Panorama map

After you have made all of the changes you need, you are ready to save the mrl3. Press on the File button in the top left corner, and then hit Save. You are now ready to test your model in-game.

![](https://i.imgur.com/rmKrDT6.jpg)