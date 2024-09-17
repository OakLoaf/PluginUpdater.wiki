# Adding PluginUpdater to your project
You can simply add PluginUpdater to your project by adding the below into your maven or gradle build file 

![Version Number](https://repo.lushplugins.org/api/badge/latest/snapshots/org/lushplugins/pluginupdater/PluginUpdater-API?color=40c14a&name=Maven)

<details open>
<summary>Maven</summary>

**Repository:**
```xml
<repositories>
    <repository>
        <id>lushplugins.org</id>
        <url>https://repo.lushplugins.org/releases/</url>
    </repository>
</repositories>
```
**Artifact:**
```xml
<dependencies>
    <dependency>
        <groupId>org.lushplugins.pluginupdater</groupId>
        <artifactId>PluginUpdater-API</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```
</details>

<details>
<summary>Gradle</summary>

**Repository:**
```gradle
repositories {
    mavenCentral()
    maven { url = "https://repo.lushplugins.org/releases/" }
}
```
**Artifact:**
```gradle
dependencies {
    compileOnly "org.lushplugins.pluginupdater:PluginUpdater-API:1.0.0"
}
```
</details>

# Creating an updater
Setting up an updater is incredibly easy and just requires using the `Updater.Builder` class. 
For example, this is the code to setup a simple updater that will send notifications to players with the default `pluginupdater.notifications` permission:
```java
Updater updater = new Updater.Builder(plugin)
    .modrinth("djC8I9ui") // Updater platform(s)
    .build();
```

Each updater can be configured more deeply and can also have multiple different platforms for fallback incase the first platform is unreachable. Everything about the updater is configurable from the check frequency to  
```java
Updater updater = new Updater.Builder(plugin)
    .modrinth("djC8I9ui") // Main platform
    .spigot("107545") // First fallback platform
    .checkSchedule(900) // The number of seconds between update checks
    .notify(true) // Whether notifications should be sent
    .notificationPermission("pluginupdater.notifications") // Permission required to receive update notifications
    .notificationMessage("%plugin% has an update! %current_version% -> %latest_version%")
    .build();
```

# Downloading updates
To download the latest version you can simply run `Updater#attemptDownload`, this returns a CompletableFuture<Boolean> where the result represents the download's success. All updates will be downloaded to the [Bukkit update directory](https://bukkit.fandom.com/wiki/Installing_Plugins#Updating_Plugins) and will be applied by Bukkit upon the server restarting.

An example that could be used in an update command would be:
```java
if (updater.isAlreadyDownloaded() || !updater.isUpdateAvailable()) {
    sender.sendMessage("It looks like there is no new update available!");
    return true;
}

updater.attemptDownload().thenAccept(success -> {
    if (success) {
        sender.sendMessage("Successfully updated plugin, restart the server to apply changes!");
    } else {
        sender.sendMessage("Failed to update plugin!");
    }
});
```