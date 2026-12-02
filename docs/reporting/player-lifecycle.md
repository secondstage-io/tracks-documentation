---
description: "Retention, churn and reactivation by media channel, built from in-game Game Open events joined to campaign data."
---

# Player Lifecycle: Retention, Churn & Reactivation

<p class="docs-audience">For: UA and marketing leads, producers</p>

The Player Lifecycle report shows which media channels bring players who keep playing, not only players who install. Every metric is built from in-game Game Open events sent to TRACKS, joined to the TRACKS attribution of each player's install.

It answers four questions:

- **Who is playing today?** Daily active players, split into new installs and returning players.
- **Who stays?** D1 to D30 retention by country, channel, platform, storefront and game version.
- **Who leaves?** First-month churn: new players who never came back in their first 30 days.
- **Who comes back?** Players who play again after 30 or more full days without playing (reactivations).

The report is for UA and marketing leads judging channel quality, and for producers watching the health of the live player base.

## Lifecycle states and definitions

A player is "active" on a day when the game sends at least one Game Open event for them that day. Days are UTC calendar days. Every other state is derived from those active days and the player's install day.

| State | Rule | Counted on |
| --- | --- | --- |
| **Install (Day 0)** | The player's first detected Game Open. Install day = that event's UTC date. | Install date |
| **Daily active player (DAU)** | At least one Game Open on that day. One player counts once per day. | Activity date |
| **Returning player** | Active on a day after their install day. Players with no install record are also counted here. | Activity date |
| **Retained on Day N** | Active on exactly day N after install (N = 1, 3, 7, 14, 30). A single-day check, not cumulative. | Install date |
| **Matured install (30d)** | Eligibility only: the install is at least 30 days old, so its first month (days 1 to 30 after install) is over and can be judged. | Install date |
| **Returned (30d)** | A matured install with at least one Game Open on days 1 to 30 after the install day. | Install date |
| **Churned (30d)** | A matured install with no Game Open on days 1 to 30 after the install day (first-month churn). | Install date |
| **Reactivated player** | Active today, not on their install day, after 30 or more full days without playing (31 or more days since their previous active day). | Activity date |

Retained on Day N is a spot check. A player who skips day 7 but plays on day 14 counts for D14, not D7. For "came back at least once by day N", use the cumulative retention metrics below.

**How churn is judged, step by step.** Two separate rules decide it: when an install can be judged (eligibility) and which days are checked (the window).

1. **1 Oct**: the player installs (day 0). The install day itself is never checked.
2. **2 Oct to 31 Oct**: the window, days 1 to 30 after install. Did the player have at least one session here?
3. **31 Oct**: the window is complete, so the install is *matured* and gets its label: **returned** (yes) or **churned** (no).

"Installed 30 or more days ago" does not mean activity after day 30 is looked at. It means the install waits until days 1 to 30 are over before it is judged. Activity after day 30 never changes the label.

Churn and reactivation use the same 30-day threshold but measure different things. Churn judges each install's first 30 days only. Reactivation can happen at any point in a player's life, to a churned player or to one who already counted as returned, and it does not change the churn label. A player who stops later in life is not counted as churned; they show up as a reactivation when they come back.

## How TRACKS computes it

The game sends a Game Open event to the TRACKS Measurement API on every launch. TRACKS turns each player's first Game Open into an install, attributes it to the ad or link click that brought them in, and then follows their active days.

