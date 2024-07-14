### Create Config
```
    @ConfigGroup(TestScript.CONFIG_GROUP_KEY)
    public interface ScriptConfig extends Config
    {

        @ConfigItem(
                keyName = "chopTree",
                name = "Chop Trees",
                description = "Should the player chop normal trees?",
                position = 1
        )
        default boolean chopTrees()
        {
            return true;
        }
    }
```

`Note:` *This [blog post](https://www.osrsbox.com/blog/2018/08/18/writing-runelite-plugins-part-3-config/#:~:text=These%20configuration%20menus%20are%20viewable,options%20for%20all%20RuneLite%20plugins) details the different types of options available in RuneLite configs with images of each type and information on how to use them properly!*

<br/>


### Register Config
``` 
    public static final String CONFIG_GROUP_KEY = "ScriptConfig";

    @Subscribe
    public void onConfigChanged(ConfigChanged e) {
        if (e.getGroup().equals(CONFIG_GROUP_KEY)) {
            log.info(e.getKey() + "=" + e.getNewValue());
        }
    }


    @Override
    public void onStart(String[] args) {
        ClientUI.addConfigPanel("TestScript", new ScriptConfig() {});
        ORB.getInstance().addSubscriptionListener(this);
    }
 
  @Override
    public void onStop() {
        ORB.getInstance().removeSubscriptionListener(this);
        ClientUI.removeConfigPanel("TestScript");
    }
```

<br />


### Reference Config
```Config config = ClientUI.getConfig(ScriptConfig.class);```



