## Action Modifiers
_**NOTE: Modifiers can be stacked**_
| Command  | Effect | Syntax |
| -------- | ------ | -----  |
| \\|      | Alternative action (Logical OR) | `[Base Action] \| [Alternative Action]` |
| + | Override action name | `[Base Action] + [Override Action]` |
| d | Damage requirement | `[Base Action] d[Damage count]` |
| h | Hit count requirement | `[Base Action] h[Hit count]` |
| i | TO-DO (Used for OMC, maybe "interrupt"?) | `[Base Action] i` |
| a | TO-DO (Used for jc and a few other moves) | `[Base Action] a` |
| p | TO-DO (Used in Lesson Mode for non-attacking actions) | `[Base Action] p` |
| c | Denote action as common to the cast | `[Base Action] c` |
| iOnly | Only show action input | `[Base Action] iOnly` |
| nOnly | Only show action name | `[Base Action] nOnly` |
| n2miss | TO-DO | `[Base Action] n2miss` |
| Special | TO-DO | `[Base Action] Special` |
| Nandodemo | Move can be repeated (TO-DO: Test this) | `[Base Action] Nandodemo` |
| nostylish | Disallow S-Hold (TO-DO: Test this) | `[Base Action] nostylish` |

### Action Examples:
* `UltimateBladeC |UltimateBladeD |UltimateBladeCD +FinalUltimateBlade nOnly`
  * Base action is `UltimateBladeC` (Not marked as common, so name lookup is `"CxBC_UltimateBladeC"` -> "Cross Slash (C)")
  * Actions `UltimateBladeD`/`UltimateBladeCD` are alternatives, and are also valid completions
    * These are also not marked as common, so their names are looked up as follows:
      * `UltimateBladeD` -> `"CxBC_UltimateBladeD"` -> "Cross Slash (D)"
      * `UltimateBladeCD` -> `"CxBC_UltimateBladeCD"` -> "Cross Slash (SB)"
  * Base action name is overridden by `FinalUltimateBlade` ("Cross Slash")
  * Base action input is not displayed ("nOnly" modifier)
* `CmnActHeatUp +HeatUp a c`
  * Base action is `CmnActHeatUp`
    * Given `a` and `c` modifier
    * Action is marked as common, so name lookup is `"CxXX_CmnActHeatUp"`, however there actually is no name for this action
      * This is why its name is overridden with `HeatUp` (`"CxXX_HeatUp"` -> "Activate Shadow Frenzy")

## List of Actions
### Common Actions (Use `c` modifier)
| Action ID | Action Text |
| --------- | ----------- |
| _Freeze | ^mCMD4;^mCMD6 repeatedly when Frozen |
| _Walk | Walk Forward |
| _BWalk | Walk Backward |
| _Dash | Dash |
| _BDash | Backstep |
| _Jump | Jump |
| _AirJump | Double Jump |
| _HighJump | High Jump |
| _Guard | Standing Block |
| _JustGuard | Instant Block |
| _CrouchGuard | Crouching Block |
| _AirGuard | Air Block |
| _Recover | Aerial Recovery |
| _GetUp | Ground Recovery |
| _Negative | Negative Penalty |
| _BadStatus | Ailment |
| _Kakusei | Awaken |
| _PersonaBreak | Persona Break |
| _Counter | Counter |
| _FirstAttack | First Attack |
| Again | One more time |
| Sakuseichu | Creating |
| NmlAtkCounterAssault | Guard Cancel |
| CmnGCSurinuke | Guard Cancel Evasive Action |
| CmnDamageBurst | Reversal Burst |
| CmnMaximumBurst | MAX Burst |
| CmnCancelBurst | One More Burst |
| BurstObj_Cancel | One More Burst |
| CmnActLockReject | Throw Escape |
| NmlAtkThrow | Throw |
| NmlAtkAirThrow | Air Throw |
| CmnActUkemiAir | Air Recovery |
| CmnActUkemiLeap | Ground Recovery |
| CmnAirTurn | Aerial Turn |
| CmnMiniJump | Hop |
| CmnOneMoreCancel | One More Cancel |
| CmnSurinuke | Evasive Action |
| Chudan | All-Out Attack |
| ChudanOiuchi | All-Out Rush |
| ChudanOiuchiMax | All-Out Rush |
| ChudanFinish | All-Out Finish (Launch) |
| ChudanBlow | All-Out Finish (Blowback) |
| CmnFAirDash | Aerial Dash |
| CmnBAirDash | Aerial Backstep |
| CmnBDash | Backstep |
| NmlAtk5A | Stand A |
| NmlAtk5A2nd_P4U2 | Additional A |
| NmlAtk5A3rd_P4U2 | Additional A |
| NmlAtk5A2nd | Additional A |
| NmlAtk5A3rd | Additional A |
| NmlAtk2A | Crouch A |
| NmlAtk5B | Stand B |
| NmlAtk2B | Crouch B |
| NmlAtkAir5A | Jump A |
| NmlAtkAirAB | Jump A + B |
| NmlAtkAir5B | Jump B |
| NmlAtkAir5B2nd | Additional B |
| NmlAtkAir2B | Jump \xc2\x93 + B |
| NmlAtkAir2A | Jump \xc2\x93 + A |
| NmlAtk5C | Stand C |
| Persona5C | Stand C |
| NmlAtk2C | Crouch C |
| Persona2C | Crouch C |
| NmlAtk5D | Stand D |
| Persona5D | Stand D |
| NmlAtk5D2nd | Additional D |
| NmlAtk2D | Crouch D |
| Persona2D | Crouch D |
| NmlAtkAir5C | Jump C |
| PersonaAir5C | Jump C |
| PersonaAir2C | Jump \xc2\x93 + C |
| NmlAtkAir5D | Jump D |
| PersonaAir2D | Jump \xc2\x93 + D |
| PersonaAir5D | Jump D |
| Ashibarai | Sweep |
| CmnOneMoreCancelDash | One More Cancel Dash |
| ChudanJump | All-Out Attack Jump |
| CmnActJumpExUpper | Jump Cancel |
| CmnActFDash | Dash Cancel |
| CmnActBDash | Backstep Cancel |
| Reversal3000 | Perform a counterattack that inflicts over 3000 damage! |
| Reversal4000 | Perform a counterattack that inflicts over 4000 damage! |
| Reversal5000 | Perform a counterattack that inflicts over 5000 damage! |
| DamageOver3000 | Inflict over 3000 damage in one combo! |
| DamageOver4000 | Inflict over 4000 damage in one combo! |
| DamageOver5000 | Inflict over 5000 damage in one combo! |
| DamageOver6000 | Inflict over 6000 damage in one combo! |
| DamageOver7000 | Inflict over 7000 damage in one combo! |
| DamageOver8000 | Inflict over 8000 damage in one combo! |
| DamageOver9000 | Inflict over 9000 damage in one combo! |
| DamageOver9500 | Defeat Yu! |
| DamageOver10000 | Inflict over 10000 damage in one combo! |
| HeatUp | Activate Shadow Frenzy |
| _HeatUp | Activate Shadow Frenzy |

