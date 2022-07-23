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
### Common Actions
**NOTE: (Use `c` modifier)**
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
| Action ID | Action Text |
| --------- | ----------- |
| ReversalAction | Dodge |
| KakeagariA | Dash Spring (A) |
| KakeagariB | Dash Spring (B) |
| KakeagariAB | Dash Spring (SB) |
| MoonsaltMoveA | Moonsault (A) |
| MoonsaltMoveHaseiA | Moonsault (A) |
| StylishMove | Moonsault (A) |
| MoonsaltMoveB | Moonsault (B) |
| MoonsaltMoveHaseiB | Moonsault (B) |
| MoonsaltMoveAB | Moonsault (SB) |
| MoonsaltMoveHaseiAB | Moonsault (SB) |
| MoonsaltSlashA | Crescent Slash (A) |
| MoonsaltSlashB | Crescent Slash (B) |
| StylishSlash | Crescent Slash |
| VSlashC | Flying Flash Cut (C) |
| VSlashHaseiC | Flying Flash Cut (C) |
| VSlashD | Flying Flash Cut (D) |
| VSlashHaseiD | Flying Flash Cut (D) |
| VSlashCD | Flying Flash Cut (SB) |
| VSlashHaseiCD | Flying Flash Cut (SB) |
| WarpLowSlashC | Mirage Slash (C) |
| WarpLowSlashD | Mirage Slash (D) |
| PersonaTentarahuC | Tentarafoo (C) |
| NmlAtkAir2B | Jump ^mCMDAB; |
| Tatsumaki | Garudyne (C) |
| TatsumakiD | Garudyne (D) |
| TatsumakiCD | Garudyne (SB) |
| StylishTatsumaki | Garudyne (C) |
| StylishKunai | Flying Kunai (A) |
| StylishVSlash | Flying Flash Cut (C) |
| UltimateSukukaja | Sukukaja |
| UltimateSukukajaC | Sukukaja (C) |
| UltimateSukukajaD | Sukukaja (D) |
| UltimateSukukajaCD | Sukukaja (SB) |
| UltimateKunai | Shippu - Nagareboshi |
| UltimateKunaiCD | Shippu - Nagareboshi (SB) |
| Ichigeki | Brave Blade |
| KunaiHit_C | Flying Kunai (A) |
| KunaiHit_D | Flying Kunai (B) |
| KunaiHit_CD | Flying Kunai (SB) |
| HoldTentarahuC | Tentarafoo (C) |
| Sukukaja5A | Stand A (Sukukaja) |
| Sukukaja5A_2nd | Additional A |
| Sukukaja5A_3rd | Additional A |
| Sukukaja5A_4th | Additional A |
| Sukukaja5A_Finish | Additional A |
| StylishKakeagari | Dash Spring (A) |
| StylishUltimateKunai | Shippu - Nagareboshi (D) |
| DamageOver8000 | Inflict over 8000 damage in one combo! |
| FinalTentarahu | Tentarafoo |
| WarpLowSlash | Mirage Slash |

### Chie (CE)
| Action ID | Action Text |
| --------- | ----------- |
| ReversalAction | High Counter |
| ReversalActionBoth | High Counter |
| ReversalActionAir | High Counter (mid-air) |
| AbaremakuriA | Rampage (A) |
| AbaremakuriB | Rampage (B) |
| AbaremakuriAB | Rampage (SB) |
| AirAbaremakuriA | Rampage (A) |
| AirAbaremakuriB | Rampage (B) |
| AirAbaremakuriAB | Rampage (SB) |
| NoutenotoshiA | Skull Cracker (A) |
| NoutenotoshiB | Skull Cracker (B) |
| NoutenotoshiAB | Skull Cracker (SB) |
| 100inchPunchA | Herculean Strike (A) |
| 100inchPunchB | Herculean Strike (B) |
| 100inchPunchAB | Herculean Strike (SB) |
| DragonKickC | Dragon Kick (C) |
| DragonKickD | Dragon Kick (D) |
| DragonKickCD | Dragon Kick (SB) |
| AirDragonKickC | Dragon Kick (C) |
| AirDragonKickD | Dragon Kick (D) |
| AirDragonKickCD | Dragon Kick (SB) |
| PersonaKokutengekiC | Black Spot (C) |
| PersonaKokutengekiD | Black Spot (D) |
| PersonaKokutengekiCD | Black Spot (SB) |
| PersonaGodHandC | God's Hand (C) |
| PersonaGodHandD | God's Hand (D) |
| PersonaGodHandCD | God's Hand (SB) |
| UltimateCharge | Power Charge  |
| UltimateChargeA | Power Charge (A) |
| UltimateChargeB | Power Charge (B) |
| meteoHit_C | Agneyastra (C) |
| meteoHit_D | Agneyastra (D) |
| Ichigeki | Galactic Punt |
| Stylish100inchPunch | Herculean Strike (A) |
| StylishDragonKick | Dragon Kick (C) |
| StylishAbaremakuri | Rampage (A) |
| StylishNoutenotoshi | Skull Cracker (A) |
| StylishGodHand | God's Hand (D) |
| StylishGodHandC | God's Hand (C) |
| StylishmeteoHit | Agneyastra (C) |
| PersonaHit_5C | Stand C |
| PersonaHit_2C | Crouch C |
| PersonaAir8D | Jump \xc2\x91 + D |
| FinalGodHand | God's Hand |
| FinalAbaremakuri | Rampage |
| Final100inchPunch | Herculean Strike |
| FinalNoutenotoshi | Skull Cracker |
| FinalMeteo | Agneyastra |
| FinalDragonKick | Dragon Kick |
| FinalKokutengeki | Black Spot |
| Persona2D2nd | Additional Attack |
| Persona2D2ndi | ^mCMDD; |
| HoldDragonKick | Dragon Kick (D) |
| HoldDragonKicki | Hold ^mCMDA; then release at S Hold Lv1 |
| HitCountOver80 | Perform a 80+ hit Combo! |

