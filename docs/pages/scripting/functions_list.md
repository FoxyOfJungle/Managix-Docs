
## Managix Functions List <!-- {docsify-ignore} -->

Below are all the functions available in Managix, so you can use.  
Although the topics are separate, they are all linked in some way. Parameters inside brackets are optional.

> Note: All content here is also available using Feather, from GameMaker, offline.

<br>



# Managix_Manager()

`Managix_Manager()` is essentially responsible for processing (loading and unloading) resources from memory.
Generally you will only need 1 for the entire game. It does not need to be destroyed.  

```gml
manager = new Managix_Manager();
```


<br><br>


## .Run()

```gml
.Run();
```
This function runs the Managix system, so that files can be processed and so on.

#### Returns: [Undefined] - N/A

### Example:
```gml
manager.Run();
```
The code above runs the Managix system in the Step Event.

<br><br><br>




## .AsyncLoadCallback()

```gml
.AsyncLoadCallback(_asyncType);
```
This function is responsible for receiving a callback when an asynchronous resource finishes loading. It is essential for asynchronous loading and saving to work.  

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| asyncType | ENUM.MANAGIX_ASYNC_EVENT | The async type to check. Use MANAGIX_ASYNC_EVENT enum. |  

#### Returns: [Undefined] - N/A

### Example:
```gml
// Async event: Save/Load
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.SAVE_LOAD);

// Async event: Image Loaded
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.IMAGE_LOADED);
```
Basically you need to write this into the appropriate asynchronous events.

<br><br><br>




## .LoadGroups()

```gml
.LoadGroups(groupsArray);
```
This function adds all Group resources to the resource processing queue. The order of the Groups array matters, those added first will be processed first.  

Note that if Managix already has resources being processed, the new resources will be added to the end of the queue, being executed after the resources that were already in the queue.  

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| groupsArray | Array | The groups that will be searched for resources. |  

#### Returns: [Undefined] - N/A

### Example:
```gml
manager.LoadGroups([spritesGroup1, spritesGroup2, textureGroup1]);
```
The code above loads 3 previously created groups, adding their resources to the processing queue. Resources in the `spritesGroup1` group are processed first.

<br><br><br>




## .LoadResource()

```gml
.LoadResource(resourceName, [group], [wait])
```
This function adds the Resource to the processing queue (on-demand). Managix will start loading automatically.  

Note that if there are already resources in the queue, the resource will be added to the end of the queue.  

If you reference the resource with it's struct directly, you don't need to reference the group for searching.  

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| resourceName | String,Struct | The resource to enqueue. Can be a struct (Managix_Resource()) or a string (needs a Group for searching). |  
| group | Struct | The Group to search resource. Created with Managix_Group(). |  
| wait | Bool | If true, the resource will not be added to the queue again until it has finished processing. |  



#### Returns: [Undefined] - N/A

### Example:
```gml
manager.LoadResource("character3", charactersModelsGroup, true);
```
The example above adds the resource to the queue just once (even if you run this in the Step Event), until it is loaded.

<br><br><br>




## .CleanMemory()

```gml
.CleanMemory([group], [forced])
```
This function cleans all loaded resources from memory, using their Group's Job's function. It will also delete the resource from the Groups's "outputStruct".  

If the group is not defined, all loaded resources will be cleaned from memory.  

If the group is marked as "Locked", it's resources will not be deleted from memory or outputStruct, unless you set "forced" to true, and everything will be deleted.  


| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| group | Struct,Undefined | If not set, it will clear all Resources, regardless of Group. If set, will filter to delete Resources from the referenced Group. |  
| forced | Bool | If true, it will delete Resources from memory, even if they are "isLocked". |  



#### Returns: [Undefined] - N/A

### Example:
```gml
// Clear all resources:
manager.CleanMemory();

// Clear all resources from "charactersModelsGroup" group (not forced):
manager.CleanMemory(charactersModelsGroup);
```

<br><br><br>




## .Stop()

```gml
.Stop();
```
This function immediately stops the Managix from processing resources (loading, saving, etc), if there are any in the queue.

#### Returns: [Real] - Progress number (0 - 1)

### Example:
```gml
manager.Stop();
```
The code above stops processing resources if there are any in the queue.  

<br><br><br>




## .SetPaused()

```gml
.SetPaused(paused);
```
Pause the Managix Resources loading queue.

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| paused | Bool | If true, the queue processing will pause until you resume it. |  

#### Returns: [Undefined] - N/A

