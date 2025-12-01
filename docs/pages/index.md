
<!-- <img class="w-8/8 flex justify-center items-center mx-auto" src="./images/PostProcessingFX_Logo.png" alt="Post-Processing FX a" /> -->
![Post-Processing FX](./images/Managix_Logo.png ":no-zoom")

<center>The most powerful memory and resource manager available for GameMaker, for games.</center>
<center>Developed and maintained by FoxyOfJungle.</center>

<p align="center">
    Get it on: <a href="https://foxyofjungle.itch.io/managix-async-loading-files">Itch.io</a> | <a href="https://marketplace.yoyogames.com/assets/10916/managix">Marketplace (soon)</a>
</p>

## Introduction

One of the biggest problems in unoptimized games is the lack of memory optimization, which can make your game crash, especially on mobile platforms and consoles, with limited hardware.

Managix is a modern, wide-use asynchronous memory manager that aims to optimize your game's memory usage, loading resources only when necessary. You have full control of this with Managix, plus several useful features.


## Features

Managix is a modern resource manager library, focused on performance, quality and stability, developed with the aim of drastically improving the use of memory and loading/saving of resources.

<ul class="a">
    <li>Cross-platform;</li>
    <dd>Windows, Mac, Ubuntu, Android, iOS, HTML5, OperaGX, Playstation 4/5, Xbox One, Series X/S and Nintendo Switch.</dd>
    <li>Easy to use;</li>
    <li>High-performance;</li>
    <li>Asynchronously process the following types, without freezing the game:</li>
        <dd>Texture Groups<dd>
        <dd>Audio Groups<dd>
        <dd>Buffers<dd>
        <dd>Sprites<dd>
        <dd>ZIP<dd>
    <li>Synchronous too: also supports synchronous file loading and saving;</li>
    <li>Deterministic: load/save files in the same order you defined (you have full control of everything);</li>
    <li>On-demand processing of individual resources;</li>
        <dd>Useful when you want to load or save a file in real-time, without being in a loading screen;</dd>
        <dd>Does not freeze the game/block the main thread;</dd>
        <dd>"Wait" feature: The resource is not added to the queue until it is processed, being possible to load stuff in the Step Event;</dd>
    <li>On Consoles:</li>
        <dd>Prevents UI from appearing multiple times when saving multiple buffers;</dd>
        <dd>Save Slots support;</dd>
    <li>Groups;</li>
        <dd>Organize resources into groups for better organization and memory management;</dd>
    <li>Jobs;</li>
        <dd>Associate a job with a group so that different groups share the same behaviour (useful  for inheritance);</dd>
    <li>Events;</li>
        <dd>Makes it 100% easier and organized to load resource groups only in specific rooms, without using cursed switch statements;</dd>
    <li>Get processing progress (useful for UI);</li>
    <li>Precise memory management:</li>
        <dd>Unload resources when you don't need them (like when you change rooms);</dd>
        <dd>Flag resources to not be automatically cleaned;</dd>
            <dd>Forced clean supported;</dd>
        <dd>Clean all resources at once;</dd>
        <dd>Clean resources by Groups;</dd>
        <dd>Overwrite: If it is false, it will not process the resource, if it has already been processed previously, greatly increasing loading speed;</dd>
        <dd>Repeat resource loading/saving if resource fails to process;</dd>
            <dd>Set the number of attempts;</dd>
    <li>Efficient in detecting errors;</li>
    <li>Documentation + Feather: Understand how Managix works;</li>    
</ul>

## FAQ

### What platforms does Managix support?
Everything. Managix has been carefully designed to be compatible with all platforms. Please note that there may be some unknown bugs on platforms that we don't test often, so always report bugs if you find one, so we can take a look. The project uses pure GML logic with no dependency, so it shouldn't be a problem.


### Is it difficult to import into an existing project?
It depends on how big your game is, but it's worth it. All you need to do is import the .yymps file and adapt your game's resource loading using Managix functions. Please read this documentation, this way it will be even simpler to implement. If in doubt, ask on our Discord server.


### What is the performance?
Managix is ridiculously fast and won't even make your game freeze when loading asynchronously, so don't worry about it.


### Where do I see the Release Notes?
The file is available in every Managix example project. There is also a copy on the store page. Note that the .yymps package file does not include the Release Notes.


### How can I contribute?
You can make suggestions on our <a href="https://discord.gg/4azKEdMNze" target="_blank">Discord</a>. If you want to support our work, you can do so through <a href="https://ko-fi.com/foxyofjungle" target="_blank">Ko-fi</a> or by <a href="https://foxyofjungle.itch.io/" target="_blank">purchasing other assets</a>. We kindly thank you! :)


## Help

If you have any questions about how to implement Managix in your project, or want to report a bug, <a href="https://discord.gg/4azKEdMNze">join our Discord group by clicking here</a>. Be welcome!
