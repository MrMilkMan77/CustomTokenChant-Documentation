# CustomTokenChant — PlaceholderAPI Reference

Use CustomTokenChant placeholders in PlaceholderAPI-compatible scoreboards, TAB lists, menus, holograms and other plugins. All placeholders are included with CustomTokenChant; there is no separate expansion download or paid add-on.

## Installation

1. Install PlaceholderAPI alongside CustomTokenChant in your server's `plugins` folder.
2. Restart the server. CustomTokenChant automatically registers its built-in expansion.
3. Run `/papi parse me %customtokenchant_balance%` to test.
4. Paste any of the placeholders below into the configuration of a compatible plugin.

PlaceholderAPI is optional. CustomTokenChant works normally without it. The integration is built against PlaceholderAPI 2.12.2; use a compatible version for your Minecraft server.

## Fishing shard drops and events

Fishing targets can now apply drop chance and shard quantity boosts and qualify for SHARDS objectives as well as FISHING objectives. The existing event placeholders below expose these targets, boosts and scores; no placeholder names changed. FISHING scores count catches, while SHARDS scores count actual awarded shards.

## Currency

| Placeholder | Description | Example |
|---|---|---|
| `%customtokenchant_balance%` | Number of recognized currency items in the player's inventory, as a raw integer. | 1250 |
| `%customtokenchant_balance_formatted%` | Same balance with thousands separators. | 1,250 |
| `%customtokenchant_balance_available%` | Whether a snapshot exists for the player. | Yes |
| `%customtokenchant_shard_name%` | Configured currency name, without formatting codes. | Soul Shard |
| `%customtokenchant_shard_name_colored%` | Configured currency name with legacy Minecraft formatting. | Soul Shard (colored) |
| `%customtokenchant_shard_material%` | Configured currency material. | AMETHYST_SHARD |

Only online player inventories are read, including equipment and offhand where present. Ender chests, containers, and dropped items do not count. Offline or missing player contexts return 0 for balances and No for availability. This does not mean their stored inventory is empty. Balances use CustomTokenChant's existing shard recognition, including recognized legacy shards.

## Active events

| Placeholder | Description | Example | No active event |
|---|---|---|---|
| `%customtokenchant_event_active%` | Whether any event is active. | Yes | No |
| `%customtokenchant_event_count%` | Number of active events. | 2 | 0 |
| `%customtokenchant_event_names%` | Comma-separated names of all active events. | Zombie Invasion, Mining Frenzy | None |
| `%customtokenchant_event_id%` | Selected event's internal ID. | zombie-invasion | none |
| `%customtokenchant_event_name%` | Selected event's name without formatting. | Zombie Invasion | None |
| `%customtokenchant_event_name_colored%` | Selected event's name with legacy Minecraft formatting. | Zombie Invasion (colored) | None |
| `%customtokenchant_event_time_left%` | Time remaining. | 24m 36s | 0m 00s |
| `%customtokenchant_event_seconds_left%` | Remaining seconds as an integer. | 1476 | 0 |
| `%customtokenchant_event_progress%` | Percentage of event duration remaining (integer 0–100, no percent suffix). | 41 | 0 |
| `%customtokenchant_event_quantity_multiplier%` | Configured shard amount multiplier. | 3x | 1x |
| `%customtokenchant_event_chance_multiplier%` | Configured shard drop chance multiplier. | 2x | 1x |
| `%customtokenchant_event_enchant_discount%` | Configured enchantment discount. | 25% | 0% |
| `%customtokenchant_event_description%` | Configured description with event placeholders expanded, colors removed and line separators converted to spaces. | Triple shards from zombies | (empty) |

Event placeholders are global, not specific to an individual player's region or target. If events overlap, single-event placeholders show the event with highest boss-bar priority, then the earliest ending time, then alphabetical ID. This selection does not depend on boss-bar visibility or rotation. Multipliers and discounts describe that event alone, not combined or guaranteed player rewards; the existing region, target, stacking and drop rules still apply.

## Upcoming events

| Placeholder | Description | Example | Nothing scheduled |
|---|---|---|---|
| `%customtokenchant_next_event%` | Name of the earliest upcoming event, without formatting. | Mining Frenzy | None |
| `%customtokenchant_next_event_id%` | Internal ID of the upcoming event. | mining-frenzy | none |
| `%customtokenchant_next_event_time%` | Time until the next event starts. | 2h 15m 00s | None |
| `%customtokenchant_next_event_seconds%` | Seconds until the next event starts. | 8100 | 0 |

