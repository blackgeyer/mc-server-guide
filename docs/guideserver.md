# Guide: how to make your own public Minecraft server without cloud VPSes, services or extra costs
In this guide I'll explain how to make your own public server that players from literally all over the world can join -- for free (self-host)
Important disclaimer: Even this way, nobody cancelled the electricity and internet bills, but it's still better than paying right away for a domain plus hosting that gives you cut-down control instead of full access, which is bad.

## Prelude
1. Take a look at your hardware. For the server to run comfortably you need decent hardware. That is:
   * RAM: 8 GB (and leave some headroom for the OS and the JVM itself, so the system doesn't go into swap and kill the server process for running out of memory)
   * Storage: at least SATA, or even better -- NVMe
   * CPU: relatively modern, with good single-core performance

   Hosting a server over WI-FI isn't always the best idea, so I recommend plugging your PC (or whatever device you've got there) into the router via Ethernet, it's faster. But it'll kinda work over WI-FI too.

2. Make sure you have the jdk installed. The version you need depends on which versions you want to support on your future server. For 1.20.5+ that's Java 21, and for newer releases (26.1+ is mentioned in the text) Java 25 is the relevant one. I recommend grabbing Java 25 right away, since it supports modern versions and is usually compatible with a number of earlier builds (although for specific versions like 1.20.5 it's safer to check the requirements of your chosen server software against Java 21/25).
   EXP: If you want to squeeze the maximum performance out of your resources you can try Graal, but I'll only cover the tried and tested method with the JDK, because it's more popular and proven.

   **Checklist after the Prelude:**
   * Running `java -version` in the terminal shows the 64-bit Java version you need.
   * There's free space on disk and in RAM, and the PC is connected by cable if possible.

## Stage 1: Installation and startup script (Aikar's flags)
3. First things first, download the server software. The choice depends on what your server is going to be like:
   * **Paper**: The proven standard for most servers. Recommended if your server is just a regular one and not some huge thing.
   * **Spigot**: Outdated software that's pretty poorly optimized. Not recommended.
   * **LeafMC**: A Paper fork focused on more performance. The best candidate if you want to squeeze the most out of your hardware, but you lack the hardware/desire for the next one.
   * **Folia**: Very good software that holds up even huge servers with thousands of players, but it's hungry for RAM. I don't recommend it if your hardware is weak, better go with the previous one. Besides, most plugins don't support Folia because of how it works.

   I don't really want to go into software like Fabric and Sponge, I don't know how things work over there.
   The guide is aimed primarily at Paper, but because of how forks work it also applies to LeafMC and other Paper forks.

