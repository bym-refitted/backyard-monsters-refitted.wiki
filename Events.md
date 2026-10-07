# 🎉 Events

*Every timed event found in the Backyard Monsters client, and the conditions a player had to meet to take part in each.*

Read from the decompiled client (version 128.5690). Where a value could not be recovered from the code, the table says so.

---

## 📋 Overview

| Event | ID | Town Hall | Other requirements | Reward |
|-------|----|-----------|--------------------|--------|
| **Wild Monster Invasion I** | – | Any | Not in an outpost or Inferno yard | Totem (6 levels) |
| **Wild Monster Invasion II** | – | Any | Main yard only | Totem (6 levels) |
| **Monster Madness** | – | Any | Tutorial finished, 5+ sessions | Korath abilities |
| **Creature Carnage** | 1 | **2–4** | None | Vorg |
| **Monster Blitzkrieg** | 2 | **3–4** | None | Slimeattikus |
| **Champion King of the Hill** | 4 | **6+** | Disabled in client | Krallen |
| **Brukkarg War** | 5 | Unknown | Disabled in client | Spurtz Cannons |
| **Hell Raisers** | 7 | Any | Must be in Map Room 3 | Event store prizes |

Only **Creature Carnage** and **Monster Blitzkrieg** have a Town Hall range. Both were starter events for new players.

---

## 🧩 Event Systems

The client has three separate event systems.

| System | Events | Client code |
|--------|--------|-------------|
| **Wild Monster Invasion** | WMI I, WMI II | `SPECIALEVENT_WM1.as`, `SPECIALEVENT.as` |
| **Monster Madness** | Monster Madness | `replayableEvents/attacking/monsterMadness/` |
| **Replayable Events** | The other five | `replayableEvents/` |

### Guards shared by every replayable event

| Guard | Requirement |
|-------|-------------|
| **Location** | Player is in their own yard |
| **Tutorial** | Finished |
| **Server flag** | `ers` is on |
| **A/B test** | Player is in the `ers` test group (about 80% of players) |
| **Cooldown** | No other event in the last 14 days |
| **Repeat** | The event has never been scheduled for this player |

---

## 🐲 Wild Monster Invasion I

*The four Wild Monster Tribes unite and attack the player's yard in waves.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | Any |
| **Yard** | Not an outpost, not an Inferno yard |
| **Phase** | Event phase is 4 or 5 |

| Detail | Value |
|--------|-------|
| **Waves** | 32 (30 regular, 2 bonus) |
| **Duration** | 7 days |
| **Start date** | Sent by the server |
| **Difficulty scaling** | None, every player gets the same waves |
| **Reward** | Totem, levelled at waves 1, 10, 20, 30, 31 and 32 |

---

## 👹 Wild Monster Invasion II

*A second invasion with the same format and a new set of waves.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | Any |
| **Yard** | Main yard only |
| **Phase** | Event phase is 4 |
| **Conflict** | Wild Monster Invasion I is not active |
| **Popups** | Build mode, tutorial stage above 200, 5+ sessions |

| Detail | Value |
|--------|-------|
| **Waves** | 32 (30 regular, 2 bonus) |
| **Duration** | 7 days |
| **Start date** | Sent by the server |
| **Countdown** | Announced 7 days, 4 days and 1 day before |
| **Difficulty scaling** | None, every player gets the same waves |
| **Reward** | Totem, levelled at waves 1, 10, 20, 30, 31 and 32 |

---

## 🔥 Monster Madness

*A points race with three goals, each unlocking an ability for the champion Korath.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | Any |
| **Mode** | Build mode |
| **Tutorial** | Stage 200 or above |
| **Sessions** | 5 or more |
| **Dates** | Event has not ended |

| Detail | Value |
|--------|-------|
| **Dates** | Hardcoded: 22–26 March 2012 |
| **Goal 1** | 42,000,000 points → Burn |
| **Goal 2** | 94,500,000 points → Breath of Fire |
| **Goal 3** | 160,125,000 points → Fists of Doom |
| **Town Hall effect** | Changes the popup text only (below 5, or 5 and above) |

