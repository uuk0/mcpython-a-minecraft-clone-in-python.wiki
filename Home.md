Wiki for the game

the game has a litle world-generator wich is using some of the blocks in the game. It came from the orginal-code. located in worldhandler.py

it contains a not efficend load and save system. loading took too long

it has a crafting system (only 2x2) in inventory. crafting-recipis are definited in crafting.py

it has a command line with the following commands:
 -/help: not implemented
 -/give item [amount]: give the player the item with the given amount. default amount 1
 -/clear: clear all inventory-slots in playerinventory
 -/kill: kill the player. at the moment the player is only teleported
 -/gamemode: set the gamemode of the player. 0, 1, 2, 3
     -0: player can die. can only brake brakeable blocks, this not instant
     -1: player can't die. infinity blocks, can break all blocks instant

wood_log: change directon with nbt: side: U, D, N, O, S, W, A: A is all sides the side textur
     -2: player can die. can't brake any block
     -3: player can't die. player has no physikal system (taht mens he don't fell and can go throw all blocks)
 -/tp x y z: telepotz the player to the given position
 -/setblock x y z blockname: set the block at the position to blockname
 -/fill: not working
 -/setPlace itemname [amount]: set the place in the inventory to item with amount(default 1)
 -/save: save the world (not good)
 -/change place1 place2: change the items between place1 and place2
 -/sort: sort the inventory after names (not working)
 -/info: get informations of the block looking at
 -/nbtNameInfo: return all nbt-tag titels
 -/nbtchange nbt-name value: change the nbt value
 -/nbtread nbt-name: return the value of an nbt-value
 -/texupdate: update an block-textur
 -/changeinventory id x y: move an inventory-slot to the given position
 -/itemnbtread: get block-nbtdatasave of selected item
 -/updatecrafting: update the crafting-slot-input and output
