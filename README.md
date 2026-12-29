<img src="icon.svg" alt="" width="56" height="56">

# alongmyroute

The road ahead for RVs and long drives, as an MCP server for ChatGPT, Claude, Claude Code, Cursor, Codex, Kazi and any MCP client. Ask your AI about the trip and it answers from real roads and places: where to eat, fuel up or dump tanks along the way, where to park tonight, whether your rig fits, and the weather at the hour you get there.

- **Sized for your rig.** Trips route for the vehicle's height, length and weight, on real roads (OpenStreetMap) across the United States, Canada and Mexico.
- **Facts with their source and date.** Every exit, posted limit, place and forecast says where it came from and when. Where nothing is recorded the answer is "no data", never "clear".
- **Your AI decides.** Granular tools that report facts; nothing is ranked or chosen for you.
- **Hand-off to your maps app.** Links that open the route in Google Maps, Apple Maps or Waze.
- **One hosted address:** `https://api.alongmyroute.com/mcp` (Streamable HTTP, OAuth sign-in with a Kazi account).

Website: [alongmyroute.com](https://alongmyroute.com) · Official MCP Registry: [`com.alongmyroute/alongmyroute`](https://registry.modelcontextprotocol.io/v0.1/servers/com.alongmyroute%2Falongmyroute/versions/latest)

## Connect

The easy way: paste this sentence into ChatGPT, Claude or the AI you use, and it walks you through the rest:

> Can you connect me to https://api.alongmyroute.com/mcp

Or add the address yourself:

```
https://api.alongmyroute.com/mcp
```

| App | How |
|---|---|
| ChatGPT | Plugins → Add → Add custom MCP server, Authentication OAuth. [Steps](https://alongmyroute.com/connect/chatgpt) |
| Claude (web, Desktop) | Settings → Connectors → Add custom connector. [Steps](https://alongmyroute.com/connect/claude) |
| Claude Code | `claude mcp add --transport http alongmyroute https://api.alongmyroute.com/mcp`, then `/mcp` to sign in. [Steps](https://alongmyroute.com/connect/claude-code) |
| Cursor | [Steps](https://alongmyroute.com/connect/cursor) |
| Codex | [Steps](https://alongmyroute.com/connect/codex) |
| Kazi | Built in. [Steps](https://alongmyroute.com/connect/kazi) |
| Any MCP client | [All the steps](https://alongmyroute.com/connect) |

Any client that takes a remote server:

```json
{ "mcpServers": { "alongmyroute": { "url": "https://api.alongmyroute.com/mcp" } } }
```

Listing the tools needs no sign-in; calling them signs you in with a Kazi account. Prices are at [alongmyroute.com/pricing](https://alongmyroute.com/pricing).

## Tools

| Tool | What it does |
|---|---|
| `trip.create` | Starts a trip from where you are (or a place you name): stops in order, the vehicle’s numbers, what to avoid. |
| `trip.get` | Reads a trip back: its stops, vehicle and what it avoids. |
| `trip.list` | Your named trips, newest first, so a trip planned in one assistant is found from another. |
| `trip.remove` | Takes one of your named trips off your list, for good. |
| `trip.load` | Makes a trip from a GPX or KML file, or a saved trip. |
| `trip.set_vehicle` | Sets length, height, width, weight and whether it carries propane. |
| `trip.set_routing` | Sets what the route avoids: tolls, ferries, unpaved roads, motorways. |
| `trip.batch` | Makes several changes to a trip at once, all or nothing. |
| `vehicle.set` | Saves one of your vehicles under your own name for it, with the numbers you give: length, height, width, weight, axle weight, propane, goods. |
| `vehicle.list` | Your saved vehicles, each with the numbers not given yet. |
| `vehicle.remove` | Removes a saved vehicle; trips already made keep its numbers. |
| `vehicle.decline` | Records that you'd rather not say what you drive; trips then route as a car. |
| `stop.add` | Adds stops, each at a named place in the order. |
| `stop.set` | Changes a stop: where it is, how long you stay, a note. |
| `stop.move` | Moves a stop earlier or later. |
| `stop.remove` | Takes stops off the trip. |
| `route.get` | Distance and drive time for each leg, with arrival times at each stop. |
| `route.distance` | Distance and drive time by road from one place to others. |
| `route.locate` | Finds a spot on the trip: where the phone is, or “30 miles on from here”. |
| `route.detour` | What it takes to leave the road for a place and come back: the exit, extra time, the turns, any U-turn, the narrowest road and posted limits on the way. |
| `route.show` | Shows you the route as a map, with your stops and the places your AI names. |
| `route.alternatives` | Other ways between the same stops, with distance and time. |
| `route.analyze` | Facts fixed to the road, in order: exits, posted height, weight and length limits, propane bans, hills, closures and roadworks. |
| `places.search` | Places around where you are, along the route or in an area, nearest or in road order. Never ranked, and nothing left out. |
| `places.get` | Everything held on a place: hours, the parking rule in the owner’s own words, the lot’s size, entrances, open sites, drivers’ reports. |
| `places.show` | Shows you a card of the places your AI picked. |
| `street.show` | Opens Google Street View at a place for you to look around. |
| `reports.search` | What drivers reported at a place or in an area, and when. |
| `reports.add` | Leaves your own report for other drivers. |
| `reports.remove` | Takes your own report down. |
| `reports.flag` | Flags another driver’s report as wrong, offensive or spam. It is hidden from you at once, and we review it. |
| `reports.block` | Hides every report from that report’s author, for you. |
| `weather.get` | The forecast at a point and time: wind, gusts, rain, snow and alerts. |
| `area.reach` | Everywhere you can reach within a drive time or a distance. |
| `nav.start` | Starts turn-by-turn navigation in your phone app for one leg of a trip, routed for its vehicle. |
| `nav.reroute` | Routes a navigation again from where the vehicle is now. |
| `nav.copilot` | Turns Copilot mode on or off: your AI hears each event as you drive (an exit ahead, arrival, leaving the route). |
| `nav.get` | The navigation in progress. |
| `nav.stop` | Ends a navigation. |
| `render.map` | A map picture of the trip or an area for your AI to look at. |
| `render.aerial` | An overhead photo of a place, with its scale and the photo’s date. |
| `render.street` | Street-level photos near a place, each with its date and direction. |
| `export.trip` | The trip as a GPX, KML or GeoJSON file. |
| `export.directions` | Links that open the drive in Waze, Google Maps or Apple Maps. |
| `skills.search` | Looks for a written method for a common job. |
| `skills.get` | Reads one method. |
| `support.contact` | Sends a message to the people who run the service. |

Turn-by-turn navigation in the alongmyroute phone app adds `nav.start`, `nav.reroute`, `nav.copilot`, `nav.get` and `nav.stop`.

## About this repository

alongmyroute is a hosted service; its server is not open source. This repository holds what directories read to list it: this README, [`server.json`](server.json) for the Official MCP Registry, [`glama.json`](glama.json), the icon and the ChatGPT plugin package in [`plugin/`](plugin/).

Support: [alongmyroute.com/support](https://alongmyroute.com/support) · Privacy: [alongmyroute.com/privacy](https://alongmyroute.com/privacy) · Terms: [alongmyroute.com/terms](https://alongmyroute.com/terms)
