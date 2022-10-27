# BounceStyles
A quick rundown;<br>
BounceStyles is our mod for making costumes/additional player customisation items using custom GeckoLib Armor models. if some of these words mean nothing to you, don't worry as I'll explain anything necessary as it becomes relevant.
<br><br>
## Modelling<br>
First things first is making our model. We'll be using **[Blockbench](https://www.blockbench.net/)**, and the **[GeckoLib animation plugin](https://www.blockbench.net/plugins/animation_utils)** for it.<br>
We make a new Geckolib Animated Model, and change it's Geckolib Properites to Armor.<br>
![](https://i.imgur.com/4QokEMb.png)<br><br>
This will give us a template to work with, as well as the necessary parent bones for us to work on.<br>
Some important things to note about creating your models:<br>
* While you can delete the "dontTouch" cubes if you really don't want the reference, the existing bones must remain otherwise the model will not function. i.e. bipedHead, armorHead, bipedBody, armorBody etc.<br>
* A good practice, especially if you wish to animate parts of your model, is to make sure all your cubes are at least within their own bone child under the relevant armor bone. If you only animate the armor bone, the animation will not be applied in game. (See below for an example of how to properly structure your bones)
![](https://i.imgur.com/HrVAmBl.png)
## Exporting<br>
_(This section may be simplified once I work on a Blockbench plugin, but for now I'll guide you through the regular export process)<br>_
When we export, we'll need to export two-to-three things (depending on if you made animations).
1. The Model
2. The Texture
3. The Animation (if applicable)  
  
To export our model, we simply export it through Blockbench under File->Export->Export GeckoLib Model  

![](https://i.imgur.com/yRT66Up.png)

Name your model file whatever you like, **just make sure it's all lower case**. I recommend ending the file in ".geo.json", and keeping the name the same across each file, as this will make importing simpler, but the import process also has options if you want to change up your naming scheme between files.  
  
Saving the texture is as simple as clicking the save button next to your texture.  

![](https://i.imgur.com/5ORmqoF.png)  
  
Finally, if you made any animations, make sure to export these under Animation->Export Animations... (and choose which animations you wish to export), which follow the same rules/tips as models. These files I recommend ending with ".animation.json".  

![](https://i.imgur.com/Zod1KYV.png)  
  
## Importing into BounceStyles  
In order to get our outfit pieces into the game, we need to do two things: Registering the pieces of your model into BounceStyles through the styles json files, and providing your models, textures, and animations through resource pack(s).  
  
### Registering  
To register our outfit pieces, we need to modify the relevant json files within the `minecraft/styles` folder. For example, if our model contains a Hat we wish to register, we need to register that in `Hats.json`, and the same goes for Body, Legs, and Feet.   
  
I'll provide an entry template that shows all options available for an item, however only `name` is required. The rest will be automatically assumed using `name` if they aren't present. For example, if we register a Head item with the name `my_model`, BounceStyles will assume the model is found in `assets/bounce_styles/geo/my_model.geo.json`, and will register it as `bounce_styles:my_model_head` in-game.  
  
```
  {
    "name": "my_model",
    "model_id": "my_namespace:geo/my_item_model.geo.json",
    "texture_id": "my_namespace:textures/my_textures/my_item_texture.png",
    "animation_id": "my_namespace:animations/my_item_animations/my_item.animation.json",
    "animations": {
      "idle": "idle_anim"
    }
  }
```
  
### Resource Packs  
Structuring your resources is important. You can use any namespace you like (for example: Minecraft's namespace is `minecraft`, so it's resources fall under `assets/minecraft/`). By default, BounceStyles assumes your resources use the `bounce_styles` namespace. If you wish to use your own, you will need to specify this when we get to registering our items.  

Also make sure you follow these rules with your assets:
* Make sure your models are inside `assets/namespace/geo`
* Make sure your textures are inside `assets/namespace/textures`
* Make sure your animations are inside `assets/namespace/animations`  
  
![](https://i.imgur.com/tsSW92B.png)

Additionally, if you wish to give your item it's own Item Model, you can do so under the `bounce_styles` namespace. So with the `my_item` Hat Item example, we can make an item model under `assets/bounce_styles/models/item/my_item_head.json`.