![Player Lifecycle data flow: the game sends a Game Open event on every launch; the first one marks the install, which is credited to an ad or link click; active days then feed DAU, retention, churn and reactivations](../assets/diagrams/lifecycle_flow-light.svg#only-light)
![Player Lifecycle data flow: the game sends a Game Open event on every launch; the first one marks the install, which is credited to an ad or link click; active days then feed DAU, retention, churn and reactivations](../assets/diagrams/lifecycle_flow-dark.svg#only-dark)

## Metrics and formulas

Every rate is a sum of counts divided by a sum of counts, so it stays correct under any filter or breakdown. Never average percentages across rows.

The date range filters on a different date depending on the metric: **install date** for retention, churn and the cohort matrix (players who installed in the range), **activity date** for active, returning and reactivated players (days played in the range).

| Metric | Formula | Date basis |
| --- | --- | --- |
| **Total Installs** | Players whose install day falls in the date range | Install date |
| **Total Unique Players** | Distinct players with at least one Game Open in the range | Activity date |
| **DAU** | Distinct active players per day | Activity date |
| **WAU (last 7 days)** | Distinct active players over the last 7 days | Last 7 days to today |
| **MAU (last 30 days)** | Distinct active players over the last 30 days | Last 30 days to today |
| **Returning Players** | Distinct players in the range with at least one active day after their install day | Activity date |
| **Share of Returning Players %** | Returning Players ÷ distinct active players in the range | Activity date |
| **D1 / D3 / D7 / D14 / D30 Retention %** | Players active on exactly day N ÷ Installs | Install date |
| **Cohort Matrix cell** | Distinct players from an install cohort active on day N after install (N = 0 to 30) | Install date |
| **Matured Installs 30d** | Installs at least 30 days old | Install date |
| **Return Rate % (30-day lookback)** | Returned (30d) ÷ Matured Installs | Install date |
| **Churn Rate % (30-day lookback)** | Churned (30d) ÷ Matured Installs (first-month churn) | Install date |
| **Reactivated Players (30d inactivity)** | Distinct players who played again after 30 or more full days without playing | Activity date |
| **Share of Reactivated Players %** | Reactivated Players ÷ distinct active players in the range | Activity date |

Return Rate and Churn Rate always add up to 100% of matured installs.

!!! note "Return Rate is not Share of Returning Players"

    Return Rate looks at **new installs**: did they come back at least once in their first 30 days? Share of Returning Players looks at **everyone who played in the date range**: how many played on a day other than their install day? It includes players who were already playing before the range (and before tracking started), who always count as returning. That is why Share of Returning Players is usually much higher than Return Rate.

### Cumulative retention, week-2 and month-2 return, inactive players

Available when the extra lifecycle metrics are switched on for your game (ask your TRACKS contact). Each rate only counts installs whose day N is already over, so the figures do not drop when the date range ends near today.

| Metric | Formula | Date basis |
| --- | --- | --- |
| **Returned by D1 / D3 / D7 / D14 / D30 %** | Installs at least N days old with at least one Game Open on days 1 to N ÷ installs at least N days old (cumulative) | Install date |
| **Week-2 return %** | Installs at least 14 days old with at least one Game Open on days 8 to 14 ÷ installs at least 14 days old (not the postback audience segment's week 2, which is days 7 to 13) | Install date |
| **Month-2 return %** | Installs at least 60 days old with at least one Game Open on days 31 to 60 ÷ installs at least 60 days old | Install date |
| **Inactive players (30d+)** | Players seen so far with no Game Open in the last 30 days, on a given date. A daily snapshot: never add it up across dates | Activity date |

Returned by D30 checks the same days as Return Rate %; it waits until day 30 is over, so the newest day of installs appears one day later. Reactivated players on a day are players who were in the inactive pool the day before.

!!! note "Unique counts don't add up"

    DAU, WAU and MAU are distinct counts. A week's DAU values cannot be summed into WAU, and weekly values cannot be summed into a month.

## Dashboard walkthrough

**Filters.** Date range, Version, GEO, Channel, Platform and Storefront. Channel, GEO, Platform, Storefront and Version describe the player's install, not the day they played.

### 1. Headline KPIs

- **D1, D3, D7, D14, D30 Retention %** for installs in the selected range.
- **Total Unique Players, Total Installs, WAU (last 7 days), MAU (last 30 days)**, each with its change against the previous period.

### 2. Daily Trends

**DAU vs Installs & Returning Players.** The line is DAU; the bars split it into new installs and returning players. A tall installs bar means today's activity is driven by acquisition. A tall returning bar means it rests on the existing player base. Launches, sales and content updates show as spikes in one or the other.

### 3. Retention by GEO and Channel

- **Retention by GEO.** One row per country: installs, then D1 to D30 retention with in-cell bars. Sort by installs to focus on markets with enough volume.
- **Retention by Channel.** Bars show D1 to D30 retention per channel; the line shows installs on the right axis. Read a channel's curve against its volume: a high curve on a few hundred installs is weak evidence.

### 4. Churn & Reactivations

- **Tiles:** Churn Rate % (30-day lookback), Share of Reactivated Players %, Share of Returning Players %. The first is about new installs (by install date); the other two are about everyone who played in the range (by activity date), so they are not meant to add up.
- **Daily Trend Reactivations.** Installs and returning players as bars, reactivated players as a line. Reactivation peaks usually follow updates, sales or re-engagement campaigns.
- **Churn by GEO and Churn by Channel.** Installs, matured installs, Return Rate % and Churn Rate % per row. Only matured installs (30+ days old) enter the rates, so recent installs never inflate churn.
- **Reactivated Players by Channel and by GEO.** Active players, reactivated players and the reactivated share per row. The channel here is the player's original install channel.

### 5. Cohort Matrix

Rows are install cohorts (for example, grouped by install month) and columns are days since install. Each cell is the number of players from that cohort active on that day. Read across a row to see how fast a cohort decays; read down a column to compare cohorts at the same age. Empty rows are periods before tracking started.

## Requirements per game

The report needs one Game Open event per game launch, sent to the game's TRACKS Measurement API endpoint. No extra events are needed for retention, churn or reactivation.

| Field | Example | Why it matters |
| --- | --- | --- |
| `event_name` | `game_open` | Marks an active day. The name is configurable per game. |
| `user_id` | a stable player or account ID | Must stay the same across sessions and reinstalls, or one player becomes several installs. |
| `timestamp` | `2026-08-20T12:00:00Z` | Sets the activity day (UTC). Send ISO 8601 with a time zone. |
| `is_first_game_open` | `true` on the very first launch | Marks the install. |
| `first_session_timestamp` | `2026-08-20T12:00:00Z` | Install time; an alternative install signal when no first-open flag exists. |
| `ip` | `203.0.113.7` | Country and click matching. |
| `platform`, `storefront`, `version` | `PC`, `Steam`, `1.0.3` | Report filters and breakdowns. |

Attribution by channel also needs [TRACKS tracking links](../support/trackinglinks.md) or the [TRACKS website tag](../platform/landingpages.md) on the paths players take to the store. Without them, every install lands in Direct.

## Caveats and FAQ

**Why is D30 retention so low for the last few weeks?**
Retention divides by all installs in the date range, including players who have not reached day 30 yet. For a fair D30 figure, end the install range at least 30 days ago (14 days ago for D14).

**Why is churn so much higher than D30 retention?**
They answer different questions. Churn (and Return Rate) asks whether a new player came back **at least once** on days 1 to 30. D30 asks whether they played on **exactly** day 30. Many players come back once or twice early and then stop, so "came back at least once" is much higher than "playing on day 30".

**How can Share of Returning Players be high when churn is also high?**
Churn counts new installs in their first month. Share of Returning Players counts everyone who played in the date range, including your existing player base, who always count as returning. The players who are not returning are mostly players who only played on their install day.

**Why is Direct so large in active players?**
Players with no install record count as returning and have no channel, so they land in Direct. This covers players who installed before TRACKS tracking started and installs no click could be matched to.

**Can reactivations be sent to ad platforms?**
Yes, as an additional Reactivation postback per game. It needs its own event name, value and currency. Only confident and consented matches are sent, 1 to 7 days after the return, for clicks within 30 days before it. See [Conversions & Audiences](../attribution/postbacks/conversions-audiences.md).

**Can a player reactivate more than once?**
Yes. Each return after 30 or more full days without playing is a separate reactivation.

**Is a returned player ever counted as churned later?**
No. First-month churn is decided once, at day 30. A player who came back in their first month and stops later shows up as a reactivation if they return after 30 or more full days away (and, with the extra metrics, as an inactive player while they are away).

**Why are churn and reactivations empty for a new game?**
Churn needs installs at least 30 days old, and a reactivation needs 31 or more days between two sessions. Both stay empty for the first month after launch.

**Why did recent numbers change after I looked?**
Late events are folded in on every pipeline run, so the most recent days can still move. Treat the last 2 to 3 days as provisional.

**Which clock defines a day?**
The timestamp the game sends, converted to UTC. A wrong device clock can move a session to another day.

**What if a player uses two platforms?**
They count as one player only if the game sends the same `user_id` on both. Otherwise each platform is a separate install.

**Demo and full game?**
For games with a demo, use the Version filter to separate demo and full-game players. See [Demo → Full Game Conversion](demo-conversion.md).

## Related

- [Telemetry Setup](../attribution/telemetry.md) and [Measurement API](../attribution/measurementapi.md): how the game sends Game Open events.
- [Marketing Analytics](../support/marketinganalytics.md#post-launch-lifetime-value): retention and LTV in the wider KPI picture.
- [Glossary](../glossary.md#d): DAU, retention, churn and reactivation in one line each.
