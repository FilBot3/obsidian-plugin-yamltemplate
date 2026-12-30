# GURPS Demo — Thorin Ironhelm

Put `examples/HTML Templates/gurps-character-sheet.md` into your vault's
templates folder, enable the plugin, then view this note in Reading view.

```yamltemplate
template: gurps-character-sheet
name: "Thorin Ironhelm"
player: "Phillip"
point_total: 127
unspent_pts: 0
height: "5'2\""
weight: "180 lbs"
SM: 0
age: 85
appearance: "Dwarven warrior; braided red beard, scarred brow"
ST: { value: 13, cost: 30 }
DX: { value: 12, cost: 40 }
IQ: { value: 10, cost: 0 }
HT: { value: 12, cost: 20 }
HP: { value: 15, current: 15, cost: 4 }
WILL: { value: 11, cost: 5 }
PER: { value: 11, cost: 5 }
FP: { value: 12, current: 12, cost: 0 }
basic_lift: 34
damage_thr: "1d"
damage_sw: "2d-1"
basic_speed: { value: 6.00, cost: 0 }
basic_move: { value: 6, cost: 0 }
base_dodge: 9
enc_move: [6, 4, 3, 2, 1]
TL: { value: 3, cost: 0 }
languages:
  - { name: "Dwarven", spoken: "Native", written: "Native", cost: 0 }
  - { name: "Common", spoken: "Accented", written: "None", cost: 2 }
cultural_familiarities:
  - { name: "Dwarven Holds", cost: 0 }
reaction_modifiers:
  - { label: "Status 1 (among dwarves)", value: "+1" }
DR: 4
parry: 10
block: 9
advantages:
  - { name: "Combat Reflexes", cost: 15 }
  - { name: "DR 2 (Tough Skin)", cost: 6 }
  - { name: "High Pain Threshold", cost: 10 }
disadvantages:
  - { name: "Code of Honor (Warrior's)", cost: -10 }
  - { name: "Greed", cost: -15 }
  - { name: "Stubborn", cost: -5 }
skills:
  - { name: "Axe/Mace", level: 14, relative: "DX+2", cost: 8 }
  - { name: "Shield", level: 13, relative: "DX+1", cost: 4 }
  - { name: "Brawling", level: 13, relative: "DX+1", cost: 2 }
  - { name: "Survival (Underground)", level: 11, relative: "PER+0", cost: 4 }
  - { name: "Climbing", level: 12, relative: "DX+0", cost: 2 }
hand_weapons:
  - { weapon: "Battle Axe", damage: "2d+2 cut", reach: "1", parry: "+0F", notes: "", cost: 60, weight: 7 }
  - { weapon: "Hatchet", damage: "2d cut", reach: "1", parry: "-1", notes: "Can throw", cost: 40, weight: 2 }
ranged_weapons:
  - { weapon: "Hatchet", damage: "2d cut", acc: 1, range: "ST×1/ST×1.5", rof: 1, shots: "T(1)", ST: 8, bulk: -2, rcl: 1, lc: 4, cost: 40, weight: 2 }
possessions:
  - { item: "Scale Mail (torso/arms)", location: "Torso+Arms", cost: 420, weight: 35 }
  - { item: "Pot Helm", location: "Head", cost: 100, weight: 5 }
  - { item: "Medium Shield", location: "Left arm", cost: 60, weight: 15 }
  - { item: "Battle Axe", location: "Belt", cost: 60, weight: 7 }
  - { item: "Hatchet", location: "Belt", cost: 40, weight: 2 }
  - { item: "Waterskin", location: "Pack", cost: 4, weight: 4 }
  - { item: "Rations (4 days)", location: "Pack", cost: 8, weight: 4 }
possessions_total_cost: "$692"
possessions_total_weight: "72 lbs"
points:
  attributes: 104
  advantages: 33
  disadvantages: -30
  skills: 20
  other: 0
  total: 127
notes: |
  Thorin hails from Kharak Dum, a minor hold in the Iron Hills. He seeks
  gold and glory in equal measure. His clan was wiped out by goblin raiders
  ten years past; he has wandered mercenary work since.

  Hooks: owes a debt to a halfling fence named Potto Bracegirdle; dreams
  of reclaiming Kharak Dum one day.
```
