**A lesson/trial can have up to 4 unique sections, two of which are required.**
  
## MISSION (Required)
* The "MISSION" section's header contains the `-MISSION-` tag, as well as the mission's ID (beginning from 1).  
* This section contains information on how the lesson/trial should be set up. This includes a variety of settings, and values that can be adjusted.  
  Some examples:
    * Jump/Attack/Crouch (Enemy AI behavior)
    * Konran/Kanden/PersonaBreak (Player ailments)
    * HPRecover/Counter/Junhudo (Global settings)
    * HP/SP/Burst (Configurable values)
* All information on this section can be found [here](Mission-Section)

## LIST (Required)
* The "LIST" section's header contains the `-LIST-` tag.
* This section includes all actions the player must perform to complete the lesson/trial. 
  Some examples:
    * CmnCancelBurst (One More Burst)
    * NmlAtkThrow (Throw)
    * Persona5C (Stand C)
    * HeatUp (Activate Shadow Frenzy)
* All information on this section can be found [here](List-Section)

## KEY (Optional)
* The "KEY" section's header contains the `-KEY-` tag.
* This section includes the inputs for the trial demonstration.
* Key input is split into three parts: stick input, button input, and the duration of the input.
  Some examples:
    * `2 -AB 6` (Input 2AB for 6 frames)
    * `5 - 180` (Wait for 180 frames)
    * `5 -ABC 10` (ABC for 10 frames)
* All information on this section can be found [here](Key-Section)

## EKEY (Optional)
* The "EKEY" section's header contains the `-EKEY-` tag.
* This section includes inputs for the enemy AI to execute (Same format as the KEY section).
* All information on this section can be found [here](Key-Section)