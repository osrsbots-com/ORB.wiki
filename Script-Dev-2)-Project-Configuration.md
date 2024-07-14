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

`Windows Only:` *Upon creation you may be prompted for **Windows Defender Configuration**. It is recommended to click **Automatically** which will allow IntelliJ to add an exception to Windows Defender, excluding scanning in our project's directory which can slow down compilation and other processes*

The final steps are to create configurations for **Compile** and **Run**

### Compile

In order to compile our java files for ORB we will use Maven, we can create a profile to easily compile with one click.

* Open the Maven panel by clicking the `M` button, usually on the right by default

* Expand Maven options by clicking on the project name > Expand the `Lifecycle` options

* Right click on `compile` > Click the 2nd option `Run 'Project Name'`

The project will now compile with Maven, you should notice a new folder appear in your project's directory called `target`.
Within this folder should be a sub-folder named `classes` with your compiled class files!

In the top-right, configuration selector, a profile should have been created named `My-Project-name [compile]`

You can select this profile and press the green `▶` button at any time to re-compile and update your class files.

### Run