### Example:
```gml
manager.SetPaused(true);
```
The code above permanently pauses the queue, until you set it to false again.

<br><br><br>




## .GetPaused()

```gml
.GetPaused();
```
Returns if the processing queue is paused or not.

#### Returns: [Bool] - true if paused, false if not paused

### Example:
```gml
manager.SetPaused(!manager.GetPaused());
```
The code above toggle between paused and unpaused.

<br><br><br>




## .GetProgress()

```gml
.GetProgress();
```
Returns the normalized processing progress (from 0 to 1, where 1 = all resources processed).

#### Returns: [Real] - Progress number (0 - 1)

### Example:
```gml
var _progress = manager.GetProgress();
```
The above variable receives the loading progress from 0 to 1.

> Tip: You can use lerp() for smoother progress. Example: uiProgress = lerp(uiProgress, _progress, 0.2);

<br><br><br>





# Managix_Resource()

`Managix_Resource()` is the item you want to be processed (loaded or saved), which can be an included file, audio group, texture group, buffer, zip and others.

> Resources must be in a Group! Because the Group has a Job, which is responsible for processing the Resource (see Documentation about Jobs and Groups, to understand).

```gml
resource = new Managix_Resource("name", parametersStruct);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | String | The name used to reference this Resource later. This will be a variable, so never use spaces! |  
| parameters | Struct | Struct responsible for sending variables to the Resource. This struct can be accessed within the Job later. |  

Depending on the type of `Resource` being processed (which is defined by the `Job`), if you are using the standard Managix `Jobs`, there are known variables that you can send to the `Resource`:  

```gml
// For single Sprite:
resource = new Managix_Resource("image1", {path: "Sprites/Image_0.png"});

// For single Buffer:
resource = new Managix_Resource("buffer1", {path: "Test1.zip"});

// For single Audio Group:
resource = new Managix_Resource("AGMusic", {name: AGMusic});

// For single Texture Group:
resource = new Managix_Resource("TGBackgrounds", {name: "TGBackgrounds"});

// For single Zip:
resource = new Managix_Resource("updatePack", {path: "Test1.zip", destination: game_save_id + ""});
```

You can create as many Resources as you want, there really are no limits!  

![Many Resources](/./images/ResourcesEverywhere.jpg)

You can also send additional parameters that are optional:

```
Texture Groups: prefetch
Sprites: subImages, xOffset, yOffset, prefetch (default: true)
Buffers: type (buffer_grow, etc), alignment (1, 4...)
```

> Again, Resources need to be in a Group, so you will create these resources directly within the Group later... See the documentation to understand.

> IMPORTANT: For Texture Groups, you must mark the Texture Group as "Dynamic". In: Tools > Texture Groups > YourGroup > Texture Group Type > Dynamic.

This is the common way:

```gml
spritesGroup.AddResource(new Managix_Resource(...));
```
More about `Groups` below...  

<br><br>





# Managix_Group()

`Managix_Group()` Managix_Group is a class responsible for storing `Resources`. It is useful for loading/saving/cleaning resources per group.  

```gml
group = new Managix_Group(name, outputStruct, job, onEnterAction, isFrozen, isLocked);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | String | The Group name, is used for reference. |  
| isAsync | Bool | If true, you are assuming you are using a Job that uses async functions (for saving or loading). |  
| outputStruct | Struct,Undefined | Struct where the index returned from the Resource is stored. Use this to reference an asset obtained by Resources. |  
| job | Struct | The Job defines the behavior of processing (saving, loading or unloading) each Resource from memory. You can create your own, or use he presets from global.ManagixDefaultLoadJobs. |  
| isFrozen | Bool | If true, the resources can only be loaded once, until it is cleaned up. |  
| isLocked | Bool | If true, resources once processed cannot be cleaned unless a forced memory clean is performed. |  

The group needs an `outputStruct`, which will be responsible for storing the index of the loaded resources (such as sprites, 3d models, buffers, texture groups names, audio groups names and zips). If you _don't_ need to output the resources, you can set it to `undefined`.  

The group _necessarily_ needs a `Job`, as it is responsible for giving behavior/actions for each resource when processing (onLoad, afterLoad, onClean). _More information about Jobs in the documentation_.  

The group also allows you to execute an initial function `onEnterAction`. This function takes the group itself as a parameter, which means you can pass shared settings to all resources.
```gml
// for example, set the imported sprites resolutions to 0.5
backgroundSprites = new Managix_Group("bgSprites", global.GameSprites, global.ManagixDefaultAsyncLoadJobs.sprites, function(_group) {_group.resolution = global.GameSettings.graphics.rendering.mapTexturesResolution;}, true);
```  
As this function is executed upon group loading, it allows you to obtain configurations from a struct, for example.  

