# How to create rooms

Step 1: Rooms are stored in Assets/Ressources/Rooms/<levelname>

Step 2: Create a new empty GameObject in a level directory and give it a name (number)

Step 3: Add Component "Level Meta Inf" to the GameObject. Set the "room number" in LevelMetaInf to the name
of the GameObject.

Step 4: Create the actual Room. and make it a prefab in the level directory.

Step 5: The first block of the room must be at (0,0,0)

Step 6: Give all Platforms the "ground" layer.

Step 7: Set the last block position in LevelMetaInf

Step 8: Make sure to add a 'Death Zone' and add the "ArturDeathScript" to it. The 'Death Zone' is just a trigger collider underneath the stage to reset the players' positions if they fall off.

Step 9: Give the room the tag "Room".