---
title: Kira Vance - BRP Demo
created: 2026-12-30
modified: 2026-12-30
tags:
  - brp
  - basic-roleplaying
  - tabletop
  - character-sheet
  - demo
aliases: []
type: reference
status: active
description: Demo BRP UGE character using the brp-character-sheet template.
---

# Kira Vance

```yamltemplate
template: brp-character-sheet
name: "Kira Vance"
player: "Phillip"
culture: "Western"
gender: "Female"
handedness: "Right"
height: "5'6\""
weight: "130 lbs"
profession: "Private Detective"
wealth: "Struggling"
gods_religion: "Secular"
distinctive_features: "Sharp eyes, perpetually ink-stained fingers, old burn scar on left wrist"
move: 8
description: "Lean and watchful. Never without a notepad."
age: 32
STR: 10
CON: 12
SIZ: 11
INT: 16
POW: 14
DEX: 13
CHA: 12
EDU: 17
effort_roll: 50
stamina_roll: 60
damage_modifier: "+0"
idea_roll: 80
luck_roll: 70
agility_roll: 65
charm_roll: 60
knowledge_roll: 85
pow_checked: false
luck_checked: false
HP: { max: 12, current: 12, major_wound: 6 }
skills_communication:
  - { name: "Bargain",          base: "05",          value: 45 }
  - { name: "Command",          base: "05",          value: 0  }
  - { name: "Disguise",         base: "01",          value: 0  }
  - { name: "Etiquette",        base: "05",          value: 25 }
  - { name: "Fast Talk",        base: "05",          value: 55 }
  - { name: "Language",         base: "INT/EDU×05",  spec: "English",  value: 85 }
  - { name: "Language",         base: "INT/EDU×05",  spec: "French",   value: 40 }
  - { name: "Language",         base: "INT/EDU×05",  spec: "",         value: 0  }
  - { name: "Language",         base: "INT/EDU×05",  spec: "",         value: 0  }
  - { name: "Perform",          base: "05",          value: 0  }
  - { name: "Persuade",         base: "15",          value: 60 }
  - { name: "Status",           base: "15",          value: 25 }
  - { name: "Teach",            base: "10",          value: 0  }
skills_manipulation:
  - { name: "Art",              base: "05",          spec: "",             value: 0  }
  - { name: "Art",              base: "05",          spec: "",             value: 0  }
  - { name: "Craft",            base: "05",          spec: "Lockpicking",  value: 35 }
  - { name: "Craft",            base: "05",          spec: "",             value: 0  }
  - { name: "Demolition",       base: "01",          value: 0  }
  - { name: "Fine Manipulation",base: "05",          value: 40 }
  - { name: "Heavy Machine",    base: "01",          value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "Repair",           base: "15",          spec: "Electronics",  value: 30 }
  - { name: "Repair",           base: "15",          spec: "",             value: 0  }
  - { name: "Sleight of Hand",  base: "05",          value: 20 }
skills_mental:
  - { name: "Appraise",         base: "15",          value: 55 }
  - { name: "First Aid",        base: "30",          value: 50 }
  - { name: "Gaming",           base: "INT+POW",     value: 0  }
  - { name: "Knowledge",        base: "05",          spec: "Law",          value: 65 }
  - { name: "Knowledge",        base: "05",          spec: "Criminology",  value: 70 }
  - { name: "Knowledge",        base: "05",          spec: "",             value: 0  }
  - { name: "Literacy",         base: "00",          value: 85 }
  - { name: "Medicine",         base: "05",          value: 20 }
  - { name: "Psychotherapy",    base: "01",          value: 25 }
  - { name: "Science",          base: "01",          spec: "Forensics",    value: 45 }
  - { name: "Science",          base: "01",          spec: "",             value: 0  }
  - { name: "Science",          base: "01",          spec: "",             value: 0  }
  - { name: "Strategy",         base: "01",          value: 30 }
  - { name: "Technical",        base: "05",          spec: "Photography",  value: 50 }
  - { name: "Technical",        base: "05",          spec: "",             value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "",                 base: "",            value: 0  }
skills_perception:
  - { name: "Insight",          base: "05",          value: 70 }
  - { name: "Listen",           base: "25",          value: 55 }
  - { name: "Navigate",         base: "10",          value: 35 }
  - { name: "Research",         base: "25",          value: 75 }
  - { name: "Sense",            base: "10",          value: 45 }
  - { name: "Spot",             base: "25",          value: 65 }
  - { name: "Track",            base: "10",          value: 30 }
skills_physical:
  - { name: "Climb",            base: "40",          value: 50 }
  - { name: "Drive",            base: "20",          spec: "Car",          value: 55 }
  - { name: "Drive",            base: "01",          spec: "",             value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "Fly",              base: "DEX×04",      value: 0  }
  - { name: "Hide",             base: "10",          value: 40 }
  - { name: "Jump",             base: "25",          value: 35 }
  - { name: "Pilot",            base: "01",          spec: "",             value: 0  }
  - { name: "Pilot",            base: "01",          spec: "",             value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "Projection",       base: "DEX×02",      value: 65 }
  - { name: "Ride",             base: "05",          spec: "",             value: 0  }
  - { name: "Ride",             base: "05",          spec: "",             value: 0  }
  - { name: "Stealth",          base: "10",          value: 45 }
  - { name: "Swim",             base: "25",          value: 30 }
  - { name: "Throw",            base: "25",          value: 40 }
skills_combat:
  - { name: "Dodge",            base: "DEX×02",      value: 65 }
  - { name: "Martial Arts",     base: "01",          value: 25 }
  - { name: "Handgun",          base: "00",          spec: ".38 Revolver", value: 55 }
  - { name: "",                 base: "",            value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "",                 base: "",            value: 0  }
  - { name: "",                 base: "",            value: 0  }
weapons:
  - { name: "Brawl (30)",   pct: 50, damage: "1d3+dm",  range: "touch", attacks: 1, length: "close", hand: "1h", hp: ""  }
  - { name: "Grapple (25)", pct: 45, damage: "special", range: "touch", attacks: 1, length: "close", hand: "2h", hp: ""  }
  - { name: ".38 Revolver", pct: 55, damage: "1d8+1",   range: "15m",   attacks: 1, length: "—",     hand: "1h", hp: 8   }
armor:
  - { name: "Leather Jacket", value: 1 }
shield: { name: "", pct: 0, damage: "", hp: 0 }
combat_notes: "Called shot -20%. Shoot into melee -20%."
campaign_power_level: "Normal"
character_points: 0
character_failings:
  - { name: "", points: "" }
  - { name: "", points: "" }
  - { name: "", points: "" }
PP: { max: 14, current: 14, unconscious: 1, battery: 0 }
fatigue_exhausted_at: 12
sanity: { max: 70, current: 70, temporary: 0, insane_at: 0 }
powers: []
attack_powers: []
attack_misc: { projection: 65, throw: 40, brawl: 50, fly: 0, defense: 0, dodge: 65 }
notes: |
  Former beat cop, now private detective on retainer for the Eastside DA.
  Specializes in white-collar crime and missing persons.

  Contacts: Ofc. Thad Briggs (NYPD), Lena Morrow (ADA), "Fingers" Duvall (fence).
```