### Yukiko (YU)
| Action ID | Action Text |
| --------- | ----------- |
| Sensu_5B | Stand B |
| Sensu_5B2nd | Additional B |
| Sensu_2B | Crouch B |
| Sensu_Air5B | Jump B |
| ReversalAction | Dia |
| LandAgiA | Agi (A) |
| LandAgiB | Agi (B) |
| LandAgirao | Agi (SB) |
| AirAgiA | Agi (A) |
| AirAgiB | Agi (B) |
| AirAgirao | Agi (SB) |
| AgishotA | Agi (Explosion) |
| AgishotB | Agi (Explosion) |
| AgishotAB | Agi (Explosion) |
| AgishotAB2nd | Agi (Explosion) |
| MaharagiC | Maragi (C) |
| MaharagiD | Maragi (D) |
| Maharagion | Maragi (SB) |
| Maharagi | Maragi |
| FireBoosterC | Fire Boost |
| FireBoosterD | Fire Break |
| FireBoosterCD | Fire Amp |
| PersonaFireAttackA | Flame Dance (A) |
| PersonaFireAttackB | Flame Dance (B) |
| PersonaFireAttackAB | Flame Dance (SB) |
| PersonaFireBirdA | Phoenix Flame Swirl (A) |
| PersonaFireBirdB | Phoenix Flame Swirl (B) |
| PersonaFireBirdAB | Phoenix Flame Swirl (SB) |
| AgidineC | Agidyne (C) |
| AgidineD | Agidyne (D) |
| AgidineCD | Agidyne (SB) |
| MaharagidineC_Frontfire_col | Maragidyne (C) |
| MaharagidineC_Backfire_col | Maragidyne (C) |
| MaharagidineD_Frontfire_col | Maragidyne (D) |
| MaharagidineD_Backfire_col | Maragidyne (D) |
| MaharagidineCD_Frontfire_col | Maragidyne (SB) |
| MaharagidineCD_Backfire_col | Maragidyne (SB) |
| PersonaIchigeki | Full Bloom |
| StylishAgi | Agi (A) |
| StylishFire | Flame Dance (B) |
| StylishAgidine | Agidyne (C) |
| HoldMaharagi | Maragi (C) |
| DamageOver10000 | Inflict over 10000 damage in one combo! |
| FinalAgi | Agi  |
| FinalBird | Phoenix Flame Swirl |