### Narukami (BC)
| Action ID | Action Text |
| --------- | ----------- |
| ReversalAction | Big Gamble |
| ReversalActionAir | Big Gamble |
| MidAssaultA | Raging Lion (A) |
| MidAssaultB | Raging Lion (B) |
| MidAssaultAB | Raging Lion (SB) |
| AirMidAssaultA | Raging Lion (A) |
| AirMidAssaultB | Raging Lion (B) |
| PersonaLowAssaultC | Swift Strike (C) |
| PersonaLowAssaultD | Swift Strike (D) |
| PersonaLowAssaultCD | Swift Strike (SB) |
| DashAssaultA | Heroic Bravery (A) |
| DashAssaultB | Heroic Bravery (B) |
| DashAssaultAB | Heroic Bravery (SB) |
| ElectricBall_HontaiC | Zio (C) |
| ElectricBall_HontaiD | Zio (D) |
| ElectricBall_HontaiCD | Zio (SB) |
| UltimateLaserLandC | Ziodyne (C) |
| UltimateLaserLandD | Ziodyne (D) |
| UltimateLaserLandCD | Ziodyne (SB) |
| UltimateAssaultA | Lightning Flash (A) |
| UltimateAssaultB | Lightning Flash (B) |
| UltimateAssaultAB | Lightning Flash (SB) |
| UltimateLaserAirC | Ziodyne (C) |
| UltimateLaserAirD | Ziodyne (D) |
| UltimateLaserAirCD | Ziodyne (SB) |
| UltimateBladeC | Cross Slash (C) |
| UltimateBladeD | Cross Slash (D) |
| UltimateBladeCD | Cross Slash (SB) |
| Ichigeki | Myriad Truths |
| UltimateWildRush | Thunder God Dance |
| UltimateWildRush_1st | Additional A |
| UltimateWildRush_2nd | Additional A |
| UltimateWildRush_3rd | Additional B |
| UltimateWildRush_4th | Additional C |
| UltimateWildRush_5th | Additional B |
| UltimateWildRush_6th | Additional C |
| UltimateWildRush_7th | Additional D |
| UltimateWildRush_8th | Additional AB |
| UltimateWildRush_9th | Additional Attack |
| PersonaUltimateWildFinish | Finish |
| StylishAsssault | Swift Strike (D) |
| StylishLaser | Ziodyne (C) |
| StylishMidAsssault | Raging Lion (A) |
| StylishBlade | Cross Slash (C) |
| UltimateLaserAir | Ziodyne |
| HoldLowAssault | Swift Strike (D) |
| ReversalActionAdd | Extra Attack |
| FinalUltimateBlade | Cross Slash |

### Yosuke (YO)