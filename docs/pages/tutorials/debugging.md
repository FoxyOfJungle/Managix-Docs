
## Debugging Managix <!-- {docsify-ignore} -->

You can view information about the processing of Managix Resources in the console (output).

![Console](/./images/Debugging.png)

To do this, simply open the `ManagixSettings` script and choose the configuration you want:

```gml
// Debug messages from Managix
// 0 > Disabled.
// 1 > Error debug messages.
// 2 > Error debug messages + Warnings. (default)
// 3 > Error debug messages + Warnings + Actions
// 4 > Error debug messages + Warnings + Actions + Create/Destroy systems etc
#macro MANAGIX_CFG_TRACE_LEVEL 3
```

Among countless messages, you can see:
<ul class="a">
<li>Error messages</li>
<li>Current processing group</li>
<li>Current processing resource</li>
<li>If resource failed to load</li>
<li>If resource is trying to load again</li>
<li>If resource was skipped</li>
<li>If resource is frozen</li>
<li>If resource is locked</li>
<li>Confirmation of function/callback execution (onLoad, onProcess, afterLoad, etc)</li>
<li>Resources processed/failed/count
<li>Creation of resources, groups, jobs, etc</li>
</ul>
