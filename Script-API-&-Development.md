### JavaDocs
https://osrsbots-com.github.io/ORB/

#### Ask questions in `#development` on our Discord server!
https://osrsbots.com/discord


## Prerequisites and Dependencies
### Java Development Kit 11

RuneLite and therefore the ORB client requires Java Development Kit (JDK) 11

You can identify what version of Java you currently have by following the steps below

https://www.java.com/en/download/help/version_manual.html

Or download and install the version for your operating system from here

https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html

### Integrated Development Environment

With the appropriate JDK installed, you will also need an Integrated Development Environment (IDE), it is recommended to use IntelliJ.

IntelliJ has free and paid version, download and install one to continue.

https://www.jetbrains.com/idea/download

## Configuring your project

### File Structure
Begin configuring your project by opening IntelliJ and selecting `File > New > Project`

![New Project](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/1.png?raw=true)


Name your project and adjust the settings to match as shown

![Create Project](https://github.com/osrsbots-com/ORB/assets/135070155/0dd6c153-330b-4aa8-8b20-054526bd3192)


After creating a project, on the left, you should see all of your project files and structure.

To begin we must create a [package](https://www.w3schools.com/java/java_packages.asp) in the `src` folder. Create a package by right clicking the src folder, and selecting `File > New > Package`

Learn more about how to properly name a package [here](https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html)

![Create Package](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/3.png?raw=true)

Once the package is created you will need to create a main class, this is the start of our script, the main class is traditionally the name of script or application.

Right click on the created package and reference the steps above `File > New > Java Class`

![File Structure](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/4.png?raw=true)

### Import Library Jars

Nice! Your project file structure is ready to use, almost ready to start scripting - but first we need to add the ORB and RuneLite API jars into our project, this will allow us to use all that they offer and create the scripts themselves.

To do this we need to open the project settings by selecting `File > Project Structure`
Once the project settings are open select the **Libraries** tab.

![Project Structure](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/5.png?raw=true)

Click the `+` button to add a new Java library, there are three jars we need to add to the project.

* orb-api.jar
* client-X.X.X.jar
* runelite-api-X.X.X.jar

The library jars are downloaded automatically after opening ORB_Launcher.jar which can be downloaded from https://osrsbots.com/dashboard?module=download
The jars are placed in `%LocalAppData/ORB/libs` on Windows, `/home/Username/ORB/libs` on Linux and in `/Users/Username/ORB/libs` on MacOS.

Combined, these provide access to the ORB and RuneLite API. They all work together and use references from each other - documentation for both can be found below.

[ORB JavaDocs](https://osrsbots-com.github.io/ORB/) | [RuneLite JavaDocs](https://static.runelite.net/api/runelite-api/net/runelite/api/package-summary.html)

![Library Jars](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/7.png?raw=true)

### Configure Artifact

Once the library jars are imported we need to setup the **Artifact**. This is the compiled Jar which is used to distribute your script for production!

On the `Artifacts` tab click the `+` button and select `JAR > From modules with dependencies...`

![Artifacts](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/8.png?raw=true)

In the next prompt leave the settings to the default, ensure they match the picture below, and press `OK`

![New Artifact](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/9.png?raw=true)

Once the artifact is created you must select the imported jars from the `Output Layout` and press `-` to **Remove** them.

Doing this ensures the library jars are not copied to the script's .jar file - which reduces file size, prevents duplicate imports, and prevents possible conflicts.

![Output Layout](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/10.png?raw=true)

Press `OK` within the `Project Structure` to continue. The final step before writing code is to configure the `Rub/Debug Configurations`

### Setup Run Configuration

Near the top right, select `Current File > Edit Configurations...` 

![Run Configurations](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/11.png?raw=true)

Press the `+` button and select `Add New Configuration`

![New Run Config](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/12.png?raw=true)

You may change the name to anything you'd like, here we use **Develop**.
The main class should be `com.osrsbots.orb.exec.Develop` this is how we will run **development mode**, write scripts, and easily reload changes to test code. Once done press `OK` to add the run configuration - and it's time to start writing some code!

![Create Run Configuration](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/13.png?raw=true)

Now that the project is completely configured, we have setup;

* File structure has been created
* Library jars are imported to the project
* Artifact is configured to compile script to jar for production
* Run/Debug configuration setup to run, test, and reload script code


## Using the ORB API

### Script Interface
The first step is writing a Script is to implement the Script interface provided by `com.osrsbots.orb.scripts.Script`

![Script Interface](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/14.png?raw=true)

The [Script](https://osrsbots-com.github.io/ORB/com/osrsbots/orb/scripts/Script.html) interface contains several methods to assist in script development, however, only one method `loop()` is **required**, you can access the [ScriptUtil](https://osrsbots-com.github.io/ORB/com/osrsbots/orb/api/util/ScriptUtil.html) class to adjust execution delay of **loop()**, with `setLoopDelay()`, and more! It is important that the main class is also annotated with the [ScriptMeta](https://osrsbots-com.github.io/ORB/com/osrsbots/orb/scripts/ScriptMeta.html) annotation, which provides ORB with information about your script - such as; author, name, and version.

![Script Interface](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/15.png?raw=true)

### Development, Run, and Reload Code

When you are ready to run your code, press the green play button to initialize the Run/Debug Configuration we created previously. This will execute the ORB Launcher into development mode and load script to test.

![Run Dev Mode](https://raw.githubusercontent.com/osrsbots-com/ORB/javadocs/imgs/16.png)
![Dev Mode](https://raw.githubusercontent.com/osrsbots-com/ORB/javadocs/imgs/17.png)

With the ORB Launcher open, and in `DEV MODE`, code in your script can be updated live without restarting the application by following two steps.

* Stop any running script
* (Re)Build the project
* Reload scripts

![Reload Script](https://raw.githubusercontent.com/osrsbots-com/ORB/javadocs/imgs/19.png)

### Compiling for Production

When you are ready to distribute your script you can compile the source into a .jar file by selecting `Build > Build Artifacts...`
and within the follow up prompt, select, `Artifact Name > Build`

![Build Artifact](https://raw.githubusercontent.com/osrsbots-com/ORB/javadocs/imgs/20.png)

This will produce your compiled source code into a jar file, to load the script outside of development place the compiled jar into the `scripts` folder located at `%UserProfile%/ORB/scripts` on Windows, `/home/user/ORB/scripts` on Linux, and `/Users/Username/ORB/scripts` on MacOS.

### Snippets and Example Code

Examples Scripts:
https://github.com/osrsbots-com/ORB

#### Events

Using the provided methods from [com.osrsbots.orb.scripts.Script](https://osrsbots-com.github.io/ORB/com/osrsbots/orb/scripts/Script.html) - `onPlayerLogin(RSPlayer)` and `onPlayerLogout()` you can easily monitor and track the local player's login state.

```
final AtomicBoolean shouldLoop = new AtomicBoolean(false);
    
@Override
public void onPlayerLogin(RSPlayer player) {
    shouldLoop.set(true);
}
    
@Override
public void onPlayerLogout() {
    shouldLoop.set(false);
}
```

Aside from login state, you also have full access to [net.runelite.api.events](https://static.runelite.net/api/runelite-api/net/runelite/api/events/package-summary.html) - such as GameTick, NpcSpawned, AnimationChanged, and much more!

To listen to RuneLite events use ORB.getInstance() to add/remove the specified class as an event listener. Once this is complete
the registered class may use the `@Subscribe` annotation for any valid events - the subscribing method must be named appropriately relative to the event.

```
final ORB orb = ORB.getInstance();
    
@Override
public void onStart(String[] args){
    orb.addEventListener(this);
}

@Override
public void onStop() {
    orb.removeEventListener(this);
}

@Subscribe
public void onAnimationChanged(AnimationChanged e) {
    final int anim = e.getActor().getAnimation();
}
```

#### Interactions

```
RSNpc rsn = Npcs.query().names("Cow").actions("Attack").results().nearestToMouse();
if (rsn != null) rsn.interactWithMouse("Attack");

RSPlayer rsp = Players.query().names("Zezima").equipment(1337).results().first();
if (rsp != null) rsp.interact("Attack");

RSObject rso = Objects.query().types(RSObject.Type.WALL).names("Door").actions("Open").results().nearestToPlayer();
if (rso != null) rso.interactWithMouse("Open");

RSLoot rsl = Loot.query().minPrice(25000).results().first();
if (rsl != null) rsl.interact();

RSItem rsi = Items.query().types(RSItem.Type.EQUIPMENT, RSItem.Type.INVENTORY).names("Rune scimitar").results().first();
if (rsi != null) rsi.interact();
```