### Kanji (KA)
| Action ID | Action Text |
| --------- | ----------- |
| fukidashi | Stand B |
| fukidashi_Tame | Stand B (charged) |
| ReversalAction | What a Pain! |
| BusterAttackA | Cruel Attack (ground A) |
| BusterAttackB | Cruel Attack (B) |
| BusterAttackAB | Cruel Attack (SB) |
| AirBusterAttackA | Cruel Attack (A) |
| AirBusterAttackB | Cruel Attack (B) |
| AirBusterAttackAB | Cruel Attack (SB) |
| OiuchiA | Added Cruel Attack (A) |
| OiuchiB | Added Cruel Attack (B) |
| OiuchiAB | Added Cruel Attack (SB) |
| PersonaAssaultC | Primal Force (C) |
| PersonaAssaultD | Primal Force (D) |
| PersonaAssaultCD | Primal Force (SB) |
| PCommandNageC | This'll Hurt! (C) |
| PersonaAntiAirC | Gotcha! (C) |
| PersonaAntiAirD | Gotcha! (D) |
| PAntiAirNageCD | Gotcha! (SB) |
| AirMountA | Bet Ya Can't Take This! (A) |
| AirMountB | Bet Ya Can't Take This! (B) |
| AirMountAB | Bet Ya Can't Take This! (SB) |
| UltimateCriticalCombo | Ass Whoopin', Tatsumi-Style |
| UltimateCriticalComboA | Ass Whoopin', Tatsumi-Style (A) |
| UltimateCriticalComboB | Ass Whoopin', Tatsumi-Style (B) |
| UltimateCriticalComboAB | Ass Whoopin', Tatsumi-Style (SB) |
| UltimateThrow | Burn To A Crisp!! (C) |
| UltimateThrowBoth | Burn To A Crisp!! |
| UltimateThrowD | Burn To A Crisp!! (D) |
| UltimateThrowCD | Burn To A Crisp!! (SB) |
| Ichigeki | The Man Series: Brofist |
| StylishBusterAttack | Cruel Attack (ground A) |
| StylishAirBusterAttack | Cruel Attack (A) |
| StylishCriticalCombo | Ass Whoopin', Tatsumi-Style |
| HoldPCommandNage | This'll Hurt! (D) |
| DamageOver9000 | Inflict over 9000 damage in one combo! |
| AirMountFinal | Bet Ya Can't Take This!  |

### Teddie (KU)
| Action ID | Action Text |
| --------- | ----------- |
| AtemiSmoke | Teddie Decoy |
| ScrewDriverA | Bearscrew (A) |
| ScrewDriverB | Bearscrew (B) |
| ScrewDriverAB | Bearscrew (SB) |
| AirScrewDriverA | Bearscrew (A) |
| AirScrewDriverB | Bearscrew (B) |
| AirScrewDriverAB | Bearscrew (SB) |
| MoudokuTsumeA | Puppeteddie (A) |
| MoudokuTsumeB | Puppeteddie (B) |
| MoudokuTsumeAB | Puppeteddie (SB) |
| AirMoudokuTsumeA | Puppeteddie (A) |
| TvHit_C | Teddivision (C) |
| TvHit_D | Teddivision (D) |
| TvHit_CD | Teddivision (SB) |
| TVWarpC | Teddie Warp (C) |
| TVWarpD | Teddie Warp (D) |
| TVWarpCD | Teddie Warp (SB) |
| TsubureruKumaA | 2D Teddie (A) |
| UltimateItem | Mystery Teddie SP |
| UltimateItem_hatudou | Mystery Teddie SP |
| UltimateItemAB | Mystery Teddie SP (SB) |
| AirUltimateItemAB | Mystery Teddie SP (SB) |
| UltimateItemABset | Mystery Teddie SP (SB) |
| MissileC | Tomahawk (C) |
| MissileD | Tomahawk (D) |
| MissileCD | Tomahawk (SB) |
| AirMissileC | Mid-Air Tomahawk (C) |
| AirMissileD | Mid-Air Tomahawk (D) |
| AirMissileCD | Mid-Air Tomahawk (SB) |
| MissileBomb | Tomahawk (Explosion) |
| UltimateGorogoroTamaC | Circus Bear (C) |
| UltimateGorogoroTamaD | Circus Bear (D) |
| UltimateGorogoroTamaCD | Circus Bear (SB) |
| UltimateNihilA | Nihil Hand (A) |
| UltimateNihilB | Nihil Hand (B) |
| UltimateNihilAB | Nihil Hand (SB) |
| ShadowKuma | Extra Attack |
| Ichigeki | Kamui Kablooey |
| Item_kazaguruma | Stand D (Pinwheel) |
| Item_agni | Stand D (Heavy-Armor Agni) |
| Item_drumkan | Stand D (Oil Drum) |
| Item_dryice | Stand D (Dry Ice) |
| Item_varunana | Stand D (Mobile Model Varna) |
| DamageOver10000 | Inflict over 10000 damage in one combo! |
| StylishAirDriver | Bearscrew (B) |
| StylishDriver | Bearscrew (A) |
| StylishMissile | Tomahawk (C) |
| StylishNihil | Nihil Hand (A) |
| AirChudan | Air All-Out Attack |
| HoldTv_D | Teddivision (D) |
| FinalNihil | Nihil Hand |

