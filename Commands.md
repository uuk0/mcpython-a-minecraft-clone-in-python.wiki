Commands are definited in chat.py

the following commands are definited:

-/give [itemname] ([amount]): give the amount of item (default 1) to the player
-/clear: clears the inventory
-/kill: kill the player
-/gamemode [id]: set the gamemode
-/tp [x] [y] [z]: teleport the player
-/setblock [x] [y] [z] [blockname]: set at the position the given block
-/fill [sx] [sy] [sz] [ex] [ey] [ez] [blockname] ("replace" [blockname]):
     fill the given area with the given block replacing blockname (default: all)
-/setPlace [id] [itemname] ([amount]) set the inventory place to itemname with amount (default: 1)
-/save [worldname]: save the world
-/change [idA] [idB] change the items in  both slots
-/info: give informations about the block looking at
-/nbtNameInfo: returns all nbt-names of the block looking at
-/nbtchange [name] [value]: set the nbt value at the block looking at to value (coding in config.py)
-/nbtread [name]: give the nbt value of the block looking at
-/texupdate: update the textur of the block looking at
-/changeinventory [mode] ...: change the inventory:
    - mode == 1: [id] [x] [y]:  set the position of the slot
-/itemnbtread: read stored block nbt in selected item
-/updatecrafting: update the player-intern crafting system
-/itemnameread: read the name of the selected item
-/getOpenGuis: read the opened guis
-/resetInventory: resets all open inventory (except the hotbar) to visbale state False
-/generate: generate the chunk you are into
-/load [worldname]: load the world
-/generatechunk [x] [z]: generate the chunk
-/movecamera [x] [y]: change the camera axis
-/gamerule [name] [value]: change the gamerule (in config.txt) for the local game
-/resetslots: reset the positions of ALL slots
-/list [group]: list all items of the group. arival groups: items, blocks
-/reload: reload all chunks
-/savestructur [name] [sx] [sy] [sz] [ex] [ey] [ez] {bool copyair}: save the given area to file
-/gamestatechange [name]: change the game state (list in initscript.txt)
-/backup {name}: make a backup
-/summon [name] [x] [y] [z]: summon the given entity at the gievn position