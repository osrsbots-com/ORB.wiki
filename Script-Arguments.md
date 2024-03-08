## Supported

`--proxy` **Opens the ProxyManager instead of the Launcher**

`--proxy:#` **Runs the game client with selected proxy index**

`--world:#` **Loads the game client on the selected world number**

`--account:#` **Initialize game client with selected account index**

`--script:name` **Initialize game client with selected script name**

`--script-args:xxxx` **Provides start arguments for selected script**


### Notes:

Echo supports the following: `--script-args:leader` and `--script-args:follower`

Multiple script arguments should be ; EX: `--script-args:one;two;three`

## Example

`java -jar ORB_Launcher.jar --proxy:1 --world:301 --account:1 --script:echo --script-args:leader`



## One-Click

Easily run multiple accounts with a batch script!

Provided is an example script that will launch multiple instance of ORB using quick-start args, with a 15s delay between each client!

**[one-click.bat](https://pastebin.com/gEvWqPSG)**