And finally, the group allows you to freeze (load only once) and lock (once loaded, cannot be cleaned) resources.  

<br><br>




## .AddResource()

```gml
.AddResource(resource);
```
This function adds a `Managix_Resource()` to the group. You must use the `new` operator.

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| resource | Struct | The resource struct to add. You will use: new Managix_Resource(...). |  

#### Returns: [Struct] - Group struct, so you can nest .AddResource()

### Example:
#### All related to ASYNC loading:

This is the normal way to add resources for loading. It works on all platforms, but in `Consoles` (like Playstation), you _may_ need an alternative when **saving** buffers _(explanation below)_ if you are saving more than one.

```gml
// For single Sprite:
spritesGroup.AddResource(new Managix_Resource("image1", {path: "Sprites/Image_0.png"}));

// For single Buffer:
buffersGroups.AddResource(new Managix_Resource("buffer1", {path: "Test1.zip"}));

// For single Audio Group:
audioGroups.AddResource(new Managix_Resource("AGMusic", {name: AGMusic}));

// For single Texture Group:
textureGroups.AddResource(new Managix_Resource("TGBackgrounds", {name: "TGBackgrounds"}));

// For single Zip:
zipGroups.AddResource(new Managix_Resource("updatePack", {path: "Test1.zip", destination: game_save_id + ""}));
```
<br>

#### Saving many buffers on the Console

If you are targeting exporting to Consoles (like Playstation), one thing you may experience is that if you save `multiple` buffers at the same time, the console UI may appear multiple times. To prevent this from happening, the syntax changes a little. Check out the example below:

Saving many Buffers:
```gml
// 1 - Create "save group" with `buffersMultiple` Job.
// You just need to do this once, like in the Create Event of obj_data_manager - where Managix_Manager is.
// Note that you don't need an "outputStruct" here! (not relevant...)
saveGroup = new Managix_Group("SaveData",, global.ManagixDefaultAsyncSaveJobs.buffersMultiple);


// 2 - When saving... (any place), create buffers and write your game data (simple test here)
buffer1 = buffer_create(0, buffer_grow, 1);
repeat(1000000) buffer_write(buffer1, buffer_f32, 1000);
buffer2 = buffer_create(0, buffer_grow, 1);
repeat(1000000) buffer_write(buffer2, buffer_f32, 1000);
buffer3 = buffer_create(0, buffer_grow, 1);
repeat(1000000) buffer_write(buffer3, buffer_f32, 1000);

// 3 - Send the buffers to the Managix's processing queue.
// Make sure to remove all resources from the group, because we are saving new stuff
saveGroup.RemoveAllResources();
// Add a new "save pack", with all buffers
// We are saving to the slot 0 here
// If you want more slots, add more resources to the saveGroup!
saveGroup.AddResource(new Managix_Resource("saveSlot0", {
	showDialog : false, // If set to true, when you save or load GameMaker will show the System UI, otherwise it will do a quicksave/quickload with no UI shown. You normally only need this if you're supporting multiple save slots to allow the user to pick a slot, but if you just support one slot per user, set this to false.
	savePadIndex : 0, // For this option you would specify the pad index of the player who is saving or loading and the system will write data to and read data from this player's save folder.
	folderName : "GameData", // The place where save files will be stored.
	slotTitle : "GAME", // Is shown to the user when managing their save data in the OS. This is only important when saving data, not when loading again.
	slotSubTitle : "GAME Save Data",
	buffers : [
		{
			buffer : buffer1,
			path : "buffer1.sav",
		},
		{
			buffer : buffer2,
			path : "buffer2.sav",
		},
		{
			buffer : buffer3,
			path : "buffer3.sav",
		},
	],
}));

// 4 - Send the saving group to the Managix processing queue. So all buffers will be safely saved on the memory.
manager.LoadGroups([saveGroup]);
```

#### Loading many buffers on Consoles

This is a safe way to load multiple buffers on Consoles (like Playstation) without showing the UI multiple times. I couldn't test it to see if it's really necessary, but this works and is available on Managix.

