
## Managix Tips <!-- {docsify-ignore} -->

Here are some cool tips when using Managix! :D


### Downscale imported sprites

Managix allows you to downscale imported sprites. You can do this by setting a "resolution" variable to a value other than `1`, in a Group's `onEnterAction` function, and Managix will resize the sprite.

```gml
spritesGroup1 = new Managix_Group("name", outputStruct, job, function(_group) {
    _group.resolution = global.GameSettings.graphics.rendering.mapTexturesResolution;
}, true);
```

This will cause all sprites in that group to be resized. If the value is 1 (default), the resize algorithm is not executed.  

> Note: this obviously only works with the default "sprites" Job.

Another tip is that you can have different groups of sprites, with different scales, using a configuration struct!
Useful for mobile platforms, for VRAM usage optimization.  

<br><br>




### Save and load without being on a loading screen

With the on-demand feature, you can tell Managix to process resources whenever you want:

```gml
manager.LoadResource("character3", charactersModelsGroup, true);
```
See: [LoadResource()](./pages/scripting/functions_list.md?id=loadresource)  

<br><br>



### Many Groups, same Job

You can create several `Groups` that use the same `Job`, this way, Resources will be processed in the same way.

```gml
// Characters
charactersModelsGroup = new Managix_Group("charactersModels", global.GameModels, loadModelsJob,, false, false);
charactersModelsGroup.AddResource(new Managix_Resource("character1", {path: "Models/" + "Character1.kmod", freeze: true}));
charactersModelsGroup.AddResource(new Managix_Resource("character2", {path: "Models/" + "Character2.kmod", freeze: true}));
charactersModelsGroup.AddResource(new Managix_Resource("character3", {path: "Models/" + "Character3.kmod", freeze: true}));

// Accessories
hoverboardsModelsGroup = new Managix_Group("hoverboardsModels", global.GameModels, loadModelsJob,, false, false);
hoverboardsModelsGroup.AddResource(new Managix_Resource("accessory1", {path: "Models/" + "accessory1.kmod", freeze: true}));
hoverboardsModelsGroup.AddResource(new Managix_Resource("accessory2", {path: "Models/" + "accessory2.kmod", freeze: true}));
hoverboardsModelsGroup.AddResource(new Managix_Resource("accessory3", {path: "Models/" + "accessory3.kmod", freeze: true}));
```

<br><br>



### Clean Resources by Group

You can clean Resources by group, just use:
```gml
manager.CleanMemory(charactersModelsGroup);
```

<br><br>



### Execute function when Managix finishes processing Resources

Managix can execute a function after all resources are processed.
You can do this when using `Managix_Events`! See: [Managix_Events](./pages/scripting/functions_list.md?id=managix_events)

```gml
afterLoadAction = function() {
    show_message_async("EVERYTHING PROCESSED yayy");
}

changeRoomsEvents = new Managix_Events(manager);
changeRoomsEvents.Add("rmLevel1", [mapSnowModelsGroup, audioGroups], afterLoadAction);
```

The cool part is that this event function is _only executed once_! which means that if you load on-demand later (add Resources to que queue), the function will not be executed again after loading all resources.

<br><br>

