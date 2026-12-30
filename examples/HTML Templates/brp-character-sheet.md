# BRP Universal Game Edition Character Sheet

Full BRP UGE character sheet (both pages). Skills are data-driven — add or
remove any skill by editing your YAML; the template renders whatever is there.

## Data

- **Personal** — `name`, `player`, `culture`, `gender`, `handedness`, `height`, `weight`, `profession`, `wealth`, `gods_religion`, `distinctive_features`, `move`, `description`, `age`
- **Characteristics** — `STR`, `CON`, `SIZ`, `INT`, `POW`, `DEX`, `CHA`, `EDU`
- **Derived Rolls** — `effort_roll`, `stamina_roll`, `damage_modifier`, `idea_roll`, `luck_roll`, `agility_roll`, `charm_roll`, `knowledge_roll`, `pow_checked`, `luck_checked`
- **Hit Points** — `HP` (`{ max, current, major_wound }`)
- **Skills** — six arrays: `skills_communication`, `skills_manipulation`, `skills_mental`, `skills_perception`, `skills_physical`, `skills_combat` — each entry: `{ name, base, spec?, value, checked? }`
- **Weapons** — `weapons` list: `{ name, pct, damage, range, attacks, length, hand, hp, checked? }`
- **Armor** — `armor` list: `{ name, value }` — plus `shield` (`{ name, pct, damage, hp }`) and `combat_notes`
- **Character Points (pg 2)** — `campaign_power_level`, `character_points`, `character_failings` list: `{ name, points }`
- **Power Points** — `PP` (`{ max, current, unconscious, battery? }`)
- **Fatigue** — `fatigue_exhausted_at`
- **Sanity** — `sanity` (`{ max, current, temporary, insane_at? }`)
- **Powers** — `powers` list: `{ name, energy_type, active_levels, total_levels, range, cost_to_use, duration, notes, cp_cost }`
- **Attack Powers** — `attack_powers` list: `{ name, pct, damage, range, energy_type, energy_cost, checked? }` — plus `attack_misc` (`{ projection, throw, brawl, fly, defense, dodge }`)
- **Notes / Portrait** — `notes` (block scalar), `portrait` (image path, optional)

## Template source

