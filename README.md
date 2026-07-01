# BLACKBOX — Solo AI Commander

A single-file, offline artificial opponent for solo play of **Age of Darkness (3rd edition)**–style tabletop battles. It runs the enemy army for you: posture and orders for each unit, a target-priority ranker, reaction-economy advice, challenge calls, and built-in dice.

> **Unofficial fan-made tool.** BLACKBOX contains **no rules, profiles, points, or text** from any published rulebook. It's a decision aid that sits *beside* your book — you still use the rulebook for everything mechanical (ranges, weapon profiles, dice modifiers, exact wording). Keep your rulebook to hand.

---

## What it does

You tell BLACKBOX the situation; it tells you what the enemy does. It models the three systems that actually shape this edition — **tactical statuses**, the **reaction allotment**, and **challenges** — plus vehicles, casualties, and an army-wide **doctrine** that gives each game a personality. A hidden command die keeps it from being predictable, so you can't bait the same move twice.

It is a **decision aid, not an autopilot.** It can't see your table, so it gives you *rules to apply* (e.g. a target-priority ladder) rather than picking exact models or measuring distances.

---

## Quick start (about 5 minutes)

1. **Open it.** Double-click the HTML file, or visit your hosted link. Works fully offline.
2. **Roll a doctrine** (panel 01). Do this once at the start of the battle — it's the single biggest lever on how the whole army behaves.
3. **Set the objective count** (panel 02): how many objectives the AI holds vs how many you hold. If the AI falls behind, its units push harder.
4. **Build the enemy roster** (panel 03) — either add units by hand (name, rulebook category, starting strength) or **import a New Recruit list** in seconds (see below).
5. **Play.** On the enemy turn, hit **Activate** on each unit to get its orders. Use the other panels (reactions, challenges, target ranker) as those situations come up.

That's it. Everything autosaves in your browser, so a refresh won't lose your game. First-timers get a collapsible **"First time? Start here"** card at the top of the page.

---

## The turn loop

A clean way to run an enemy turn:

1. **Check the activation strip** at the top of the readout — it shows whose turn it is to act and suggests an order (commanders and transports first, chargers last). Work down it so you never forget a unit.
2. **Activate each unit.** Read its posture and the four order blocks: Movement, Shooting (a priority ladder), Charge, and Reaction. Anything the unit *can't* legally do (because of its status) is greyed out.
3. **Shooting:** if you want a concrete pick, drop the candidate targets into the **Target Ranker** (panel 05) and it sorts them for that unit's posture.
4. **Update casualties** as models die — use the +/– steppers on each unit. This feeds back into how cautious the AI gets.

On **your** turn, the only AI thing in play is reactions:

- When you move, shoot, or charge near an enemy unit, check the **Reaction Allotment** panel. You usually only get **one** reaction for the whole turn, so the adviser helps you decide whether *this* trigger is worth spending it on.
- When you increment the turn counter, the reaction pool and the activation tracker reset automatically.

---

## Panel-by-panel

**01 Army Doctrine.** Roll or pick once per battle. Decapitation hunts your characters; Gunline holds and shoots; Zealous never retreats and gets *angrier* as it takes losses; and so on. The doctrine colours every later decision.

**02 Battlefield State.** Turn counter (in the header) and the objective tally. Keep the objective numbers current — being behind makes the AI more aggressive about taking ground.

**03 Enemy Roster.** Add units by hand or import a list. Each unit has:
- **Category** — the unit's actual Force Organisation slot from the rulebook (Troops, Elites, Heavy Support, Armour, War-engine, Recon, Fast Attack, Heavy Assault, Lord of War, and so on). This is the "role" and it drives the unit's default stance behind the scenes.
- **Strength** (current/start) feeds caution — a battered unit plays safer, unless the doctrine is Zealous.
- **Status** toggles (Pinned, Suppressed, Stunned, Routed) gate what the unit is *allowed* to do.
- **⚙ Veh** marks a vehicle: no morale, clears statuses with a Repair Test, fires Defensive Weapons only when reacting. Imported units set this automatically from the list's own type tags.

**04 Command Readout.** The orders for the activated unit, with a status banner if any are active, the posture maths spelled out, and a morale reminder at 25%+ casualties.

**05 Target Ranker.** Punch in candidate enemy units, tag each (on objective, weakened, threatens it, soft, character, close), and it ranks them for the last unit's posture — or a posture you pick manually. It tells you *why* each ranked where it did.