Upcoming events include manual countdowns and enabled once, daily or weekly schedules. A recurring event can appear as both active and upcoming if its next occurrence is scheduled. Disabled events and skipped scheduled starts are excluded. Ties use highest priority, then alphabetical ID. When events are globally disabled, active and upcoming selection placeholders return their inactive defaults.

## Event objectives, competitions and community goals

These placeholders refer to the selected active event, with the same priority rules as above. Numeric scores are unformatted integers; ranks are 1-based and 0 means not qualified. Community progress includes contributions from everyone who scored, even those below the individual reward threshold.

| Placeholder | Description | Example | No active event |
|---|---|---|---|
| `%customtokenchant_events_active_ids%` | IDs of all active events | zombie-invasion, mining-goal | None |
| `%customtokenchant_event_mode%` | Boost, Competition or Community | Community | None |
| `%customtokenchant_event_community_reward_mode%` | PARTICIPATION, TIERS, COMPETITIVE, HYBRID or NONE | HYBRID | NONE |
| `%customtokenchant_event_community_winners_also_earn_tiers%` | Hybrid pays winners both types of prize | Yes | No |
| `%customtokenchant_event_player_rank_reward%` | Current projected ranked prize (if top three and rank prizes enabled) | 100 Soul Shard | None |
| `%customtokenchant_event_objective%` | Human-readable objective | Blocks mined | None |
| `%customtokenchant_event_objective_type%` | NONE, MINING, FARMING, MOBS, SHARDS, ENCHANTS or FISHING | MINING | NONE |
| `%customtokenchant_event_minimum_score%` | Individual score needed to qualify for rewards | 50 | 0 |
| `%customtokenchant_event_duration%` | Configured occurrence length (formatted) | 30m 00s | 0m 00s |
| `%customtokenchant_event_duration_seconds%` | Occurrence length in seconds | 1800 | 0 |
| `%customtokenchant_event_total_score%` | Combined score of all contributors | 4250 | 0 |
| `%customtokenchant_event_participants%` | Number of distinct contributors with a positive score | 24 | 0 |
| `%customtokenchant_event_qualified%` | Number of contributors at or above the minimum | 18 | 0 |
| `%customtokenchant_event_player_score%` | Requesting player's contribution | 250 | 0 |
| `%customtokenchant_event_player_rank%` | Requesting player's rank among qualified contributors (also informational for community goals) | 2 | 0 |
| `%customtokenchant_event_player_qualified%` | Whether the requesting player has reached the minimum | Yes | No |
| `%customtokenchant_event_goal%` | Shared target (community only) | 10000 | 0 |
| `%customtokenchant_event_goal_progress%` | Shared contribution total (community only) | 4250 | 0 |
| `%customtokenchant_event_goal_remaining%` | Remaining objective units | 5750 | 0 |
| `%customtokenchant_event_goal_percent%` | Shared completion percentage, 0–100, no suffix | 42 | 0 |
| `%customtokenchant_event_goal_complete%` | Whether the shared target has been reached | No | No |
| `%customtokenchant_event_goal_finish_early%` | Whether completed goals automatically end the event | Yes | No |
| `%customtokenchant_event_goal_milestones%` | Whether milestone broadcasts are enabled | Yes | No |
| `%customtokenchant_event_top_1_name%` | First qualified contributor's name | Milk | None |
| `%customtokenchant_event_top_1_score%` | First qualified contributor's score | 950 | 0 |
| `%customtokenchant_event_top_2_name%` | Second qualified contributor's name | Alex | None |
| `%customtokenchant_event_top_2_score%` | Second qualified contributor's score | 800 | 0 |
| `%customtokenchant_event_top_3_name%` | Third qualified contributor's name | Steve | None |
| `%customtokenchant_event_top_3_score%` | Third qualified contributor's score | 700 | 0 |
| `%customtokenchant_event_reward_1%` | Public description of first-place prize | 25 Soul Shard | No reward |
| `%customtokenchant_event_reward_2%` | Public description of second-place prize | 15 Soul Shard | No reward |
| `%customtokenchant_event_reward_3%` | Public description of third-place prize | 5 Soul Shard | No reward |
| `%customtokenchant_event_reward_participant%` | Public participation reward description | 2 Soul Shard | No reward |
| `%customtokenchant_event_reward_completion%` | Public community reward description | 2 Soul Shard | None |
| `%customtokenchant_event_blocks%` | Block targets, comma-separated; * means any, @CONFIGURED means positive configured shard drop chance | STONE, DIAMOND_ORE | None |
| `%customtokenchant_event_block_mode%` | ANY, CONFIGURED, SELECTED or NONE | ANY | NONE |
| `%customtokenchant_event_fishing%` | Fishing target IDs: FISH, COD, SALMON, TROPICAL_FISH, PUFFERFISH, TREASURE, JUNK or * (all catches) | FISH | None |
| `%customtokenchant_event_mobs%` | Configured mob targets | ZOMBIE | None |
| `%customtokenchant_event_enchantments%` | Configured enchantment targets | sharpness | None |
| `%customtokenchant_event_items%` | Configured enchantable item targets | DIAMOND_SWORD | None |
| `%customtokenchant_event_regions%` | Configured WorldGuard regions | mine-a | None |
| `%customtokenchant_event_repeat%` | Schedule type (MANUAL, ONCE, DAILY, WEEKLY) | DAILY | NONE |
| `%customtokenchant_next_event_community_reward_mode%` | Next event community reward mode | COMPETITIVE | NONE |
| `%customtokenchant_next_event_mode%` | Mode of the next event | Community | None |
| `%customtokenchant_next_event_fishing%` | Next event fishing target IDs | FISH | None |
| `%customtokenchant_next_event_block_mode%` | Next event block target mode | CONFIGURED | NONE |
| `%customtokenchant_next_event_objective%` | Objective of the next event | Mobs killed | None |
| `%customtokenchant_next_event_goal%` | Shared target of the next event | 500 | 0 |

