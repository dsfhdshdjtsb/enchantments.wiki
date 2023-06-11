## 2.14.8 (upcoming)
- nerfed lethality from [armor difference / (6- level)] to cuberoot(level * armor difference)
 - [graph to visualize](https://www.desmos.com/calculator/qhdaavibdo)

## 2.14.7
- updated to 1.20

## 2.14.6
- updated to 1.19.4
- Fixed projectile damage type detection (arrow vs proj, so more accurate)
- Added shield and sleepy particles back
- removed shield enchants (kinda)
- removed print statements (the ones that spammed the logs)

## 2.14.5 
- antiheal duration increase to 8 secs from 4 secs
    - slightly harder to find
- Combo now works (unironically has not worked this whole time) without damaging the user
    - particles only spawn on "good" hits (qol)
    - now takes 10 - level hits from 12 - level hits to trigger
- inking rain chance increase to 50 (from level*10 + 10), thunder to 100 ( from level * 20 + 20)
    - inking blindness increase to 1 + level sec, from 0.5 + level*0.5 sec
- Sorcery nerfs - basically made you unkillable in previous versions
    - can no longer grant absorption
    - reistance capped at level 1
- knockup rare (from very rare)
- lifeline cooldown icon changed
- lifesteal cooldown icon changed
- antiheal icon changed (is now the former lifesteal cooldown icon)
- rampage icon changed
- added lightning immunity status effect )invisible effect used by combo)
- rampage PvE buff - status effects now last for 4 + level*2 seconds from 1 + level seconds
- vision glowing increased to level *1.5 + 1 second from level seconds
- zap damage increased to level + 2 magic damage from level + 1 damage


## 2.14.3
- updated to mc 1.19.3 (idk where the other patch notes for 2.14.1 and 2.14.2 went tbh)
- rejuvenate works on players now
- aftershock delay reduced to 3 seconds from 4
- bite fixed to properly kill wolves (got messed up in one of the recent patches)
- volley spread tightened to hit the target more frequently 

## 2.14.0
- changed from 1.x to 2.x to avoid confusion with mc versions
- updated to mc 1.19.0
- Grab changed
   - works better in y direction
- Tremor Enchant added
   - Rare boot enchantment, max level 1
   - Taking fall damage will cause nearby enemies to take the same amount of damage and become slowed
   - Damage caps at 10 HP, slowness(ii) caps at 5 seconds(scales with damage)
   - Damage calculated before feather falling reduction
- combo changed
   - lightning should no longer damage the user, only the target
- Aftershock enchant added
  - rare sword enchant, max level 2
  - each attack increases afterschock stacks on the enemy by 1
  - after not attacking enemy for 4 seconds, they will take (stacks * 2) magic damage
- fervor duration up 
- Rename suicide to explode
- to do - fix bow damage check to !bow vs xbow


## 1.13.0
- Updated to mc version 1.18.2 (sorry for wait)
- added Grab Enchantment
   - Very rare Bow enchant, max level 2, incompatible with knockup and punch
   - Hitting 2 enemies will launch them towards each other, and also slow both of them
- knockup works now lol
- shield enchantments are disabled by default because of enchanting table bugs, sorry

## 1.12.0
- Added particle effects for lifesteal, deflect, combo, triumph, rampage, inferno, inking, lifeline, shielding, frost, tranquilize
- Bug Fixes 
   - Bow enchants would proc on crossbow hits if used on offhand
   - Lifesteal worked with projectiles if mainhand was swapped
- Added config file support(disable/enable enchantments)

## 1.11.0
- Added support for enchantment descriptions (thanks to laceflowermc)
- Rejuvenate now works with pets and all nearby players(but not the user)
- Lifeline enchant added
   - Very rare chest plate enchant, max level 1
   - Gain absorption when health falls below half
   - absorption level = amount of nearby mobs within 8 blocks(capped at 4)
   - absorption duration = (amount of nearby mobs + 2) seconds (capped at 6 secs)
   - 1-minute cooldown
- Inking Enchant added
   - Rare trident enchant, max level 2
   - gain chance to inflict blinding on the target
   - chance = level * 10%, + 10% if raining, + 30% if thundering 
- Milk no longer removes Lifesteal, Shielding, or Lifeline cooldown effects
- Suicide will not work on mobs if mob griefing is off
- Snap of the Deep is no longer treasure, but is now very rare

## 1.10.2
- increased lightweight max level to 5 (from 4)
- changed particle effects for steadfast
- renamed Inspiration to Inspire
- renamed Aggression to Bite
- reworked Resilience
   - Now applies to all nearby entities 
   - No longer applies fire resistance at level 1, or absorption at level 2
   - Renamed to Rejuvenate
- made shield enchants treasure

## 1.0.0 - 1.10.1
- not recorded