---

## 🐸 Creature Carnage

*Known as "Battletoads" in the code. The player attacks a chain of enemy yards.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | 2–4 |
| **To attack** | Map Room, Flinger, Housing and at least one monster |

| Detail | Value |
|--------|-------|
| **Priority** | 100 |
| **Yards** | 10 by default, list sent by the server |
| **Duration** | 4 days |
| **Start date** | None, scheduled per player |
| **Reward** | Unlocks Vorg |
| **Town Hall 5+** | Vorg is given without playing the event |

---

## ⚡ Monster Blitzkrieg

*The player defends their yard against a short series of waves.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | 3–4 |
| **To start a wave** | Build mode, main yard |

| Detail | Value |
|--------|-------|
| **Priority** | 200 (chosen ahead of Creature Carnage) |
| **Waves** | 10 |
| **Duration** | 4 days |
| **Start date** | None, scheduled per player |
| **Reward** | Unlocks Slimeattikus |
| **Town Hall 5+** | Slimeattikus is given without playing the event |

---

## 👑 Champion King of the Hill

*A looting event that awards the champion Krallen.*

| Guard | Requirement |
|-------|-------------|
| **Eligibility** | Disabled, `doesQualify()` returns `false` |
| **Town Hall** | 6 or above |
| **Tutorial** | Finished |
| **Server flag** | `krallen` is on |
| **Yard** | Main yard, build mode |

| Detail | Value |
|--------|-------|
| **Priority** | 0 |
| **Duration** | 7 days |
| **Original date** | 11 June 2012 |
| **Thresholds** | Sent by the server as flags |
| **Reward** | Krallen |

---

## ⚔️ Brukkarg War

*The player defends against waves, then counter-attacks Brukkarg yards. The final yard is a copy of their own.*

| Guard | Requirement |
|-------|-------------|
| **Eligibility** | Disabled, `doesQualify()` returns `false` |
| **Town Hall** | Unknown, no check in the code |
| **To start a wave** | Build mode, main yard |
| **To attack** | Working Map Room, Flinger and Housing, plus a monster or champion |
| **To receive rewards** | Player is in their own yard |

| Detail | Value |
|--------|-------|
| **Priority** | 500 (highest of any event) |
| **Waves** | 25, in sets of 5 |
| **Yards** | 5, one after each set of waves |
| **Duration** | 5 days |
| **Original date** | 19 July 2012 |
| **Reward at 3 yards** | Spurtz Cannon |
| **Reward at 4 yards** | Second Spurtz Cannon |
| **Reward at 5 yards** | Both become Black Diamond Spurtz Cannons |

---

## 😈 Hell Raisers

*The player attacks event bases on the Map Room 3 world map to earn event XP.*

| Guard | Requirement |
|-------|-------------|
| **Town Hall** | Any |
| **Map Room** | Must be in Map Room 3 |

| Detail | Value |
|--------|-------|
| **Priority** | 0 |
| **Duration** | 4 days |
| **Start date** | None set |
| **Reward** | Event XP, spent in an event store |
| **State** | Unfinished, store prices and the event tribe are placeholders |

---

## 🗓️ Scheduling

Replayable events were scheduled **per player**, not globally.

| Step | Rule |
|------|------|
| **1** | Find the events the player qualifies for |
| **2** | Pick the one with the highest priority |
| **3** | Start it on the next Thursday at noon, 3 to 7 days away |
| **4** | Save the choice and start date to the player's save |

Events with a fixed date (King of the Hill, Brukkarg War) skipped step 3 and appeared for everyone 7 days ahead.

### Timeline of one event

| Phase | Length |
|-------|--------|
| **Promo popups** | 7 days before the start |
| **Event** | 4 to 7 days, depending on the event |
| **After the event** | 2 days |
