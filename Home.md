Welcome to the EdiZon-SE wiki!

Focusing on search functionality. This fork aim to enhance the memory location search functionality and to create pointer that points to the found memory location.

Here are the steps to do pointer chain search in app. 
1. Clear previous search result if any.
2. Perform a search of type pointer when the game is in the state you want. (Press Lstick down will quickly setup the search). The result of this search is used for subsequent pointer search. Very important to get it right to find the pointer chains.
3. Select the bookmark with address you want to find the pointer chain that targets it. 
4. Press Lstick down will start the search with default configuration. 
5. Or press LZ+Y to go setting page for the search parameters. Move the cursor to the position you want to modify and press L or R to increment or decrement the value. Some value cannot be modified at the moment. Press + to start the search.
6. Results are appended to the bookmark list. Test them to see the validity of the chain when the game state change, especially after relaunching the game. When satisfied that a good bookmark entry is found press Y while highlighting the bookmark to add it to the cheat code file.
7. Pointer search can be paused by holddown ZL+B. Normal functionality of the app is all available while pointer search is pause. 
8. Start pointer search again to resume (step 4 or 5), in resume case the currently search parameters are used for future iteration of the loop, intermediate targets that are queued up for processing is preserved. Very important to ensure memory search results is valid before continuing the pointer chain search, repeat step 2 if necessary. To abort the search and start from scratch press ZL+"+". 

Interpreting the pointer chain search status display.

  F=(pointer chain found) Z=(depth from target):(index to intermediate target being processed currently at this depth)/(total number of intermediate targets at this depth)   

Steps to export dump to PC app and import results back to EdiZon SE
1. Select bookmark with target memory location. The game must be in the correct state where this memory location is valid. 
2. Press LZ+Y to go into pointer search setting. Press LZ+Y again to dump the file. The cursor will stop blinking and the LED will flash for a short while. When the cursor starts to blink again the dump is done. The file created is named "(titleID).dmp(x)". x starts from 1 and increment from there(Plan to make use of multiple dump in future release, currently only one dump is used).
3. Stop EdiZon SE (must do this for the dump to be accessible from PC). Copy (titleID).dmp(x) to PC. 
4. Launch pointersearcher SE on PC (A fork from pointersearcher 0.4 with changes to enable importing and exporting to EdiZon SE). Click on the top left corner box underneath the word "Path". Pick the dump file to load. Click on "Read 1st Dump Data" box to import the dump. 
5. Set the search parameters "MaxDepth", "OffsetNum", "OffsetRange". (The "TargetAddress" box has the memory location of the bookmark, this can be changed to another target as long as the state of the game is correct for this other target when making the dump, no need to make multiple dump to search for pointer chains what are valid at the same time for different targets.) 
6. Click on "Reset and Search" box to start the pointer search based on "MaxDepth", "OffsetNum", "OffsetRange" and "TargetAddress".
7. "Book Mark File" box is prefilled with the dump file path. Edit this box to have the filename "(titleID).bmk". 
8. Click "Export to EdiZon SE" box to create "(titleID).bmk". 
9. Copy "(titleID).bmk" to edizon directory on switch.
10. Make sure the game is in the correct state where the pointer chain should be valid. 
11. Launch EdiZon SE. Select a bookmark(bookmark selected is not important for this step). Press LZ+"+" to import "(titleID).bmk". Pointer chains from "(titleID).bmk" that can resolve into valid memory location will be added to bookmark for further testing and validation. 









what right stick down and left stick down do. Right stick down relates to memory edit and Left stick down relates to pointer search. Just try it to figure it out. New key combo ZL+Y to get into pointer search setup when bookmark . 

