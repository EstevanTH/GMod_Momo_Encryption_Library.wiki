Adapting scripts require some experience in Lua. This guide is not for beginners!

Having a good knowledge of the scope of variables in Lua is really important here, to properly split code into different Lua files.

The general rule is that anything that must be present during startup cannot be encrypted because of the delayed loading.

I only give advice about hooks that exist in the `base` gamemode. They are inherited by all gamemodes.

Hooks / events that are shown here are for reference. There are cases where care is needed with other hooks / events.

Do not forget functions that are required by another scripts! They may become missing at the time they are called.

There is no point in keeping empty Lua files.

# Adapt an `autorun` Lua script
For `autorun` scripts, I suggest you to split your code into the following files:
- For encrypt-able code: `lua/protected/myautorun.lua`
- For code that cannot be delayed: `lua/autorun/myautorun.lua`

The most noticeable pieces of code that cannot take place in an encrypted script are:
- [`hook.Add( "EntityRemoved", ... )`](http://wiki.garrysmod.com/page/GM/EntityRemoved)
- [`hook.Add( "Initialize", ... )`](http://wiki.garrysmod.com/page/GM/Initialize)
- [`hook.Add( "InitPostEntity", ... )`](http://wiki.garrysmod.com/page/GM/InitPostEntity)
- [`hook.Add( "OnEntityCreated", ... )`](http://wiki.garrysmod.com/page/GM/OnEntityCreated)
- [`hook.Add( "OnGamemodeLoaded", ... )`](http://wiki.garrysmod.com/page/GM/OnGamemodeLoaded)
- [`hook.Add( "PlayerConnect", ... )`](http://wiki.garrysmod.com/page/GM/PlayerConnect)
- [`hook.Add( "PostGamemodeLoaded", ... )`](http://wiki.garrysmod.com/page/GM/PostGamemodeLoaded)
- [`hook.Add( "PreGamemodeLoaded", ... )`](http://wiki.garrysmod.com/page/GM/PreGamemodeLoaded)

The rest of the code will probably have no trouble.

# Adapt an `autorun/client` Lua script
The exact same rule applies.

For `autorun/client` scripts, I suggest you to split your code into the following files:
- For encrypt-able code: `lua/protected/client/myautorun.lua`
- For code that cannot be delayed: `lua/autorun/client/myautorun.lua`

Encrypted `autorun/client` Lua files are not guaranteed to be loaded after encrypted `autorun` ones, so be careful if your client protected Lua code requires a function from shared protected Lua code.

# Adapt an `entities` Lua script
Rules for `autorun` scripts apply, although there also is `ENT` code that also cannot be delayed:
- The hook [`ENT:Initialize()`](http://wiki.garrysmod.com/page/ENTITY/Initialize)
- The hook [`ENT:OnRemove()`](http://wiki.garrysmod.com/page/ENTITY/OnRemove)
- The hook [`ENT:SetupDataTables()`](http://wiki.garrysmod.com/page/ENTITY/SetupDataTables)
- `ENT` attributes that are parts of the [ENT Structure](http://wiki.garrysmod.com/page/Structures/ENT)

For `entities` scripts, I suggest you to split your code into the following files:
- For *shared* encrypt-able code: `lua/entities/.../shared.lua`
- For *shared* code that cannot be delayed: `lua/entities/.../shared_protected.lua`
- For *client* encrypt-able code: `lua/entities/.../cl_init.lua`
- For *client* code that cannot be delayed: `lua/entities/.../client_protected.lua`

Because the execution context is unusual for encrypted `entities` scripts, you need to adapt them by adding the following pieces of code.

Add the following header at the top of your script:
```lua
----- PROTECTED -----
local className = "my_entity"
local ENT_context = ENT
local ENT = SERVER and ENT_context or scripted_ents.GetStored( className ).t
----- END PROTECTED -----
```
where `"my_entity"` is the entity class name.

Add the following at the end of your script:
```lua
----- PROTECTED -----
if not ENT_context then
	scripted_ents.Register( ENT, className )
end
----- END PROTECTED -----
```

# Adapt a `weapons` Lua script
Rules for `autorun` scripts apply, although there also is `SWEP` code that also cannot be delayed (to be confirmed):
- The hook [`SWEP:Initialize()`](http://wiki.garrysmod.com/page/WEAPON/Initialize)
- The hook [`SWEP:OnRemove()`](http://wiki.garrysmod.com/page/WEAPON/OnRemove)
- The hook [`SWEP:OwnerChanged()`](http://wiki.garrysmod.com/page/WEAPON/OwnerChanged)
- The hook [`SWEP:SetupDataTables()`](http://wiki.garrysmod.com/page/WEAPON/SetupDataTables)
- The hook [`SWEP:SetDeploySpeed()`](http://wiki.garrysmod.com/page/WEAPON/SetDeploySpeed)
- The hook [`SWEP:SetWeaponHoldType()`](http://wiki.garrysmod.com/page/WEAPON/SetWeaponHoldType)
- The hook [`SWEP:TranslateActivity()`](http://wiki.garrysmod.com/page/WEAPON/TranslateActivity)
- `SWEP` attributes that are parts of the [SWEP Structure](http://wiki.garrysmod.com/page/Structures/SWEP)

For `weapons` scripts, I suggest you to split your code into the following files:
- For *shared* encrypt-able code: `lua/weapons/.../shared.lua`
- For *shared* code that cannot be delayed: `lua/weapons/.../shared_protected.lua`
- For *client* encrypt-able code: `lua/weapons/.../cl_init.lua`
- For *client* code that cannot be delayed: `lua/weapons/.../client_protected.lua`

Because the execution context is unusual for encrypted `weapons` scripts, you need to adapt them by adding the following pieces of code.

Add the following header at the top of your script:
```lua
----- PROTECTED -----
local className = "my_weapon"
local SWEP_context = SWEP
local SWEP = SERVER and SWEP_context or weapons.GetStored( className )
----- END PROTECTED -----
```
where `"my_weapon"` is the entity class name.

Add the following at the end of your script:
```lua
----- PROTECTED -----
if not SWEP_context then
	weapons.Register( SWEP, className )
end
----- END PROTECTED -----
```

# Adapt a `gamemode` Lua script
