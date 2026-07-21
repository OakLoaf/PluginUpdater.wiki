# Platforms
PluginUpdater currently supports the following platforms:
- `paper` - Supports [PaperMC](https://papermc.io/software/paper/) and forks
- `velocity` - Supports [VelocityMC](https://papermc.io/software/velocity/) and forks _(Note that Velocity support requires https://github.com/PaperMC/Velocity/pull/1736 to function)_

## Platform Update Folder
Each platform has it's own update folder, which is handled by the platform itself both the paper and velocity platforms update folders follow the same [Bukkit update directory](https://bukkit.fandom.com/wiki/Installing_Plugins#Updating_Plugins) functionality

# Adding PluginUpdater to your project
You can simply add PluginUpdater to your project by adding the below into your maven or gradle build file, make sure to replace `PLATFORM` with the [platform](https://github.com/OakLoaf/PluginUpdater/wiki/Shadeable-API#platforms) your project is targeting

![Version Number](https://repo.lushplugins.org/api/badge/latest/releases/org/lushplugins/pluginupdater/updater.common-api?color=40c14a&name=Latest)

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
        <artifactId>updater.common-api</artifactId>
        <version>4.0.0</version>
    </dependency>
    <dependency>
        <groupId>org.lushplugins.pluginupdater</groupId>
        <artifactId>updater.PLATFORM-api</artifactId>
        <version>4.0.0</version>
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
    implementation "org.lushplugins.pluginupdater:updater.common-api:4.0.0"
    implementation "org.lushplugins.pluginupdater:updater.PLATFORM-api:4.0.0"
}
```
</details>

# Creating an updater
Setting up an updater is incredibly easy and just requires creating an `Updater.Builder`. Each platform has it's own implementation for creating this. For Paper use `PaperUpdater.builder(plugin)` for Velocity use `VelocityUpdater.builder(server, plugin, logger)`

For example, this is the code to setup a simple updater that will send notifications to players with the default `pluginupdater.notifications` permission on Paper:
```java
Updater updater = PaperUpdater.builder(plugin)
    // Updater source(s)
    .modrinth(modrinth -> modrinth
        .projectId("djC8I9ui"))
    .build();
```

Each updater can be configured more deeply and can also have multiple different sources for fallback incase the first source is unreachable. Everything about the updater is configurable from the check frequency to  
```java
Updater updater = PaperUpdater.builder(plugin)
    // Main source
    .modrinth(modrinth -> modrinth
        .projectId("djC8I9ui"))
    // First fallback source
    .spigot(spigot -> spigot
        .resourceId("107545"))
    .checkSchedule(900) // The number of seconds between update checks
    .notify(true) // Whether notifications should be sent
    .notificationPermission("pluginupdater.notifications") // Permission required to receive update notifications
    .notificationMessage("%plugin% has an update! %current_version% -> %latest_version%")
    .build();
```

# Downloading updates
To download the latest version you can simply run `Updater#attemptDownload`, this returns a CompletableFuture<Boolean> where the result represents the download's success. All updates will be downloaded to the platform's update directory which will be handled by the platform, this is usually handled when the server restarts.

An example implementation for in an update command would be:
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