```gml
// 1 - Where we will store our loaded buffers
loadedBuffers = {};

// 2 - Create "load group" with `buffersMultiple` Job.
// You just need to do this once, like in the Create Event of obj_data_manager - where Managix_Manager is.
loadGroup = new Managix_Group("LoadData", loadedBuffers, global.ManagixDefaultAsyncLoadJobs.buffersMultiple);
loadGroup.AddResource(new Managix_Resource("", {
	showDialog : false,
	savePadIndex : 0,
	folderName : "GameData",
	slotTitle : "GAME",
	slotSubTitle : "GAME Load Data",
	afterLoad : function() {
		// get and read or buffers here
		show_debug_message(other.loadedBuffers);
	},
	buffers : [
		{
			name : "buffer1",
			path : "buffer1.sav",
		},
		{
			name : "buffer2",
			path : "buffer2.sav",
		},
		{
			name : "buffer3",
			path : "buffer3.sav",
		},
	],
}));

// 3 - Send the loading group to the Managix processing queue. So all buffers will be safely loaded from disk.
manager.LoadGroups([loadGroup]);
```

> Note: when saving and loading this way, it's recommended to use the same folderName.

<br><br><br>




## .RemoveResource()

```gml
.RemoveResource(name);
```
Removes a Resource from the Group.

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | String | The Resource name to remove from the group. |  

#### Returns: [Undefined] - N/A

### Example:
```gml
spritesGroup.RemoveResource("sprite1");
```
The code above removes the "sprite1" Resource from the Group.

<br><br><br>




## .RemoveAllResources()

```gml
.RemoveAllResources();
```
Removes all Resources from the Group.

#### Returns: [Undefined] - N/A

### Example:
```gml
spritesGroup.RemoveAllResources();
```
The code above removes all Resources from the Group.

<br><br><br>





# Managix_Job()

`Managix_Job()` defines the behavior of processing (saving, loading or unloading) each Resource from memory.  

```gml
job = new Managix_Job(resourcesType, isAsync, actionOnProcess, actionAfterProcess, actionOnClean);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| resourceType | Enum.MANAGIX_RESOURCE_TYPE | The type of Resource to be managed. |  
| isAsync | Bool | If true, you are assuming you are using a Job that uses async functions (for saving or loading). |  
| actionOnProcess | Function,Undefined | Function executed when processing the Resource. Used to load and save things. It receives the "resource" struct as a parameter, which you can define "asyncId" or "data" in the struct. |  
| actionAfterProcess | Function,Undefined | Function that is executed after Resource process. Useful for reading async buffers. |  
| actionOnClean | Function,Undefined | Function that is executed when cleaning Resource from memory. Tip: Delete stuff defined by "data" variabled. |  

<br>

`Jobs` are always associated with a `Group`. Without the `Job`, the group's resources **cannot be processed**, because _there will be no actions to perform_.  

You can create your own `Jobs`, which allows you to define the way something can be processed, for example, when loading 3D models _(tutorial below)_.  

Or you can simply use the templates that Managix provides to make it easier, using the global variables:

#### Using default Jobs

```gml
// For async loading
global.ManagixDefaultAsyncLoadJobs.sprites
global.ManagixDefaultAsyncLoadJobs.audioGroups
global.ManagixDefaultAsyncLoadJobs.textureGroups
global.ManagixDefaultAsyncLoadJobs.zip
global.ManagixDefaultAsyncLoadJobs.buffers
global.ManagixDefaultAsyncLoadJobs.buffersMultiple

// For async saving
global.ManagixDefaultAsyncSaveJobs.buffers
global.ManagixDefaultAsyncSaveJobs.buffersMultiple
```

#### Creating your own Job

Creating a Job is easy. Let's create one to load 3D models using a function from some framework.  

The first thing you need to know is that all functions receive a `resource` parameter, which is the current resource being processed. Which means you can create and receive variables along the way.  

In general, you will only need to access and manipulate the following Managix_Resource variables:

<ul class="a">
    <li>data >> Useful for creating buffers, data etc;</li>
	<li>asyncId >> Useful for setting the async id, after calling an asynchronous function such as buffer_load_async();</li>
	<li>index >> Useful for defining or accessing the asset that will be used by the outputStruct later. You can use this to free from memory  in the onClean method.</li>
</ul>




```gml
// [not part of Managix]
modelLoader = new Flame_ModelLoader();

