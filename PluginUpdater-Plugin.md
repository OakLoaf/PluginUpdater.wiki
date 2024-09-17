## Configuring PluginUpdater

Adding new plugins is really easy! Each plugin requires the plugin name to be defined (this is case sensitive) and also the platform. Each platform will require different information, examples for each platform are shown below.

### Modrinth
  
```yml
  PluginName:
    platform: modrinth
    # A project id is a plugin's identifier which can be found in the "Technical Information" section on the Modrinth plugin page, as shown here (The project slug can also be used)
    modrinth-project-id: "djC8I9ui"
    # Some projects post all beta versions on Modrinth - disable this setting if you want to receive updates for all versions including beta versions
    featured-only: true
```

<details><summary><b>Finding the Project ID</b></summary>
  <img src="https://imgur.com/xWnjjud.png"/>
</details>

### Spigot

```yml
  PluginName:
    platform: spigot
    # A resource id is a plugin's identifier which can be found at the end of the page's url
    spigot-resource-id: 107545
```

<details><summary><b>Finding the Resource ID</b></summary>
  <img src="https://i.imgur.com/ONpNxMz.png"/>
</details>

### Hangar

```yml
  PluginName:
    platform: hangar
    # A project slug is a plugin's identifier which can be found at the end of the page's url
    hangar-project-slug: "FancyHolograms"
```

### GitHub Releases

```yml
  PluginName:
    platform: github
    # The GitHub repo should be formatted as 'Owner/Repo'
    github-repo: "OakLoaf/LushRewards"
```

<br>

## Adding support for PluginUpdater
Making your plugin appear in PluginUpdater is super easy, just add any of the following lines into your `plugin.yml` with the correct information for your plugin. For information regarding finding the ids, reference the [Configuring PluginUpdater](https://github.com/OakLoaf/PluginUpdater/blob/master/README.md#configuring-pluginupdater) section.

```yml
modrinth-project-id: "djC8I9ui"
spigot-resource-id: 107545
hangar-project-slug: "FancyHolograms"
github-repo: "OakLoaf/LushRewards"
```