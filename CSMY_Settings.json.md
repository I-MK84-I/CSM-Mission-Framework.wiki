<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CSMY_Settings.json</h1>
<p><code>CSMY_Settings.json</code> is the server settings file for <strong>CSM Mission Framework</strong>. Each feature reads its own section from this one shared file.</p>
<h2>Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#where-the-file-goes">Where the file goes</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#how-the-file-works">How the file works</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#full-example">Full example</a></li>
<li><strong>Respawn &amp; Teleport</strong>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#respawn">Respawn</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#beaconteleport">BeaconTeleport</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#deathscreen">DeathScreen</a></li>
</ul></li>
<li><strong>Unconscious Players</strong>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#nounconsciousrespawn">NoUnconsciousRespawn</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#unconsciouscomms">UnconsciousComms</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#keepweaponunconscious">KeepWeaponUnconscious</a></li>
</ul></li>
<li><strong>Player Experience</strong>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#thirdpersonrestriction">ThirdPersonRestriction</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#equipmentbreak">EquipmentBreak</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#weaponslotrestriction">WeaponSlotRestriction</a></li>
</ul></li>
<li><strong>World Management</strong>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#garbagecollection">GarbageCollection</a></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#safezonebodycleanup">SafezoneBodyCleanup</a></li>
</ul></li>
<li><strong>Game Master Tools</strong>
<ul>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#qrf">QRF</a></li>
</ul></li>
<li><a href="https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#troubleshooting">Troubleshooting</a></li>
</ul>
<hr>
<h2>Where the file goes</h2>
<pre><code>&lt;server profile folder&gt;/CSMY/CSMY_Settings.json
</code></pre>
<p>In script this path is <code>$profile:CSMY/CSMY_Settings.json</code>. The profile folder is the one set with the server's <code>-profile</code> launch parameter.</p>
<p>Only the server reads the file. Players don't need a copy. Settings that clients need, such as the third-person rules, are sent to them automatically, including to players who join mid-mission.</p>
<h2>How the file works</h2>
<ul>
<li><strong>One section per feature.</strong> Each feature reads only its own top-level section. Sections can be in any order.</li>
<li><strong>Everything is optional.</strong> If a section is missing, that feature uses its built-in defaults. If a key is missing or invalid, that key uses its default.</li>
<li><strong>Restart to apply changes.</strong> Settings are read once, when the server or scenario starts.</li>
<li><strong>Use plain JSON.</strong> Comments (<code>//</code>) and trailing commas aren't allowed. A syntax error makes <strong>every</strong> feature fall back to its defaults, and the server log shows a <code>Failed to parse</code> / <code>Could not parse</code> error.</li>
<li><strong>When the file doesn't exist yet</strong>, Beacon Teleport and QRF each create it with their own section of defaults. Other features never write to the file. If the file exists but a section is missing, add that section yourself; nothing will add it for you.</li>
<li><strong>Lists in text form.</strong> Settings that take several values in one text string, such as <code>Whitelist</code> and <code>RadioKeywords</code>, are <strong>comma-separated</strong>, e.g. <code>"Rifle_M16, 9C5C20FB0E01E64F"</code>.</li>
</ul>
<hr>
<h2>Full example</h2>
<p>This is every section with its default values. Copy it as a starting point and change only what you need.</p>
<pre><code class="language-json">{
  "Respawn": {
    "WavesEnabled": true,
    "WaveIntervalSeconds": 120,
    "MinWaitSeconds": 15,
    "DeployWindowSeconds": 20,
    "AutoRespawn": true
  },
  "BeaconTeleport": {
    "CycleDurationSeconds": 600,
    "OpenDurationSeconds": 60,
    "RingFactionKey": "US",
    "RingEvent": "SOUND_CSMY_PHONE_RING",
    "RingIntervalSeconds": 4,
    "SameFactionOnly": true,
    "LandingRadiusMeters": 10,
    "TeleportCooldownSeconds": 5
  },
  "DeathScreen": {
    "Enabled": true,
    "Title": "KILLED IN ACTION",
    "ShowCauseOfDeath": true,
    "ShowInjuries": true,
    "ShowSeverity": true,
    "HideHealedInjuries": true,
    "MaxInjuries": 8,
    "ShowQuote": true,
    "Quotes": [
      "War is hell.|William T. Sherman",
      "No plan survives first contact with the enemy.|After Helmuth von Moltke"
    ],
    "DisplaySeconds": 10,
    "FadeInSeconds": 1,
    "FadeOutSeconds": 2,
    "BackgroundOpacity": 0.85,
    "Font": "",
    "DelaySeconds": 0.2,
    "Debug": false
  },
  "NoUnconsciousRespawn": {
    "Enabled": true,
    "HintText": "You can't do that while unconscious."
  },
  "UnconsciousComms": {
    "BlockVON": true,
    "BlockChat": true,
    "ShowChatHint": true,
    "ChatHintText": "You can't use chat while unconscious."
  },
  "KeepWeaponUnconscious": {
    "Enabled": true,
    "PlayersOnly": true,
    "RestoreWindowSeconds": 3.0,
    "Log": false
  },
  "ThirdPersonRestriction": {
    "Enabled": true,
    "AllowCommander": true,
    "AllowTurrets": false,
    "CommanderSeatKeywords": "commander",
    "ShowHint": true,
    "HintText": "Third person is only available to pilots, copilots, drivers and commanders.",
    "LogSeatNames": false
  },
  "EquipmentBreak": {
    "Enabled": true,
    "IncludeAI": false,
    "EquippedOnly": true,
    "RadioBreakChance": 30,
    "BackpackRadioBreakChance": 0,
    "BinocularsBreakChance": 30,
    "BrokenRadioPrefab": "",
    "BrokenBackpackRadioPrefab": "",
    "BrokenBinocularsPrefab": "",
    "BrokenHintText": "That item is broken beyond repair",
    "HintDurationSeconds": 4,
    "SafezoneOverride": true,
    "SafezoneBreakChance": 100,
    "RadioKeywords": "",
    "BinocularsKeywords": "",
    "DelaySeconds": 0.5,
    "Debug": false
  },
  "WeaponSlotRestriction": {
    "Enabled": true,
    "SlotType": "primary",
    "SlotNumber": 2,
    "AllowedWeaponTypes": "WT_ROCKETLAUNCHER",
    "Whitelist": "",
    "PlayersOnly": true,
    "MoveToInventory": true,
    "ShowHint": true,
    "HintText": "Your second weapon slot is for launchers only. The weapon was moved out of it.",
    "LogWeapons": false
  },
  "GarbageCollection": {
    "Enabled": true,
    "KeepAliveVehicles": true,
    "KeepDestroyedVehicles": true,
    "KeepAliveStaticWeapons": true,
    "KeepDestroyedStaticWeapons": true,
    "SweepIntervalSeconds": 10
  },
  "SafezoneBodyCleanup": {
    "Enabled": true,
    "IncludeAI": false,
    "DelaySeconds": 0,
    "Debug": false
  },
  "QRF": {
    "CheckIntervalSeconds": 2,
    "CountUnconscious": false,
    "ClearanceMeters": 25,
    "NotifyGameMasters": true,
    "DebugLog": false
  }
}
</code></pre>
<blockquote>
<p>The built-in quote list has 14 quotes. The example shows only two. Leave <code>Quotes</code> out to keep the built-in list, or set your own list to replace it.</p>
</blockquote>
<hr>
<h1>Respawn &amp; Teleport</h1>
<h2>Respawn</h2>
<p>Wave respawn. Dead players wait for the next shared wave and deploy together, instead of each running their own timer.</p>
<p>Waves run on a fixed cycle that starts from the first death. A player who dies joins the next wave that's at least <code>MinWaitSeconds</code> away. The vanilla deploy-menu countdown shows the time to that wave.</p>

Key | Type | Default | What it does
-- | -- | -- | --
WavesEnabled | true/false | true | Turns wave respawns on. When false, players use the normal vanilla respawn timer.
WaveIntervalSeconds | number | 120 | Seconds between waves.
MinWaitSeconds | number | 15 | Minimum time a player stays dead before joining a wave. If the next wave is sooner than this, they wait for the one after.
DeployWindowSeconds | number | 20 | How long after a wave players have to deploy. Anyone who misses it waits for the next wave. 0 = no limit.
AutoRespawn | true/false | true | Deploys players automatically when their wave comes, as if they had pressed Deploy.


<p>Each feature logs its loaded values at startup with a tag such as <code>[CSMY_Respawn]</code> or <code>[CSMY_QRF]</code>. Search the server log for <code>CSMY</code> to see what was read.</p></body></html><!--EndFragment-->
</body>
</html># CSMY_Settings.json

`CSMY_Settings.json` is the server settings file for **CSM Mission Framework**. Each feature reads its own section from this one shared file.

## Contents

- [[Where the file goes](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#where-the-file-goes)](#where-the-file-goes)
- [[How the file works](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#how-the-file-works)](#how-the-file-works)
- [[Full example](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#full-example)](#full-example)
- **[Respawn](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#respawn) & Teleport**
  - [Respawn](#respawn)
  - [[BeaconTeleport](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#beaconteleport)](#beaconteleport)
  - [[DeathScreen](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#deathscreen)](#deathscreen)
- **Unconscious Players**
  - [[NoUnconsciousRespawn](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#nounconsciousrespawn)](#nounconsciousrespawn)
  - [[UnconsciousComms](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#unconsciouscomms)](#unconsciouscomms)
  - [[KeepWeaponUnconscious](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#keepweaponunconscious)](#keepweaponunconscious)
- **Player Experience**
  - [[ThirdPersonRestriction](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#thirdpersonrestriction)](#thirdpersonrestriction)
  - [[EquipmentBreak](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#equipmentbreak)](#equipmentbreak)
  - [[WeaponSlotRestriction](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#weaponslotrestriction)](#weaponslotrestriction)
- **World Management**
  - [[GarbageCollection](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#garbagecollection)](#garbagecollection)
  - [[SafezoneBodyCleanup](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#safezonebodycleanup)](#safezonebodycleanup)
- **Game Master Tools**
  - [[QRF](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#qrf)](#qrf)
- [[Troubleshooting](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#troubleshooting)](#troubleshooting)

---

## Where the file goes

```
<server profile folder>/CSMY/CSMY_Settings.json
```

In script this path is `$profile:CSMY/CSMY_Settings.json`. The profile folder is the one set with the server's `-profile` launch parameter.

Only the server reads the file. Players don't need a copy. Settings that clients need, such as the third-person rules, are sent to them automatically, including to players who join mid-mission.

## How the file works

- **One section per feature.** Each feature reads only its own top-level section. Sections can be in any order.
- **Everything is optional.** If a section is missing, that feature uses its built-in defaults. If a key is missing or invalid, that key uses its default.
- **Restart to apply changes.** Settings are read once, when the server or scenario starts.
- **Use plain JSON.** Comments (`//`) and trailing commas aren't allowed. A syntax error makes **every** feature fall back to its defaults, and the server log shows a `Failed to parse` / `Could not parse` error.
- **When the file doesn't exist yet**, Beacon Teleport and QRF each create it with their own section of defaults. Other features never write to the file. If the file exists but a section is missing, add that section yourself; nothing will add it for you.
- **Lists in text form.** Settings that take several values in one text string, such as `Whitelist` and `RadioKeywords`, are **comma-separated**, e.g. `"Rifle_M16, 9C5C20FB0E01E64F"`.

---

## Full example

This is every section with its default values. Copy it as a starting point and change only what you need.

```json
{
  "Respawn": {
    "WavesEnabled": true,
    "WaveIntervalSeconds": 120,
    "MinWaitSeconds": 15,
    "DeployWindowSeconds": 20,
    "AutoRespawn": true
  },
  "BeaconTeleport": {
    "CycleDurationSeconds": 600,
    "OpenDurationSeconds": 60,
    "RingFactionKey": "US",
    "RingEvent": "SOUND_CSMY_PHONE_RING",
    "RingIntervalSeconds": 4,
    "SameFactionOnly": true,
    "LandingRadiusMeters": 10,
    "TeleportCooldownSeconds": 5
  },
  "DeathScreen": {
    "Enabled": true,
    "Title": "KILLED IN ACTION",
    "ShowCauseOfDeath": true,
    "ShowInjuries": true,
    "ShowSeverity": true,
    "HideHealedInjuries": true,
    "MaxInjuries": 8,
    "ShowQuote": true,
    "Quotes": [
      "War is hell.|William T. Sherman",
      "No plan survives first contact with the enemy.|After Helmuth von Moltke"
    ],
    "DisplaySeconds": 10,
    "FadeInSeconds": 1,
    "FadeOutSeconds": 2,
    "BackgroundOpacity": 0.85,
    "Font": "",
    "DelaySeconds": 0.2,
    "Debug": false
  },
  "NoUnconsciousRespawn": {
    "Enabled": true,
    "HintText": "You can't do that while unconscious."
  },
  "UnconsciousComms": {
    "BlockVON": true,
    "BlockChat": true,
    "ShowChatHint": true,
    "ChatHintText": "You can't use chat while unconscious."
  },
  "KeepWeaponUnconscious": {
    "Enabled": true,
    "PlayersOnly": true,
    "RestoreWindowSeconds": 3.0,
    "Log": false
  },
  "ThirdPersonRestriction": {
    "Enabled": true,
    "AllowCommander": true,
    "AllowTurrets": false,
    "CommanderSeatKeywords": "commander",
    "ShowHint": true,
    "HintText": "Third person is only available to pilots, copilots, drivers and commanders.",
    "LogSeatNames": false
  },
  "EquipmentBreak": {
    "Enabled": true,
    "IncludeAI": false,
    "EquippedOnly": true,
    "RadioBreakChance": 30,
    "BackpackRadioBreakChance": 0,
    "BinocularsBreakChance": 30,
    "BrokenRadioPrefab": "",
    "BrokenBackpackRadioPrefab": "",
    "BrokenBinocularsPrefab": "",
    "BrokenHintText": "That item is broken beyond repair",
    "HintDurationSeconds": 4,
    "SafezoneOverride": true,
    "SafezoneBreakChance": 100,
    "RadioKeywords": "",
    "BinocularsKeywords": "",
    "DelaySeconds": 0.5,
    "Debug": false
  },
  "WeaponSlotRestriction": {
    "Enabled": true,
    "SlotType": "primary",
    "SlotNumber": 2,
    "AllowedWeaponTypes": "WT_ROCKETLAUNCHER",
    "Whitelist": "",
    "PlayersOnly": true,
    "MoveToInventory": true,
    "ShowHint": true,
    "HintText": "Your second weapon slot is for launchers only. The weapon was moved out of it.",
    "LogWeapons": false
  },
  "GarbageCollection": {
    "Enabled": true,
    "KeepAliveVehicles": true,
    "KeepDestroyedVehicles": true,
    "KeepAliveStaticWeapons": true,
    "KeepDestroyedStaticWeapons": true,
    "SweepIntervalSeconds": 10
  },
  "SafezoneBodyCleanup": {
    "Enabled": true,
    "IncludeAI": false,
    "DelaySeconds": 0,
    "Debug": false
  },
  "QRF": {
    "CheckIntervalSeconds": 2,
    "CountUnconscious": false,
    "ClearanceMeters": 25,
    "NotifyGameMasters": true,
    "DebugLog": false
  }
}
```

> The built-in quote list has 14 quotes. The example shows only two. Leave `Quotes` out to keep the built-in list, or set your own list to replace it.

---

# Respawn & Teleport

## Respawn

Wave respawn. Dead players wait for the next shared wave and deploy together, instead of each running their own timer.

Waves run on a fixed cycle that starts from the first death. A player who dies joins the next wave that's at least `MinWaitSeconds` away. The vanilla deploy-menu countdown shows the time to that wave.

| Key | Type | Default | What it does |
|---|---|---|---|
| `WavesEnabled` | true/false | `true` | Turns wave respawns on. When `false`, players use the normal vanilla respawn timer. |
| `WaveIntervalSeconds` | number | `120` | Seconds between waves. |
| `MinWaitSeconds` | number | `15` | Minimum time a player stays dead before joining a wave. If the next wave is sooner than this, they wait for the one after. |
| `DeployWindowSeconds` | number | `20` | How long after a wave players have to deploy. Anyone who misses it waits for the next wave. `0` = no limit. |
| `AutoRespawn` | true/false | `true` | Deploys players automatically when their wave comes, as if they had pressed Deploy. |

## BeaconTeleport

Teleport to deployed backpack radio beacons. Beacons are for teleporting only, not respawning. Teleporting is open for a short window at the end of each cycle, and a phone rings at the teleport object while it's open.

| Key | Type | Default | What it does |
|---|---|---|---|
| `CycleDurationSeconds` | whole number | `600` | Length of one full cycle (closed + open) in seconds. Must be larger than `OpenDurationSeconds`; if not, it's raised to `OpenDurationSeconds + 1`. |
| `OpenDurationSeconds` | whole number | `60` | How long teleporting is open at the end of each cycle. Minimum `1`. With the defaults it's closed for 9 minutes, then open for 1. |
| `RingFactionKey` | text | `"US"` | Faction key whose deployed backpack radio makes the phone ring. `""` = any faction. |
| `RingEvent` | text | `"SOUND_CSMY_PHONE_RING"` | Sound event played on the teleport object's SoundComponent. |
| `RingIntervalSeconds` | number | `4` | Seconds between rings. Minimum `0.5`. |
| `SameFactionOnly` | true/false | `true` | Players only see beacons belonging to their own faction. |
| `LandingRadiusMeters` | number | `10` | How far around the beacon to search for a free spot to land the player. |
| `TeleportCooldownSeconds` | number | `5` | Seconds a player must wait between teleports. `0` = no cooldown. |

## DeathScreen

A full-screen death screen that fades in when a player dies. It shows the cause of death, the injuries they took that life, and a random quote. It doesn't block the deploy menu.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the death screen on or off. |
| `Title` | text | `"KILLED IN ACTION"` | Heading at the top of the screen. |
| `ShowCauseOfDeath` | true/false | `true` | Shows what killed the player (the killing hit, or "Blood loss" if they bled out). |
| `ShowInjuries` | true/false | `true` | Lists the injuries taken during that life, worst first, by body part and type (gunshot, shrapnel, blast, burns, blunt trauma, melee). |
| `ShowSeverity` | true/false | `true` | Adds minor / serious / critical to each injury. |
| `HideHealedInjuries` | true/false | `true` | Leaves out body parts that were fully healed before death. |
| `MaxInjuries` | whole number | `8` | Number of injury lines shown before "+N more". Minimum `1`. |
| `ShowQuote` | true/false | `true` | Shows a random quote at the bottom. |
| `Quotes` | list of text | 14 built-in quotes | Your own quotes. Put a `\|` between the quote and the author, e.g. `"War is hell.\|William T. Sherman"`. A quote with no `\|` shows without an author. Setting this replaces the built-in list. |
| `DisplaySeconds` | number | `10` | How long the screen stays fully visible. |
| `FadeInSeconds` | number | `1` | Fade-in time. |
| `FadeOutSeconds` | number | `2` | Fade-out time. |
| `BackgroundOpacity` | number | `0.85` | Background darkness, from `0` (see-through) to `1` (solid black). |
| `Font` | text | `""` | Font resource to use. `""` = the game's default font. |
| `DelaySeconds` | number | `0.2` | Wait after death before the injuries are read, so the killing hit is included. |
| `Debug` | true/false | `false` | Logs every damage event and every screen sent. Use it for testing only. |

---

# Unconscious Players

## NoUnconsciousRespawn

Stops unconscious players from giving up. The pause-menu **Respawn** button is greyed out, and **Leave Faction** is refused. Bleeding out and respawning normally from the deploy screen still works.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the restriction on or off. |
| `HintText` | text | `"You can't do that while unconscious."` | Hint shown when an unconscious player tries to leave their faction. |

> The Respawn button state is checked when the pause menu opens. A player who wakes up with the menu already open needs to close and reopen it. Respawn or "give up" actions added by other mods, such as ACE, aren't blocked.

## UnconsciousComms

Stops unconscious players from talking on VON or typing in chat.

| Key | Type | Default | What it does |
|---|---|---|---|
| `BlockVON` | true/false | `true` | Blocks all VON while unconscious, both direct speech and radio. Uses the game's own unconscious-VON switch, so the game mode needs the `SCR_GameModeHealthSettings` component (vanilla game modes have it). |
| `BlockChat` | true/false | `true` | Blocks sending chat messages while unconscious. The chat box still opens, but pressing Enter closes it without sending. |
| `ShowChatHint` | true/false | `true` | Shows a hint when a blocked chat message is closed. |
| `ChatHintText` | text | `"You can't use chat while unconscious."` | The chat hint text. |

> Radio mods with their own transmit system, such as Pegasus or ACE Radio, may not go through vanilla VON. Test them separately.

## KeepWeaponUnconscious

Players keep their weapons when they go unconscious. Any weapon that drops in the first few seconds is put back in the slot it came from. After that, other players can loot weapons from an unconscious player as normal.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the feature on or off. |
| `PlayersOnly` | true/false | `true` | Only players keep their weapons. AI drop theirs as in vanilla. Set to `false` to include AI. |
| `RestoreWindowSeconds` | number | `3.0` | How long after going unconscious dropped weapons are put back. Must be above `0`. |
| `Log` | true/false | `false` | Logs each step to the server log. Use it for testing only. |

---

# Player Experience

## ThirdPersonRestriction

Third person view only for pilots, copilots, drivers and commanders. Everyone else, on foot, as a passenger or as a gunner, is kept in first person.

> **Important:** the server must **not** have third person disabled (`disableThirdPerson` must be `false` in the server config). Otherwise nobody gets third person.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the restriction on or off. |
| `AllowCommander` | true/false | `true` | Allows third person in commander seats. |
| `AllowTurrets` | true/false | `false` | Allows third person in gunner and other turret seats. |
| `CommanderSeatKeywords` | text (comma-separated) | `"commander"` | Commander and gunner seats are both turret seats, so commander seats are recognised by their name. A seat whose name contains one of these words counts as a commander seat. |
| `ShowHint` | true/false | `true` | Shows a hint when a player is put back into first person. |
| `HintText` | text | `"Third person is only available to pilots, copilots, drivers and commanders."` | The hint text. |
| `LogSeatNames` | true/false | `false` | Logs each seat's name when a player gets in. Use it to find the right `CommanderSeatKeywords` for modded vehicles. |

## EquipmentBreak

When a player dies, each radio and pair of binoculars they carry has a chance to break. With no broken prefab set, a broken item stays on the body. Whoever picks it up gets a hint and the item is removed.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the feature on or off. |
| `IncludeAI` | true/false | `false` | Also rolls for AI deaths. |
| `EquippedOnly` | true/false | `true` | `true` = only items in the character's own slots (gadget slots, back slot, in hand). `false` = also items stowed in vest and backpack pouches. Set to `false` for loadouts that carry radios or binoculars in pouches, such as ALICE webbing. |
| `RadioBreakChance` | number (%) | `30` | Chance for each handheld radio to break. |
| `BackpackRadioBreakChance` | number (%) | `0` | Chance for each backpack radio to break. **Warning:** everything stored in the backpack is lost with it. |
| `BinocularsBreakChance` | number (%) | `30` | Chance for each pair of binoculars to break. |
| `BrokenRadioPrefab` | prefab | `""` | Optional prefab to swap a broken handheld radio for. `""` = the item stays on the body and shows the hint when picked up. |
| `BrokenBackpackRadioPrefab` | prefab | `""` | Same, for backpack radios. |
| `BrokenBinocularsPrefab` | prefab | `""` | Same, for binoculars. |
| `BrokenHintText` | text | `"That item is broken beyond repair"` | Hint shown when someone picks up a broken item. |
| `HintDurationSeconds` | number | `4` | How long the hint stays on screen. |
| `SafezoneOverride` | true/false | `true` | Dying inside a safezone uses `SafezoneBreakChance` for radios and binoculars instead. |
| `SafezoneBreakChance` | number (%) | `100` | Break chance for radios and binoculars when a player dies inside a safezone. Backpack radios keep their own chance. |
| `RadioKeywords` | text (comma-separated) | `""` | Fallback for modded radios that aren't detected automatically, such as Pegasus. An item whose prefab path contains one of these words counts as a radio. Items with storage count as backpack radios. Empty = off. This checks every item on the body by name, which is slower, so use it only when needed. |
| `BinocularsKeywords` | text (comma-separated) | `""` | Same fallback, for modded binoculars. |
| `DelaySeconds` | number | `0.5` | Wait after death before rolling, so the game finishes its own death handling first. |
| `Debug` | true/false | `false` | Logs every roll. Use it for testing only. |

> **Making a broken prefab:** create an inventory item, for example by inheriting the radio prefab, and **remove** its radio and gadget components. Otherwise the broken item still works and is rolled again on the next death.

## WeaponSlotRestriction

The second primary weapon slot only holds launchers or whitelisted weapons. Anything else put in it is moved into the player's inventory, or dropped if there's no room, and the player gets a hint.

This catches every way a weapon can reach the slot: picking up, drag and drop, arsenal, loadouts and swaps. The weapon may sit in the slot for a moment before it's moved.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the restriction on or off. |
| `SlotType` | text | `"primary"` | Which kind of weapon slot to restrict. |
| `SlotNumber` | whole number | `2` | Which slot of that kind to restrict: `2` = the second one. Minimum `1`. |
| `AllowedWeaponTypes` | text (comma-separated) | `"WT_ROCKETLAUNCHER"` | Weapon types allowed in the slot, using the game's weapon type names. |
| `Whitelist` | text (comma-separated) | `""` | Extra weapons allowed in the slot. Each entry can be a full prefab name, a GUID or part of a path, e.g. `"{9C5C20FB0E01E64F}Prefabs/Weapons/Rifles/M16/Rifle_M16A2.et"`, `"9C5C20FB0E01E64F"` or `"Rifle_M16"`. Matching ignores upper/lower case and also checks parent prefabs, so whitelisting a base prefab covers all its variants. |
| `PlayersOnly` | true/false | `true` | Only restricts players. AI are left alone. |
| `MoveToInventory` | true/false | `true` | `true` = move the weapon into the inventory if there's room, otherwise drop it. `false` = always drop it on the ground. |
| `ShowHint` | true/false | `true` | Shows a hint when a weapon is moved out of the slot. |
| `HintText` | text | `"Your second weapon slot is for launchers only. The weapon was moved out of it."` | The hint text. |
| `LogWeapons` | true/false | `false` | Logs each weapon's prefab and type when it enters the slot. Use it to fill in the `Whitelist`. |

---

# World Management

## GarbageCollection

Stops the game's garbage system from removing vehicles and static weapons, such as MG tripods and turrets. Abandoned and destroyed ones have separate switches.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the feature on or off. When off, vanilla garbage collection applies. |
| `KeepAliveVehicles` | true/false | `true` | Never removes abandoned (undamaged or drivable) vehicles. |
| `KeepDestroyedVehicles` | true/false | `true` | Never removes vehicle wrecks. |
| `KeepAliveStaticWeapons` | true/false | `true` | Never removes static weapons and turrets. |
| `KeepDestroyedStaticWeapons` | true/false | `true` | Never removes destroyed static weapons and turrets. |
| `SweepIntervalSeconds` | number | `10` | How often tracked vehicles are re-checked. This catches a vehicle that's destroyed after it was first protected. |

> Turrets mounted on vehicles count as part of the vehicle. Don't run this together with the "Keep Vehicles" workshop mod: its config overrides these switches.

## SafezoneBodyCleanup

When a player dies inside a safezone, including using pause-menu Respawn there, their body is deleted along with everything it carried and any loose weapons within 3 m.

The safezone itself, including its radius, is set on the safezone entity in the World Editor, not in this file.

| Key | Type | Default | What it does |
|---|---|---|---|
| `Enabled` | true/false | `true` | Turns the cleanup on or off. |
| `IncludeAI` | true/false | `false` | Also removes AI bodies that die inside a safezone. |
| `DelaySeconds` | number | `0` | Extra wait before the body is removed. `0` = as soon as possible. |
| `Debug` | true/false | `false` | Logs every player death (with the zone check result) and every removal. |

> If the death screen is on, removal waits until the death screen has read the player's injuries, so they still get their injury list. With the defaults the body is gone after about 0.3 seconds.

---

# Game Master Tools

## QRF

Server-wide settings for the **CSM QRF Marker** and **CSM QRF Backup**. Each marker's own radius, threshold, squad and waves are set by the Game Master in-game.

| Key | Type | Default | What it does |
|---|---|---|---|
| `CheckIntervalSeconds` | number | `2` | Seconds between enemy counts on each marker. |
| `CountUnconscious` | true/false | `false` | Counts unconscious enemies towards the threshold. |
| `ClearanceMeters` | number | `25` | Starting outer zone for new markers: the QRF won't spawn while an opposing player is within the marker radius + this distance. The GM can change it per marker (5–50 m). Minimum `0`. |
| `NotifyGameMasters` | true/false | `true` | Shows a hint to Game Masters when a QRF arms or spawns. |
| `DebugLog` | true/false | `false` | Logs every enemy count to the console. Use it for testing only. |

---

## Troubleshooting

| Problem | Check |
|---|---|
| Nothing I change has any effect | Look in the server log for `Failed to parse` or `Could not parse`. A single JSON syntax error, such as a missing comma, a trailing comma or a `//` comment, makes every feature use its defaults. Paste the file into a JSON validator to find it. |
| One feature ignores its settings | Look in the server log for `No "<Section>" section`. Check the section name's spelling and capitals: names are case-sensitive and must match this page exactly. |
| Changes don't show up | Restart the server or scenario. Settings are only read at start. |
| The file only has a `BeaconTeleport` or `QRF` section | The server created it because it didn't exist. Add the other sections from the [[full example](https://claude.ai/chat/4ab97bff-2f4a-4c2a-8f98-698dd9690d5b#full-example)](#full-example). |
| Third person doesn't work for anyone | Set `disableThirdPerson` to `false` in the server config. |

Each feature logs its loaded values at startup with a tag such as `[CSMY_Respawn]` or `[CSMY_QRF]`. Search the server log for `CSMY` to see what was read.