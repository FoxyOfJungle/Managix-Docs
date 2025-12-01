
## Getting started with Managix <!-- {docsify-ignore} -->

This page explains how to easily add Managix to your game.
This quick-start guide requires a basic knowledge of GML and GameMaker.
Estimated setup time: 10 min or less.

> Although Managix can be used to load and save, this quick guide will only show the resource loading part, in order to make it easy for you.

> You can also see the project working in the .yyz example GM project.

</br></br>


## Create a Manager object <!-- {docsify-ignore} -->

You will need an object where all Managix logic will occur.  

In this object, everything related to resources will be managed by it. Texture Groups, Audio Groups, Buffers/game data, External Sprites, 3D Models, etc.  

It is recommended that this object be one of the first objects to be created in the game.  

> Tip: It can be an object called obj_data_manager. For example:

![Quickstart](/../images/QuickStart_0.png)


### Persistent

Make sure object persistence is enabled, so Managix will not be destroyed when changing rooms.  
Managix will be responsible for loading/saving resources whenever you want, so it always needs to exist. Don't worry, Managix won't use any of the CPU if it's not in use.

![Quickstart](/../images/QuickStart_1.png)


### Create Event

Add a **Create Event** to the object if it doesn't exist

![Quickstart](/../images/QuickStart_2.gif)

</br></br>

## Classes <!-- {docsify-ignore} -->

First of all, you need to know that Managix has 4 types of main classes, one of which is optional:  

<ul class="a">
    <li>Manager</li>
    <li>Resource</li>
    <li>Group</li>
    <li>Job</li>
    <li>Event (optional)</li>
</ul>

### Managix Manager

It is the main system, responsible for managing the loading of Resources. It is recommended to create just one for the entire game.

Just write this in Create Event of the `obj_data_manager` object:
```gml
manager = new Managix_Manager();
```

You will also need to add three more events to `obj_data_manager`, and write the following codes:

```gml
// Step Event:
manager.Run();

// Async - Save/Load:
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.SAVE_LOAD);

// Async - Image Loaded:
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.IMAGE_LOADED);
```

<br>



### Resource

It's literally anything you want to load.
It can be a: Texture Group, Audio Group, External Sprite, Buffer (file) and Zip file.

![Quickstart](/../images/doge.png)
Let's load this doge above. :)

You can create a Resource this way:
```gml
var resource = new Managix_Resource("doge", {path: "Textures/doge.png"});
```
> Resources must be in a Group (read the documentation to understand)...

In the example above, we are creating a resource for an external sprite (doge.png).  
This sprite is in the [Included Files](https://manual.gamemaker.io/monthly/en/Settings/Included_Files.htm), so that's why it has a small path.

The resource has a `name`, and this is what will be used to reference this resource later.  
The second argument is the `parameters`. They will be used by the resource. In the case of the sprite, we are sending a variable with its path.

_More info:_ [Managix_Resource()](./pages/scripting/functions_list.md?id=managix_resource)  

<br>



### Group

A Group is like a "virtual folder" where you will add Resources inside. They exist to better organize game resources as well as facilitate memory management.

![Quickstart](/../images/Demonstration1.png)

Let's create a group and add our doge and other resources inside it.

Before that, we need to create a struct variable where our sprites will be stored, for example:
```gml
global.GameSprites = {};
```

And now we create the `Group` and add our doge sprite:

```gml
level1_SpritesGroup = new Managix_Group("level1_sprites", global.GameSprites, undefined);
level1_SpritesGroup.AddResource(new Managix_Resource("doge", {path: "Textures/doge.png"}));
```

Where it says `undefined` it's the `Job`, and we'll talk about it below.

_More info:_ [Managix_Group()](./pages/scripting/functions_list.md?id=managix_group)  

<br>



### Job

The `Job` defines the behavior of processing (saving, loading or unloading) each `Resource` from memory.  

You can create your own `Job`, where you define the functions to be executed for each `Resource` (see documentation), or use presets, to make it easier.  

```gml
global.ManagixDefaultAsyncLoadJobs.<name>
global.ManagixDefaultAsyncSaveJobs.<name>
```
Then it will look like this:
```gml
level1_SpritesGroup = new Managix_Group("level1_sprites", global.GameSprites, global.ManagixDefaultAsyncLoadJobs.sprites);
```

The `Job` is linked to a `Group`, this way, the Group will load all Resources in the same way, using the Jobs's functions.  

_More info:_ [Managix_Job()](./pages/scripting/functions_list.md?id=managix_job)  

[How to create your own Jobs](./pages/scripting/functions_list.md?id=creating-your-own-job)  

<br><br>




## Loading <!-- {docsify-ignore} -->

Since `Resources` are in `Groups`, you can load the group of resources like this:

```gml
manager.LoadGroups([level1_SpritesGroup]);
```
This will send all Resources in the Group to be loaded asynchronously.  

You can load `Resources` manually too (on-demand) using the following function:
```gml
manager.LoadResource("doge", level1_SpritesGroup);
```
You specify the `name` of the Resource and the `group` the Resource is in. Managix will load it automatically. You can call this at any time, anywhere, and in any room.  

[See: .LoadGroups()](./pages/scripting/functions_list.md?id=loadgroups)  
[See: .LoadResource()](./pages/scripting/functions_list.md?id=loadresource)  



</br></br></br>


## Final Code

So the final code to manage resource loading looked like this:  

Object: `obj_data_manager`  

```gml
// ## Create Event: 
// Create Managix manager
manager = new Managix_Manager();

// Create Group and Add sprites
level1_SpritesGroup = new Managix_Group("level1_sprites", global.GameSprites, undefined);
level1_SpritesGroup.AddResource(new Managix_Resource("doge", {path: "Textures/doge.png"}));


// ## Step Event:
manager.Run();


// ## Async - Save/Load:
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.SAVE_LOAD);

// ## Async - Image Loaded:
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.IMAGE_LOADED);
```


See how to load other types of data into Documentation.  

[See: .AddResource()](./pages/scripting/functions_list.md?id=addresource) 

<br>

And when you want to clear a group from memory, call:
```gml
// Clean resources from "level1_SpritesGroup" group only
manager.CleanMemory(level1_SpritesGroup);

// Or just call without the group, to free all resources from memory.
manager.CleanMemory();
```

## Conclusion

With this, it is enough to load/save resources asynchronously.  

There are **so many more cool features** in Managix, but you need to check the documentation.
