# ToastsAPI

Send Minecraft toast notifications from your Bukkit or Spigot plugin. Choose an item icon, a title, and a **TASK**, **GOAL**, or **CHALLENGE** frame. The library supports [Minecraft 1.15 through 26.4](#supported-releases) and ships inside your plugin.

## Embed the library

### Maven dependency

Add this to `<dependencies>` in your plugin’s `pom.xml`. Version 2.1 is on [Maven Central](https://central.sonatype.com/artifact/io.github.maximus-f/toastapi/2.1), so no extra repository is needed.

```xml
<dependency>
    <groupId>io.github.maximus-f</groupId>
    <artifactId>toastapi</artifactId>
    <version>2.1</version>
</dependency>
```

### Shade and relocate ToastAPI

Add the following plugin under `<build><plugins>`. Replace `com.example.quests.libs.toastapi` with a package inside your plugin. Keep your Bukkit or Paper API dependency in `provided` scope.

<details>
<summary><strong>Show Maven Shade configuration</strong></summary>

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
        </execution>
    </executions>
    <configuration>
        <createDependencyReducedPom>false</createDependencyReducedPom>
        <!-- Adapters are loaded reflectively; minimization can remove them. -->
        <minimizeJar>false</minimizeJar>
        <artifactSet>
            <includes><include>io.github.maximus-f:toastapi</include></includes>
        </artifactSet>
        <relocations>
            <relocation>
                <pattern>com.frengor.toastapi</pattern>
                <shadedPattern>com.example.quests.libs.toastapi</shadedPattern>
            </relocation>
        </relocations>
    </configuration>
</plugin>
```

</details>

If you already use Maven Shade, merge the relocation into your existing configuration. Include `io.github.maximus-f:toastapi` alongside any other libraries in your `artifactSet`. **Keep `minimizeJar` disabled** because ToastAPI loads adapters through reflection.

Your users only need your plugin JAR. Leave ToastAPI out of `depend` in `plugin.yml`.

### Java usage

Call `ToastAPI.initialize(this)` once in your plugin’s `onEnable()` to start [shared metrics](#metrics). Call `sendQuestToast(player)` on the server thread when a player finishes a quest.

```java
package com.example.quests;

import com.frengor.toastapi.AdvancementFrameType;
import com.frengor.toastapi.ToastAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.plugin.java.JavaPlugin;

public class QuestPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        ToastAPI.initialize(this);
    }

    public void sendQuestToast(Player player) {
        if (ToastAPI.isSupported()) {
            ToastAPI.displayCustomToast(
                player,
                new ItemStack(Material.DIAMOND),
                "Quest complete!",
                AdvancementFrameType.GOAL
            );
        }
    }
}
```

Use a non-air `ItemStack` for the icon. Custom item metadata is preserved. The Java imports use `com.frengor.toastapi` even though the Maven group is `io.github.maximus-f`.

`isSupported()` checks whether the library includes an adapter for the server release. Calling `displayCustomToast` on an unsupported release throws `UnsupportedOperationException`. A server fork can still differ from the expected implementation.

[Try the demo](#test-plugin) · [Supported releases](#supported-releases) · [Build from source](#build) · [Server tests](#automated-server-and-bot-tests) · [Changelog](CHANGELOG.md)

## Test plugin

To try the notifications in game, download the [standalone demo from SpigotMC](https://www.spigotmc.org/resources/toastapi.125938/) or [build it locally](#build). Copy the demo JAR (`TestPlugin/target/toastapi-test-plugin-2.1.jar` for a local build) into your server’s `plugins/` folder and restart the server.

Run these commands as a player with `toastapi.toast` permission. Operators have it by default, and `toastapi.*` includes it.

```text
/toast task Quest completed!
/toast goal Achievement unlocked!
/toast challenge Boss defeated!
```

The demo disables itself on unsupported releases. The Maven library has no commands or plugin entry point.

## Supported releases

ToastAPI 2.1 adds Minecraft **26.4** using the 26.3 adapter. Only the releases listed below are accepted. New patches, prereleases, and Minecraft snapshots require explicit support.

| Minecraft | Adapter | Runtime Java minimum |
| --- | --- | --- |
| 1.15, 1.15.1, 1.15.2 | `v1_15_R1` | 8 |
| 1.16, 1.16.1 | `v1_16_R1` | 8 |
| 1.16.2, 1.16.3 | `v1_16_R2` | 8 |
| 1.16.4, 1.16.5 | `v1_16_R3` | 8 |
| 1.17, 1.17.1 | `v1_17_R1` | 16 |
| 1.18, 1.18.1 | `v1_18_R1` | 17 |
| 1.18.2 | `v1_18_R2` | 17 |
| 1.19, 1.19.1, 1.19.2 | `v1_19_R1` | 17 |
| 1.19.3 | `v1_19_R2` | 17 |
| 1.19.4 | `v1_19_R3` | 17 |
| 1.20, 1.20.1 | `v1_20_R1` | 17 |
| 1.20.2 | `v1_20_R2` | 17 |
| 1.20.3, 1.20.4 | `v1_20_R3` | 17 |
| 1.20.5, 1.20.6 | `v1_20_R4` | 21 |
| 1.21, 1.21.1 | `v1_21_R1` | 21 |
| 1.21.2, 1.21.3 | `v1_21_R2` | 21 |
| 1.21.4 | `v1_21_R3` | 21 |
| 1.21.5 | `v1_21_R4` | 21 |
| 1.21.6, 1.21.7, 1.21.8 | `v1_21_R5` | 21 |
| 1.21.9, 1.21.10 | `v1_21_R6` | 21 |
| 1.21.11 | `v1_21_R7` | 21 |
| 26.1, 26.1.1, 26.1.2 | `v26_1_R2` | 25 |
| 26.2 | `v26_2_R1` | 25 |
| 26.3, 26.4 | `v26_3_R1` | 25 |

Server forks may require newer Java versions. The table lists adapter coverage. See [server tests](#automated-server-and-bot-tests) for the versions tested with a bot.

<details>
<summary>Paper mappings and version detection</summary>

Use a conventional Bukkit plugin with `plugin.yml`. For Minecraft through 1.21.11, the public library uses Spigot mappings. [Paper](https://docs.papermc.io/paper/dev/userdev/) remaps these plugins on 1.20.5–1.21.11. If your plugin supports releases before 26.1, do not mark it as Mojang-mapped. Minecraft 26.x ships unobfuscated and requires no remapping.

Version detection recognizes Spigot’s `-R0.1-SNAPSHOT` and Paper’s `.build.<number>-<channel>` and `.local-SNAPSHOT` build suffixes. Native Mojang-mapped hosts on older releases and Folia are outside this integration’s coverage.

</details>

## Metrics

`ToastAPI.initialize(this)` starts a shared bStats reporter for the ToastsAPI dashboard (ID `35472`). Server owners can disable reporting with `enabled: false` in `plugins/bStats/config.yml`.

The first plugin to initialize owns the reporter. The version chart shows that plugin’s version. When it shuts down, the next initialization can take over. The demo also initializes metrics on enable.

## Build

**For contributors.** If you’re adding ToastAPI to a plugin, the [Maven dependency](#embed-the-library) is enough to get started. Building this repository requires Maven 3.9+, JDK 25+ running Maven, and local Spigot BuildTools outputs for all 25 server targets.

<details>
<summary><strong>Prepare the Spigot dependencies for a source build</strong></summary>

Use [Spigot BuildTools](https://www.spigotmc.org/wiki/buildtools/) to install the full server JARs, APIs, parent POMs, and mappings locally. Select the indicated Java version before each command. The helper uses `JAVA_HOME/bin/java` if set or `java` on your PATH otherwise.

```sh
# With Java 8 selected:
bash install_spigot_jars.sh 1.15.2 1.16.1 1.16.3 1.16.5

