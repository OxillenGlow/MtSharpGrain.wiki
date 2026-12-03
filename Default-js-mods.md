in construction 🚧

Go [here](https://github.com/OxillenGlow/MtSharpGrain/tree/main/src/main/resources/mods) for actual code

## Message convention and use

### Kill player
To kill a player send a JSON.stringify(JSONobject) that has fields

```js
{
    messageType: "die",
    reason: "you staved" // or anything else here
}
```

```
{
    messageType: "ranged attack",
    x: 10012.5,
    y: 18.0,
    z: -4.2,
    damage: 40,                    // % player heart points if player is inside radius
    radius: 6,
    reason: "grenade"
}
```


### Placement
When a block is placed and placement is registered and intercepted by Open_Inventory/SurvivalFramework mod pack, a message of content:

```js
{
    messageType: "blockNotifyFromFramework",
    x: x, y: y, z: z,
    pre: pre, //the block before
    post: post //the block after
}
```
strinified will be sent out
> [!WARNING]
> Inventory has been moved to java side so best to use the Engine api to register listeners for block place.
### Send messages with 
```
Mod.send(JSON.stringify({
    messageType: "someType",
    //... rest of message
}));
```

### Recive messages with
```
function onReceive(data, fromPack) {
    var msg;
    try {
        msg = JSON.parse(data);
    } catch (e) {
        return; // not JSON — not meant for us
    }
    // ... rest of your on recive stuff
}
```

There is already a system for making simple NPCs see [this](https://github.com/OxillenGlow/MtSharpGrain/blob/main/src/main/resources/mods/npcs/SIMPLE-USAGE.md).