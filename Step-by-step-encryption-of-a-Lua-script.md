The guide will help you through the process of encrypting a *shared* or a *client* Lua script.

I will try to be clear and easy, but if you have any problem while trying to understand, please post an issue.

I will not deal with encrypted Lua files that include other encrypted Lua files.

Every console command that I tell you to run is always to be entered in the server's console.

# Step 1: Adapt your Lua scripts
You need to make sure that your scripts can be encrypted.
- Supported scripts are: `autorun`, `autorun/client`, `gamemode`, `entities`, `weapons`.
- You need to split parts that can be encrypted and parts that cannot be into 2 different Lua files.

You need to understand that encrypted files will by loaded by the client after startup because decryption information will arrive late.

Note that, for clientside encrypted files:
- `GM` / `hook.Add()` / `ENT` / `SWEP` hooks that happen at initialize time will be ignored because they will be loaded late.
- `gamemode` / `entities` / `weapons` scripts require an additional header before encryption, because they won't be loaded in the same context they usually are otherwise.

See {TODO: the page about how to adapt the scripts}.

# Step 2: Move files that you want to encrypt
Now it's time to move your non-encrypted files into a safe folder, outside of Lua folders.  
You can choose `garrysmod/data/momo_encryption/myaddon/`. Do not forget to create that folder.

By doing this, you keep clear files for future edits in a safe place.

# Step 3: Generate a key
For safety, avoid reusing keys and do your best to make them unique. This applies when you update a file, when you change encryption method and when you encrypt different files.

To generate a new key, type in the console and copy-paste the returned value in your text editor:
```lua
lua_run print( momo_encryption.CreateKey( bits ) )
```
where `bits` is the number of bits in the key (default 64, recommended 512).

The length of the key depends on the requirement of the encryption method, when specified. The longer the key is, the safer the encryption will be.

# Step 4: Encrypt your Lua file

# Step : Make inclusions