# With Java 16 selected:
bash install_spigot_jars.sh 1.17.1

# With Java 17 selected:
bash install_spigot_jars.sh 1.18.1 1.18.2 1.19.2 1.19.3 1.19.4 1.20.1 1.20.2 1.20.4

# With Java 21 selected:
bash install_spigot_jars.sh 1.20.6 1.21.1 1.21.3 1.21.4 1.21.5 1.21.8 1.21.10 1.21.11

# With Java 25 selected:
bash install_spigot_jars.sh 26.1.2 26.2 26.3 26.4
```

The helper refreshes BuildTools and requests `--remapped` only for 1.17–1.21.x. Preserve the generated POMs and mappings. Set `TOASTS_BUILD_DIR` to change the default working directory (`~/spigot-builds`).

</details>

From the repository root, run `mvn clean verify` or select **Build JARs** in IntelliJ. Check `mvn -version` if Maven picks up the wrong JDK.

### Artifacts

| Module | Output | Purpose |
| --- | --- | --- |
| `ToastAPI` | `ToastAPI/target/toastapi-2.1.jar` | Shadeable library with all supported adapters. No `plugin.yml`, commands, or plugin entry point. |
| `TestPlugin` | `TestPlugin/target/toastapi-test-plugin-2.1.jar` | Standalone `/toast` test plugin that embeds and relocates the library. |
| `NMS` | Internal adapter and distribution jars | Build inputs; do not install these in a server's plugins folder. |

<details>
<summary>Packaging, bytecode targets, and local installs</summary>

The library is about **325 KiB** including all 24 adapters and bStats 3.2.1, relocated to `com.frengor.toastapi.internal.bstats`. Packaging removes internal adapter Maven metadata and redundant ZIP directories, then compresses both JARs at level 9. Packaging tests enforce a 328 KiB library budget and verify adapter discovery after relocation.

Shared classes and the demo target Java 8. Adapters target Java 8 for 1.15–1.16, Java 16 for 1.17, Java 17 for 1.18–1.20.4, and Java 21 for later versions. This keeps the combined JAR readable by older Paper remappers. The 26.x servers still require Java 25 at runtime.

Run `mvn clean install` to install the local library under `com.frengor:toastapi`. To test an unpublished version, use `mvn -Drevision=2.2-SNAPSHOT clean install`. The [Flatten Maven Plugin](https://www.mojohaus.org/flatten-maven-plugin/) resolves module versions before packaging. Maven Enforcer checks parent and module versions. Each adapter’s `mc-version` selects its Spigot target independently of the library version.

</details>

<details>
<summary>Verify with an isolated Maven repository</summary>

After preparing the BuildTools prerequisites, run the clean build script.

```sh
python3 scripts/verify_clean_build.py
```

This creates an isolated Maven repository, copies **only** the required Spigot server/mapping/parent outputs, and runs `mvn clean verify`. It copies no ToastsAPI or UAA artifacts, no Maven plugins, and no other dependency caches; public dependencies are downloaded again. The repository and its seed manifest remain available for inspection.

To specify both repositories, use the following options.

```sh
python3 scripts/verify_clean_build.py \
  --buildtools-repository /path/to/buildtools/maven-repository \
  --repository /path/to/empty/verification-repository
