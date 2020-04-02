## Adjust Logistics Force Pool (Currently Disabled)

Military Logistics and the Player Resupply module both work from the Global Force Pool to establish the allowed reinforcement levels for a faction. You can adjust this value on the fly in your own missions to add or remove from the global force pool. If running on a dedicated server, this must be performed on the server side only. 

```[ALIVE_globalForcePool,"BLU_F",20] call ALIVE_fnc_hashSet;```

## Pausing ALiVE

Use the following code on the server to pause and un pause modules completely. Pausing `"ALIVE_SYS_PROFILE"` will stop all simulation of profiles, and prevent spawning / despawning. Pausing OPCOM will stop OPCOM from issuing orders and running battlefield analysis. Pausing civ_population will stop all civilian AI commands and prevent spawning / despawning. 

```
["Module_1","Module_2"] call ALiVE_fnc_pauseModule;
 
["Module_1","Module_2"] call ALiVE_fnc_unPauseModule;
```

## Adjust Force Size After ALiVE is Initialized

Specify side and number of each group/profile type. Fire the code via script, trigger etc and the OPCOM will now have force cap set to those values and bring in "replacements" to get up to strength. 

```
{
    private _side = [_x, "side", ""] call ALIVE_fnc_hashGet;
 
    if (_side == "WEST") then {
        [
            _x,
            "startForceStrength",
            [
                0, // Infantry
                0, // Motorized
                0, // Mechanized
                0, // Armored
                0, // Artillery
                0, // AAA
                0, // Air
                0  // Sea
            ]
        ] call ALIVE_fnc_hashSet;
    };
} forEach OPCOM_INSTANCES;
```