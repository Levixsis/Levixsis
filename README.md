# Hey, I’m Levixsis

I build multiplayer games and tools for the communities around them. I run **DMZ Chronoverse**, a DragonMine Z Minecraft server, and I’m developing a multiplayer game in **Roblox Studio**.

## [Roblox Multiplayer Toolkit](https://github.com/Levixsis/roblox-multiplayer-toolkit)

What happens if the same win reward arrives twice while the first payout is still running? I built **RewardGate**, a server-side Luau module that tracks each player’s rewards for one round. The [tests](https://github.com/Levixsis/roblox-multiplayer-toolkit/blob/main/tests.luau) cover overlapping requests, retries and a write that succeeds before its callback throws.

## Minecraft Server Analytics

[Try the interactive demo](https://levixsis.github.io/minecraft-server-analytics/) · [View the source](https://github.com/Levixsis/minecraft-server-analytics)

I built this to answer two questions about a Minecraft server. How many people play together at peak times, and how much time do they spend in the game? A Python script converts dated Java server logs into daily totals. The dashboard runs locally in a browser and can also chart TPS and tick time from a CSV.

[![Server Analytics dashboard with simulated data](https://raw.githubusercontent.com/Levixsis/minecraft-server-analytics/main/preview.png)](https://levixsis.github.io/minecraft-server-analytics/)

## DMZ Chronoverse

Why did a story reward give me fewer training points than I expected? Which bonuses stack? I maintain a [player wiki](https://levixsis.github.io/chronoverse/) to answer questions like these with worked examples and guides.

| Explore | What you’ll find |
| --- | --- |
| [Player guides](https://levixsis.github.io/chronoverse/tp.html) | How training points, boosts and progression work |
| [Wiki source](https://github.com/Levixsis/chronoverse) | A static HTML and CSS site you can preview locally |
| [Offline link checker](https://github.com/Levixsis/chronoverse/blob/main/tools/check_links.py) | A Python tool that finds missing files and broken section links without downloading anything |

## On the workbench

In Roblox Studio, I’m testing what happens when two players interact with the same game state. If one disconnects mid-action, both players’ inventories and rewards need to stay consistent. I use two clients to reproduce those edge cases.

Longer term, I want to bring a game to Steam.

[Suggest a wiki correction](https://github.com/Levixsis/chronoverse/issues/new) · [See the roadmap](https://github.com/Levixsis/chronoverse/blob/main/ROADMAP.md)
