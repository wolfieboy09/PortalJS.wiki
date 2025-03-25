# The Required Methods
Creating portals must go in the **startup** folder
```js
PortalEvents.register(event => {
    // We start a new portal
    event.create()
        .frameBlock("minecraft:dirt") // The portal frame we want to use. For this example, let's use dirt
        .setDestination("minecraft:the_end") // We need to tell the portal where to send players (and entities) to. Let's go to the end for this example
        // This is optional, but here you can set the portal color here. This is the color orange
        .tint(0xFCBA03)
})
```
Yay! You just created a basic portal <br>
![image](https://github.com/user-attachments/assets/8bc0457d-8e5d-44d0-8243-f831082fad56) <br>
*The color is broken, yes, but other then that, it works*

# Pre/Post Teleportation
## Pre Teleportation
Let's say you only wanted players to enter the portal, and nothing else. You can do the following:
```js
.beforeTeleportation(entity => {
   // You can do stuff with the entity, like check if it's a player or not
   // You will need to return one of the following:
   // ShouldTP.CONTINUE - Allow the entity to enter the portal
   // ShouldTP.CANCEL   - Do not allow the entity to enter the portal
})
```

# Post Teleportation
Want to do something after an entity is teleported?
```js
.afterTeleportation(entity => {
   console.log("Entity teleported: " + entity.getName().getString())
   // No need to return anything here. It's stuff after it get's teleported.
})
```

# Random Ticking
You can have a method that will randomly tick.
```js
.onRandomTick(context => {
    // Context supplies you with four things:
    // context.state - BlockState
    // context.level - ServerLevel
    // context.pos   - BlockPos of the portal block
    // context.randomSource - The RandomSource context   
})

```

# Sounds
## Inside the portal
This will play a sound when inside the portal (pre-teleportation).
Three things are needed: A SoundEvent, sound pitch, and sound volume
```js
.inPortalAmbienceSound("your sound event here", 1, 1)
```

## After Teleportation
Same thing as above, but this is played after teleported
```
.afterTeleportationAmbienceSound("your sound event here", 1, 1)
```
```