```

</details>

## Automated server and bot tests

| IntelliJ configuration | Coverage |
| --- | --- |
| **Build JARs** | Runs `mvn clean verify` without launching servers. Tests version selection, toast and removal packets for all three frames across 25 server targets, and both packaged JARs. |
| **Test Servers** | Builds the JARs and runs a bot on Paper 1.19.4, 1.20.6, and 1.21.11. |
| **Test All Servers** | Attempts all 25 targets. Any failed or unsupported target fails the overall run. |

The pinned [minecraft-protocol](https://github.com/PrismarineJS/node-minecraft-protocol) bot lacks protocol data for **26.2, 26.3, and 26.4**. These targets report `UNSUPPORTED` in the bot suite. Java packet tests still cover them, including the compiled 26.3 adapter running against 26.4 server classes. Check rendering, animation, and timing in a matching Minecraft client.

<details>
<summary>Set up the bot and run tests from IntelliJ or Maven</summary>

Use Python 3.9+, Node.js 22+ with npm, and the Java versions for the target servers. The shorter suite needs Java 17 and 21 alongside JDK 25 for Maven. On macOS and Linux, the runner can download a checksum-verified Node 22.14.0 into `.test-tools/node`.

Set `JAVA_8_HOME`, `JAVA_16_HOME`, `JAVA_17_HOME`, `JAVA_21_HOME`, and `JAVA_25_HOME` as needed or use the local settings below. Java 25 can also come from Maven’s runtime. If IntelliJ cannot find Python, set `-DserverTests.python=/path/to/python3`.

Read the [Minecraft EULA](https://aka.ms/MinecraftEULA) before launching servers. Only set `acceptEula` to `true` if you accept it. Keep the following configuration in the Git-ignored `.test-tools/server-tests-local.json`.

```json
{
  "acceptEula": true,
  "javaHomes": {
    "8": "/path/to/jdk8",
    "16": "/path/to/jdk16",
    "17": "/path/to/jdk17",
    "21": "/path/to/jdk21"
  }
}
```

Select a shared configuration from `.run/` in IntelliJ or use Maven from the repository root.

```sh
mvn verify -Pserver-tests
mvn verify -Pserver-tests -DserverTests.versions=1.19.4,1.20.4
mvn verify -Pserver-tests -DserverTests.versions=all
```

For your own server builds, supply runnable distributions named by version (for example, `1.19.4.jar`).

```sh
python3 scripts/server-tests/run.py \
  --plugin TestPlugin/target/toastapi-test-plugin-2.1.jar \
  --versions 1.19.4 --server-dir /path/to/jars
