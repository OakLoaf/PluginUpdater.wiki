# Commands

## Checking for Updates
| Command | Permission | Description |
|:--- |:--- |:--- |
| /updates | pluginupdater.checkupdates | View a list of colour coded plugins. Plugins marked with `*` have already been downloaded and will be applied on restart |
| /updates list | pluginupdater.checkupdates | View a list of plugins with available updates with their version details |

## Downloading Updates
| Command | Permission | Description |
|:--- |:--- |:--- |
| /updater update <plugin> | pluginupdater.downloadupdates | Download a plugin's latest update |
| /updater update $<source> | pluginupdater.downloadupdates | Download updates for plugins with the specified source (eg. modrinth or hangar) |
| /updater update #<tag> | pluginupdater.downloadupdates | Download updates for plugins labelled with the specified tag |
| /updater update all | pluginupdater.downloadupdates | Download all available minor updates |
| /updater update all --force | pluginupdater.downloadupdates | Download all available updates, including major updates |

## Other Commands
| Command | Permission | Description |
|:--- |:--- |:--- |
| /updater reload | pluginupdater.reload | Reload the plugin |
| /updater check <plugin> | pluginupdater.checkupdates | Run update checks for a specific plugin |
| /updater check all | pluginupdater.checkupdates | Run update checks for all registered plugins |
| /updater list unregistered | pluginupdater.unregisteredplugins | Get a list of plugins that are not registered in PluginUpdater |


<br>

# Configuring PluginUpdater

Adding new plugins is really easy! Each plugin requires the plugin name to be defined (this is case sensitive) and also the source to check/download updates from. Each source will require different information, examples for the default sources are shown below.

## Modrinth
  
```yml
  PluginName:
    source: modrinth
    # A project id is a plugin's identifier which can be found in the "Technical Information" section on the Modrinth plugin page, as shown here (The project slug can also be used)
    modrinth-project-id: "djC8I9ui"
    # Some projects post all builds on Modrinth as beta or alpha - remove this option if you want to receive updates for all release channels
    channels: release
```

<details><summary><b>Finding the Project ID</b></summary>
  <img src="https://imgur.com/xWnjjud.png"/>
</details>

## Spigot

```yml
  PluginName:
    source: spigot
    # A resource id is a plugin's identifier which can be found at the end of the page's url
    spigot-resource-id: 107545
```

<details><summary><b>Finding the Resource ID</b></summary>
  <img src="https://i.imgur.com/ONpNxMz.png"/>
</details>

## Hangar

```yml
  PluginName:
    source: hangar
    # A project slug is a plugin's identifier which can be found at the end of the page's url
    hangar-project-slug: "FancyHolograms"
```

## GitHub Releases

```yml
  PluginName:
    source: github
    # The GitHub repo should be formatted as 'Owner/Repo'
    github-repo: "OakLoaf/PluginUpdater"
    # An optional GitHub token for accessing private repositories (Please use with caution)
    token: "GITHUB_TOKEN"
```

<br>

# Version Comparators
Version comparators allow for alternative ways of comparing versions for plugin in addition to the default of [SemVer](https://semver.org/). The currently supported versioning types are:

| Type | Name | Description |
|:--- |:--- |:--- |
| `build` | Build Number | A simple integer based comparison, a higher number refers to a newer build |
| `cal-ver` | CalVer | https://calver.org/ |
| `sem-ver` _(default)_ | SemVer | https://semver.org/ |

You can find configuration examples for each comparator type below:

<details><summary><b>Examples</b></summary>

## Build Number
```yml
  PluginName:
    platform: modrinth
    modrinth-project-id: "IBSpJfbm"
    comparator:
      type: build
      pattern: "[.#-+]([0-9]+)$"
```

## CalVer
```yml
  PluginName:
    platform: modrinth
    modrinth-project-id: "IBSpJfbm"
    comparator:
      type: cal-ver
      date-format: "yyyy.MM.dd"
```

## SemVer
```yml
  PluginName:
    platform: modrinth
    modrinth-project-id: "IBSpJfbm"
    comparator:
      type: sem-ver
      pattern: "(\\d+(\\.\\d+)*)"
```
</details>

<br>

# Adding support for PluginUpdater
Making your plugin appear in PluginUpdater is super easy, just add any of the following lines into your `plugin.yml` with the correct information for your plugin. For information regarding finding the ids, reference the [Configuring PluginUpdater](https://github.com/OakLoaf/PluginUpdater/wiki/PluginUpdater-Plugin#configuring-pluginupdater) section.

```yml
modrinth-project-id: "djC8I9ui"
spigot-resource-id: 107545
hangar-project-slug: "FancyHolograms"
github-repo: "OakLoaf/LushRewards"
```