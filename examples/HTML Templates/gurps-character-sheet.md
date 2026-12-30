# GURPS 4th Edition Character Sheet

Renders a full GURPS 4e character sheet: identity, primary/secondary attributes,
encumbrance, languages, advantages/disadvantages, skills, combat (hand & ranged
weapons, DR/Parry/Block), armor & possessions, points summary, and the reference
tables from the official SJ Games sheet.

## Data

See the demo block at the bottom for a complete example. All fields:

- **Identity** — `name`, `player`, `point_total`, `unspent_pts`, `height`, `weight`, `SM`, `age`, `appearance`
- **Primary Attributes** — `ST`, `DX`, `IQ`, `HT` (each `{ value, cost }`)
- **Secondary Characteristics** — `HP` (`{ value, current, cost }`), `WILL`, `PER` (`{ value, cost }`), `FP` (`{ value, current, cost }`)
- **Derived** — `basic_lift`, `damage_thr`, `damage_sw`, `basic_speed` (`{ value, cost }`), `basic_move` (`{ value, cost }`), `base_dodge`
- **Encumbrance** — `enc_move` (array of 5 ints: None/Light/Medium/Heavy/X-Heavy move values)
- **TL** — `TL` (`{ value, cost }`)
- **Languages** — `languages` (list of `{ name, spoken, written, cost }`)
- **Cultural Familiarities** — `cultural_familiarities` (list of `{ name, cost }`)
- **Reaction Modifiers** — `reaction_modifiers` (list of `{ label, value }`)
- **Combat** — `DR`, `parry`, `block`
- **Advantages/Perks** — `advantages` (list of `{ name, cost }`)
- **Disadvantages/Quirks** — `disadvantages` (list of `{ name, cost }`)
- **Skills** — `skills` (list of `{ name, level, relative, cost }`)
- **Hand Weapons** — `hand_weapons` (list of `{ weapon, damage, reach, parry, notes }`)
- **Ranged Weapons** — `ranged_weapons` (list of `{ weapon, damage, acc, range, rof, shots, ST, bulk, rcl, lc }`)
- **Armor & Possessions** — `possessions` (list of `{ item, location, cost, weight }`)
- **Points Summary** — `points` (`{ attributes, advantages, disadvantages, skills, other, total }`)
- **Notes** — `notes` (block scalar, supports newlines)

## Template source