**Compatibility:** `event_progress` is still the percentage of time remaining. Use `event_goal_percent` for a community progress bar. Community payouts require goal success. The configured reward mode determines whether qualified participants receive base rewards, contribution tiers, ranked prizes, or a combination; see Community reward modes below. Reward placeholders expose descriptions, never the private console commands. These values describe live occurrences, not historical results, and reset when a run ends (including early completion).

## Community contribution tiers

Each percentage is measured against the original shared target, not the total contributed or other players' scores. In contribution tiers mode, a player receives only the highest earned tier's configured reward when the goal succeeds. Hybrid mode may combine this with a ranked prize. Contributions beyond 20% still count. Unconfigured tiers inherit the next configured lower reward; the existing participation reward remains the base tier. The minimum individual score applies to all tiers; fractional target thresholds round up. A configured zero reward remains zero. Rank placeholders remain available; competitive and hybrid community modes support ranked prizes.

| Placeholder | Description | Example |
|---|---|---|
| `%customtokenchant_event_player_contribution_percent%` | Personal contribution as a percentage of the shared target (capped at 100 for display) | 25 |
| `%customtokenchant_event_player_reward_tier%` | Highest reached tier label, or None | 20% Contribution |
| `%customtokenchant_event_player_reward_tier_percent%` | Highest reached tier threshold (0, 5, 10, 20) | 20 |
| `%customtokenchant_event_player_tier_reward%` | Reward description for that player's tier, conditional on success | 20 Shards |
| `%customtokenchant_event_player_next_tier_remaining%` | Additional contribution needed for the next tier, 0 when max reached | 50 |
| `%customtokenchant_event_tier_0_score%` | Base qualifying score | 10 |
| `%customtokenchant_event_tier_5_score%` | Required score for 5% tier | 50 |
| `%customtokenchant_event_tier_10_score%` | Required score for 10% tier | 100 |
| `%customtokenchant_event_tier_20_score%` | Required score for 20% tier | 200 |
| `%customtokenchant_event_tier_0_reward%` | Base reward description | 2 Shards |
| `%customtokenchant_event_tier_5_reward%` | 5% reward description | 5 Shards |
| `%customtokenchant_event_tier_10_reward%` | 10% reward description | 10 Shards |
| `%customtokenchant_event_tier_20_reward%` | 20% reward description | 20 Shards |

Numeric fields return 0 and tier/reward descriptions return None for non-community events; named inactive community events expose configured threshold/reward details but no earned player tiers. The existing reward_completion field remains the base reward. All new fields also support the by-ID syntax below.

## Individual events by ID

Use `%customtokenchant_event_by_id_<event-id>__<field>%` (two underscores before the field). For example:

- `%customtokenchant_event_by_id_zombie-invasion__active%`
- `%customtokenchant_event_by_id_zombie-invasion__player_score%`
- `%customtokenchant_event_by_id_mining-goal__goal_remaining%`
- `%customtokenchant_event_by_id_mining-goal__goal_percent%`
- `%customtokenchant_event_by_id_mining-goal__top_1_name%`

All single-event fields above are supported by ID, excluding aggregate fields (`event_count`, `event_names`, `events_active_ids`) and `next_event_*` fields. Use the following complete suffix list:

