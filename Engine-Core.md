### 1. Steamworks initialized. 
* Set up a singleton for Steamworks
* Set up the core data structs
Separate Steam Core from UI app
Separate Profiles from Manager data (KMM -> Profiles, Manager)
Update Steamworks

### 2. Steam checked to see if it is running. 
* Add a latency check/timer for when Steam is lost/sleeping/braindead since it's an async call
* Exit if Steam is not running with a warning after the timer


### 3a. First Time Initialization Logic:
* Use Spacewar to initialize Steamworks ID
* Load SteamIDs from CoreIDs.XML so the list of all Total War games is current (along with AppDataGameName and ExeName). _Footnote: This list is based on actual install experience or from knowledgeable information provided by others to update the list/information. The exe name could be picked up dynamically but the appdata folder name is typically a mashup of words so is much harder to find correctly when multiple titles are installed_
* Scan for all Total War titles owned (read SteamIDs from CoreIDs.XML) and record their **ExePath, IsOwned, and SteamID** in GameDataV2.xml _Footnote: I believe the API will give you a blank value if you own the game and you don't have it installed, I'll verify this when I test Empire and the like. This won't be an issue due to the dynamic filepath pickup later_
* Assign AppDataGameName and ExeName based on SteamIDs from the CoreIDs.XML data
* "Ownership" has now been established
* Set Warhammer 2 or the last owned+installed game in the list (if Warhammer 2 is not owned/not installed) as the "Current" game for KMM so it uses that game when it starts next. Installed is defined as the ExePath is valid and the ExeName + ExePath results in a valid exe located there
* Close down Steamworks and Exit after firing a message about needing to restart


### 3b. After Initial Setup Logic:
* Check to see if the path for the "Current" game is still valid
* If it is not: use the steam api to get the current ExePath
* If it returns NULL/Blank, the game is not installed and you need to switch to another owned+installed game
* Start at the first game in the owned list and check the install path for a valid game (then check steam for the current path) till you find an installed game
* Error out if you don't find any games at all (which you should never see this error, why did they launch KMM?!)
* Assign the SteamID for the Current game (and it's path) now that you have finally chosen one
* Continue to preference loading once you have a valid location (or game):

### 4 Preference Loading Logic:
* Out of date moved to per xml file, per game


### 5 Game Specific Logic:
* Backup path can be set separately for each game
Steam Info cached, considered stale, updated if author not unknown

### 6 Workshop/Content Folder Logic:
*
Detect thumbnail issues
Cleanup methods
Load from content by default

### 7 Data Folder Logic:
*
Detect thumbnail issues
Cleanup methods

### 8 File Handling Logic:
*
Rename mods
Merge Mods
Steam Info cached, considered stale, updated if author not unknown
Unsubscribe
Delete
Unsubscribe and Purge
Cleanup methods

### 8 Backup Folder Logic:
* Backup path can be set separately for each game
Detect thumbnail issues
Backup folders (multiple)
Unsubscribe
Cleanup methods
Autobackup of CA files

### 9 User Mod Folder Logic:
*
Detect thumbnail issues
Allow migration of folders (user path)

### 10 File Loading Logic:
*  File content loading at start Affects merge, view contents, ect

### 11 Upload Folder Logic:
*