```html
<div style="font-family:'Palatino Linotype','Book Antiqua',Palatino,Georgia,serif;font-size:12px;background:#fef9ee;color:#1a1209;border:2px solid #4a3520;border-radius:6px;overflow:hidden;max-width:900px;">

  <!-- TITLE BAR -->
  <div style="background:#2a1a08;color:#f0d890;text-align:center;padding:6px 12px;letter-spacing:3px;font-size:13px;font-weight:bold;font-variant:small-caps;">
    GURPS &#10022; 4th Edition &#10022; Character Sheet
  </div>

  <div style="padding:10px 12px;">

    <!-- IDENTITY ROW 1 -->
    <div style="display:grid;grid-template-columns:3fr 2fr 1fr 1fr;gap:8px;margin-bottom:6px;">
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Name</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px 2px;font-size:14px;font-weight:bold;">{{name}}</div>
      </div>
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Player</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px 2px;">{{default player "—"}}</div>
      </div>
      <div style="text-align:center;border:2px solid #4a3520;border-radius:4px;padding:4px 2px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">Point Total</div>
        <div style="font-size:18px;font-weight:bold;">{{point_total}}</div>
      </div>
      <div style="text-align:center;border:2px solid #4a3520;border-radius:4px;padding:4px 2px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">Unspent</div>
        <div style="font-size:18px;font-weight:bold;">{{default unspent_pts 0}}</div>
      </div>
    </div>

    <!-- IDENTITY ROW 2 -->
    <div style="display:grid;grid-template-columns:1fr 1fr 0.7fr 0.7fr 3fr;gap:8px;margin-bottom:10px;padding-bottom:8px;border-bottom:1.5px solid #bba880;">
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Height</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px;">{{default height "—"}}</div>
      </div>
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Weight</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px;">{{default weight "—"}}</div>
      </div>
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Size Mod</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px;text-align:center;">{{default SM 0}}</div>
      </div>
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Age</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px;text-align:center;">{{default age "—"}}</div>
      </div>
      <div>
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;margin-bottom:1px;">Appearance</div>
        <div style="border-bottom:1.5px solid #4a3520;padding:2px;">{{default appearance "—"}}</div>
      </div>
    </div>

    <!-- PRIMARY ATTRIBUTES + SECONDARY CHARACTERISTICS -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px;">

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;text-align:center;letter-spacing:1px;">Primary Attributes</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;">
              <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Attr</th>
              <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:60px;">Score</th>
              <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:50px;">Cost</th>
            </tr>
          </thead>
          <tbody>
            <tr style="background:#fef9ee;"><td style="padding:4px 8px;font-weight:bold;font-size:14px;">ST</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{ST.value}}</td><td style="text-align:center;font-size:11px;color:#666;">[{{ST.cost}}]</td></tr>
            <tr style="background:#f5ecd4;"><td style="padding:4px 8px;font-weight:bold;font-size:14px;">DX</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{DX.value}}</td><td style="text-align:center;font-size:11px;color:#666;">[{{DX.cost}}]</td></tr>
            <tr style="background:#fef9ee;"><td style="padding:4px 8px;font-weight:bold;font-size:14px;">IQ</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{IQ.value}}</td><td style="text-align:center;font-size:11px;color:#666;">[{{IQ.cost}}]</td></tr>
            <tr style="background:#f5ecd4;"><td style="padding:4px 8px;font-weight:bold;font-size:14px;">HT</td><td style="text-align:center;font-size:20px;font-weight:bold;">{{HT.value}}</td><td style="text-align:center;font-size:11px;color:#666;">[{{HT.cost}}]</td></tr>
          </tbody>
        </table>
      </div>

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;text-align:center;letter-spacing:1px;">Secondary Characteristics</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;">
              <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Stat</th>
              <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:50px;">Max</th>
              <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:50px;">Current</th>
              <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:45px;">Cost</th>
            </tr>
          </thead>
          <tbody>
            <tr style="background:#fef9ee;">
              <td style="padding:4px 8px;font-weight:bold;font-size:14px;">HP</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;">{{HP.value}}</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;color:{{#if (lt HP.current 1)}}#c00{{else}}#1a1209{{/if}};">{{HP.current}}</td>
              <td style="text-align:center;font-size:11px;color:#666;">[{{HP.cost}}]</td>
            </tr>
            <tr style="background:#f5ecd4;">
              <td style="padding:4px 8px;font-weight:bold;font-size:14px;">Will</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;">{{WILL.value}}</td>
              <td style="text-align:center;color:#aaa;">—</td>
              <td style="text-align:center;font-size:11px;color:#666;">[{{WILL.cost}}]</td>
            </tr>
            <tr style="background:#fef9ee;">
              <td style="padding:4px 8px;font-weight:bold;font-size:14px;">Per</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;">{{PER.value}}</td>
              <td style="text-align:center;color:#aaa;">—</td>
              <td style="text-align:center;font-size:11px;color:#666;">[{{PER.cost}}]</td>
            </tr>
            <tr style="background:#f5ecd4;">
              <td style="padding:4px 8px;font-weight:bold;font-size:14px;">FP</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;">{{FP.value}}</td>
              <td style="text-align:center;font-size:20px;font-weight:bold;color:{{#if (lt FP.current 1)}}#c00{{else}}#0066aa{{/if}};">{{FP.current}}</td>
              <td style="text-align:center;font-size:11px;color:#666;">[{{FP.cost}}]</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- DERIVED STATS -->
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:8px;margin-bottom:10px;padding:8px;background:#e8d9b8;border:1px solid #bba880;border-radius:4px;">
      <div style="text-align:center;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Basic Lift</div>
        <div style="font-size:18px;font-weight:bold;">{{basic_lift}}</div>
        <div style="font-size:9px;color:#888;">lbs</div>
      </div>
      <div style="text-align:center;border-left:1px solid #bba880;padding-left:8px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Damage</div>
        <div style="font-size:11px;font-weight:bold;margin-top:2px;">Thr: {{damage_thr}}</div>
        <div style="font-size:11px;font-weight:bold;">Sw: {{damage_sw}}</div>
      </div>
      <div style="text-align:center;border:1.5px solid #4a3520;border-radius:4px;padding:4px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Basic Speed</div>
        <div style="font-size:18px;font-weight:bold;">{{basic_speed.value}}</div>
        <div style="font-size:9px;color:#666;">[{{basic_speed.cost}}]</div>
      </div>
      <div style="text-align:center;border:1.5px solid #4a3520;border-radius:4px;padding:4px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#555;">Basic Move</div>
        <div style="font-size:18px;font-weight:bold;">{{basic_move.value}}</div>
        <div style="font-size:9px;color:#666;">[{{basic_move.cost}}]</div>
      </div>
    </div>

    <!-- ENCUMBRANCE TABLE -->
    <div style="margin-bottom:10px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Encumbrance</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Level</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;">Max Carry</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;">Move</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;">Dodge</th>
          </tr>
        </thead>
        <tbody>
          <tr style="background:#fef9ee;"><td style="padding:3px 8px;">None (0)</td><td style="text-align:center;">{{basic_lift}} lbs</td><td style="text-align:center;font-weight:bold;">{{lookup enc_move 0}}</td><td style="text-align:center;font-weight:bold;">{{base_dodge}}</td></tr>
          <tr style="background:#f5ecd4;"><td style="padding:3px 8px;">Light (1)</td><td style="text-align:center;">{{multiply basic_lift 2}} lbs</td><td style="text-align:center;font-weight:bold;">{{lookup enc_move 1}}</td><td style="text-align:center;font-weight:bold;">{{subtract base_dodge 1}}</td></tr>
          <tr style="background:#fef9ee;"><td style="padding:3px 8px;">Medium (2)</td><td style="text-align:center;">{{multiply basic_lift 3}} lbs</td><td style="text-align:center;font-weight:bold;">{{lookup enc_move 2}}</td><td style="text-align:center;font-weight:bold;">{{subtract base_dodge 2}}</td></tr>
          <tr style="background:#f5ecd4;"><td style="padding:3px 8px;">Heavy (3)</td><td style="text-align:center;">{{multiply basic_lift 6}} lbs</td><td style="text-align:center;font-weight:bold;">{{lookup enc_move 3}}</td><td style="text-align:center;font-weight:bold;">{{subtract base_dodge 3}}</td></tr>
          <tr style="background:#fef9ee;"><td style="padding:3px 8px;">X-Heavy (4)</td><td style="text-align:center;">{{multiply basic_lift 10}} lbs</td><td style="text-align:center;font-weight:bold;">{{lookup enc_move 4}}</td><td style="text-align:center;font-weight:bold;">{{subtract base_dodge 4}}</td></tr>
        </tbody>
      </table>
    </div>

    <!-- LANGUAGES -->
    <div style="margin-bottom:8px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Languages</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:2px 6px;text-align:left;border-bottom:1px solid #bba880;">Language</th>
            <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Spoken</th>
            <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Written</th>
            <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Cost</th>
          </tr>
        </thead>
        <tbody>
          {{#each languages}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
            <td style="padding:2px 6px;">{{name}}</td>
            <td style="text-align:center;">{{spoken}}</td>
            <td style="text-align:center;">{{written}}</td>
            <td style="text-align:center;">[{{cost}}]</td>
          </tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- DR / TL / CULTURAL FAMILIARITIES -->
    <div style="display:grid;grid-template-columns:auto 1fr;gap:8px;margin-bottom:8px;align-items:start;">
      <div style="text-align:center;border:2px solid #4a3520;border-radius:4px;padding:6px 12px;min-width:52px;">
        <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">DR</div>
        <div style="font-size:22px;font-weight:bold;">{{DR}}</div>
      </div>
      <div style="border:1.5px solid #4a3520;border-radius:4px;padding:6px 8px;">
        <span style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">TL </span>
        <span style="font-size:14px;font-weight:bold;">{{TL.value}}</span>
        <span style="font-size:9px;color:#666;"> [{{TL.cost}}]</span>
        {{#if cultural_familiarities}}
        <div style="margin-top:4px;border-top:1px solid #bba880;padding-top:4px;">
          <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">Cultural Familiarities</div>
          {{#each cultural_familiarities}}
          <div style="font-size:11px;padding:1px 0;">{{name}} <span style="color:#666;">[{{cost}}]</span></div>
          {{/each}}
        </div>
        {{/if}}
      </div>
    </div>

    <!-- PARRY / BLOCK + REACTION MODIFIERS -->
    <div style="display:grid;grid-template-columns:auto 1fr;gap:8px;margin-bottom:10px;align-items:start;">
      <div style="display:flex;flex-direction:column;gap:6px;">
        <div style="text-align:center;border:2px solid #4a3520;border-radius:4px;padding:6px 12px;min-width:52px;">
          <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">Parry</div>
          <div style="font-size:22px;font-weight:bold;">{{parry}}</div>
        </div>
        <div style="text-align:center;border:2px solid #4a3520;border-radius:4px;padding:6px 12px;min-width:52px;">
          <div style="font-size:9px;font-variant:small-caps;font-weight:bold;color:#666;">Block</div>
          <div style="font-size:22px;font-weight:bold;">{{block}}</div>
        </div>
      </div>
      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Reaction Modifiers</div>
        <div style="border:1.5px solid #4a3520;border-top:none;padding:6px 8px;min-height:68px;">
          {{#each reaction_modifiers}}
          <div style="display:flex;justify-content:space-between;padding:2px 0;border-bottom:1px dotted #bba880;font-size:11px;">
            <span>{{label}}</span><span style="font-weight:bold;margin-left:8px;">{{value}}</span>
          </div>
          {{/each}}
        </div>
      </div>
    </div>

    <!-- ADVANTAGES + DISADVANTAGES -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:10px;">

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Advantages &amp; Perks</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;">
              <th style="padding:2px 8px;text-align:left;border-bottom:1px solid #bba880;">Name</th>
              <th style="padding:2px 8px;text-align:center;border-bottom:1px solid #bba880;width:40px;">Cost</th>
            </tr>
          </thead>
          <tbody>
            {{#each advantages}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
              <td style="padding:3px 8px;">{{name}}</td>
              <td style="text-align:center;">[{{cost}}]</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Disadvantages &amp; Quirks</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;">
              <th style="padding:2px 8px;text-align:left;border-bottom:1px solid #bba880;">Name</th>
              <th style="padding:2px 8px;text-align:center;border-bottom:1px solid #bba880;width:40px;">Cost</th>
            </tr>
          </thead>
          <tbody>
            {{#each disadvantages}}
            <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
              <td style="padding:3px 8px;">{{name}}</td>
              <td style="text-align:center;">[{{cost}}]</td>
            </tr>
            {{/each}}
          </tbody>
        </table>
      </div>
    </div>

    <!-- SKILLS -->
    <div style="margin-bottom:10px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Skills</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Skill</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:50px;">Level</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:80px;">Relative</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:40px;">Cost</th>
          </tr>
        </thead>
        <tbody>
          {{#each skills}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
            <td style="padding:3px 8px;">{{name}}</td>
            <td style="text-align:center;font-weight:bold;font-size:14px;">{{level}}</td>
            <td style="text-align:center;color:#555;">{{relative}}</td>
            <td style="text-align:center;">[{{cost}}]</td>
          </tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- HAND WEAPONS -->
    <div style="margin-bottom:10px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Hand Weapons</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Weapon</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;">Damage</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:50px;">Reach</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:50px;">Parry</th>
            <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Notes</th>
            <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:50px;">Cost $</th>
            <th style="padding:3px 8px;text-align:center;border-bottom:1px solid #bba880;width:50px;">Wt lbs</th>
          </tr>
        </thead>
        <tbody>
          {{#each hand_weapons}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
            <td style="padding:3px 8px;font-weight:bold;">{{weapon}}</td>
            <td style="text-align:center;">{{damage}}</td>
            <td style="text-align:center;">{{reach}}</td>
            <td style="text-align:center;">{{parry}}</td>
            <td style="padding:3px 8px;color:#555;font-size:10px;">{{default notes "—"}}</td>
            <td style="text-align:center;">{{default cost "—"}}</td>
            <td style="text-align:center;">{{default weight "—"}}</td>
          </tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- RANGED WEAPONS -->
    <div style="margin-bottom:10px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Ranged Weapons</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:10px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:2px 4px;text-align:left;border-bottom:1px solid #bba880;">Weapon</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Dmg</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Acc</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Range</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">RoF</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Shots</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">ST</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Bulk</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">Rcl</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">LC</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">$</th>
            <th style="padding:2px 3px;border-bottom:1px solid #bba880;">lbs</th>
          </tr>
        </thead>
        <tbody>
          {{#each ranged_weapons}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
            <td style="padding:2px 4px;font-weight:bold;">{{weapon}}</td>
            <td style="text-align:center;padding:2px 3px;">{{damage}}</td>
            <td style="text-align:center;padding:2px 3px;">{{acc}}</td>
            <td style="text-align:center;padding:2px 3px;">{{range}}</td>
            <td style="text-align:center;padding:2px 3px;">{{rof}}</td>
            <td style="text-align:center;padding:2px 3px;">{{shots}}</td>
            <td style="text-align:center;padding:2px 3px;">{{ST}}</td>
            <td style="text-align:center;padding:2px 3px;">{{bulk}}</td>
            <td style="text-align:center;padding:2px 3px;">{{rcl}}</td>
            <td style="text-align:center;padding:2px 3px;">{{lc}}</td>
            <td style="text-align:center;padding:2px 3px;">{{default cost "—"}}</td>
            <td style="text-align:center;padding:2px 3px;">{{default weight "—"}}</td>
          </tr>
          {{/each}}
        </tbody>
      </table>
    </div>

    <!-- ARMOR & POSSESSIONS -->
    <div style="margin-bottom:10px;">
      <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Armor &amp; Possessions</div>
      <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
        <thead>
          <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
            <th style="padding:3px 8px;text-align:left;border-bottom:1px solid #bba880;">Item</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;">Location</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:60px;">Cost $</th>
            <th style="padding:3px 8px;border-bottom:1px solid #bba880;width:60px;">Wt lbs</th>
          </tr>
        </thead>
        <tbody>
          {{#each possessions}}
          <tr style="background:{{#if (eq (mod @index 2) 0)}}#fef9ee{{else}}#f5ecd4{{/if}};">
            <td style="padding:3px 8px;">{{item}}</td>
            <td style="text-align:center;">{{location}}</td>
            <td style="text-align:center;">{{default cost "—"}}</td>
            <td style="text-align:center;">{{default weight "—"}}</td>
          </tr>
          {{/each}}
          <tr style="background:#2a1a08;color:#f0d890;">
            <td colspan="2" style="padding:4px 8px;font-weight:bold;font-variant:small-caps;text-align:right;">Totals:</td>
            <td style="text-align:center;font-weight:bold;">{{possessions_total_cost}}</td>
            <td style="text-align:center;font-weight:bold;">{{possessions_total_weight}}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- POINTS SUMMARY + CHARACTER NOTES -->
    <div style="display:grid;grid-template-columns:1fr 2fr;gap:10px;margin-bottom:10px;">

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Points Summary</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:11px;">
          <tbody>
            <tr style="background:#fef9ee;"><td style="padding:3px 8px;">Attributes &amp; Sec. Char.</td><td style="text-align:center;font-weight:bold;">{{points.attributes}}</td></tr>
            <tr style="background:#f5ecd4;"><td style="padding:3px 8px;">Adv / Perks / TL / Lang / CF</td><td style="text-align:center;font-weight:bold;">{{points.advantages}}</td></tr>
            <tr style="background:#fef9ee;"><td style="padding:3px 8px;">Disadv / Quirks</td><td style="text-align:center;font-weight:bold;">{{points.disadvantages}}</td></tr>
            <tr style="background:#f5ecd4;"><td style="padding:3px 8px;">Skills / Techniques</td><td style="text-align:center;font-weight:bold;">{{points.skills}}</td></tr>
            <tr style="background:#fef9ee;"><td style="padding:3px 8px;">Other</td><td style="text-align:center;font-weight:bold;">{{default points.other 0}}</td></tr>
            <tr style="background:#2a1a08;color:#f0d890;">
              <td style="padding:4px 8px;font-weight:bold;font-variant:small-caps;">Total</td>
              <td style="text-align:center;font-weight:bold;font-size:15px;">{{points.total}}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Character Notes</div>
        <div style="border:1.5px solid #4a3520;border-top:none;padding:8px;min-height:80px;font-size:12px;line-height:1.5;white-space:pre-wrap;">{{default notes "—"}}</div>
      </div>
    </div>

    <!-- REFERENCE TABLES -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Speed / Range Modifier</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:10px;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
              <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Mod</th>
              <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Range</th>
              <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Mod</th>
              <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Range</th>
            </tr>
          </thead>
          <tbody>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">0</td><td style="text-align:center;">2 yd</td><td style="text-align:center;">&#8722;8</td><td style="text-align:center;">50 yd</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;1</td><td style="text-align:center;">3 yd</td><td style="text-align:center;">&#8722;9</td><td style="text-align:center;">70 yd</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;2</td><td style="text-align:center;">5 yd</td><td style="text-align:center;">&#8722;10</td><td style="text-align:center;">100 yd</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;3</td><td style="text-align:center;">7 yd</td><td style="text-align:center;">&#8722;11</td><td style="text-align:center;">150 yd</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;4</td><td style="text-align:center;">10 yd</td><td style="text-align:center;">&#8722;12</td><td style="text-align:center;">200 yd</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;5</td><td style="text-align:center;">15 yd</td><td style="text-align:center;">&#8722;13</td><td style="text-align:center;">300 yd</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;6</td><td style="text-align:center;">20 yd</td><td style="text-align:center;">&#8722;14</td><td style="text-align:center;">500 yd</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;7</td><td style="text-align:center;">30 yd</td><td style="text-align:center;">&#8722;15</td><td style="text-align:center;">700 yd</td></tr>
          </tbody>
        </table>
      </div>

      <div>
        <div style="background:#4a3520;color:#f0d890;font-variant:small-caps;font-weight:bold;font-size:10px;padding:3px 8px;border-radius:3px 3px 0 0;letter-spacing:1px;">Hit Location</div>
        <table style="width:100%;border-collapse:collapse;border:1.5px solid #4a3520;border-top:none;font-size:10px;">
          <thead>
            <tr style="background:#6b5340;color:#f5e8c8;font-size:9px;font-variant:small-caps;text-align:center;">
              <th style="padding:2px 6px;border-bottom:1px solid #bba880;">Mod</th>
              <th style="padding:2px 6px;text-align:left;border-bottom:1px solid #bba880;">Location</th>
            </tr>
          </thead>
          <tbody>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">0</td><td style="padding:2px 6px;">Torso</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;2</td><td style="padding:2px 6px;">Arm / Leg</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;3</td><td style="padding:2px 6px;">Groin</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;3</td><td style="padding:2px 6px;">Vitals (Imp/Pi only)</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;4</td><td style="padding:2px 6px;">Hand</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;5</td><td style="padding:2px 6px;">Face</td></tr>
            <tr style="background:#fef9ee;"><td style="text-align:center;padding:2px 4px;">&#8722;7</td><td style="padding:2px 6px;">Skull</td></tr>
            <tr style="background:#f5ecd4;"><td style="text-align:center;padding:2px 4px;">&#8722;9</td><td style="padding:2px 6px;">Eyes (Imp/Pi only)</td></tr>
          </tbody>
        </table>
        <div style="padding:5px 8px;font-size:9px;color:#888;border:1.5px solid #4a3520;border-top:none;font-style:italic;">
          &#169; 2004 Steve Jackson Games. May be copied for personal use.
        </div>
      </div>
    </div>

  </div>
</div>
```

## Preview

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