```
active, id, name, name_colored, mode, community_reward_mode, community_winners_also_earn_tiers, objective, objective_type,
minimum_score, duration, duration_seconds, seconds_left, time_left,
progress, quantity_multiplier, chance_multiplier, enchant_discount,
description, goal, goal_progress, goal_remaining, goal_percent,
goal_complete, goal_finish_early, goal_milestones, total_score,
participants, qualified, player_score, player_rank, player_rank_reward, player_qualified,
top_1_name, top_1_score, top_2_name, top_2_score, top_3_name, top_3_score,
reward_1, reward_2, reward_3, reward_participant, reward_completion,
player_contribution_percent, player_reward_tier, player_reward_tier_percent,
player_tier_reward, player_next_tier_remaining, tier_0_score, tier_5_score,
tier_10_score, tier_20_score, tier_0_reward, tier_5_reward, tier_10_reward,
tier_20_reward, blocks, block_mode, fishing, mobs, enchantments, items, regions, repeat,
next_seconds, next_time, status
```

The extra suffixes `next_seconds`, `next_time` and `status` are specific to the named event. Status is Active, Upcoming, Inactive or Disabled. A known inactive event still exposes its configured name, mode, duration, targets, goal and reward details; live data is zero or empty. If the event is globally disabled, named event configuration is still readable, but live and upcoming values are inactive. Unknown event IDs are unresolved. Wildcards in targets are displayed as `*`.

## Community scoreboard example

```yaml
lines:
  - '&b%customtokenchant_event_name%'
  - '&7Goal: &a%customtokenchant_event_goal_progress%/&f%customtokenchant_event_goal%'
  - '&7Remaining: &f%customtokenchant_event_goal_remaining%'
  - '&7Complete: &a%customtokenchant_event_goal_percent%%'
  - '&7Your contribution: &f%customtokenchant_event_player_score%'
  - '&7Qualified: &f%customtokenchant_event_player_qualified%'
  - '&7Time left: &f%customtokenchant_event_time_left%'
```

## Built-in event text tokens (not PlaceholderAPI)

These work in the plugin's own GUI text fields without PlaceholderAPI installed.

| Text field | Supported tokens |
|---|---|
| Boss bar | `{event}`, `{time}`, `{quantity}`, `{chance}`, `{discount}`, `{objective}`; community only: `{progress}`, `{goal}`, `{remaining}`, `{percent}` |
| Countdown, start/end message, event description | `{event}`, `{seconds}`, `{duration}`, `{quantity}`, `{chance}`, `{discount}` |
| Community success/failure | `{event}`, `{progress}`, `{goal}`, `{remaining}`, `{percent}` |
| Competition result heading | `{event}` |
| Competition result line | `{event}`, `{player}`, `{place}`, `{position}`, `{score}`, `{reward}` |
| Private reward message | `{event}`, `{player}`, `{position}`, `{score}`, `{reward}` |
| Console reward command | `{player}`, `{uuid}`, `{score}`, `{position}` (rank in competition; tier threshold 0/5/10/20 in community) |

## Example scoreboard

```yaml
lines:
  - '&b%customtokenchant_shard_name%: &f%customtokenchant_balance_formatted%'
  - '&6Active Event'
  - '&f%customtokenchant_event_name%'
  - '&7Time left: &f%customtokenchant_event_time_left%'
  - '&7Shard amount: &a%customtokenchant_event_quantity_multiplier%'
  - '&6Next Event'
  - '&f%customtokenchant_next_event%'
  - '&7Starts in: &f%customtokenchant_next_event_time%'
```

This is an illustration; each scoreboard plugin has its own configuration format. Color rendering and refresh frequency depend on the consuming plugin.

## Refreshing and troubleshooting

- Values are refreshed approximately once per second on the server thread (20 ticks). The consuming plugin's own refresh interval can add delay.
- Placeholder requests read a cached immutable snapshot, so asynchronous consumers do not scan inventories or manipulate the event engine.
- Use `/papi list` to confirm the `customtokenchant` expansion is registered.
- Test a known placeholder using `/papi parse me %customtokenchant_event_name%`.
- If a placeholder stays unchanged, check spelling, installed plugins, and whether the consumer supports PlaceholderAPI. Unknown IDs are not resolved.
- No `/papi ecloud download` command is needed for this built-in expansion.

## Community reward modes

All four modes require community success before any payout. PARTICIPATION uses the base reward, TIERS uses the highest earned contribution tier, COMPETITIVE uses the top three qualified ranks, and HYBRID combines ranks and tiers. In HYBRID a configured rank prize can replace the tier reward if the admin disables winners also earning tiers. Rank and tier placeholders show projected rewards, not confirmed payout; they may change before the event ends. Rank reward fields are available in COMPETITIVE and HYBRID as well as standalone ranked events. Unused tier fields return 0 or None. The mode, winner toggle, and projected rank reward fields support by-ID syntax.
