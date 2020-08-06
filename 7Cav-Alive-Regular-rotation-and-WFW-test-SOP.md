## Full Test Checklist

1. Admin login works correctly
2. Vehicles spawn correctly
3. ALiVE Initializes correctly
4. ALiVE Debug is not on
5. All player slots are nominal
 5a. Slot spawns in in the correct location
 5b. Slot respawns correctly
 5c. All slot permissions are nominal (Vehicle, ACE Medical, ACEX Fortify, Zeus)
6. All Arsenals work correctly
7. Arsenal blacklist is correct
8. All Logistics spawners work correctly
9. ALiVE AI are spawning with nominal group types, total number of AI, and in correct locations
10. ALiVE AI are not spawning inside the main base
11. ALiVE AI are automatically removed upon entering the main base
12. All vehicles are respawning correctly after being destroyed


## Local Testing
First in order to ensure that the game does not crash upon loading the mission, you must comment out a line in two script files.
* In initServer.sqf comment out `#include "\serverscripts\zeusserverscripts\secretKey.sqf"`
* In scripts\server\curator.sqf comment out `#include "\serverscripts\zeusserverscripts\tac2_zeus_guids.sqf"`
You are now ready to test the mission. Make sure you do NOT commit these changes to your local branch.