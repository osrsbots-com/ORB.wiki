### Use Template

* Navigate to https://github.com/osrsbots-com/Script-Template > Login to Github

* Green `Use this template` button > Create a new repository

* Set Repository name

* Set Visibility > Private

* Create repository > Wait...

* Green `Code` button > `Local` tab > Copy HTTPS Clone URL

`https://github.com/username/repo-name.git`

### Import VCS

* Open IntelliJ

* Top left `File` button > New > Project from Version Control...

* Paste the HTTPS Clone URL into the `URL` field

* Click `Clone` button > Wait...

`Note:` *You may be prompted and required to login and authorize with Github*

### Configure

*Upon creation you may be prompted for **Lombok requires enabled annotation processing**. This is used for logging and should be enabled by pressing **Enable annotation processing***

`Windows Only:` *You may also be prompted for **Windows Defender Configuration**. It is recommended to click **Automatically** which will allow IntelliJ to add an exception to Windows Defender, excluding scanning in our project's directory which can slow down compilation and other processes*

The final steps are to create configurations for **Compile** and **Run**

### Compile

In order to compile our java files for ORB we will use Maven, we can create a profile to easily compile with one click.

* Open the Maven panel by clicking the `M` button, usually on the right by default

* Expand Maven options by clicking on the project name > Expand the `Lifecycle` options

* Right click on `compile` > Click the 2nd option `Run 'Project Name'`

The project will now compile with Maven, you should notice a new folder appear in your project's directory called `target`.
Within this folder should be a sub-folder named `classes` with your compiled class files!

In the top-right, a profile should have been created named `My-Project-name [compile]`.

You can select this profile and press the `▶` button at any time to re-compile and update your class files.


 
`Note:` *After creating changes in your project you should **clean** the project _before_ **compiling**. This can be done in one instance by using
the command:* `mvn clean compile`

### Run

The final step is create a run profile which will open the ORB launcher in development mode and read our compiled class files.

* Select the `Configuration Profile` drop-down box, which should contain your [compile] profile > Press `Edit Configurations`

* Press the white `+` button, located in the top-left of the configurations panel > Select `Application`

* Enter a name for the profile, such as **[run:dev]** or **Dev Mode**

* In the `Main class` field enter **com.osrsbots.orb.Develop**

* Press the blue `Okay` button, located at the bottom of the configurations panel

Your newly created profile should be selected, if all was configured correctly, pressing the green `▶` button should open the ORB launcher with the text [DEV MODE] displayed above the ORB logo!