// Create Job to load models
loadModelsJob = new Managix_Job(MANAGIX_RESOURCE_TYPE.BUFFER, true,
	function(_resource) { // _resource is a STRUCT
		// on current resource load
		// the data will be a buffer
		_resource.data = buffer_create(1, buffer_grow, 1);
		_resource.asyncId = buffer_load_async(_resource.data, _resource.parameters.path, 0, -1);
		return (_resource.asyncId < 0); // return true if failed
	},
	
	function(_resource) {
		// after current resource load
		// use this to read the contents of the buffer (since it can only do so after it has 100% loaded)
		// this index will be returned to Group's outputStruct
		_resource.index = modelLoader.LoadKmodModel(_resource.data, _resource.parameters.freeze); // data is the buffer
		return (_resource.index == undefined); // return true if failed
	},
	
	function(_resource) {
		// on clean (delete asset from game memory)
		modelLoader.UnloadKmodModel(_resource.index);
		//if (buffer_exists(_resource.data)) buffer_delete(_resource.data);
		// in the case of kmod, no need to delete the buffer... it is already deleted when loading the kmod. So UnloadKmodModel() function only deletes the vertex buffers.
	}
);


```

> Jobs can be used for literally anything, mostly related to saving and loading things.

<br><br><br>





# Managix_Events()

`Managix_Events()` is used to organize the execution of `Groups` in certain situations, such as when changing rooms (for example).  

> Events are useful when you don't want to load everything on-demand, but want to load everything before entering the level and ensure that everything will be loaded there before going to the level. 

> This is the moment when you can create a UI with a loading bar. :)

Creating Managix events:
```gml
events = new Managix_Events(managixManager);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | Struct | The Managix instances returned by Managix_Manager(). |  

It is necessary to pass the manager, as this class will access its methods for loading Groups.



#### Load Resources (from Groups) in specific rooms

```gml
// Create a variable that will be the room we will go to after loading the resources
targetRoom = undefined;

// Create a load function (call this when you want to go to a room)
roomGotoAfterLoad = function(_room) {
	// set target room index
	targetRoom = _room;

	// load event based on room name
	var _roomName = room_get_name(targetRoom);
	if (_roomName != undefined) {
		// WE RECOMMEND GOING TO AN EMPTY ROOM BEFORE LOADING (explanations below)
		room_goto(rmLoadData);
		// clean all resources from memory
		manager.CleanMemory();
		// start loading Event with many Groups
		changeRoomsEvents.Load(_roomName);
	} else {
		manager.CleanMemory();
		show_message_async("NO EVENT TO LOAD!");
	}
}

// callback to be executed after Managix fully loaded
afterLoadAction = function() {
	if (targetRoom != undefined) {
		room_goto(targetRoom);
		gc_collect();
	}
}

// Create "change room" events (this is done after defining the functions, since we need to reference them)
changeRoomsEvents = new Managix_Events(manager);
changeRoomsEvents.Add("rmLevel1", [mapSnowModelsGroup, audioGroups], afterLoadAction);
changeRoomsEvents.Add("rmLevel2", [charactersModelsGroup, hoverboardsModelsGroup], afterLoadAction);
```

As you can see, we define the groups to be loaded, depending on the room.  

> Tip: Again, we particularly recommend going to an empty room before start loading, as the memory will be cleaned, and this will cause the resource indexes to be removed. And stuff that are accessing the outputStruct (e.g. global variable) will cause errors. This also allows you to prioritize loading performance.

<br><br><br>




## .Add()

```gml
.Add(name, groups, [queueEndCallback]);
```
Adds an event.

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | String | The event name to add. Tip: can be the room name. |  
| groups | Array | Array of Managix_Group() Groups that will be used to load Resources by Managix, when the event is called. |  
| queueEndCallback | Function,Undefined | Function that will be sent to Managix, which will be executed after all Resources are processed. |  

> One thing to note is that the queueEndCallback function is only sent to Managix when you use events.Load(). And then Managix automatically removes this function after calling, which means it no longer runs after you add more resources to the queue (like when loading on-demand).

#### Returns: [Self] - Managix_Events struct instance

### Example:
```gml
changeRoomsEvents.Add("rmLevel1", [mapSnowModelsGroup, audioGroups], afterLoadAction);
```
The code above adds an event called `rmLevel1` to the events. This event has two groups to be loaded: `mapSnowModelsGroup` and `audioGroups`.
Loading the event will make Managix load these groups.  

After loading these groups, Managix will execute the `afterLoadAction` function and then never execute it again unless you load the event again.  

<br><br><br>




## .Load()

```gml
.Load(name);
```
Makes Managix load the groups from the selected event.

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| name | String | The event name to access. |  


#### Returns: [Undefined] - N/A

### Example:
```gml
changeRoomsEvents.Load("rmLevel1");
```
The code above will access the `rmLevel1` event and send Resources from the Groups for Managix to start processing.

<br><br><br>