### Naoto (NA)
| Action ID | Action Text |
| --------- | ----------- |
| ReversalAction | Shield of Justice |
| ImpactReversal | Counter Shot |
| ReversalActionBDash | Safety |
| BanditRevolverA | Double Fangs (A) |
| BanditRevolverB | Double Fangs (B) |
| BanditRevolverAB | Double Fangs (SB) |
| AirBanditRevolverA | Double Fangs (A) |
| AirBanditRevolverB | Double Fangs (B) |
| AirBanditRevolverAB | Double Fangs (SB) |
| KamaeA | Aim (A) |
| KamaeB | Aim (B) |
| KamaeAB | Aim (SB) |
| DanganHit_Mae | Snipe (Front) |
| DanganHit_Ue | Snipe (Anti-Air) |
| DanganHit_Shita | Snipe (Ricochet) |
| DanganLastAB | Snipe (SB) |
| DanganLastA | Snipe (Front) |
| DanganLastB | Snipe (Anti-Air) |
| DanganD | Snipe (D) |
| TrapC | Hair-Trigger Megido (C) |
| TrapD | Hair-Trigger Megido (D) |
| TrapCD | Hair-Trigger Megido (SB) |
| AirTrapCD | Hair-Trigger Megido (SB) |
| PersonaAssaultC | Blight (C) |
| PersonaAssaultD | Blight (D) |
| PersonaAssaultCD | Blight (SB) |
| DanganKakushiA | Anti-S SP Pistol \xc2\xb1 |
| DanganKakushiB | Anti-S SP Pistol \xc2\xb2 |
| DanganKakushiAB | Anti-S SP Pistol (SB) |
| HamaonKill | Hamaon (C) |
| MudoonKill | Mudoon (D) |
| Mudoon | Mudoon (D) |
| HamaonCDKill | Hamaon (SB) |
| DanganUltimate | Raid (A) |
| DanganUltimateAB | Raid (SB) |
| UltimateWalkingShotKickC | Critical Shot (C) |
| UltimateWalkingShotKickD | Critical Shot (D) |
| Ichigeki_Atk | Judge of Hell |
| HoldPAssault | Blight (D) |
| StylishBandit | Double Fangs (A) |
| StylishDangan | Additional A |
| StylishKakushi | Anti-S SP Pistol \xc2\xb1 |
| DanganUltimateTama | Raid (A) |
| ShagekiD | Cancel Aim |
| PersonaThrowC | Throw Follow-Up |
| Persona2CHold | Crouch C (Delayed) |
| DamageOver10000 | Inflict over 10000 damage in one combo! |
| StylishKamaeB | Aim (B) |
| HitCountOver65 | Perform a 65+ hit Combo! |
| Final | Double Fangs |

### Mitsuru (MI)
| Action ID | Action Text |
| --------- | ----------- |
| NmlAtk5A4th | Additional A |
| NmlAtk5A5th | Additional A |
| NmlAtk2A2nd | Crouch A |
| 5Dhikiyose | Additional D |
| 2Dhikiyose | Additional D |
| Air5Dhikiyose | Additional D |
| ReversalAction | Getsu-ei |
| ReversalActionAir | Getsu-ei |
| TosshinA | Coup Droit (A) |
| TosshinB | Coup Droit (B) |
| TosshinAB | Coup Droit (SB) |
| IceMiller_ShotC | Bufula (C) |
| IceMiller_ShotD | Bufula (D) |
| IceMiller_ShotCD | Bufula (SB) |
| TentarahuC | Tentarafoo (C) |
| TentarahuD | Tentarafoo (D) |
| TentarahuCD | Tentarafoo (SB) |
| UltimateRenzokuA | Myriad Arrows (A) |
| UltimateRenzokuB | Myriad Arrows (B) |
| UltimateRenzokuAB | Myriad Arrows (SB) |
| Renzokufull | Myriad Arrows (fully charged) |
| aref_431_colC | Bufudyne (C) |
| aref_431_colD | Bufudyne (D) |
| aref_431_colCD | Bufudyne (SB) |
| UltimateTsuraraThrough | Mabufudyne |
| UltimateTsuraraThroughCD | Mabufudyne (SB) |
| Tsurara_ShotC | Additional C |
| Tsurara_ShotD | Additional D |
| Ichigeki_Whip | Niflheim |
| StylishTosshin | Coup Droit (A) |
| StylishRenzoku | Myriad Arrows (A) |
| TosshinExtra | Coup Droit |
| NmlAtk5Btame | Stand B (fully charged) |
| NmlAtk2Btame | Crouch B (fully charged) |
| NmlAtk5Ctame | Stand C (fully charged) |
| HoldTentarahu | Tentarafoo (D) |
| HitCountOver140 | Perform a 140+ hit combo! |
| FinalRenzoku | Myriad Arrows |

### Other
I haven't finished making these tables, you can see the list of actions here in code: https://github.com/kiwi515/P4U2TrialEditor/blob/main/Util/ActionUtil.cs#L50  
(Ignore the "Cx**" prefixes when typing names into the editor, but anything with "CxXX" requires the common (`c`) modifier)