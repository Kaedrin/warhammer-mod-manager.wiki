v1.8.16
1. New option to disable generals for custom battles which can be found in the Options menu with the name "Disable Generals for Custom Battles." Please note that this setting affects the user script which affects multiplayer compatibility. All users must have this setting enabled or disabled equally.
2. Full support for all of the settings in the User Script Modification document. Included in the .zip is a .TXT file named "UserScriptModification.txt" which has all of the options option added (Beta) for War2 with their defaults already set. Changing the true/false value will cause KMM to set the value the next time KMM starts and the Launch button is pressed. 
3. New option to disable loading of mod contents (Alpha, FAST performance but some options may not work, ~4x)
4. Test two mods with identical names
5. Add option to delete CA appdata folder
6. Add Troy Support
7. "When sorting by number of conflicts it still lists by order of 1st character rather than number order ie 1, 10, 100, 2, 23, 240 rather than 001. 002. 010, 023, 100, 240." Sort order will be fixed for number of conflicts.
Support for two new RPFM features added
8. New Right-Click option for "Re-Subscribe to Mod" added which will unsubscribe to the mod, delete it from Content and Data, Subscribe to it, and trigger a download
9. Support for two new features in RPFM
10. Error message improved when the game hasn't been run yet (CA AppData directory does not exist)
11. New game detection system detects game location moves
12. Auto-unsub deleted/hidden mods (that are not yours) option
13. Add mergedmodslist.txt to merged mods to display which packs were sourced, including date
14. New options for Open folders in windows explorer for mod author section
15. Merge mod capability will only allow “movie only” and “non-movie” groups to be merged
16. Check for downloads option added
17. Profiles library xml added. On load profile, check if alpha and pop a message if not. Store decisions to preserve non-alpha. 
18. Try to fix adding mods to profiles being added out of alpha order (whatever the sequence is that causes this) so that profiles are always alpha unless a user chooses. When a priority change is done, disable the alpha bark
19. New option -> Deep Clean for Data (all user hak/png files scrubbed, not just loaded ones)
20. Move all new menu code to Menu.cs
21. Unknown author bug investigated
22. Profiles menu now has a new option for "Export Checked Mods to HTML" which includes URLs to their steam page(s)
23. Pack files that have a % in the pack file name now properly give a warning instead of just erroring out
24. Steamworks has been rolled back for greater compatibility at this time
25. Pack type doesn't show when Conflict detect is on?
26. ConflictScanSelectedOnly option
27. RPFM path option now looks for rpfm.exe since the EXE name was changed
28. Force steam update now changes when checked


Moved to 1.9:

1. Content only loading for the titles that support it. No more copying to Data
2. Out of Date check potentially added for 3K
3. Readme option/link at the top added (disabled option moved out of Information, will be incredibly barebones for now as it's going to be more of a FAQ till 1.9 and Content loading get completed)
4. Export Profile to Steam Collection (or Update)
5. Import Profile from Steam Collection 
6. Validate and Clean Data option added which will compare Content and Data and remove anything from Data that is not in Content. WARNING: This is meant for maximum multiplayer compatibility and is NOT meant for mod developers using the Data folder. Be careful when you use this option!
7. Uploader now available
8. Add set alternate path option for Uploads to Author section
9. Add set alternate path option for Mods to Author section
10. Option to add new pack to auto merge
11. Add new option to update auto-merge with modlist.txt file
12. Add option to add steam item to favorites?
13. Backup path can now be set separately for each game
14.  Ability for Mod Author's to have a readme.txt displayed via Right Click option
15. Mods missing from profile on load will be reported to the user
16. Napoleon Support
17. Global search Steam Data, File name, and file contents (if enabled for the last)
18. Review Shogun 2 vs Saga: Fall of the Samurai
19. Review open issues can review/fix/close them