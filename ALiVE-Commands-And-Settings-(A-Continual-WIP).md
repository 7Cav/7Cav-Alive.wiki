## Adjust Logistics Force Pool (Currently Disabled)

Military Logistics and the Player Resupply module both work from the Global Force Pool to establish the allowed reinforcement levels for a faction. You can adjust this value on the fly in your own missions to add or remove from the global force pool. If running on a dedicated server, this must be performed on the server side only. 

```[ALIVE_globalForcePool,"BLU_F",20] call ALIVE_fnc_hashSet;```

## Pausing ALiVE

Use the following code on the server to pause and un pause modules completely. Pausing `"ALIVE_SYS_PROFILE"` will stop all simulation of profiles, and prevent spawning / despawning. Pausing OPCOM will stop OPCOM from issuing orders and running battlefield analysis. Pausing civ_population will stop all civilian AI commands and prevent spawning / despawning. 

```
["Module_1","Module_2"] call ALiVE_fnc_pauseModule;
 
["Module_1","Module_2"] call ALiVE_fnc_unPauseModule;
```