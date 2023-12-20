Ask questions in `#development` on our Discord server: [here](https://discord.com/invite/ju4mbrv3Qs)

JavaDocs: [here](https://osrsbots-com.github.io/ORB/)

## Prerequisites and Dependencies
* **Java Development Kit 11**

RuneLite and therefore the ORB client requires Java Development Kit (JDK) 11 - Find the version for your operating system [here](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html)

You can identify what version of Java you currently have by following the steps [here](https://www.java.com/en/download/help/version_manual.html)

  <br/>


* **Integrated Development Environment**

With the appropriate JDK installed, you will also need an Integrated Development Environment (IDE), it is recommended to use IntelliJ.

IntelliJ has free and paid version, download one [here](https://www.jetbrains.com/idea/download/?section=windows)

## Configuring your project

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

Nice! Your project file structure is ready to use, almost ready to start scripting - but first we need to add the ORB and RuneLite API jars into our project, this will allow us to use all that they offer and create the scripts themselves.

To do this we need to open the **Project Structure** by selecting `File > New > Package`
Once the project settings are open select the **Libraries** tab.

![Project Structure](https://github.com/osrsbots-com/ORB/blob/javadocs/imgs/5.png?raw=true)

## Using the ORB API