**06 Reaction Allotment.** The AI's scarcest resource. Set the pool (default 1; raise it for special rules). The adviser weighs the unit's role, how dangerous the trigger is, and how much of the pool is left, then says spend or hold. "Spend" marks the unit as reacted and ticks the pool down.

**07 Challenge Adviser.** For Command/Champion/Paragon models in melee: whether the AI should issue a challenge on its turn, and whether to accept or decline one of yours (declining inflicts the Disgraced penalty).

**08 Dice & Tests.** d6 / 2d6 / 3d6, a Repair test (6+), and a Leadership/Cool test against a value you set. Keeps a log of your last dozen rolls.

**09 Save & Reference.** Autosave status, a copy/paste box to move a battle between devices, and a Reset battle button.

---

## Importing your army list

Setup is fastest if you import straight from **New Recruit** (or any BattleScribe-compatible builder).

1. In New Recruit, export your roster as **JSON**.
2. In BLACKBOX, open **panel 03 → Import from New Recruit** and either **load the `.json` file** or paste its contents into the box, then hit **Parse list**.
3. Review the preview — one row per unit — and hit **Add all**.

What BLACKBOX pulls from the file, automatically:

- **Unit name.**
- **Model count** — summed from the unit's models (a 9-marine squad plus its sergeant comes in as 10).
- **Category** — the unit's real Force Organisation slot, taken from the roster's primary category. No guessing; if the file says a unit is Heavy Support, that's what it is.
- **Vehicle vs infantry** — read from the unit's own **type tags**, not the category. A unit is treated as a vehicle if it has a Vehicle stat profile (armour values) or a Walker / Automata type; units tagged Infantry or Cavalry take morale as normal. The preview's ⚙ toggle shows the detected type on hover, and you can override any edge case before adding.

A plain **text** export works too — paste it and it'll pull names and model counts, defaulting the category to Troops for you to adjust in the preview.

> The importer was built and tested against a Solar Auxilia JSON export. The type-tag scheme is consistent across the game system, so other factions should parse the same way — but if a very different list ever misclassifies something, the ⚙ override has you covered.

---

## How the AI decides (the short version)

1. **Status first.** What is the unit *allowed* to do? Illegal orders are filtered out before anything else.
2. **Posture.** The unit's category maps to a behaviour profile, then doctrine + casualties + the objective race set a stance from HOLD up to PRESS, nudged by a hidden command die.
3. **Orders.** Movement, a shooting priority ladder, a charge call, and how the unit reacts when you act against it.

Falling back happens only when a unit is **Routed** — units fight on through casualties until morale actually breaks, which is how the real game plays. Vehicles have no morale at all: casualties don't shake them, and they clear statuses with a Repair Test.

---

## Tips for good games

- **Roll the doctrine before you build expectations.** It changes everything; a gunline game and a zealous-assault game feel completely different.
- **Be honest with the threat/matchup inputs.** The advisers can't see your dice or the two profiles in a fight. Garbage in, garbage out — give them a fair read and they give you a fair call.
- **Keep casualties and statuses updated.** They're what stop the AI from being a static, exploitable wall.
- **Respect the one-reaction limit.** The temptation is to react to the first thing that happens. Hold it for the trigger that actually hurts.
- **Tweak it.** The doctrine table, the category→behaviour map, the archetype spectrums, and the scoring weights all live in plain JavaScript near the top of the file's `<script>`. If the AI feels too soft or too reckless after a few games, nudge the numbers. The built-in self-test (the green line at the bottom) will flag if a change breaks the logic.

---

## Saving and sharing battles

- **Autosave** keeps your game in the browser. It's per-device and per-browser — a battle on your phone won't show up on your laptop.
- To **move a game between devices**, open panel 09, hit **Copy battle state**, and paste the text into the box on the other device, then **Load**.
- **Reset battle** wipes the current game and clears the autosave.

---

## Limitations (read these)

- It **can't see your table**. It gives decision rules, not measured moves or chosen models.
- The advisers depend on **your judgment calls** (threat level, matchup, model value).
- "Balanced" depth means it decides **one unit at a time** — no clever multi-unit combined-arms sequencing.
- It is **not a rules reference**. Use your rulebook for all profiles, ranges, and exact wording.

---

*BLACKBOX is an independent fan project and is not affiliated with, endorsed by, or connected to the publisher of the game it supports.*
