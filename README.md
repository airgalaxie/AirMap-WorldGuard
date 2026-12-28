AirMap-WorldGuard
================

AirMap-WorldGuard adds WorldGuard region overlay support to dynmap.

This is a maintained fork of
[Dynmap-WorldGuard](https://github.com/mikeprimm/Dynmap-WorldGuard) by
mikeprimm. It targets Paper. See the [version catalog](gradle/libs.versions.toml)
for the current build and server API requirements.

Map Plugin Detection
--------------------

The plugin is built against the dynmap marker API and detects the map plugin by
the name `dynmap`.
[AirMap](https://github.com/airgalaxie/AirMap) works as well: it provides
itself under the name `dynmap` and implements the same marker API, so it is
picked up without any special handling and is never queried under its own name.
The Dynmap project itself does not support AirMap, and AirMap is not an
official Dynmap release.

Runtime Dependencies
--------------------

Use a Paper server that supports at least the API version specified by
`apiVersion` in the [version catalog](gradle/libs.versions.toml). Install
WorldEdit (required by WorldGuard), WorldGuard and either Dynmap or AirMap
before installing AirMap-WorldGuard.

Both `paper-plugin.yml` and the legacy Bukkit descriptor `plugin.yml` declare
`dynmap` and `WorldGuard` as required dependencies.

The plugin uses the marker set id `worldguard.markerset` and registers the
WorldGuard boolean flag `dynmap-boost`. Both are kept identical to upstream so
existing marker sets and region flags keep working.

Configuration
-------------

Defaults ship in `src/main/resources/config.yml` and are copied to
`plugins/AirMap-WorldGuard/config.yml` on first start. Because the plugin name
differs from upstream, an existing `plugins/Dynmap-WorldGuard/config.yml` has to
be copied over once.

| Setting | Purpose |
| --- | --- |
| `update.period` | Seconds between update cycles (minimum 15). |
| `updates-per-tick` | Maximum number of regions processed per tick (minimum 1). |
| `layer.name`, `layer.hidebydefault`, `layer.layerprio`, `layer.minzoom` | Layer name, initial visibility, menu priority and minimum zoom. |
| `infowindow` | HTML template for the region popup. |
| `use3dregions` | Show regions as 3D volumes. |
| `visibleregions`, `hiddenregions` | Include or exclude regions by name or world. |
| `maxdepth` | Limit the depth of nested regions. |
| `regionstyle` | Default appearance for all regions. |
| `custstyle.<region>` | Override the default style for a region or pattern. |
| `ownerstyle.<owner>` | Override the default style by owner when no region override applies. |

All three style sections support `strokeColor`, `unownedStrokeColor`,
`strokeOpacity`, `strokeWeight`, `fillColor` and `fillOpacity`. Only
`custstyle.<region>` and `ownerstyle.<owner>` support a custom `label`.

Building
--------

Gradle uses the Spigot JAR from the [Dynmap CE releases](https://github.com/webbukkit/dynmap/releases)
as a compile-only dependency. The `dynmap` entry in
[`gradle/libs.versions.toml`](gradle/libs.versions.toml) selects the release.

Use a JDK that can compile for the catalog’s `javaTarget` and is supported by
both the Gradle wrapper and the Shadow plugin. Build the plugin with the
included wrapper.

```sh
./gradlew build
```

The build writes the deployable JAR to `target/libs/`. Run `./gradlew packageZip`
separately to create a ZIP archive in `target/distributions/`.

| Task | Output |
| --- | --- |
| `./gradlew shadowJar` | `target/libs/AirMap-WorldGuard-<version>-<timestamp>.jar`, the jar to deploy |
| `./gradlew packageZip` | `target/distributions/AirMap-WorldGuard-<version>-bin.zip`, containing the timestamped jar |
| `./gradlew compileJava` | compiled classes only |
| `./gradlew printJavaCompatibility` | prints the Gradle runtime Java and the compiled bytecode level |

The plugin version, Java target, server API version and dependency versions are
defined in `gradle/libs.versions.toml`. Gradle inserts `plugin` and `apiVersion`
into both `plugin.yml` and `paper-plugin.yml`. The `javaTarget` entry sets the
compiled bytecode level. The Gradle wrapper version is pinned in
`gradle/wrapper/gradle-wrapper.properties`.

Project layout
--------------

| Path | Purpose |
| --- | --- |
| `settings.gradle` | Project name `AirMap-WorldGuard`, plugin and dependency repositories |
| `build.gradle` | Java target, compile-only dependencies, output directory `target/`, Shadow jar and zip packaging |
| `gradle/libs.versions.toml` | Plugin version, Java target, minimum server API version and dependency versions |
| `gradle/wrapper/` | Pinned Gradle wrapper version |
| `src/main/java/org/airmap/worldguard/AirMapWorldGuardPlugin.java` | Plugin entry point |
| `src/main/resources/paper-plugin.yml` | Paper plugin metadata, preferred descriptor |
| `src/main/resources/plugin.yml` | Legacy Bukkit descriptor for non-Paper servers |
| `src/main/resources/config.yml` | Default configuration |
| `LICENSE` | Apache License 2.0 |
| `NOTICE` | Attribution for the upstream project, dynmap and AirMap |

Changes compared to upstream master
-----------------------------------

- Renamed the project, artifacts and plugin descriptors to `AirMap-WorldGuard`.
- Moved the plugin package from `org.dynmap.worldguard` to
  `org.airmap.worldguard` and renamed the main class to
  `AirMapWorldGuardPlugin`.
- Replaced the Maven build with the Gradle wrapper, `settings.gradle`,
  `build.gradle` and a Gradle version catalog.
- Added Paper's `paper-plugin.yml` metadata with required `dynmap` and
  `WorldGuard` server dependencies, and kept `plugin.yml` for non-Paper
  servers.
- Raised the compile target to the level defined in the version catalog.
- Switched to the Dynmap CE Spigot JAR for compile-time access to the marker API.
- Removed bStats usage and the bStats shaded dependency from the plugin.
- Moved build output to `target/` and centralized the plugin version, Java target,
  server API version and dependency versions in `gradle/libs.versions.toml`.
  Both plugin descriptors use the same `apiVersion` entry.
- Added the Apache License 2.0 and a `NOTICE` file.

License
-------

Licensed under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

Thanks to mikeprimm for the original Dynmap-WorldGuard plugin and for dynmap.
