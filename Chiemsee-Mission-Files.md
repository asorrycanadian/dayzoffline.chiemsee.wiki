# How to use/install mission?

1. Create a folder called dayzoffline.chiemsee in your server's mpmissions directory, then extract Mission Files there.

2. Edit serverdz.cfg (in your DayZServer direcory). Near the bottom, define mission as dayzoffline.chiemsee, then save. 

`template="dayzOffline.chiemsee"; // Mission to load on server startup. <MissionName>.<TerrainName>`

3. Copy Chiemsee mod to your DayZServer directory. Dont forget to add the bikey.

4. Add Chiemsee mod to your server start.bat, or management software.

# How to update mission
1. Delete the contents of your mission folder ( dayzoffline.chiemsee), **except for the Storage folder**. These are your persistence files.

2. Place new mission files in your mission folder.

3. Navigate to dayzoffline.chiemsee\storage\data and delete types.001, types.002, and types.bin to reinitialize the loot table.
