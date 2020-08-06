```Full Test Checklist

Pre-test checklist (In the editor)
1. Multiplayer Attributes check
 1a Type
  a Game Type: Cooperative Mission
  b Min Players: 1
  c Max Players: 80
 1b Lobby
  a Summary: Blank
  b Enable AI: Unchecked
  c Auto Assign Slots: Unchecked
 1c Respawn
   a Respawn: Respawn on Custom Position
   b Rulesets: Only 'Select respawn position' checked
   c Respawn Delay: 00:00:05
   d Vehicle respawn Delay: 00:00:00
   e Show scoreboard: Checked
   f Allow Manual Respawn: Checked
   g Allow AI Score: Unchecked
 1d Tasks
  a Shared objectives: Enabled with task propagation
 1e Revive
   a Revive Mode: Disabled
   b Skip remaining settings

Main Test Checklist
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
