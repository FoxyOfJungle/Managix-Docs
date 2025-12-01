
## Managix Enumerators <!-- {docsify-ignore} -->

The enums below are used to differentiate the type of asynchronous event returned from the object's "async" event:

```gml
enum MANAGIX_ASYNC_EVENT {
	SAVE_LOAD,
	IMAGE_LOADED,
}

// Example: In the Async/Load event:
manager.AsyncLoadCallback(MANAGIX_ASYNC_EVENT.SAVE_LOAD);
```


The enums below are used to differentiate the type of resource being processed with the Job:
```gml
enum MANAGIX_RESOURCE_TYPE {
	UNDEFINED,
	SPRITE,
	AUDIO_GROUP,
	TEXTURE_GROUP,
	BUFFER,
	ZIP,
}

// Example: When creating a Job:
loadModelsJob = new Managix_Job(MANAGIX_RESOURCE_TYPE.BUFFER, ...);
```

