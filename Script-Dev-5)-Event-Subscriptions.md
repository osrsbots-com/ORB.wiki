#### Events

Using the provided methods from [com.osrsbots.orb.scripts.framework.ORBScript](https://orbclient.com/api/com/osrsbots/orb/scripts/framework/ORBScript.html) - `onPlayerLogin(RSPlayer)` and `onPlayerLogout()` you can easily monitor and track the local player's login state.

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

To listen to RuneLite events use [com.osrsbots.orb.api.util.ScriptUtil](https://orbclient.com/api/com/osrsbots/orb/api/util/ScriptUtil.html) to add/remove the specified class as an event listener. Once this is complete
the registered class may use the `@Subscribe` annotation for any valid events - the subscribing method must be named appropriately relative to the event.

```    
@Override
public void onStart(String[] args){
    ScriptUtil.addSubscriptionListener(this);
}

@Override
public void onStop() {
    ScriptUtil.removeSubscriptionListener(this);
}

@Subscribe
public void onAnimationChanged(AnimationChanged e) {
    final int anim = e.getActor().getAnimation();
}
```