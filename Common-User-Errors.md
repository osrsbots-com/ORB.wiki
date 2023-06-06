### Error - Unsupported Java Version
`Class has been compiled by a more recent version of the Java Environment (class file version XX.0), this version of the Java Runtime only recognizes class file versions up to XX.0.`

You are attempting to run ORB with an incompatible Java version, ORB requires Java 11.
You can verify your current version of Java by following the instructions [here](https://www.java.com/en/download/help/version_manual.html).
To correct this issue, either un-install the unsupported Java version(s), or directly initialize ORB with the path to Java 11 by following the instructions [here](https://stackoverflow.com/questions/10757851/run-a-jar-file-using-a-specific-jre).

### Error - Firewall
`My Launcher hangs/freezes on downloading a new update!`

If there are no errors in console or log, **and the resources were able to download but not update** - it is likely there is an internet configuration issue. Please check your firewall and consider retrying with it disabled, if you are unable to proceed please [Report an Issue](https://github.com/osrsbots-com/ORB/issues)