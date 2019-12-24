The plugin's API is accessible through Bukkit's [ServicesManager](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/plugin/ServicesManager.html).

Much like Vault, you will need to grab the API through the service.
```
RegisteredServiceProvider<MasksApi> registeredServiceProvider = Bukkit.getServicesManager().getRegistration(MasksApi.class);
if (registeredServiceProvider == null) {
    //not installed
    return;
}
MasksApi masksApi= registeredServiceProvider.getProvider();
if (masksApi == null) {
    //not installed
    return;
}
// use masksApi
```
### Events
* `MaskActionEvent` - called when a mask's effects are applied
* `MaskWornEvent` - called when a mask is put on
* `MaskRemovedEvent` - called when a mask is removed