```

Run `python3 scripts/server-tests/test_runner.py` to check the runner’s failure handling.

</details>

<details>
<summary>How the bot works and where to find reports</summary>

The runner downloads [Paper builds](https://docs.papermc.io/misc/downloads-service/), verifies SHA-256 checksums, and caches build metadata. It prefers stable builds and records the selected channel. Each server uses a fresh world, a local-only port, offline authentication, and an operator bot. The runner stops each server before starting the next.

The bot runs `/toast` for each frame and checks the title, icon, count, frame, toast flag, parent, completed criteria, and removal packets. Patch aliases require matching protocol numbers. Startup failures, missing downloads or Java runtimes, timeouts, disconnects, assertion failures, and server error logs fail the run.

Each run writes to `target/server-tests/<timestamp>/`.

- `summary.md` shows the pass/fail table.
- `summary.json` includes server builds, hashes, assertions, and failures.
- `junit.xml` records CI results and marks unsupported targets as skipped.
- Each version has its own `server.log`, `bot.log`, and `bot.json`.

Save reports before running `clean`. Cached servers and local settings live in `.test-tools/`. Delete a cached version’s `servers/paper/<version>/build.json` to select a newer Paper build next time.

</details>

## Maven Central publishing

<details>
<summary>Prepare and publish a signed release</summary>

Update `<revision>` in the root `pom.xml` and the version in [central/pom.xml](central/pom.xml). The latter defines the public `io.github.maximus-f:toastapi` coordinates. Run these commands from the repository root.

```sh
mvn clean verify
python3 central/bundle.py --signing-key YOUR_OPENPGP_FINGERPRINT
```

Upload the resulting `target/*-central.zip` in the [Central Publisher Portal](https://central.sonatype.com/publishing/deployments), review validation, and publish. The release signer must have a [discoverable public key](https://central.sonatype.org/publish/requirements/gpg/).

To rehearse dependency resolution before publishing, run `python3 central/bundle.py --stage /path/to/test-repository` after the build. This writes the binary, sources, Javadoc, consumer POM and checksums into a fresh version directory using Maven's repository layout.

</details>

## Attribution and license

The restored adapters for 1.15–1.19.3 and the adapters for 1.21.6–26.3 are adapted from UAA 2.8.2, commit [`dfbcbb4`](https://github.com/frengor/UltimateAdvancementAPI/tree/dfbcbb4c6988fe570eb63454833b65f0ea524ffa). Only the identifier, display, advancement, frame, packet and supporting utility classes are included. The restored 1.15/1.16 code is adjusted for Java 8. Version selection uses the CraftBukkit package revisions in actual Spigot jars: 1.16.2/1.16.3 use R2, and 1.16.4/1.16.5 use R3; this corrects the boundaries in that upstream version table.

Derived from [UltimateAdvancementAPI](https://github.com/frengor/UltimateAdvancementAPI) by fren_gor and EscanorTargaryen, particularly its NMS wrappers and toast implementation. This project declares **LGPL-3.0-or-later** in its Maven metadata. See [LICENSE](LICENSE), [LGPL](LGPL), and [NOTICE](NOTICE); these notices are also included in the distributed library.