4. Create a folder anywhere (preferably with no folders containing unusual characters or other languages in the path), drop the jar you downloaded into it, open a terminal in that folder and type:
   `java -jar (jar name).jar nogui`
   (the nogui suffix is there so that launching the server doesn't open a resource-hungry graphical window with statistics)

   At first the server will NOT start, and that's normal. Some files, folders and eula.txt may appear in the folder, and that last one is what we need.

   eula.txt is there so you accept Mojang's agreement and the server can start. Open it and BEFORE changing the boolean value in it to true (which means "I agree"), I recommend reading the EULA itself, to avoid violating it and getting your server blocked.

5. **Startup script with Aikar's flags:**
   Launching the server with a bare `java -jar ...` with no memory limits or garbage collector tuning is a so-so idea. Aikar's flags tune the `G1GC` garbage collector to reduce those rare but nasty freezes caused by memory cleanup.
   The main rule: make `-Xms` and `-Xmx` **the same**, so memory is allocated right away and the JVM doesn't waste effort constantly resizing the heap during the game, and don't give `-Xmx` all of your PC's RAM (leave the OS and the JVM itself at least 1.5–4 GB of headroom).

   Example `start.sh` (Linux / macOS) for a heap of, say, `6G` (plug in your own value and the name of your `.jar`):
   ```bash
   #!/usr/bin/env bash
   java -Xms6G -Xmx6G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -jar paper.jar --nogui

```

Example `start.bat` (Windows):

```bat
@echo off
java -Xms6G -Xmx6G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -jar paper.jar --nogui
pause

```

*(Important: all JVM flags go **before** `-jar <name>.jar`, while arguments like `--nogui` go **after**. If you're allocating a heap bigger than `12G`, it's better to take the Aikar's flag values for large amounts of memory separately from the official flags page rather than just changing numbers at random).*

**Checklist after Stage 1:**

* `eula.txt` has been created and contains `eula=true`.
* The startup script runs without `Unrecognized VM option` and drops into the console with the server fully started.

## Stage 2: Configuration and deep performance optimization

6. After you've read (or haven't read) the EULA, change the key's value in eula.txt from false to true, start the server with the command from earlier and wait... Now your server is up, but... nobody can join it right now, and it's only up on localhost (locally on your machine).
To join the server you need to add yourself to the whitelist. A whitelist means that NOBODY can join the server except those listed in it (by nickname).
Type this in the terminal with the server process running:
`whitelist add (your nickname)`
or just turn the damn thing off:
`whitelist off`
**HOWEVER**: If you have a pirated Minecraft client rather than a licensed version, you will NOT be able to connect with `online-mode: true` enabled, even if you're in the whitelist or have turned it off. To join from such a client you need to shut the server down with:
`stop`
go into server.properties and change the value of the `online-mode:` key to `false` (and don't forget to set up external access/a tunnel for connecting from outside). But I strongly advise against this, because then any player can join with any nickname (even an admin's) and hack the server.
7. To begin with, set the server up for sensible optimization and security:
* Lower the number of chunks sent for loading and simulation in server.properties from (whatever number) to 3-4 chunks, depending on your hardware. Note that in Paper it's important to distinguish between **`view-distance`** (how many chunks the player sees) and **`simulation-distance`** (the radius where entities, redstone and mechanics actually tick — simulation is the first thing worth cutting, without going below reasonable values, and only then look at render distance).
* Configure network packet compression (`network-compression-threshold`) and restrict the limits/volume of network packets to save traffic.
* Restrict mob spawning and entity activation ranges in the Paper/world configs, so that crowds of mobs, hoppers and farms don't eat up the whole server tick (TPS).
* etc.
I won't list every single point, but you can trim what I listed above and optimize mobs and other stuff.


8. I strongly recommend that before letting yourself (or your players) onto the server, you pre-generate the world's chunks and set up a border of, say, 10000x10000 blocks. The thing is, if players scatter across the world and keep generating new chunks, that quickly leads to freezes or even crashes. So pre-generating the world's chunks saves your nerves.
To pre-generate chunks use the Chunky plugin. Install it into the `/plugins/` folder and type something like:
```text
chunky world world
chunky shape square
chunky center 0 0
chunky radius 5000
chunky start

```


*(A radius of 5000 from the center gives a square of 10000x10000 blocks.)* And wait... wait a LOT, but it's better than flying around the world by hand and loading everything. And yes, keep the server running, because if it's shut off abruptly the pre-generated chunks can get corrupted.
Oh, and also set up anti-xray in the Paper configs with `engine-mode: 2`, it's important so the server economy doesn't die.
**Checklist after Stage 2:**
* The server starts cleanly without crashes, you can join from the right account, and `whitelist` / `online-mode` are set up deliberately.
* The world border and chunk pre-generation are running/finished, and TPS stays stable under load.



## Stage 3: Plugins

Here comes the most interesting part. Don't download unverified or badly made plugins, they can either infect your PC with malicious software (malware) or choke the server's main thread to death. I can give you a minimal basic list of FREE plugins:

* **LuckPerms**: for conveniently setting up user and administrator permissions.
* **GrimAC**: pretty much the best free anticheat, great at catching fly, killaura and other nonsense.
* **LibertyBans**: for conveniently handing out punishments to users.
* **EssentialsX**: this one depends on what you want:
* If you want good functionality, ready-made /home and /kit commands, economy and so on, then this is for you.
* If you want every plugin to do one thing WELL and not conflict with other plugins, then this is NOT for you.


* **WorldGuard/FastAsyncWorldEdit**: For land claims and such. Not needed if you want a pure vanilla server, but needed if you want proper protection against griefing.
* **CoreProtect**: the ULTIMATE MUST-HAVE, logs every action and lets you roll back all the griefers' evil deeds in an instant, and also expose what they did.

## Stage 4: Going online and tunneling

On its own, a local server can't be reached from anywhere but your home network.
I **STRONGLY** advise against letting people connect via your bare real IP, because:
First: Not everyone has a static IP, so it can change, and the players who joined using the old one won't be able to anymore.
Second: Bad actors can easily launch an L4 DDoS attack this way and take down your machine along with your whole home internet.

So we'll look at the option with playit:
It gives you a domain of sorts (a random one on the free plan) and protection of sorts against L4 DDoS.

Sign up for playit, download and set up the agent on your local machine, create a tunnel (minecraft java, nothing else!) and that's it.

## Common mistakes and how to avoid them

* **Gave `-Xmx` all of the computer's RAM:** the system starts swapping, or it kills the server process for running out of memory. Leave a buffer for the OS and the JVM itself.
* **Put the flags after `-jar paper.jar`:** the JVM simply won't see them. All `-XX` and `-Xms`/`-Xmx` must come **before** `-jar`.
* **Cut everything down to zero without measuring:** if you slash simulation and limits blindly, farms and mob spawning will break, while the real cause of the lag may be sitting in one badly written plugin. Look at a performance profile first (for example, via Spark / timings), then cut.
* **Turned off `online-mode: true` and didn't set up account protection:** anyone can join under the admin's nickname and wreak havoc.
* **Abruptly killed the process during chunk generation or saving:** you can end up with broken chunks or lose some data — shut the server down properly with `stop`.

### How to check that everything works as it should

* **Checking flags and memory:** on server startup there should be no errors about unknown options (`Unrecognized VM option`) in the console, and after several players join there should be no sharp drops caused by garbage collection.
* **Checking distance and TPS:** look at TPS and MSPT under load and change values gradually (for example, `simulation-distance` first, then `view-distance` if needed), not everything at once.