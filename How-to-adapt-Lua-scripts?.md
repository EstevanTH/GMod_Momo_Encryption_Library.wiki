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
- `hook.Add( "EntityRemoved", ... )`
- `hook.Add( "Initialize", ... )`
- `hook.Add( "InitPostEntity", ... )`
- `hook.Add( "OnEntityCreated", ... )`
- `hook.Add( "OnGamemodeLoaded", ... )`
- `hook.Add( "PlayerConnect", ... )`
- `hook.Add( "PostGamemodeLoaded", ... )`
- `hook.Add( "PreGamemodeLoaded", ... )`

The rest of the code will probably have no trouble.

# Adapt an `autorun/client` Lua script
The exact same rule applies.

For `autorun/client` scripts, I suggest you to split your code into the following files:
- For encrypt-able code: `lua/protected/client/myautorun.lua`
- For code that cannot be delayed: `lua/autorun/client/myautorun.lua`

Encrypted `autorun/client` Lua files are not guaranteed to be loaded after encrypted `autorun` ones, so be careful if your client protected Lua code requires a function from shared protected Lua code.

# Adapt an `entities` Lua script

# Adapt a `weapons` Lua script

# Adapt a `gamemode` Lua script
