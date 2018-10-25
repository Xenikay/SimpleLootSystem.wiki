
Currently, only three hooks are available for use all of which are server-side.



```lua
XeLootingSystemDropStart(Entity self, Player ply)
```

#### Description
    Called right after the NextSearch values are set on the entity but before the item to be dropped is determined


#### Arguments
    Entity self
        The entity being looted

    Player ply
        The player looting

#### Returns
    boolean
        Return true to override the rest of the looting method.



-----------------------------------------------------

```lua
XeLootingSystemDropResultDetermined(Entity self, Player ply, string result)
```

#### Description
    Called when the item to be dropped is determined but before it's spawned


#### Arguments
    Entity self
        The entity being looted

    Player ply
        The player looting

    string result
        The item to be dropped, can be any of the keys in the entity's lootList

#### Returns
    boolean
        Return true to override the rest of the looting method.


-----------------------------------------------------