```html
<div style="font-family:'Palatino Linotype','Book Antiqua',Palatino,Georgia,serif;font-size:12px;background:#f4f4f2;color:#0a0f1a;border:2px solid #1c3a5c;border-radius:6px;overflow:hidden;max-width:900px;">

  <div style="background:#1c3a5c;color:#d4aa70;text-align:center;padding:6px 12px;letter-spacing:4px;font-size:14px;font-weight:bold;">BASIC ROLEPLAYING</div>
  <div style="background:#2a5278;color:#f4f4f2;text-align:center;padding:3px;font-size:10px;font-variant:small-caps;letter-spacing:2px;">Universal Game Edition</div>

  <div style="padding:10px 12px;">

    <!-- TOP: PERSONAL | CHARACTERISTICS | HIT POINTS -->
    <div style="display:grid;grid-template-columns:1.3fr 1fr 0.7fr;gap:10px;margin-bottom:10px;padding-bottom:10px;border-bottom:1.5px solid #2a5278;">

      <!-- PERSONAL -->
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;text-align:center;letter-spacing:1px;">Personal</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="display:grid;grid-template-columns:2fr 1fr;gap:6px;margin-bottom:5px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Name</div><div style="border-bottom:1.5px solid #1c3a5c;padding:2px;font-size:14px;font-weight:bold;">{{name}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Player</div><div style="border-bottom:1.5px solid #1c3a5c;padding:2px;">{{default player "—"}}</div></div>
          </div>
          <div style="display:grid;grid-template-columns:2fr 1fr;gap:6px;margin-bottom:5px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Culture</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default culture "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Gender</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default gender "—"}}</div></div>
          </div>
          <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;margin-bottom:5px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Handedness</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default handedness "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Height</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default height "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Weight</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default weight "—"}}</div></div>
          </div>
          <div style="display:grid;grid-template-columns:2fr 1fr;gap:6px;margin-bottom:5px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Profession</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default profession "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Wealth</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default wealth "—"}}</div></div>
          </div>
          <div style="margin-bottom:5px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Gods / Religion</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default gods_religion "—"}}</div></div>
          <div style="margin-bottom:5px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Distinctive Features</div><div style="border-bottom:1px solid #aaa;padding:2px;min-height:1.4em;">{{default distinctive_features "—"}}</div></div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:5px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Move (MOV)</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;font-weight:bold;font-size:14px;">{{default move "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Age</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;">{{default age "—"}}</div></div>
          </div>
          <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Description</div><div style="border-bottom:1px solid #aaa;padding:2px;min-height:1.4em;">{{default description "—"}}</div></div>
        </div>
      </div>

      <!-- CHARACTERISTICS + DERIVED ROLLS -->
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;text-align:center;letter-spacing:1px;">Characteristics</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <table style="width:100%;border-collapse:collapse;">
            <tbody>
              <tr><td style="font-weight:bold;font-size:15px;padding:3px 4px;">STR</td><td style="text-align:center;font-size:20px;font-weight:bold;width:38px;">{{STR}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Effort</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{effort_roll}}%</td></tr>
              <tr style="background:#e4eaf0;"><td style="font-weight:bold;font-size:15px;padding:3px 4px;">CON</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{CON}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Stamina</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{stamina_roll}}%</td></tr>
              <tr><td style="font-weight:bold;font-size:15px;padding:3px 4px;">SIZ</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{SIZ}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Damage Mod</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{damage_modifier}}</td></tr>
              <tr style="background:#e4eaf0;"><td style="font-weight:bold;font-size:15px;padding:3px 4px;">INT</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{INT}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Idea</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{idea_roll}}%</td></tr>
              <tr><td style="font-weight:bold;font-size:15px;padding:3px 4px;">POW {{#if pow_checked}}&#9745;{{else}}&#9744;{{/if}}</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{POW}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Luck {{#if luck_checked}}&#9745;{{else}}&#9744;{{/if}}</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{luck_roll}}%</td></tr>
              <tr style="background:#e4eaf0;"><td style="font-weight:bold;font-size:15px;padding:3px 4px;">DEX</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{DEX}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Agility</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{agility_roll}}%</td></tr>
              <tr><td style="font-weight:bold;font-size:15px;padding:3px 4px;">CHA</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{CHA}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Charm</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{charm_roll}}%</td></tr>
              <tr style="background:#e4eaf0;"><td style="font-weight:bold;font-size:15px;padding:3px 4px;">EDU</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{EDU}}</td><td style="font-size:9px;color:#555;padding-left:8px;">Knowledge</td><td style="text-align:right;font-size:11px;font-weight:bold;">{{knowledge_roll}}%</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- HIT POINTS -->
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;text-align:center;letter-spacing:1px;">Hit Points</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="margin-bottom:8px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Major Wound</div><div style="border-bottom:1.5px solid #1c3a5c;padding:2px;text-align:center;font-size:16px;font-weight:bold;">{{HP.major_wound}}</div></div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;">
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Max HP</div><div style="font-size:22px;font-weight:bold;">{{HP.max}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Current</div><div style="font-size:22px;font-weight:bold;color:{{#if (lt HP.current 1)}}#c00{{else}}#0a0f1a{{/if}};">{{HP.current}}</div></div>
          </div>
          <div style="margin-top:6px;font-size:9px;color:#888;text-align:center;">Dead at 0 or below</div>
        </div>
      </div>
    </div>

    <!-- SKILLS HEADER -->
    <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:12px;padding:4px 8px;text-align:center;letter-spacing:2px;margin-bottom:8px;">Skills</div>

    <!-- SKILLS ROW 1: Communication | Mental | Physical -->
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:8px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Communication</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_communication}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Mental</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_mental}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Physical</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_physical}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
    </div>

    <!-- SKILLS ROW 2: Manipulation | Perception | Combat -->
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:10px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Manipulation</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_manipulation}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Perception</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_perception}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Combat</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Skill (base)</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:30px;">%</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:18px;">&#10003;</th></tr></thead>
          <tbody>
            {{#each skills_combat}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
              <td style="padding:2px 4px;">{{name}}{{#if spec}} – {{spec}}{{/if}}{{#if (and name base)}} <span style="color:#888;font-size:9px;">({{base}})</span>{{/if}}</td>
              <td style="text-align:center;font-weight:bold;">{{#if (and name (gt value 0))}}{{value}}{{/if}}</td>
              <td style="text-align:center;">{{#if name}}{{#if checked}}&#9745;{{else}}&#9744;{{/if}}{{/if}}</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
    </div>

    <!-- WEAPONS -->
    <div style="margin-bottom:10px;">
      <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Weapons</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
        <thead>
          <tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:2px 6px;text-align:left;border-bottom:1px solid #aaa;">Weapon Type</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:35px;">%</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Damage</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Range</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:40px;">Attacks</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Length</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:30px;">Hand</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:30px;">HP</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:18px;">&#10003;</th>
          </tr>
        </thead>
        <tbody>
          {{#each weapons}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
            <td style="padding:2px 6px;font-weight:bold;">{{name}}</td>
            <td style="text-align:center;font-weight:bold;">{{#if (gt pct 0)}}{{pct}}%{{else}}—{{/if}}</td>
            <td style="text-align:center;">{{default damage "—"}}</td>
            <td style="text-align:center;">{{default range "—"}}</td>
            <td style="text-align:center;">{{default attacks "—"}}</td>
            <td style="text-align:center;">{{default length "—"}}</td>
            <td style="text-align:center;">{{default hand "—"}}</td>
            <td style="text-align:center;">{{default hp "—"}}</td>
            <td style="text-align:center;">{{#if checked}}&#9745;{{else}}&#9744;{{/if}}</td>
          </tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- ARMOR + SHIELD + COMBAT NOTES -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Armor</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:11px;">
          <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 6px;text-align:left;border-bottom:1px solid #aaa;">Armor</th><th style="padding:2px 6px;text-align:center;border-bottom:1px solid #aaa;width:80px;">Armor Value</th></tr></thead>
          <tbody>
            {{#each armor}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};"><td style="padding:3px 6px;">{{name}}</td><td style="text-align:center;font-weight:bold;">{{value}}</td></tr>
            {{/each}}
          </tbody>
        </table>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Shield &amp; Combat Notes</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:4px;align-items:end;margin-bottom:8px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Shield</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default shield.name "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">%</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;">{{#if (gt shield.pct 0)}}{{shield.pct}}%{{else}}—{{/if}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Damage</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;">{{default shield.damage "—"}}</div></div>
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">HP</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;">{{#if (gt shield.hp 0)}}{{shield.hp}}{{else}}—{{/if}}</div></div>
          </div>
          <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Combat Notes</div><div style="border:1px solid #aaa;border-radius:3px;padding:4px;min-height:40px;font-size:11px;white-space:pre-wrap;">{{default combat_notes "—"}}</div></div>
        </div>
      </div>
    </div>

    <!-- PAGE 2 DIVIDER -->
    <div style="border-top:2px dashed #2a5278;margin:12px 0;padding-top:6px;text-align:center;font-size:9px;font-variant:small-caps;color:#2a5278;letter-spacing:1px;">&#8213; Page 2 &#8213;</div>

    <!-- CHARACTER POINTS + POWER POINTS -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Character Points</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="display:grid;grid-template-columns:2fr 1fr;gap:8px;margin-bottom:8px;">
            <div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Campaign Power Level</div><div style="border-bottom:1px solid #aaa;padding:2px;">{{default campaign_power_level "—"}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Points</div><div style="font-size:18px;font-weight:bold;">{{default character_points 0}}</div></div>
          </div>
          <table style="width:100%;border-collapse:collapse;font-size:11px;">
            <thead><tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;"><th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Character Failings</th><th style="padding:2px 4px;text-align:center;border-bottom:1px solid #aaa;width:50px;">Points</th></tr></thead>
            <tbody>
              {{#each character_failings}}
              <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};"><td style="padding:2px 4px;">{{default name ""}}</td><td style="text-align:center;">{{default points ""}}</td></tr>
              {{/each}}
            </tbody>
          </table>
        </div>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Power Points</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;margin-bottom:8px;">
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Max PP</div><div style="font-size:20px;font-weight:bold;">{{PP.max}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Current</div><div style="font-size:20px;font-weight:bold;color:{{#if (lt PP.current 1)}}#c00{{else}}#0a0f1a{{/if}};">{{PP.current}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Unconscious</div><div style="font-size:14px;font-weight:bold;">{{PP.unconscious}}</div></div>
          </div>
          {{#if PP.battery}}<div><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Battery</div><div style="border-bottom:1px solid #aaa;padding:2px;text-align:center;font-weight:bold;">{{PP.battery}}</div></div>{{/if}}
        </div>
      </div>
    </div>

    <!-- FATIGUE + SANITY -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Fatigue</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:8px;">
          <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Exhausted at</div>
          <div style="border-bottom:1.5px solid #1c3a5c;padding:2px;text-align:center;font-size:20px;font-weight:bold;">{{fatigue_exhausted_at}}</div>
        </div>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Sanity</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:6px 8px;">
          <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;">
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Max</div><div style="font-size:20px;font-weight:bold;">{{sanity.max}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Current</div><div style="font-size:20px;font-weight:bold;">{{sanity.current}}</div></div>
            <div style="text-align:center;border:1.5px solid #1c3a5c;border-radius:4px;padding:4px;"><div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Temporary</div><div style="font-size:14px;font-weight:bold;">{{sanity.temporary}}</div></div>
          </div>
          {{#if sanity.insane_at}}<div style="margin-top:6px;font-size:11px;"><span style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Insane below: </span><strong>{{sanity.insane_at}}</strong></div>{{/if}}
        </div>
      </div>
    </div>

    <!-- POWERS -->
    <div style="margin-bottom:10px;">
      <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Powers</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
        <thead>
          <tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Power</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Energy Type</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Active</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Total</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Range</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Cost</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Duration</th>
            <th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Notes</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">CP Cost</th>
          </tr>
        </thead>
        <tbody>
          {{#each powers}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
            <td style="padding:2px 4px;font-weight:bold;">{{name}}</td>
            <td style="text-align:center;">{{default energy_type "—"}}</td>
            <td style="text-align:center;">{{default active_levels "—"}}</td>
            <td style="text-align:center;">{{default total_levels "—"}}</td>
            <td style="text-align:center;">{{default range "—"}}</td>
            <td style="text-align:center;">{{default cost_to_use "—"}}</td>
            <td style="text-align:center;">{{default duration "—"}}</td>
            <td style="padding:2px 4px;">{{default notes "—"}}</td>
            <td style="text-align:center;">{{default cp_cost "—"}}</td>
          </tr>
          {{else}}
          <tr><td colspan="9" style="padding:4px 8px;color:#aaa;font-style:italic;text-align:center;">No powers</td></tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- ATTACK POWERS -->
    <div style="margin-bottom:10px;">
      <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Attack Powers</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #1c3a5c;border-top:none;font-size:10px;">
        <thead>
          <tr style="background:#2a5278;color:#f4f4f2;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:2px 4px;text-align:left;border-bottom:1px solid #aaa;">Attack Power</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:35px;">%</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Damage</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Range</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;">Energy Type</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:40px;">Cost</th>
            <th style="padding:2px 4px;border-bottom:1px solid #aaa;width:18px;">&#10003;</th>
          </tr>
        </thead>
        <tbody>
          {{#each attack_powers}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#f4f4f2{{else}}#e4eaf0{{/if}};">
            <td style="padding:2px 4px;font-weight:bold;">{{name}}</td>
            <td style="text-align:center;font-weight:bold;">{{#if (gt pct 0)}}{{pct}}%{{else}}—{{/if}}</td>
            <td style="text-align:center;">{{default damage "—"}}</td>
            <td style="text-align:center;">{{default range "—"}}</td>
            <td style="text-align:center;">{{default energy_type "—"}}</td>
            <td style="text-align:center;">{{default energy_cost "—"}}</td>
            <td style="text-align:center;">{{#if checked}}&#9745;{{else}}&#9744;{{/if}}</td>
          </tr>
          {{else}}
          <tr><td colspan="7" style="padding:4px 8px;color:#aaa;font-style:italic;text-align:center;">No attack powers</td></tr>
          {{/each}}
        </tbody>
      </table>
      <div style="display:flex;flex-wrap:wrap;gap:12px;padding:5px 8px;background:#e4eaf0;border:1.5px solid #1c3a5c;border-top:none;font-size:11px;">
        <span>Projection: <strong>{{#if (gt attack_misc.projection 0)}}{{attack_misc.projection}}%{{else}}—{{/if}}</strong></span>
        <span>Throw: <strong>{{#if (gt attack_misc.throw 0)}}{{attack_misc.throw}}%{{else}}—{{/if}}</strong></span>
        <span>Brawl: <strong>{{#if (gt attack_misc.brawl 0)}}{{attack_misc.brawl}}%{{else}}—{{/if}}</strong></span>
        <span>Fly: <strong>{{#if (gt attack_misc.fly 0)}}{{attack_misc.fly}}%{{else}}—{{/if}}</strong></span>
        <span>Defense: <strong>{{#if (gt attack_misc.defense 0)}}{{attack_misc.defense}}%{{else}}—{{/if}}</strong></span>
        <span>Dodge: <strong>{{#if (gt attack_misc.dodge 0)}}{{attack_misc.dodge}}%{{else}}—{{/if}}</strong></span>
      </div>
    </div>

    <!-- NOTES + PORTRAIT -->
    <div style="display:grid;grid-template-columns:1.5fr 1fr;gap:10px;margin-bottom:10px;">
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Notes</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;padding:8px;min-height:100px;font-size:12px;line-height:1.5;white-space:pre-wrap;">{{default notes "—"}}</div>
      </div>
      <div>
        <div style="background:#1c3a5c;color:#d4aa70;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Portrait</div>
        <div style="border:1.5px solid #1c3a5c;border-top:none;min-height:120px;display:flex;align-items:center;justify-content:center;">
          {{#if portrait}}<img src="{{portrait}}" style="max-width:100%;max-height:200px;object-fit:contain;" alt="Character portrait">{{else}}<div style="color:#aaa;font-style:italic;font-size:11px;text-align:center;padding:20px;">No portrait</div>{{/if}}
        </div>
      </div>
    </div>

    <div style="padding:4px;font-size:9px;color:#888;text-align:center;border-top:1px solid #aaa;">&#169;2023 Chaosium Inc. Basic Roleplaying is a registered trademark of Moon Design Publications. For personal use only.</div>

  </div>
</div>
```

## Preview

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
