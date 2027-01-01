## dev-20270101_1859 — 2027-01-01

- fix: hide the machine's host name in read_app_data (#2710) (11998979)

## dev-20270101_1541 — 2027-01-01

- feat: let an assistant read everything the app shows over MCP (#2708) (32ded8aa)

## dev-20270101_1458 — 2027-01-01

- fix: let the MCP server describe itself correctly to clients (#2706) (49126d14)
- fix: keep missing readings in place when a shot is analysed (#2704) (93423acd)

## dev-20270101_1444 — 2027-01-01

- feat: show the last known firmware version while a machine is offline (#2703) (f1f67bb2)

## dev-20270101_1439 — 2027-01-01

- feat: hide the API token in the settings until the eye button is pressed (#2702) (a3c05839)
- feat: split a bean's stock into loose and frozen on the shelf (#2701) (851f2191)

## dev-20270101_1321 — 2027-01-01

- Merge pull request #2697 from mxkissnr/main (d292354e)
- Merge pull request #2695 from mxkissnr/release/v3.13.0 (ce117532)
- chore: refresh dev-stats (aef637e7)
- docs: acceptance v3.13.0 case 75 result (2d8bc2a3)
- test: wait for the change watcher before the next analytics test (aee8d3e3)
- docs: mention the encrypted MQTT connection in the wiki (55593932)
- chore: refresh dev-stats (044cf36d)
- chore: refresh v3.13.0 screenshots (841f5083)
- chore: keep the What's New list at eight releases (84250e8a)
- chore: release v3.13.0 (version, changelog, whats-new, acceptance protocol) (a4b19f8e)

## dev-20270101_1221 — 2027-01-01

- fix: share card average pressure, no maintenance push for disabled machines (#2694) (bcbe69f7)

## dev-20270101_1154 — 2027-01-01

- fix: water temperature on the Live tab and other findings from the acceptance run (#2690) (fa6e3e0b)

## dev-20270101_1052 — 2027-01-01

- feat: rename the project to Golden Layer Project (#2688) (2857f72e)

## dev-20261231_1622 — 2026-12-31

- fix: end background syncs before closing the database on stop (#2686) (0fadd7a3)
- fix: use the app language's decimal sign for doses and weights (#2683) (e06ef77b)

## dev-20261231_1546 — 2026-12-31

- test: set the options file once for the server test package (#2681) (dc92fae4)

## dev-20261231_1512 — 2026-12-31

- chore(deps): update vulnerable dev dependencies (#2676) (7a41d475)

## dev-20261231_1505 — 2026-12-31

- fix: let a machine resend shots an older backup removed (#2677) (f83b63ea)

## dev-20261231_1453 — 2026-12-31

- fix: guided dial-in on a second machine, decimal signs and empty results (#2678) (d756edee)

## dev-20261229_1748 — 2026-12-29

- MQTT settings: say when GLP waits for the machine, and put labels above… (#2670) (eee151d1)

## dev-20261229_1654 — 2026-12-29

- Small display and text fixes from the app check in December (#2658) (#2668) (cea822a5)

## dev-20261229_1556 — 2026-12-29

- Statistics and dial-in recompute every shot on each request (#2655) (#2667) (c6728564)

## dev-20261229_1542 — 2026-12-29

- Shot list: searching and sorting freeze the page with a long history… (#2666) (acca53be)

## dev-20261229_1317 — 2026-12-29

- fix: hide "Create profile" on a bean while a GaggiMate is selected (#2653) (#2665) (96393d5d)
- Open interface: a shot sent again after a backup restore is stored… (#2664) (1949e66f)

## dev-20261229_1254 — 2026-12-29

- Compress large API responses (#2657) (#2663) (9bd5f4cc)

## dev-20261229_1242 — 2026-12-29

- GaggiMate shot chart colours preinfusion as extraction when that… (#2662) (154f8771)

## dev-20261229_1229 — 2026-12-29

- ci: run the Go tests without the race detector on ppops branch pushes (#2659) (#2660) (471e9530)
- fix: take dose, yield and ratio from the same shots (#2661) (3079818d)

## dev-20261229_1143 — 2026-12-29

- fix: require an owner request for the raw database routes on dev builds (#2649) (3d6d1265)

## dev-20261227_0110 — 2026-12-27

- docs: keep the wiki in the repository and check it against the app (#2647) (e4bc7c47)

## dev-20261227_0050 — 2026-12-27

- fix: ask before the backups replace a changed machine form (#2645) (a22150ee)

## dev-20261227_0035 — 2026-12-27

- fix: clean up the remaining small beta test findings (#2643) (d2a2b221)

## dev-20261227_0011 — 2026-12-27

- fix: answer 404 for unknown shots, paths and profiles (#2642) (76d8dd50)

## dev-20261227_0000 — 2026-12-27

- fix: load the open shot before the shot list (#2641) (2e25aaed)

## dev-20261226_2349 — 2026-12-26

- fix: keep analytics and library in place while they load (#2640) (1479fcc7)

## dev-20261226_2333 — 2026-12-26

- feat: step between days in the coffee year's day sheet (#2639) (24506bb1)

## dev-20261226_2250 — 2026-12-26

- fix: raise form fields, the archive row and the stars to the target size (#2638) (0f74049e)

## dev-20261226_2229 — 2026-12-26

- fix: one time rule for the guided dial-in and the shot page (#2637) (f7dcb5a8)

## dev-20261226_2214 — 2026-12-26

- fix: world map rests, note fields name the allowed range (#2636) (26a5a4c9)

## dev-20261226_2108 — 2026-12-26

- fix: name the profile to delete, show the open shot, translate the machine status (#2635) (cd3bf07b)
- fix: show the next order first, keep the orders switch, follow links over sheets (#2634) (088796c5)

## dev-20261226_2043 — 2026-12-26

- fix: keep notes from other devices, ask before discarding, refuse bad grinds (#2633) (6191a55b)

## dev-20261226_2000 — 2026-12-26

- ci: start the image jobs without waiting for the Go job (#2613) (d3204e11)

## dev-20261226_1906 — 2026-12-26

- feat: show the loose and the frozen part of a bean's stock (#2610) (#2611) (4e146983)

## dev-20261226_1844 — 2026-12-26

- feat: back up and restore a GaggiMate's settings and profiles (#2600) (#2609) (e272f9df)

## dev-20261226_1826 — 2026-12-26

- feat: assign frozen portions to a chosen bag (#2607) (#2608) (a06bc648)

## dev-20261226_1448 — 2026-12-26

- feat: open interface for machines that send their own shots (#2602) (#2606) (daccfcc1)

## dev-20261226_1436 — 2026-12-26

- feat: mode, tare and settings of a GaggiMate through the API (#2599) (#2605) (0cd2bb46)

## dev-20261226_1430 — 2026-12-26

- feat: GaggiMate firmware version, updates and release channel (#2595, #2598) (#2596) (7ee33ba7)

## dev-20261226_1417 — 2026-12-26

- Profile editor drops global stop conditions: time, pumped water and… (#2604) (514d8e9a)

## dev-20261226_1405 — 2026-12-26

- feat: energy per day and week, and live power draw (#2511) (#2597) (74426cdd)

## dev-20261226_1351 — 2026-12-26

- feat: energy and cost per shot (#2511) (#2593) (ee6e5454)
- fix: bean photo can be saved on short phone screens and is confirmed (#2591) (#2592) (eefd8a4a)

## dev-20261226_1241 — 2026-12-26

- feat: notification switches directly on the settings page (#2589) (#2590) (daa621a8)

## dev-20261223_1220 — 2026-12-23

- feat: push notification when a maintenance task is due (#2587) (#2588) (8f926d6f)

## dev-20261222_1430 — 2026-12-22

- fix: share card font, texts after a language switch, sync after a new shot numbering (#2585) (#2586) (e2fe0f9d)

## dev-20261222_1331 — 2026-12-22

- feat: brew setup also applies the shot logging defaults (#2583) (#2584) (62d39ec8)

## dev-20261222_1308 — 2026-12-22

- fix: dial-in wizards on a GaggiMate, summary texts and session per bean (#2582) (6da28531)

## dev-20261222_1224 — 2026-12-22

- fix: shot defaults follow the library, machineId stays in the app (#2578, #2579) (#2580) (c79fa5f6)

## dev-20261222_1145 — 2026-12-22

- refactor: remove leftovers of the JavaScript and Node.js versions (#2577) (28814103)

## dev-20261222_1131 — 2026-12-22

- fix: read library beans through one typed structure (#2576) (adfc2f7e)

## dev-20261222_1115 — 2026-12-22

- fix: read shot annotations through one typed structure (#2572) (a30ba379)

## dev-20261222_0929 — 2026-12-22

- test: click tests for the forms in a real browser (#2570) (d16d090e)

## dev-20261222_0909 — 2026-12-22

- feat: check request limits and the API layer in CI (#2568) (43eb258c)

## dev-20261222_0845 — 2026-12-22

- fix: field check findings, open issues and profile editors (#2564) (da87aa09)

## dev-20261221_2309 — 2026-12-21

- fix: small faults in import, statistics, charts, orders and error messages (#2561) (4fdface1)

## dev-20261221_2258 — 2026-12-21

- fix: 13 logic faults in profiles, machine settings, notifications and restore (#2559) (e1a444e4)

## dev-20261221_2216 — 2026-12-21

- Fix profile export, switch state, ready-by, import currency and share card (#2557) (45f367b4)

## dev-20261221_2138 — 2026-12-21

- Fix logic faults in beans, orders, maintenance and the shot list (#2554) (#2555) (3354cbb5)

## dev-20261221_2102 — 2026-12-21

- fix: correct stock after undoing a drink, and a lighter page load (#2553) (a9e31b12)

## dev-20261221_2049 — 2026-12-21

- fix: stricter handling of stored credentials and restored settings (#2551) (910f6aa4)
- docs: the integration's poll interval is no longer configurable (#2545) (6af3df41)

## dev-20261221_1409 — 2026-12-21

- Merge pull request #2544 from mxkissnr/main (9fd60ea8)
- Merge pull request #2542 from mxkissnr/release/v3.12.0 (c802d54d)
- docs: acceptance v3.12.0 case 38 result (3f621a7f)
- chore: refresh dev-stats (44907b3e)
- chore: refresh v3.12.0 screenshots without the banner gap (4050919f)
- fix: hide the update banner before the screenshot run starts (#2541) (45ee9e5c)
- chore: refresh v3.12.0 screenshots (6fc15c1e)
- chore: release v3.12.0 (version, changelog, whats-new, acceptance protocol) (85b63bae)

## dev-20261221_1238 — 2026-12-21

- Ready follows the machine's countdown, dial-in fixes (#2536, #2537, #2538) (#2540) (8dc12253)

## dev-20261221_1127 — 2026-12-21

- Holiday decoration: a small Christmas train (#2534) (#2535) (89f0425b)

## dev-20261221_1100 — 2026-12-21

- Holiday decoration with snow, tree, snowman and sleigh (#2532) (#2533) (84380dfc)

## dev-20261221_0957 — 2026-12-21

- fix(deps): update dependency barcode-detector to v3.2.6 (#2530) (6859810e)

## dev-20261221_0945 — 2026-12-21

- fix(deps): update go-dependencies (#2531) (7d6f0e8d)

## dev-20261221_0931 — 2026-12-21

- chore(deps): update actions/setup-node digest to 8fccf15 (#2499) (b8730010)

## dev-20261220_2108 — 2026-12-20

- Energy use and cost per shot from the Gaggiuino energy monitor (#2529) (5c63430b)

## dev-20261220_2025 — 2026-12-20

- Profile draft from a bean is built only in TypeScript (#2494) (#2528) (073b1d2f)

## dev-20261220_2009 — 2026-12-20

- Shot comparison has no address of its own (#2527) (6215f6f9)

## dev-20261220_1920 — 2026-12-20

- Profile dial-in rules live only in TypeScript (#2482) (#2526) (0ab70812)

## dev-20261220_1858 — 2026-12-20

- Connection test: show why a machine is not reachable (#2525) (2fbb3d69)

## dev-20261220_1617 — 2026-12-20

- fix: refresh all stored bean ages once after the update (#2524) (f3ea7bd1)

## dev-20261220_1607 — 2026-12-20

- Bean age is computed in Go and TypeScript with different time zones… (#2523) (ead4c2b8)

## dev-20261220_1558 — 2026-12-20

- Interpret the Gaggiuino readinessState after the warm-up (#2522) (2c4dc75c)

## dev-20261220_1459 — 2026-12-20

- feat(machines): show a firmware stage at 0 % as preparing (#2510) (#2520) (ac4fc577)

## dev-20261220_1425 — 2026-12-20

- Shot detail, library and maintenance API slower than in v3.10.0 (#2519) (3c324ffe)

## dev-20261220_1400 — 2026-12-20

- MCP: let the write tools set a shot's bean and dose (#1991) (#2518) (517de291)

## dev-20261220_1040 — 2026-12-20

- Shot detail, library and maintenance API slower than in v3.10.0 (#2480) (#2517) (9d22bea4)

## dev-20261220_1018 — 2026-12-20

- Unset machine clock can stall the shot import (#2484) (#2516) (5e69e3ca)

## dev-20261220_1006 — 2026-12-20

- Use the Gaggiuino machine's own warm-up state for readiness (#2515) (27c97f62)

## dev-20261220_0952 — 2026-12-20

- Calendar day sheet and recipe badge average only the loaded shots… (#2514) (3f96db47)

## dev-20261219_1027 — 2026-12-19

- feat: add Brazilian Portuguese (pt-BR) as a UI language (#2506) (6a4bc76f)

## dev-20261219_0943 — 2026-12-19

- chore(deps): update github/codeql-action digest to 915412f (#2366) (9368037c)

## dev-20261219_0930 — 2026-12-19

- feat: add Brazil to the home country list (#2504) (48cc98ae)

## dev-20261219_0911 — 2026-12-19

- ci: rebuild the cached apk upgrade layer daily in the PR gate (#2508) (49105160)

## dev-20261215_1538 — 2026-12-15

- fix(deps): update dependency chart.js to v4.6.3 (#2500) (ba4c7197)
- fix: count the soak after the fill as preinfusion (#2496) (af9827ad)

## dev-20261214_1714 — 2026-12-14

- feat(mcp): save an assistant's analysis to a shot (#2497) (#2498) (4681f6c4)

## dev-20261213_0004 — 2026-12-13

- Shot page shows no error state when only the shot detail request fails (#2493) (2e502e51)

## dev-20261212_2348 — 2026-12-12

- Dial-in wizard never finds the shot when the machine clock is behind (#2492) (fdd01ce8)

## dev-20261212_1649 — 2026-12-12

- Merge pull request #2491 from mxkissnr/main (84e5bb60)
- Merge pull request #2489 from mxkissnr/release/v3.11.0 (0a239cf7)
- docs: acceptance v3.11.0 case 40 result (492426ec)
- docs: acceptance v3.11.0, CI results for cases 37 and 39 (1ddaff4c)
- chore: refresh dev-stats (b2d81cc4)
- chore: refresh v3.11.0 screenshots and dev-stats (d603da7a)
- chore: drop oldest what's-new entry (cap of 8) (8e26011f)
- chore: release v3.11.0 screenshots and dev-stats (6453a275)
- docs: README and DOCS for v3.11.0 features (addresses, aborted shots) (87a21cae)
- chore: release v3.11.0 (version, changelog, whats-new, acceptance protocol) (85c2c30c)

## dev-20261212_1447 — 2026-12-12

- fix: "Last" clones only from the same machine's earlier shot (#2479) (#2488) (86b01979)

## dev-20261212_1404 — 2026-12-12

- German theme toggle: Dunkel instead of Dark (#2477) (#2478) (3e7497ed)

## dev-20261212_1327 — 2026-12-12

- Beta retest fixes: shot load error, language re-render, accent contrast, duration rounding, annotate bean link (#2473) (939e0aba)

## dev-20261212_1210 — 2026-12-12

- fix: shot page keeps offline-typed notes when the open shot refreshes (#2472) (ecc6159d)

## dev-20261212_1152 — 2026-12-12

- Shot page: a star tap right after reconnect saves the old rating (#2470) (6c8ad7d3)

## dev-20261212_0316 — 2026-12-12

- Move the machine readout out of the topbar status button (#2462) (e8afbf0e)

## dev-20261212_0313 — 2026-12-12

- Frontend fixes from the beta re-test (forms, bean sheet, routing, banner, deltas) (#2461) (f77fcd02)

## dev-20261212_0301 — 2026-12-12

- Go fixes from the beta re-test: bean age, phase-time verdict, Connected stamp (#2460) (9aff194f)
- Shot page retry saves the offline rating, not the reset form (#2459) (e1e5586e)

## dev-20261212_0224 — 2026-12-12

- Fix Italian period phrasing in the statistics lines (#2447) (fe6309ec)
- Topbar machine button contains the live readout text (#2446) (ce17ee8b)

## dev-20261212_0036 — 2026-12-12

- Mobile: shot number truncated in the title, phase labels cut (#2445) (eb70c23f)

## dev-20261211_2354 — 2026-12-11

- "Up to date" achievement popup blocks a fresh install (#2444) (64f7adb8)

## dev-20261211_2122 — 2026-12-11

- Restore dialog and achievement popup lack a dialog role (#2443) (33dcc842)

## dev-20261211_2113 — 2026-12-11

- Shot-saved event of a non-default GaggiMate triggers the default machine's sync (#2442) (5580fe14)

## dev-20261211_1949 — 2026-12-11

- Statistics recipe card mixes shot sets for the ratio (#2441) (ad958b64)

## dev-20261211_1941 — 2026-12-11

- Bean freshness settings: error text allows equal peak bounds, server… (#2440) (4d2224ed)

## dev-20261211_1832 — 2026-12-11

- Degassing tracker shows the bean's age at the shot (#2439) (349ee818)

## dev-20261211_1431 — 2026-12-11

- Shot page colours degassing and almost-ready freshness green (#2415) (#2438) (091ab394)

## dev-20261211_1424 — 2026-12-11

- Start grind is empty for a new bean when a default grinder is set… (#2436) (0d4a1f53)
- Deep link to a shot of another machine silently opens a different shot (#2435) (f11b369a)

## dev-20261211_1343 — 2026-12-11

- Guided dial-in wizard does not fetch the start grind after the bean is chosen (#2434) (bd2e44c3)

## dev-20261211_1058 — 2026-12-11

- Move the bean facts of the comparison and the bean sheet to the Go service (#2406) (9501bd4c)

## dev-20261211_0756 — 2026-12-11

- security(deps): build with Go 1.27.5 and golang.org/x/net v0.64.0 (#2404) (f2dd5d26)

## dev-20261210_1821 — 2026-12-10

- Bean card and bean comparison compute the rating with different rules… (#2402) (37467f1c)

## dev-20261210_1648 — 2026-12-10

- Remove the unused GET /api/analytics/compare route (#2401) (92c39d38)

## dev-20261210_1609 — 2026-12-10

- Move the world map counts, the bean comparison and the Dial-In verdict to the Go analytics service (#2399) (d963cb8e)

## dev-20261210_1405 — 2026-12-10

- App boots without a token after GET /api/token is rate-limited and only… (#2398) (9d3c30d9)

## dev-20261210_1307 — 2026-12-10

- No URL/history navigation: back button leaves the app, no deep links (#2397) (04861b94)

## dev-20261210_0940 — 2026-12-10

- Compute shot statistics only in the backend (one analytics service for app and MCP) (#2395) (0dfc1b46)

## dev-20261210_0928 — 2026-12-10

- Dial-In start grind gives up when the newest shot on the grinder has no grind setting (#2394) (ed66ad9d)

## dev-20261210_0853 — 2026-12-10

- Keep remembered grind settings and shot defaults linked to a grinder… (#2393) (17a5be72)

## dev-20261209_2000 — 2026-12-09

- Compare view shows single-shot values instead of A/B side by side… (#2392) (c5146e73)

## dev-20261209_1809 — 2026-12-09

- Fix the maintenance #1616 tests to use the machineId query key and cover the per-machine and all-machines views (#2391) (c5c51f23)

## dev-20261209_1745 — 2026-12-09

- Store a grinder id on shot annotations instead of matching by name (#2390) (1c5f6c6e)

## dev-20261208_2200 — 2026-12-08

- Move best grind combos and the dial-in start grind to the backend and delete the frontend zero-point module (#2386) (ee2fc039)

## dev-20261208_1823 — 2026-12-08

- Pick the previous comparable shot only in the backend (card delta and comparison line) (#2385) (a8524f65)

## dev-20261208_1812 — 2026-12-08

- Maintenance: one Go rule for shared (global) tasks instead of four copies (#2383) (45cf4720)

## dev-20261208_1727 — 2026-12-08

- Notifications card cannot save while the orders feature is off (#2359) (#2381) (f06221d2)

## dev-20261208_1658 — 2026-12-08

- fix: compute shot metrics only in the backend, show yield without a dose (#2312, #2273) (#2380) (4f129d75)

## dev-20261207_2117 — 2026-12-07

- fix: German day unit, achievement panel size and live chart reference (#2300, #2303, #2308) (#2378) (2c262c89)

## dev-20261207_2021 — 2026-12-07

- Score hints: no-extraction can contradict the score, cached-only hints, brittle fixture test (#2377) (9dc63254)

## dev-20261207_1901 — 2026-12-07

- Sync can stall silently when the machine no longer serves any stored shot (#2376) (f1a08a89)

## dev-20261207_1849 — 2026-12-07

- Bump the dev dependency minimatch to 11.0.10 (#2375) (001b511c)

## dev-20261207_1802 — 2026-12-07

- fix(deps): update dependency barcode-detector to v3.2.5 (#2374) (4c1c4823)

## dev-20261207_1752 — 2026-12-07

- Live tab returns to standby after a shot without offering the new shot (#2373) (34b477b1)

## dev-20261207_1714 — 2026-12-07

- fix: local-time stats in standalone installs, MCP bean grouping by name (#2274, #2319) (b52404ec)

## dev-20261207_1632 — 2026-12-07

- chore(deps): update zizmorcore/zizmor-action to v0.9.2 (f6f5acca)

## dev-20261207_0533 — 2026-12-07

- chore(deps): update dev-dependencies (#2367) (266b9d49)

## dev-20261206_1955 — 2026-12-06

- fix(live): quiet log for unreachable machines, no 0 target or cold-start hints in standby (#2296, #2297) (62a9258d)

## dev-20261206_1927 — 2026-12-06

- fix(maintenance): firmware stamp per shot, consistent counts, log count scope (#2317, #2318, #2294) (6ecb4907)

## dev-20261206_1918 — 2026-12-06

- fix: backup dialog Escape guard, orders-off nav and settings request (#2358, #2285, #2302) (a6e55e17)

## dev-20261206_1805 — 2026-12-06

- fix(shots): date-unknown shots and shot date in the header (#2278, #2289) (f096c8a6)

## dev-20261206_1758 — 2026-12-06

- fix(backup): per-section restore result and MQTT kept unless chosen (#2287, #2288) (e42b21e8)

## dev-20261206_1518 — 2026-12-06

- fix(library): distinct sort control and frozen-only bean stock (#2292, #2293) (428bb94c)

## dev-20261206_1430 — 2026-12-06

- fix(machines): deleting a machine removes its data and keeps its backups (#2316) (34dc984c)

## dev-20261206_1418 — 2026-12-06

- fix(shots): trash shows real days left and the machine shot number (#2268) (eaaab62c)

## dev-20261206_1300 — 2026-12-06

- fix(shots): consistent score and verdict, aborted shots excluded from scoring (#2265) (4bd056d9)

## dev-20261205_1247 — 2026-12-05

- fix(shots): labelled process values, add-bean prompt, no overlapping phase labels (#2352) (d7578d5d)

## dev-20261205_1214 — 2026-12-05

- Shot counter reset on the machine stops the import of new shots (#2350) (b9f8f100)

## dev-20261205_0030 — 2026-12-05

- Annotation edits made while offline appear saved but are silently lost (#2349) (7d568b7c)

## dev-20261204_2312 — 2026-12-04

- build: bump dev dependency cross-spawn 7.0.6 -> 7.1.2 (#2348) (c9867def)

## dev-20261204_2306 — 2026-12-04

- New bean form silently drops out-of-range values (#2347) (fa5bb5c6)

## dev-20261204_2253 — 2026-12-04

- Shot counter reset on the machine stops the import of new shots (#2346) (843535b6)

## dev-20261204_2245 — 2026-12-04

- Compute grind advice and the share-card verdict only in the backend (#2345) (eef5eef1)

## dev-20261204_1537 — 2026-12-04

- Mobile nav editor controls have identical accessible names (#2286) (#2343) (cea9f6c3)

## dev-20261204_1014 — 2026-12-04

- Compute grind advice and the share-card verdict only in the backend (#2338) (28365d7a)

## dev-20261204_1004 — 2026-12-04

- Mobile topbar touch targets below 44 px (#2342) (29ddc7bb)

## dev-20261204_0916 — 2026-12-04

- Dial-In list is empty-looking for shots without bean, grind not shown (#2340) (8188214e)

## dev-20261204_0906 — 2026-12-04

- Empty shot list on a fresh install points to a URL that was never configured (#2339) (d3e0e450)

## dev-20261204_0852 — 2026-12-04

- Accessibility: no main landmark; decorative machine display not hidden (#2341) (9afbcac1)

## dev-20261204_0726 — 2026-12-04

- Onboarding: Save without host gives no feedback (#2337) (eefef812)

## dev-20261203_2117 — 2026-12-03

- fix(onboarding): modal welcome dialog with a single title and a restore-from-backup entry (#2336) (17cff84e)

## dev-20261203_1852 — 2026-12-03

- fix(auth): recognise ingress through X-Forwarded-Prefix before HA removes X-Ingress-Path (#2335) (31132fc9)

## dev-20261203_1710 — 2026-12-03

- fix(shots): refresh the open shot when the server score or bean-target hint changes (#2331) (c11bb23b)

## dev-20261203_1702 — 2026-12-03

- fix(docker): upgrade all base packages in the runtime image (CVE-2026-140044) (#2333) (3ec5f58f)

## dev-20261201_2035 — 2026-12-01

- Compute the shot score only in the backend (remove the TypeScript twin) (#2324) (49c7a966)

## dev-20261201_2025 — 2026-12-01

- Maintenance auto-sync logs the same backflush on every sync cycle… (#2313) (7238406b)
- docs: generalise the domain-logic rule to Go decides, TypeScript displays (#2321) (17d520a8)

## dev-20261201_2003 — 2026-12-01

- fix(docker): upgrade OpenSSL in the runtime image for CVE-2026-124709 (#2322) (d3a4630c)
- docs: single source of domain logic and verified machine behaviour in CLAUDE.md (#2314) (4551264f)

## dev-20261130_2025 — 2026-11-30

- chore(deps): update actions/setup-go digest to d8cbb80 (#2261) (9da7a065)

## dev-20261130_2019 — 2026-11-30

- chore(deps): update golang:1.27.4-alpine docker digest to 70bd7dd (#2262) (9227998d)

## dev-20261130_2010 — 2026-11-30

- fix(deps): update go-dependencies (#2264) (e41afb8b)

## dev-20261130_1952 — 2026-11-30

- chore(deps): update github-actions (#2263) (c26c6897)

## dev-20261128_2252 — 2026-11-28

- Logs: name the machine in live polling, preheat and power log lines (#2260) (a3bce389)

## dev-20261128_2230 — 2026-11-28

- Live tab: keep a non-default machine live when SSE falls back to REST polling (#2259) (b2a2a75a)

## dev-20261128_2155 — 2026-11-28

- Preheat history: close the old default machine's open run when the… (#2258) (f7cf7970)

## dev-20261128_2108 — 2026-11-28

- Live tab for every machine: per-machine live polling and SSE keyed by machineId (#2257) (5334e2f2)

## dev-20261128_1947 — 2026-11-28

- Shot verdict: a shot in which the pump never ran still says the grind setting is good (#2255) (11528772)

## dev-20261128_1416 — 2026-11-28

- Merge pull request #2251 from mxkissnr/main (03ad2be8)
- Merge pull request #2249 from mxkissnr/release/v3.10.0 (c634e5c9)
- docs(release): lead What's New with the shot donation, align wording (d9d495c5)
- docs(changelog): merge the three date and time fixes into one entry (c36db4d6)
- chore: regenerate screenshots and dev-stats for v3.10.0 (0d63fa02)
- chore: whats-new entry for v3.10.0, keeping the latest eight releases (466f50e9)
- chore: release v3.10.0 (version, changelog, whats-new, docs) (4ff108a7)

## dev-20261128_1218 — 2026-11-28

- ci: security scan report survives a single findings artifact and closes clean branches' issues (#2246) (106afee9)

## dev-20261128_1211 — 2026-11-28

- Score: a shot in which the pump never ran gets a perfect score (#2244) (725e63d9)

## dev-20261128_1116 — 2026-11-28

- Date locale: derive the region from a bare browser language when no locale has one (still AM/PM for "de" without region) (#2241) (7fd87194)

## dev-20261128_0935 — 2026-11-28

- Date locale: use the first browser language that has a region, then the system region (#2239) (ab76ac4b)

## dev-20261127_2217 — 2026-11-27

- Grinder scale form: hidden fields still show, the layout picker resets silently, and the dial fields need clearer labels (#2237) (b7879d4b)

## dev-20261127_2149 — 2026-11-27

- Dates and times follow the browser's region, not only the UI language (no AM/PM or month-first dates for English UI outside the US) (#2236) (58b167af)

## dev-20261127_1951 — 2026-11-27

- Gaggiuino main-7cb0a86: accept settings backup v2 and keep Cafe Mode per-user tokens out of backups and the browser (#2235) (c8490530)

## dev-20261127_1832 — 2026-11-27

- Firmware update: a half-finished update (new controller, old frontend)… (#2234) (222bd055)

## dev-20261127_1703 — 2026-11-27

- Grinder scales: multi-part dial notation (number.tick, rotation.number.click, macro+letter) and keep trailing .0 (#2230) (d1f7600f)

## dev-20261127_1506 — 2026-11-27

- Quick rating right after a shot: stars and taste tag in two taps, and taste tags in the donation export (#2228) (efc0b16b)

## dev-20261127_0726 — 2026-11-27

- Score: match shots without phaseIndex against their profile's phases instead of a per-sample guess (#2224) (c78d13a5)

## dev-20261126_2109 — 2026-11-26

- Donate anonymised shots for score research (export file for the Discord donation channel) (#2223) (5c16052d)

## dev-20261126_1735 — 2026-11-26

- Score: resolve what a shot's profile controls and what is free (stop mode, per-phase control) (#2222) (b7c32a9b)

## dev-20261125_2120 — 2026-11-25

- chore(deps): update dev-dependencies (#2218) (22dc62c5)

## dev-20261125_2045 — 2026-11-25

- test: correct the phone map comment in the e2e overflow test (#2217) (08d11be7)
- Mobile: no horizontal scrolling — shot notes photo row, library actions and tabs, achievement chips, calendar (#2216) (82bfa91a)

## dev-20261124_2017 — 2026-11-24

- Statistics world map: make the home country a setting instead of guessing it from the browser language (#2215) (0c751a17)

## dev-20261124_1901 — 2026-11-24

- Statistics and shot chart: duplicate date labels on the score trend… (#2213) (3ac469ec)

## dev-20261124_1843 — 2026-11-24

- Live tab only works for the default machine: the switch endpoint ignores machineId (#2212) (4075380b)
- Statistics: coffee world map says "0 countries" while the map shows points (#2211) (48e769a8)

## dev-20261124_1702 — 2026-11-24

- Merge pull request #2209 from mxkissnr/main (62692c6f)
- Merge pull request #2207 from mxkissnr/release/v3.9.0 (a8d584a0)
- docs: regenerate dev-stats for v3.9.0 (b53f66ca)
- docs: regenerate README screenshots for v3.9.0 (62dfa83e)
- chore(release): keep What's New at eight entries (3879246c)
- docs: regenerate dev-stats for v3.9.0 (e964ea41)
- docs: regenerate README screenshots for v3.9.0 (2fa36b9b)
- chore(release): v3.9.0 (af35912a)

## dev-20261124_1614 — 2026-11-24

- fix(ui): line up the From/To fields in the target time dialog (#2206) (ae19c17e)
- fix(ui): confirmation dialogs dim the page like the other modals (#2205) (f1ac2f14)

## dev-20261124_0804 — 2026-11-24

- Profile editors: Escape does not close them and focus is not trapped (#2199) (00633e3a)

## dev-20261124_0620 — 2026-11-24

- Dev builds: experimental score model with pressure adherence (#1505)… (#2197) (b06bca54)

## dev-20261124_0540 — 2026-11-24

- Per-profile target shot time: judge extraction time against the profile, not a fixed 25–35 s (#2196) (c1e5e9fe)

## dev-20261123_2137 — 2026-11-23

- README screenshots: content must fill the frame, no empty background… (#2193) (c19981ab)

## dev-20261123_2126 — 2026-11-23

- Security: bump indirect gorilla/websocket for GO-2026-6278 (vuln gate red on every PR) (#2195) (8235a7e2)

## dev-20261123_0832 — 2026-11-23

- Share card: score in the UI font like the app, drop the embedded Fraunces (#2192) (191e7c41)

## dev-20261123_0745 — 2026-11-23

- Verdict numbers in the UI font on every page (#2190) (0942d1ba)

## dev-20261123_0725 — 2026-11-23

- Statistics and Maintenance: verdict title in the UI font, number in the display face (#2188) (29313866)

## dev-20261123_0700 — 2026-11-23

- Third-party notices: script to update version headings after dependency… (#2185) (864c4d85)

## dev-20261123_0649 — 2026-11-23

- Menus: icons for the remaining overflow menus and a ⋯ menu for library… (#2184) (041d7b56)

## dev-20261123_0644 — 2026-11-23

- fix(deps): update go-dependencies (#2180) (f2bf712b)
- fix(deps): update dependency barcode-detector to v3.2.4 (#2179) (99076da0)

## dev-20261123_0615 — 2026-11-23

- chore(deps): lock file maintenance (#2181) (ac9136cc)

## dev-20261123_0546 — 2026-11-23

- Share card: move the PNG shot card to the new design (#2178 on current dev) (#2182) (92a4becb)
- Demo smoke: judge the shot chart fit on one settled reading (#2177) (1f3a33ea)

## dev-20261123_0531 — 2026-11-23

- Menus: bring the remaining overflow menus and the share menu to the shared menu pattern (#2176) (5a558b88)

## dev-20261122_2201 — 2026-11-22

- Add TTF copies of the app fonts for the share card (#2173) (b7a3ce29)

## dev-20261122_1846 — 2026-11-22

- Profile editor: store machine profiles locally and never open an empty… (#2171) (8256d8e4)

## dev-20261122_1829 — 2026-11-22

- Shot detail: bean and grinder rows open the notes sheet at their own field, with distinct icons (#2170) (a91697af)

## dev-20261122_1750 — 2026-11-22

- Profile editor: save updates the profile, REST create keeps phase types and curves (#2169) (b8952fe4)
- GaggiMate profile editor: unrounded time axis, cut-off phase labels and… (#2168) (8a4a0ae3)

## dev-20261122_1240 — 2026-11-22

- chore(deps): update dev-dependencies (#2160) (c98708f2)

## dev-20261122_1224 — 2026-11-22

- Profile editors: chart first, phase timeline and one sheet header (#2159) (396b03c5)

## dev-20261122_1156 — 2026-11-22

- CI: lighter and cancellable runs on agent branches (#2158) (994026e4)

## dev-20261122_0958 — 2026-11-22

- Shots list and shot detail in the Home Assistant page pattern (#2152) (#2157) (90f83f5d)

## dev-20261121_2205 — 2026-11-21

- Live tab in the Home Assistant page pattern (#2155) (2e1173ec)

## dev-20261121_1528 — 2026-11-21

- Compare two beans side by side (#2151) (99060e94)

## dev-20261121_1252 — 2026-11-21

- Orders page in the Home Assistant page pattern (#2148) (#2150) (4d4170d9)

## dev-20261121_1033 — 2026-11-21

- New-bean form: keep the save buttons visible and drop the extra Cancel (#2149) (f9becdd5)

## dev-20261121_0935 — 2026-11-21

- Remaining dialog titles: crop, sticker, scan and backup dialogs use the sheet header (#2147) (bf992fb3)

## dev-20261121_0859 — 2026-11-21

- GaggiMate: show the display's system state on the Live tab instead of… (#2146) (c79aab32)

## dev-20261121_0837 — 2026-11-21

- New-bean form: one save action instead of two (#2135) (#2145) (a1084991)

## dev-20261119_1907 — 2026-11-19

- Dialog, form and card titles: move to the sheet header and one title style (#2143) (85bb6407)

## dev-20261119_1844 — 2026-11-19

- GaggiMate: marking backflush or descaling done also resets the machine's counter (#2142) (e975a28c)

## dev-20261119_1731 — 2026-11-19

- Move the remaining non -btn action buttons to the shared button component (#2140) (31616a4f)

## dev-20261119_1655 — 2026-11-19

- Settings: help card with wiki, Discord and issue links (#2137) (d56c79c7)

## dev-20261119_1640 — 2026-11-19

- Show destructive confirmations with a danger button (#2136) (b9435e07)

## dev-20261119_0838 — 2026-11-19

- Finish the design system: section titles, spacing, transitions, inline styles (#2134) (4274f9a3)

## dev-20261118_2142 — 2026-11-18

- Document why the empty-bag offer marker is written while browsing (#2133) (2577269e)

## dev-20261118_2110 — 2026-11-18

- GaggiMate warnings backflush and descaling show untranslated (#2132) (e53322b2)
- Add AGENTS.md for every AI coding agent and tighten CLAUDE.md (#2131) (ad70e9ae)

## dev-20261118_1910 — 2026-11-18

- Merge pull request #2130 from mxkissnr/sync/v3.8.1-into-dev (dd04c8fa)
- Drop the changelog fragments already released in 3.8.1 (6f8e46a8)
- Merge remote-tracking branch 'origin/main' into sync/main-to-dev-3.8.1 (207c796e)
- Merge pull request #2128 from mxkissnr/release/v3.8.1 (8a185512)
- Regenerate README screenshots for 3.8.1 from the demo backup (458d977b)
- Release v3.8.1: version bump, changelog, acceptance protocol, dev-stats (7051ae80)
- Merge pull request #2124 from mxkissnr/backport/3.8.1 (972b960c)
- Keep the desktop shot list open when picking a shot (#2115) (#2116) (18f29b6c)
- Bean form: aroma and origin chip changes are not autosaved (#2121) (9b272ecf)
- [Bug] GaggiMate history sync fails with .slog bad magic error (index.bin returning text/html) (#2113) (04294420)

## dev-20261118_1742 — 2026-11-18

- Keep the desktop shot list open when picking a shot (#2115) (#2116) (7714a607)

## dev-20261118_1712 — 2026-11-18

- Bean form: aroma and origin chip changes are not autosaved (#2121) (32065495)

## dev-20261117_1926 — 2026-11-17

- Use one button component with four variants (#2114) (12f21178)

## dev-20261117_1709 — 2026-11-17

- [Bug] GaggiMate history sync fails with .slog bad magic error (index.bin returning text/html) (#2113) (507536a4)

## dev-20261117_1358 — 2026-11-17

- Use one status badge component on every page (#2110) (8e4a3802)

## dev-20261117_1144 — 2026-11-17

- Filter chips: one chip component with aria-pressed on every page (#2093) (#2109) (4fd2b85a)

## dev-20261117_0832 — 2026-11-17

- Design system foundation: control radius, shared components and a ratchet guard (#2108) (e56c64c3)

## dev-20261117_0819 — 2026-11-17

- Recompute the stored bean age of shots annotated before the shared rule… (#2107) (074a4720)

## dev-20261116_2223 — 2026-11-16

- Merge pull request #2106 from mxkissnr/main (aedccc49)
- Merge pull request #2104 from mxkissnr/release/v3.8.0 (85a298ed)
- Thank external contributors in the 3.8.0 changelog (3097b246)
- Regenerate dev-stats for 3.8.0 (e31ffd57)
- Regenerate README screenshots for 3.8.0 from the demo backup (1b22835c)
- Raise coverage thresholds for 3.8.0 (78b182cc)
- Prepare v3.8.0: version bump, changelog, what's new, docs (8b8ee87d)

## dev-20261116_2032 — 2026-11-16

- Shot chart follows width changes after the list folds or the window… (#2103) (27eaf064)

## dev-20261116_1945 — 2026-11-16

- Library forms: autosave hides Save while editing and shows saved or not… (#2102) (e76667e1)

## dev-20261116_1722 — 2026-11-16

- Third-party notices name the repository path of the bundled fonts (#2101) (7feca36f)

## dev-20261116_1426 — 2026-11-16

- Issue #2089 (#2090) (d21af8bb)

## dev-20261116_1358 — 2026-11-16

- Issue #2079 slice s3 (#2088) (de5902fb)

## dev-20261116_1342 — 2026-11-16

- Issue #2080 slice s4 (#2087) (c27792b4)

## dev-20261116_1315 — 2026-11-16

- Issue #2080 slice s3 (#2086) (6ad39c33)

## dev-20261116_1259 — 2026-11-16

- Issue #2079 slice s2 (#2085) (be872daa)
- Third-party notices: add the GNU GPL v3.0 text for the app and resvg-go (#2084) (bd1c51da)

## dev-20261116_1226 — 2026-11-16

- Issue #2080 slice s1 (#2083) (df9a8041)

## dev-20261116_1205 — 2026-11-16

- Issue #2079 slice s1 (#2081) (3db0ccb1)

## dev-20261116_1158 — 2026-11-16

- Achievements: call the "Coming up" list "Almost there", and describe the filter correctly in the docs (#2082) (69fe9868)

## dev-20261116_1134 — 2026-11-16

- CI: run the publishing jobs in deployment environments (#2078) (06c9ffb1)
- Document proven and suggested profiles per bean (#2074) (4340ebe5)

## dev-20261116_0700 — 2026-11-16

- Link proven profiles to beans and suggest profiles for similar beans (#2073) (1b136b0c)

## dev-20261116_0656 — 2026-11-16

- chore(deps): update node.js to e6bedef (#2072) (bbbca9bd)

## dev-20261116_0649 — 2026-11-16

- chore(deps): update alpine:3.24 docker digest to f59abe6 (#2071) (edce5889)

## dev-20261115_2128 — 2026-11-15

- Issue #2062 slice s2 (#2070) (b564eb37)

## dev-20261115_2056 — 2026-11-15

- Issue #2062 slice s1 (#2069) (8b80d758)

## dev-20261115_2043 — 2026-11-15

- Issue #2066 (#2068) (21241225)

## dev-20261115_2018 — 2026-11-15

- Link proven profiles to beans and suggest profiles for similar beans (#2067) (5aea3422)

## dev-20261115_1947 — 2026-11-15

- Issue #2025 slice s3 (#2065) (78cb3dc1)

## dev-20261115_1916 — 2026-11-15

- Issue #2025 slice s2 (#2064) (da2a6d9f)

## dev-20261115_1903 — 2026-11-15

- Link proven profiles to beans and suggest profiles for similar beans (#2063) (58200809)

## dev-20261115_1823 — 2026-11-15

- Issue #2025 slice s1 (#2061) (c4b34f9c)

## dev-20261113_1402 — 2026-11-13

- Issue #2056 slice s2 (#2060) (efaa9f1d)

## dev-20261113_1322 — 2026-11-13

- Issue #2056 slice s1 (#2059) (b199d75b)

## dev-20261113_1312 — 2026-11-13

- feat: bean roast level drives freshness windows, with an optional per-bean best-for-use range (#1977) (#2020) (95a164bd)

## dev-20261113_1246 — 2026-11-13

- Declare postcss as a pinned devDependency (#2058) (ebb204c6)

## dev-20261113_1222 — 2026-11-13

- Dev build on phones: the bottom of every page sits under the navigation bar (#2055) (17fa8c52)

## dev-20261113_1151 — 2026-11-13

- Settings page: fix the oversized verdict icon, row insets, cut-off labels and the locked navigation switch (#2054) (09e27c5a)

## dev-20261113_1129 — 2026-11-13

- Dial-In page in the Home Assistant page pattern, one name in every language (#2051) (0abcbf40)

## dev-20261113_1057 — 2026-11-13

- Issue #2038 slice s6 (#2050) (f483cb52)

## dev-20261113_1036 — 2026-11-13

- Issue #2038 slice s5 (#2049) (7c8e5868)

## dev-20261113_1016 — 2026-11-13

- Issue #2046 slice s1 (#2048) (9ad0e5ba)

## dev-20261113_0922 — 2026-11-13

- Issue #2038 slice s4 (#2047) (f59a75f0)

## dev-20261113_0825 — 2026-11-13

- Issue #2038 slice s3 (#2045) (dc774f37)

## dev-20261113_0809 — 2026-11-13

- Dev stats: show prepaid DeepSeek credit in the Cost section (#2044) (89718a12)

## dev-20261112_1937 — 2026-11-12

- Issue #2038 slice s2 (#2042) (3d73d70c)

## dev-20261112_1909 — 2026-11-12

- Issue #2038 slice s1 (#2041) (8602672b)
- Design rules: follow Home Assistant's interaction patterns (#2040) (f0cffe72)

## dev-20261112_1817 — 2026-11-12

- GaggiMate shot log v8: hardware scale weight, new exit reasons (#2039) (8656ae3f)

## dev-20261112_1753 — 2026-11-12

- GaggiMate shot log v8: hardware scale weight, new exit reasons (#2036) (2eb1d473)

## dev-20261112_1536 — 2026-11-12

- Third-party notices list every bundled library and font (#2027) (#2035) (40ad5461)

## dev-20261112_1522 — 2026-11-12

- fix: say "app" instead of "add-on" in the repository name and debug page (#2034) (9233c5b9)

## dev-20261112_1507 — 2026-11-12

- Confirm dialog opens twice, pasted decimal comma empties number fields, preference sync can stall (#2033) (0f53871b)

## dev-20261112_1501 — 2026-11-12

- Restoring a backup discards pending machine profile changes (#2032) (b70b5dd4)

## dev-20261112_1345 — 2026-11-12

- Library forms: silent save failures and duplicate entries on double tap… (#2031) (8a0b6816)

## dev-20261112_1332 — 2026-11-12

- Restoring a backup discards pending machine profile changes (#2030) (6a3472ca)

## dev-20261112_1315 — 2026-11-12

- fix(achievements): unlock badges that already hold a progress row (#2029) (e2b3fc7a)

## dev-20261112_1252 — 2026-11-12

- chore(deps): lock file maintenance (#1952) (bafde525)
- chore(deps): update github/codeql-action digest to 33d7b85 (#1950) (8d2b4566)
- chore(deps): update docker/login-action digest to 8aa5831 (#1949) (14660b2d)

## dev-20261112_1057 — 2026-11-12

- Bean autosave stops rewriting the bag; pill groups and recipe step delete get names (#2019) (e3d18f85)

## dev-20261112_0929 — 2026-11-12

- Orders keep their list on a failed refresh, bean autosave catches up, pill labels follow the language (#2017) (19163eda)

## dev-20261112_0833 — 2026-11-12

- Design rules (16/16): grinders and beans autosave, bean form pills (#2015) (f70de1fa)

## dev-20261112_0756 — 2026-11-12

- Design rules (14/16): baskets, puck screens and recipes autosave (#2014) (95d9ab83)

## dev-20261112_0749 — 2026-11-12

- Design rules (15/16): beans and bags without browser pop-ups (#2013) (fd1a01af)

## dev-20261111_2202 — 2026-11-11

- Design rules (13/16): library and orders loading states (#2011) (ff75ed3f)

## dev-20261111_2151 — 2026-11-11

- Design rules (12/16): analytics and dial-in loading states (#2012) (5f4ab8dd)

## dev-20261111_2012 — 2026-11-11

- Design rules (11/16): number fields name their unit in the label (#2009) (55569803)

## dev-20261111_1956 — 2026-11-11

- Design rules (10/16): every number field accepts a comma, and switches behave like switches (#2008) (9eb64a37)

## dev-20261111_1915 — 2026-11-11

- Design rules (9/16): analytics and achievements use the shared date… (#2007) (6dc6214b)

## dev-20261111_1821 — 2026-11-11

- Design rules (8/16): orders, maintenance and the profile editor follow the rules (#2006) (23e98a83)

## dev-20261111_1754 — 2026-11-11

- Design rules (7/16): deleting and saving library items uses the app dialog and reports failures (#2005) (5b431299)

## dev-20261111_1735 — 2026-11-11

- Design rules (6/16): bean import and the GaggiMate editor follow the rules (#2004) (7a7b8a59)

## dev-20261111_1718 — 2026-11-11

- CI: build with Go 1.27.4 and retry the Playwright install without apt (#2003) (ff96288e)

## dev-20261110_2052 — 2026-11-10

- Design rules (5/16): backup, restore and shot errors stop using browser… (#2000) (bbb1090e)

## dev-20261110_1958 — 2026-11-10

- Design rules (4/16): machine settings use the app dialog, and dates get one shared format (#1999) (2b9261c5)

## dev-20261110_1931 — 2026-11-10

- Design rules (3/16): short option lists render as visible pills (#1998) (f51091a4)

## dev-20261110_1815 — 2026-11-10

- Design rules: define how controls behave so the UI works the same everywhere (#1997) (ded7643b)

## dev-20261110_1739 — 2026-11-10

- Design rules (1/16): lint rejects native alert, confirm and datalist,… (#1996) (39a305e0)

## dev-20261110_1708 — 2026-11-10

- ci: report attestation API errors as job failures (#1992) (#1995) (53d982aa)

## dev-20261110_1639 — 2026-11-10

- docs: let contributors claim an issue before building (#1993) (#1994) (a98c9327)

## dev-20261110_1604 — 2026-11-10

- fix: keep the profile name of shots synced from a Gaggiuino's history (#1990) (58a67d35)

## dev-20261109_2158 — 2026-11-09

- Grinder scales: define stepped or stepless ranges so grind settings have one format (#1987) (9779d41a)

## dev-20261109_2148 — 2026-11-09

- ci: only accept feature/* branches in DEV_FEATURES (#1983) (50aa8f60)
- ci: make zizmor a blocking check (#1980) (#1986) (1e538246)
- ci: verify published release images against their build attestation daily (#1985) (ede4d4d6)
- chore(renovate): review GitHub Actions updates by hand (#1984) (37587a16)

## dev-20261109_2126 — 2026-11-09

- Offer to remove empty beans from the active list (#1958) (#1978) (ce5c0496)

## dev-20261109_1552 — 2026-11-09

- Offer to remove empty beans from the active list (#1958) (#1978) (ce5c0496)
- docs: add interaction rules and checklist to design guide (#1976) (fde0b9c1)

## dev-20261109_1256 — 2026-11-09

- Use dropdowns consistently for fields with a fixed set of options… (#1975) (b01615e5)

## dev-20261109_1036 — 2026-11-09

- Configurable in-app popups: What's New after an update and new achievements (#1974) (2a8dfda3)

## dev-20261109_0912 — 2026-11-09

- Taste tags on shots as structured input for grind advice (#1973) (53bae1df)

## dev-20261109_0851 — 2026-11-09

- Backup restore keeps the disabled flag of maintenance tasks (#1970) (#1972) (65288e7a)

## dev-20261109_0643 — 2026-11-09

- Maintenance: count grinder tasks per grinder and allow pausing a task (#1971) (a98aa953)

## dev-20261109_0537 — 2026-11-09

- chore(deps): update zizmorcore/zizmor-action action to v0.8.1 (#1969) (2c04fa89)

## dev-20261109_0424 — 2026-11-09

- chore(deps): update dependency playwright to v1.65.0 (#1968) (34731557)

## dev-20261108_2254 — 2026-11-08

- Default grinder: prefill the grinder in use and only its grind settings (#1966) (178abe06)

## dev-20261108_2124 — 2026-11-08

- ci: tidy up workflow defaults (#1959) (#1965) (8b253e37)

## dev-20261108_2059 — 2026-11-08

- Bean age: frozen portions should age far slower, consistently everywhere (#1964) (0f5dd22a)

## dev-20261108_1809 — 2026-11-08

- chore(deps): update dependency vite to v8.3.6 (#1951) (a5050c44)

## dev-20261108_1607 — 2026-11-08

- Merge pull request #1948 from mxkissnr/main (c3820863)
- Merge pull request #1946 from mxkissnr/release/v3.7.0 (d11535cf)
- Refresh development stats for v3.7.0 (2cd7c15f)
- Screenshots for v3.7.0 (e4f2e0f7)
- Keep What's New within its entry cap and drop the consumed changelog-fragment test (70b2dcb7)
- Screenshots for v3.7.0 (e13e598a)
- Release v3.7.0: version bump, changelog, What's New, docs, acceptance protocol (0e43a8e5)
- Collect changelog fragments for v3.7.0 (8340c53e)

## dev-20261108_1314 — 2026-11-08

- Browser demo: saving a coffee fails because a circular import is read at module load (#1944) (5d76a1cc)

## dev-20261108_1243 — 2026-11-08

- Maintenance: small coffee touches, docs and changelog, #1923 (#1942) (d8e219df)

## dev-20261108_1229 — 2026-11-08

- New bean: Save opens the new-bag form, #1933 (#1941) (56f70e42)

## dev-20261108_1157 — 2026-11-08

- Maintenance page in the bean library design language (#1940) (56c46b44)

## dev-20261108_1137 — 2026-11-08

- New bean with a roast date but no weight lists its only bag as Past (#1939) (9e52e4bf)

## dev-20261108_1124 — 2026-11-08

- Dev builds: switchable shot score models and blind rating (groundwork for #1505) (#1938) (5105f7ce)

## dev-20261108_1109 — 2026-11-08

- Coffee shelf: no grey stack frame behind sticker cut-outs (#1937) (81c40835)

## dev-20261108_1056 — 2026-11-08

- Maintenance guide: bring the Guide button back, #1928 (#1936) (b36de422)

## dev-20261108_1049 — 2026-11-08

- Maintenance: add-entry and custom-task forms in the sheet, #1923 (#1935) (1bf6a19c)

## dev-20261108_1020 — 2026-11-08

- Dev builds: switchable shot score models and blind rating (groundwork for #1505) (#1934) (a0d5fd8c)

## dev-20261108_1001 — 2026-11-08

- Maintenance guide: close the task sheet when the checklist opens, #1928 (#1931) (06477a12)

## dev-20261108_0929 — 2026-11-08

- Maintenance: task rows and log rows, #1923 (#1930) (308eaf7d)

## dev-20261108_0921 — 2026-11-08

- Score models: drop test hook from production code, #1922 (#1929) (d4e2b0da)

## dev-20261108_0453 — 2026-11-08

- Maintenance page in the bean library design language (#1927) (3bfec9d4)
- Score models side by side in MCP and status, #1922 (#1926) (b8f1da19)

## dev-20261107_2206 — 2026-11-07

- Maintenance task details in a popover or sheet, #1923 (#1925) (95ba505f)

## dev-20261107_1916 — 2026-11-07

- Score model registry for dev builds, #1922 (#1924) (bc469ccf)

## dev-20261107_1046 — 2026-11-07

- Dev config sync copies trailing comments into the schema block and drops the keys after it (#1921) (0883f7c8)

## dev-20261107_0938 — 2026-11-07

- Verify hot backups of the WAL database restore cleanly (#1919) (556ea032)

## dev-20261107_0830 — 2026-11-07

- Share card: font faces are shared across concurrent requests (#1918) (f9347033)

## dev-20261107_0001 — 2026-11-07

- Shot chart as a PNG for Home Assistant, #1851 (#1916) (da2165e6)

## dev-20261106_2356 — 2026-11-06

- Shop import fails on Shopify shops with HTTP 429 (#1917) (8b810734)

## dev-20261106_2239 — 2026-11-06

- Machine backups sheet: dark checkboxes and a popover that stays inside… (#1914) (39b6721d)
- docs: CLAUDE.md says CI uses Node 26 (#1913) (f759542e)

## dev-20261106_2207 — 2026-11-06

- chore(deps): update node.js to v26 (#1904) (9f69d607)
- chore(deps): update dependency node to v26 (#1903) (0070cf9c)

## dev-20261106_2114 — 2026-11-06

- Machine settings backups: wire the sheet into the machine settings,… (#1911) (ffbbc24a)

## dev-20261106_2043 — 2026-11-06

- Machine settings backups: compare view for two backups, #1878 (#1910) (61f09b53)

## dev-20261106_1950 — 2026-11-06

- Machine settings backups: restore flow and automatic-backup settings in… (#1909) (f3593bee)

## dev-20261106_1811 — 2026-11-06

- Machine settings backups: the backups sheet with list, back up now,… (#1908) (2d6741e6)

## dev-20261106_1708 — 2026-11-06

- Machine settings backups: frontend API client, #1878 (#1907) (bf231e9f)

## dev-20261106_1619 — 2026-11-06

- Machine settings backups: back up before every restore and restore… (#1906) (fb435819)

## dev-20261106_1550 — 2026-11-06

- Machine settings backups: restore a backup onto its machine, #1878 (#1905) (47f62ec2)

## dev-20261106_1450 — 2026-11-06

- fix(deps): update go-dependencies (#1902) (9a093054)
- fix(deps): update dependency onnxruntime-web to v1.31.1 (#1901) (0268188a)

## dev-20261106_1000 — 2026-11-06

- chore(deps): update dev-dependencies (#1900) (8dfef405)

## dev-20261106_0550 — 2026-11-06

- Machine settings backups: compare engine for two backups, #1878 (#1899) (93c8eb99)

## dev-20261105_1811 — 2026-11-05

- Machine settings backups: read, download and upload a backup, #1878… (#1898) (126227b2)

## dev-20261105_1706 — 2026-11-05

- Machine settings backups travel in the GLP backup, #1878 slice 6 (#1895) (013df0c5)

## dev-20261105_1657 — 2026-11-05

- Machine settings backups: backup before firmware updates with override,… (#1896) (f53621a0)

## dev-20261104_1356 — 2026-11-04

- Document the Watchdog switch for a hanging app (#1894) (5d849655)

## dev-20261103_2037 — 2026-11-03

- Announce the app to Home Assistant via Supervisor discovery (#1893) (3f9caf48)

## dev-20261103_2012 — 2026-11-03

- Machine settings backups: per-machine schedule and retention, #1878… (#1892) (59cd6a1f)

## dev-20261103_1947 — 2026-11-03

- PNG bean photos from a shop import are treated as sticker cut-outs (#1891) (3c5f93ea)

## dev-20261103_1924 — 2026-11-03

- Cropping a transparent photo gives a white background instead of black,… (#1890) (75bbd124)
- Adjust the crop of a saved photo later (#1888) (835bd9bf)

## dev-20261103_1834 — 2026-11-03

- Shot photos can be re-cropped later (#1886) (150f56f4)

## dev-20261103_1824 — 2026-11-03

- Machine settings backups: list, back up now and delete routes, #1878… (#1887) (72dfa67a)

## dev-20261103_1324 — 2026-11-03

- Machine settings backups: backend foundation and daily automatic… (#1885) (75e92f4f)

## dev-20261103_1249 — 2026-11-03

- Bean photos and sticker cut-outs can be re-cropped later, #1845 slice 6a (#1883) (15bb2c9c)

## dev-20261103_1151 — 2026-11-03

- Firmware update view follows the migration, #1876 part b (#1882) (21bcb663)

## dev-20261103_1128 — 2026-11-03

- Older photo hint in the crop dialog, #1845 slice 5b (#1881) (b0b48f70)

## dev-20261103_0925 — 2026-11-03

- Library photos keep their original and can be re-cropped, #1845 slice 5a (#1880) (d8a9324e)

## dev-20261103_0817 — 2026-11-03

- Crop dialog returns the crop rectangle and the uncropped original,… (#1879) (d6a97bfa)

## dev-20261103_0809 — 2026-11-03

- Backups restore the uncropped photo originals, #1845 slice 3 (#1877) (6f3ad609)

## dev-20261102_1944 — 2026-11-02

- Shot photos keep their original and can be re-cropped (API), #1845… (#1875) (3010df6c)

## dev-20261102_1904 — 2026-11-02

- Library photos keep their original and can be re-cropped (API), #1845… (#1874) (0445d272)

## dev-20261102_1852 — 2026-11-02

- ci: build only amd64 in the Docker smoke test on ppops/** pushes (#1873) (ad74c29a)

## dev-20261102_1748 — 2026-11-02

- release:check: accept a source-tree stamp for screenshot freshness (#1871) (24311680)

## dev-20261102_1718 — 2026-11-02

- ci: run Test and build on pushes to ppops/** branches (#1870) (9ceea5ad)

## dev-20261102_1653 — 2026-11-02

- chore(deps): update github/codeql-action digest to 9b32540 (#1817) (f59b87e5)

## dev-20261102_1646 — 2026-11-02

- chore(deps): update alpine:3.24 docker digest to be26560 (#1861) (07caee48)

## dev-20261102_1638 — 2026-11-02

- chore(deps): update node.js to c86ecea (#1819) (acdc8003)

## dev-20261102_1630 — 2026-11-02

- chore(deps): update golang:1.27.3-alpine docker digest to d200d2d (#1818) (255fabeb)

## dev-20261102_1621 — 2026-11-02

- chore(deps): update docker/login-action digest to 81c6f93 (#1862) (db976b5b)

## dev-20261102_1615 — 2026-11-02

- fix(deps): update dependency chart.js to v4.6.1 (#1864) (11640d7a)

## dev-20261102_1547 — 2026-11-02

- Merge pull request #1860 from mxkissnr/main (eaece6dc)
- Merge pull request #1858 from mxkissnr/release/v3.6.0-1 (928552e5)
- Release v3.6.0 (c731cadc)

## dev-20261102_0948 — 2026-11-02

- chore(deps): update dev-dependencies (#1863) (40cd7894)
- docs: install the companion integration via the HA 2026.11 Marketplace (#1834) (253d3a9c)

## dev-20261101_2109 — 2026-11-01

- Mixed beans and freshness: three small display gaps from the v3.6.0 acceptance run (#1856) (c68e63c4)

## dev-20261101_2056 — 2026-11-01

- Mixed beans and freshness: three small display gaps from the v3.6.0 acceptance run (#1855) (0e832d41)

## dev-20261101_2043 — 2026-11-01

- Restore: a JSON backup loses every shot photo (#1854) (81f69f9d)

## dev-20261031_1905 — 2026-10-31

- Mix beans in one shot: several bags with grams each, #1837 (#1843) (4c5523d5)

## dev-20261030_1143 — 2026-10-30

- Take photos with the camera directly from the app (#1846) (fdb00b3f)

## dev-20261030_1115 — 2026-10-30

- Take photos with the camera directly from the app (#1844) (9db61b2f)

## dev-20261030_1107 — 2026-10-30

- ci: check the release tag before publishing (#1842) (7418175e)

## dev-20261030_1034 — 2026-10-30

- Take photos with the camera directly from the app (#1840) (df0fb78a)

## dev-20261030_1020 — 2026-10-30

- Configurable bean freshness windows and low-stock threshold (#1839) (56f5a217)

## dev-20261030_0946 — 2026-10-30

- Take photos with the camera directly from the app (#1838) (58b147a8)

## dev-20261029_1859 — 2026-10-29

- ci: grant attestation permissions to the dev image build callers (#1833) (5afd478e)
- ci: daily vulnerability scan and Trivy image scan in the PR gate (#1832) (67b9ab78)
- ci: build provenance, SBOM and attestation for release and dev images (#1831) (aff6df0b)

## dev-20261029_1837 — 2026-10-29

- Sync: stale blocklist after a machine shot-counter reset blocks every import (#1826) (f33864d7)

## dev-20261029_1832 — 2026-10-29

- Bump golang.org/x/net to v0.62.0 (GO-2026-6860) (#1827) (aa9fa93c)

## dev-20261029_1818 — 2026-10-29

- fix(deps): update dependency barcode-detector to v3.2.3 (#1820) (cba078b2)

## dev-20261026_1740 — 2026-10-26

- CI: free the dpkg lock between Playwright install retries (#1822) (8e344735)
- docs(acceptance): run the GaggiMate simulator from the published image (#1816) (ed333719)

## dev-20261025_1710 — 2026-10-25

- ci: fail the Go job when coverage drops below the release baseline (#1814) (a84e8f59)

## dev-20261025_1548 — 2026-10-25

- Scoped orders-only credential for the guest kiosk (#1813) (051f4932)

## dev-20261025_1530 — 2026-10-25

- Scoped orders-only credential for the guest kiosk (#1812) (fc71b674)

## dev-20261025_1426 — 2026-10-25

- docs: regenerate screenshots in one full-window format (#1809) (#1811) (cce14342)

## dev-20261025_1417 — 2026-10-25

- Screenshots: one full-window format for every PNG, Live and Orders from the demo backup (#1810) (dc72804a)

## dev-20261025_1004 — 2026-10-25

- ci: title the Discord release post "GLP App <tag>" (#1808) (acdb841c)

## dev-20261025_0918 — 2026-10-25

- docs: re-render README screenshots from the sanitized demo backup (#1804) (#1806) (b76b0e70)

## dev-20261025_0915 — 2026-10-25

- Screenshots: render from the sanitized demo backup by default, not the synthetic seed (#1805) (2bd5984e)

## dev-20261025_0906 — 2026-10-25

- docs: neobrutalist style for dev-stats charts, README and DEVELOPMENT.md (#1802) (#1803) (421c5209)

## dev-20261023_2209 — 2026-10-23

- feat(dev-stats): monthly AI commits per model line chart (#1800) (#1801) (068585e7)

## dev-20261023_2139 — 2026-10-23

- Merge pull request #1799 from mxkissnr/main (1a8458f0)
- Merge pull request #1797 from mxkissnr/release/v3.5.1 (ba5b7be6)
- docs: add v3.5.1 acceptance protocol (all cases waived) (7b0a40e5)
- Release v3.5.1 (d9079832)
- docs: the cards are now part of glp-integration (#1791) (f4e19940)

## dev-20261021_1917 — 2026-10-21

- Demo fixtures: shots fall out of the 14-day sidebar window, E2E smoke test fails since 2026-10-21 (#1795) (4f9d8f47)
- Build with Go 1.27.3 (GO-2026-6809) (#1793) (81c0ab1d)

## dev-20261021_1832 — 2026-10-21

- chore(deps): update node.js to a5f4366 (#1773) (2ae88c07)
- chore(deps): update github/codeql-action digest to 6f2ac81 (#1772) (a76f896e)

## dev-20261020_1528 — 2026-10-20

- Bag roast date can't be corrected once the bag is in use; stored bean age stays wrong (#1789) (ed3fe9a6)
- Remove the non-commercial claim from the licence line (#1787) (8c6e02c8)

## dev-20261019_1819 — 2026-10-19

- ci: post published releases to Discord #announcements (#1785) (02fa95c7)
- docs: link the GLP Discord community (#1783) (82d519dd)

## dev-20261019_1759 — 2026-10-19

- Remove the deprecated ?token= on /api/events (#1781) (66188b16)

## dev-20261019_1752 — 2026-10-19

- Machine settings still wait for a timeout when the machine is known to be off (#1780) (80e28f58)
- Maintenance log: translate the auto-synced note label (#1779) (f25645d2)
- i18n: two screen-reader labels stay German, and a live language switch leaves parts of the page untranslated (#1778) (98cf21e8)

## dev-20261019_1726 — 2026-10-19

- Live: rebuild the reference-shot dropdown after a machine switch (#1777) (41a52b84)

## dev-20261019_1718 — 2026-10-19

- Fix broken scale icon and drop stray separator in shot verdict header (#1775) (#1776) (9202b4c8)

## dev-20261019_1109 — 2026-10-19

- chore(deps): update dev-dependencies (#1774) (b0d171b2)

## dev-20261018_1836 — 2026-10-18

- perf-compare: measure performance against the previous release during acceptance (#1771) (2127ada8)

## dev-20261018_1831 — 2026-10-18

- dev-stats: human co-authors are counted as AI models (#1770) (f784c6ab)

## dev-20261018_1807 — 2026-10-18

- Merge pull request #1768 from mxkissnr/main (2e9dd9eb)
- Merge pull request #1766 from mxkissnr/release/v3.5.0 (79975293)
- Release v3.5.0: merge duplicate changelog lines, drop internal entry, neutral ingress wording (7ca08c19)
- Release v3.5.0: render screenshots from the demo backup used for v3.4.0 (7bb250f3)
- Release v3.5.0: refresh screenshots and dev-stats (2031392b)
- Release v3.5.0: version bump, changelog, acceptance protocol (0a67d929)

## dev-20261018_1428 — 2026-10-18

- Bean form: a save the server rejects fails silently (#1765) (32c437df)
- Translate the shot list and machine status aria-labels (#1764) (d005fca3)

## dev-20261018_1307 — 2026-10-18

- Encode ids in the remaining frontend API paths and guard against regressions (#1758) (9dde1b2a)

## dev-20261018_1303 — 2026-10-18

- Trust only the Supervisor's ingress address for Home Assistant Ingress requests (#1757) (5d3d3e8d)

## dev-20261018_1249 — 2026-10-18

- Encode ids in frontend API paths: helper, library, machines, maintenance (#1756) (c0551e79)
- Bind stored MQTT credentials to their broker and validate a restored API token (#1755) (1e7ae16d)
- Fix required check names in CONTRIBUTING (#1754) (fdd0f4d0)

## dev-20261018_1047 — 2026-10-18

- Only notify services are called; order and menu ids are checked (#1752) (6486e5c3)

## dev-20261018_1041 — 2026-10-18

- Gaggiuino profile ids are parsed before use (#1751) (163950e5)

## dev-20261018_1023 — 2026-10-18

- Complete network guard address ranges (#1750) (8d40c79a)
- Bound share-card axes and GaggiMate history sizes (#1749) (58ee36f0)

## dev-20261018_1012 — 2026-10-18

- Validate stored shot image extensions (#1748) (96171884)

## dev-20261018_0937 — 2026-10-18

- Accessibility: unlabeled form fields and non-keyboard controls (#1746) (69b9a998)

## dev-20261018_0918 — 2026-10-18

- Light theme: unreadable text and non-token colours (#1745) (edfaf6c7)

## dev-20261018_0915 — 2026-10-18

- Analytics: lay out the coffee-year card by its own width (#1744) (db3f0d80)

## dev-20261018_0907 — 2026-10-18

- i18n: hard-coded strings, unused keys, contradicting texts (#1743) (c8fdaace)

## dev-20261018_0841 — 2026-10-18

- CI and release pipeline integrity: manual image builds, unprotected branches, supply-chain delays (#1742) (d667c609)

## dev-20261018_0832 — 2026-10-18

- Accessibility: unlabeled form fields and non-keyboard controls (#1740) (e78f6ec3)

## dev-20261018_0821 — 2026-10-18

- Light theme: fix unreadable text and missing tokens (#1618) (#1739) (b3302294)

## dev-20261018_0818 — 2026-10-18

- Per-user rate-limit buckets behind HA Ingress (#1732) (#1738) (5dfbec71)

## dev-20261018_0808 — 2026-10-18

- i18n: translate remaining hard-coded UI strings in views (#1737) (27a3c376)

## dev-20261018_0805 — 2026-10-18

- ci: harden build, dev-channel, disclosure and upstream workflows (#1736) (af8a6bb6)

## dev-20261017_1636 — 2026-10-17

- fix(i18n): translate connection status texts (#1620) (#1735) (7df7cc9)

## dev-20261017_1620 — 2026-10-17

- fix(i18n): translate placeholders and onboarding text (#1620) (#1734) (3e184e4)

## dev-20261017_1609 — 2026-10-17

- fix(i18n): unused keys, consistency test, backup text, rune limits (#1620) (#1733) (fc77ada)

## dev-20261017_1543 — 2026-10-17

- security: low-severity hardening (#1626) (#1729) (b7f9b97)

## dev-20261017_1502 — 2026-10-17

- fix: small corrections from the docs pass (#1727) (#1728) (16e5b78)
- fix(sidebar): undo toast after moving a shot to the trash (#1716) (#1726) (6bdde62)

## dev-20261017_1440 — 2026-10-17

- docs: correct drifted comments, docs and API spec (#1623) (#1725) (ddbc2a7)

## dev-20261017_1421 — 2026-10-17

- perf(achievements): evaluate from the score cache and light reads (#1721) (#1724) (cb44fcc)

## dev-20261017_1412 — 2026-10-17

- fix(scores): tie the score-cache fingerprint to a named score version (#1718) (#1723) (a8f21de)

## dev-20261017_1350 — 2026-10-17

- refactor(frontend): slim main.ts boot, drop unused window exports, guard storage (#1615) (#1722) (fd88572)

## dev-20261017_1201 — 2026-10-17

- perf: stop loading the full shot history on request paths (#1616) (#1720) (9704b7b)

## dev-20261017_1033 — 2026-10-17

- refactor: split oversized files (#1627) (#1719) (a40ea31)

## dev-20261015_1943 — 2026-10-15

- Scoring: single-sample 0.0 °C thermocouple dropouts dominate the temperature score (#1715) (479fd66)

## dev-20261015_1926 — 2026-10-15

- Score CSS classes use the five-step scale too (#1714) (1fb57ce)

## dev-20261015_1923 — 2026-10-15

- Issue #1621 remove dead code, collecting branch run R3 (#1713) (3860b25)

## dev-20261015_1900 — 2026-10-15

- Issue #1622 consolidate duplicated logic, collecting branch (runs A-E) (#1712) (85f3fd9)

## dev-20261015_1835 — 2026-10-15

- Issue #1622 slice 12, see plan (#1710) (64eac9e)

## dev-20261015_1810 — 2026-10-15

- Issue #1622 slice 13, see plan (#1711) (8a83f75)

## dev-20261015_1753 — 2026-10-15

- Issue #1622 slice 11, see plan (#1709) (67e72eb)

## dev-20261015_1736 — 2026-10-15

- Consolidate duplicated logic, part 10: library updates no longer return an unused library copy (#1708) (7731d3a)

## dev-20261015_1725 — 2026-10-15

- Issue #1622 slice 8, see plan (#1707) (5219973)

## dev-20261015_1720 — 2026-10-15

- Consolidate duplicated logic, part 9: puck screen, milk and recipe creation no longer return an unused library copy (#1706) (535fd80)

## dev-20261015_1710 — 2026-10-15

- Consolidate duplicated logic, part 6: one options.json reader in internal/config (#1705) (a31b5db)
- Consolidate duplicated logic, part 7: bean, grinder and basket creation no longer return an unused library copy (#1704) (a5c8d39)

## dev-20261014_1949 — 2026-10-14

- Issue #1622 slice 5: one package for the JS-style number parsers (#1703) (5562c41)

## dev-20261014_1945 — 2026-10-14

- Consolidate duplicated logic, part 4: the library uses the shared keyed rate limiter (#1702) (7ea29a1)

## dev-20261014_1934 — 2026-10-14

- Importer: title-case umlaut-initial flavour notes, hoist static regexes (#1701) (d08f34f)
- refactor: one helper for the concrete active machine id (Refs #1622) (#1700) (7036d17)

## dev-20261014_1923 — 2026-10-14

- Consolidate duplicated logic, part 2: one roast-date parser instead of four (#1699) (c8d4d93)

## dev-20261014_1918 — 2026-10-14

- Remove the dead 3.0 cutover backup; chown /data only when needed (#1698) (5d5069b)

## dev-20261014_1915 — 2026-10-14

- Remove the dead 3.0 cutover backup; chown /data only when needed (#1698) (5d5069b)

## dev-20261014_1909 — 2026-10-14

- Remove dead code, part 2: drop the Node-backend shots.json fallback (Refs #1621) (#1697) (1e5c6f7)
- Issue #1621 slice 1: Remove dead code, part 1: Go (protobuf bool… (#1696) (dc5cd7f)

## dev-20261014_1845 — 2026-10-14

- test: restore fake timers and globals, fix frozen-portion DST flake (#1695) (0a17944)

## dev-20261014_1834 — 2026-10-14

- netguard: drop the DNS resolver address from resolve errors (#1693) (ffc93bc)
- Issue #1600 slice 4: behaviour tests instead of source-text assertions (#1692) (9cab60b)

## dev-20261014_1758 — 2026-10-14

- Issue #1600 slice 3: test the real live-sync handlers instead of… (#1687) (44d090c)

## dev-20261014_1750 — 2026-10-14

- test: fixed base for readySwitchOnAt so switch-ons never collide (Closes #1689) (#1690) (8b1df33)

## dev-20261012_2115 — 2026-10-12

- test: machine tests without real sleeps (Closes #1599) (#1686) (52e4f03)

## dev-20261012_2100 — 2026-10-12

- test: shell tests that can fail, part 2 (Refs #1599) (#1684) (7439316)

## dev-20261012_2055 — 2026-10-12

- test: frontend tests that can fail, part 2 (Refs #1600) (#1683) (32fab5a)

## dev-20261012_2049 — 2026-10-12

- test: Go tests that can fail, part 1 (Refs #1599) (#1682) (2be109c)

## dev-20261012_2041 — 2026-10-12

- test: frontend tests that can fail, part 1 (Refs #1600) (#1681) (571c3d6)

## dev-20261012_2013 — 2026-10-12

- Small frontend fixes: offline cache keeps only good pages, German flavor aliases match, clean dial-in values, sticker taps keep earlier edits (#1680) (f57b223)

## dev-20261012_2010 — 2026-10-12

- Bean ratings, frozen portions and bean analytics follow the linked bean, not just its name (#1678) (16e39c2)

## dev-20261012_2003 — 2026-10-12

- Bring back the low-stock and preheat-ready Home Assistant notifications (#1677) (4c22c03)

## dev-20261012_1949 — 2026-10-12

- Trashing opens a neighbouring shot, recipe averages skip unrated shots, .shot export with numeric grind works, all-shots CSV export stays within memory (#1676) (bdea093)

## dev-20261012_1939 — 2026-10-12

- Dates near midnight no longer jump a day, and grind setting 0 is kept (#1675) (989a046)

## dev-20261012_1931 — 2026-10-12

- Badges notice every data change, the shop import always reads the product page, and the page scrapers are tested (#1674) (f9f195d)

## dev-20261012_1921 — 2026-10-12

- Temporary geocoding failures are retried later; failed HA notifications and grinder-delete follow-ups are logged (#1673) (8ca706b)

## dev-20261012_1911 — 2026-10-12

- Annotation edits are not blocked by old invalid fields, previous-shot lookup handles equal timestamps, consistent pre-migration snapshot (#1672) (9326c14)

## dev-20261012_1856 — 2026-10-12

- The release check catches private note paths and internal hostnames in source (#1670) (3e88f7a)

## dev-20261012_1849 — 2026-10-12

- Remove private note references and a private hostname fallback from public source (#1669) (c0e932b)

## dev-20261012_1838 — 2026-10-12

- Image pipeline: no crash on 32-bit ARM, no location data kept on fallback, no stale thumbnails, imports never replace your own photo (#1668) (eb9ff93)

## dev-20261012_1834 — 2026-10-12

- docs: remove stale .claude settings, fix CLAUDE.md drift (Refs #1623) (#1667) (181368e)

## dev-20261012_1820 — 2026-10-12

- Multi-machine: profile editors and the profile dial-in write to the machine they were opened for (#1666) (adea6c9)

## dev-20261012_1817 — 2026-10-12

- Multi-machine: the status poll keeps showing the active machine, and maintenance writes in the all-machines view go to the default machine (#1665) (2586455)

## dev-20261012_1800 — 2026-10-12

- Multi-machine writes with an unknown or invalid machine id fail instead of hitting the default machine (#1664) (cdf4840)

## dev-20261012_1745 — 2026-10-12

- Client races: shot list no longer shrinks on background refresh, stale responses are dropped, double saves are blocked (#1663) (45c414d)

## dev-20261012_1726 — 2026-10-12

- Background polls no longer wipe what you are typing in the dial-in wizards, the orders view or the shot notes (#1662) (5693db7)

## dev-20261012_1713 — 2026-10-12

- Bean bag follow-ups: no stale roast date on bean save, 404 for unknown bags, unique frozen-portion ids, safe bag dragging (#1661) (0f6b10b)

## dev-20261012_1604 — 2026-10-12

- A save or order action the server rejects shows an error instead of looking successful (#1614) (#1660) (aacfde9)

## dev-20261012_1601 — 2026-10-12

- Bean bag edits, freezing and reordering act on the bag actually in use (#1606) (#1659) (25781fd)

## dev-20261012_1547 — 2026-10-12

- Saving a notification option can no longer reopen the coffee shop (#1614) (#1658) (99ab8e3)

## dev-20261012_1545 — 2026-10-12

- Shutdown drains requests before closing the DB, SSE recovers dropped refreshes, an empty token file no longer locks the app (#1612) (#1656) (7e017cb)

## dev-20261012_1537 — 2026-10-12

- Brew-start and brew-end features also run with live push updates (#1613) (#1657) (2e7babb)

## dev-20261012_1525 — 2026-10-12

- Live updates reconnect on their own after a silently dropped connection (#1612) (#1655) (53b328e)

## dev-20261012_1513 — 2026-10-12

- A backflush or descale recorded by a Gaggiuino marks the maintenance task done (#1639) (#1653) (553a596)

## dev-20261012_1506 — 2026-10-12

- Server hardening: HTTP timeouts and unbounded growth on untrusted data (#1654) (65a7261)

## dev-20261012_1440 — 2026-10-12

- Cap live accumulators, bound lastShotId (#1601 slice 3) (#1652) (3a6ace6)

## dev-20261012_1433 — 2026-10-12

- Maintenance: log date ignored, whole-map saves lose updates (#1649) (c2d8bbf)
- Restore skips unknown keys, early rate limit (#1601 slice 2) (#1651) (98056ba)

## dev-20261012_1426 — 2026-10-12

- Shot delete/purge races and stale score cache (#1609 slice 1) (#1648) (f6f1f23)

## dev-20261012_1418 — 2026-10-12

- HTTP server timeouts, rate-limit env validation, machine client… (#1650) (d65a206)

## dev-20261012_1354 — 2026-10-12

- Data races in shot trash, sync blocklist and profile sync (#1647) (69645bc)

## dev-20261012_1338 — 2026-10-12

- Restore writes data that the normal API would reject (#1645) (5b701eb)

## dev-20261012_1320 — 2026-10-12

- Restored coffee library uses the create and edit field rules, see #1603 (#1644) (4622ef5)

## dev-20261012_1304 — 2026-10-12

- Restored order menu and settings use the API checks, see #1603 (#1643) (c6c1730)

## dev-20261012_1249 — 2026-10-12

- Validate embedded shot annotations and harden the restore tx (#1642) (bcf33d1)

## dev-20261012_1228 — 2026-10-12

- Backups can become unrestorable (size cap, non-ASCII passphrase) (#1641) (861e194)

## dev-20261012_1209 — 2026-10-12

- Restore reports images it could not write, see #1602 (#1640) (ac0775c)

## dev-20261012_1057 — 2026-10-12

- Large backups and umlaut passphrases restore again, see #1602 (#1638) (1391810)

## dev-20261012_1034 — 2026-10-12

- Repo scripts produce wrong output: dev-stats AI share, close-dev-issues, changelog-collect (#1637) (1e9426e)
- fix(ci): close every issue in a closing-keyword list and skip negated ones on dev merges (#1636) (fbebdbd)

## dev-20261012_1014 — 2026-10-12

- Garbled profile list never prunes local profiles, see #1610 (#1635) (8b70e51)

## dev-20261012_1003 — 2026-10-12

- Orders: PlaceOrder reintroduces the #1199 race and other order bugs (#1634) (81312ba)

## dev-20261012_0948 — 2026-10-12

- Tests and smoke scripts read and delete real host data under /data (#1633) (45f0a4f)

## dev-20261012_0923 — 2026-10-12

- chore(deps): update ossf/scorecard-action action to v2.5.0 (#1594) (95926d4)
- fix(deps): update go-dependencies (#1591) (60ec9e0)
- chore(deps): update node.js to d6aa754 (#1588) (82b5d13)
- chore(deps): update golang:1.27.2-alpine docker digest to f92b6ef (#1587) (0780ceb)
- chore(deps): update github/codeql-action digest to 24c5418 (#1586) (a0311d2)
- chore(deps): update actions/setup-node digest to 949feb2 (#1585) (316c3a6)
- Ready-by target survives restarts and can switch the boiler on unattended (#1632) (1b45505)

## dev-20261012_0902 — 2026-10-12

- MQTT: client stays dead after a failed first connect, leaks on reconnect (#1631) (a26eb75)

## dev-20261012_0852 — 2026-10-12

- CI: Go test gate fails on failing tests (pipefail) (#1630) (f8232fb)

## dev-20261012_0833 — 2026-10-12

- Pressure hint: one icon, accurate omitted text, trimmed fragment (#1628) (#1629) (649f5ff)

## dev-20261012_0815 — 2026-10-12

- Sub-5-bar shots now get a score — profile-relative pressure scoring (#1593) (70aeb48)

## dev-20261012_0502 — 2026-10-12

- chore(deps): lock file maintenance (#1592) (7a9e512)

## dev-20261012_0057 — 2026-10-12

- chore(deps): update dev-dependencies (#1590) (2b1c640)

## dev-20261011_2057 — 2026-10-11

- chore(deps): update actions/upload-artifact action to v7.0.2 (#1589) (cea6247)

## dev-20261011_1228 — 2026-10-11

- Accessibility: 96 form fields have no associated label (#1584) (6dd9aee)

## dev-20261011_1136 — 2026-10-11

- chore(deps): bump source-map-js to 1.2.2 (#1583) (0e99473)

## dev-20261010_1155 — 2026-10-10

- Announce background bean photo and geocode results to open pages (#1581) (d552519)

## dev-20261010_1047 — 2026-10-10

- Open pages do not see changes made on another device until they reload (#1579) (9f949b1)

## dev-20261010_0955 — 2026-10-10

- live sync slice 4: shots refresh live, docs and changelog (#1539) (#1578) (bdd2b8a)

## dev-20261010_0907 — 2026-10-10

- Live sync slice 3: client core (#1539) (#1577) (3a98eea)

## dev-20261009_2040 — 2026-10-09

- Live sync slice 2: status revisions + MCP publish (#1539) (#1576) (5597c45)

## dev-20261009_2021 — 2026-10-09

- Live sync slice 1: server data-changed publish (#1539) (#1574) (642baa3)

## dev-20261009_2013 — 2026-10-09

- Profiles and firmware endpoints wait for timeouts when the machine is known to be offline (#1575) (f05b62b)

## dev-20261009_1922 — 2026-10-09

- Profiles and firmware endpoints wait for timeouts when the machine is known to be offline (#1573) (49a894c)

## dev-20261009_1851 — 2026-10-09

- MCP developer tool get_perf_stats: response times, memory and machine traffic of the running install (#1571) (027b550)

## dev-20261009_1751 — 2026-10-09

- ci: add the manually triggered perf-compare workflow (#1558) (#1570) (fc27fed)

## dev-20261009_1659 — 2026-10-09

- Perf-compare scripts: dataset generator, measurement and comparison,… (#1569) (a6b40f7)

## dev-20261009_1633 — 2026-10-09

- fix(library): round bag remaining from its rounded consumed amount (#1553) (#1567) (c732135)
- docs: link the public roadmap board (#1561) (#1566) (9a1605f)

## dev-20261009_1351 — 2026-10-09

- ci: report Go and frontend coverage, ratchet Vitest thresholds (#1565) (5fa1619)

## dev-20261009_1328 — 2026-10-09

- chore: add needs-triage label to issue forms (#1559) (#1564) (fdf607c)

## dev-20261009_1259 — 2026-10-09

- ci: dev channel merges DEV_FEATURES branches; CI on feature and release branches (#1562) (cd170b4)
- Document the release-oriented branch model, part of #1557 (#1563) (21e01d2)

## dev-20261009_1130 — 2026-10-09

- Merge pull request #1555 from mxkissnr/main (0e84643)
- Merge pull request #1554 from mxkissnr/release/v3.4.0 (a7a6dbc)
- Refresh orders screenshot from demo seed for v3.4.0 (90a5654)
- Release prep v3.4.0: changelog, version, acceptance protocol, docs, screenshots, demo data, dev-stats (f253a8e)
- Merge pull request #1320 from mxkissnr/release/v3.3.0 (ab4fdef)
- fix: cap What's New at 8 entries (15e7656)
- docs: regenerate dev-stats for v3.3.0 (9ca2987)
- docs: refresh README screenshots for v3.3.0 (8174560)
- Merge origin/main into release/v3.3.0 (d08c917)
- chore(release): v3.3.0 (48565e8)
- ci: build and smoke-test the browser demo in PR CI (#1316) (cf953d1)
- fix(demo-fixtures): allow the loopback range in the leak check (#1318) (98c8687)
- Part of #1241: acceptance protocol format and release-check gate (#1314) (2443ee6)
- ci: watch GaggiMate and Gaggiuino for upstream firmware and API changes (#1313) (55239fd)
- Merge pull request #1310 from mxkissnr/ci/deadcode-gate-1285 (a57c950)
- ci: fail on unreachable Go functions (deadcode gate) (55ec7d4)
- Merge pull request #1309 from mxkissnr/ppops/remove-test-only-dead-go-funct-1790958146 (2a44904)
- #1285 D2: record why internal/machines/proto/messages.go is untouched (052405c)
- #1285 D2: delete test-only dead Go functions with no reachable callers (26861ca)
- #1285 D2: move test-only Go helpers into _test.go files (62468a2)
- Merge pull request #1308 from mxkissnr/ppops/gaggimate-v190-merge-partial-e-1790957171 (31553da)
- docs(machines): explain why GaggiMate GetStatus mapping is unchanged (52a75a8)
- fix(machines): merge partial GaggiMate v1.9.0 evt:status frames (c769798)
- Merge pull request #1307 from mxkissnr/ppops/1200-part-3b-11-last-node-era-1790956283 (20eed05)
- Address review: drop the CHANGELOG entry and reword the proto doc (d01ea10)
- Add CHANGELOG entry for the Node-era comment cleanup (0428c66)
- Drop the last Node file references from index.html and tokens.css (1571246)
- Drop go/RESEARCH.md and its Node-era provenance references (9c8e884)
- Merge pull request #1306 from mxkissnr/ppops/1200-part-3b-10-remove-the-las-1790955621 (079fd34)
- Remove Node-era comments from frontend modules and their tests (6a253a9)
- Remove Node-era comments from ingress, auth, ratelimit and machine tests (2d3f3f0)
- Merge pull request #1305 from mxkissnr/ppops/1200-part-3b-9-remove-node-era-1790953783 (798bf08)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-9-remove-node-era-1790953783 (778139a)
- Drop CHANGELOG entry for the OpenAPI description fix (b00ce77)
- Add CHANGELOG entry for the OpenAPI description fix (e8d68d1)
- Fix openapi.yaml descriptions to match generated API types (3614b8a)
- Merge pull request #1304 from mxkissnr/ppops/1200-part-3b-8-remove-node-era-1790953546 (c089107)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-9-remove-node-era-1790953783 (7de7db5)
- Tidy stale JS file names in backup-modal markup test comments (5b9e9bc)
- Remove Node-era comments from views and their tests (8a7c96a)
- Remove Node-era comments from i18n, machine icon and shared modules (db77cb4)
- Remove Node-era comments from frontend components and schema (bd345f0)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-8-remove-node-era-1790953546 (af6fa6d)
- Merge pull request #1302 from mxkissnr/ppops/1200-part-3b-6-remove-node-era-1790952494 (0a75e2a)
- Remove Node-era comments from debug package (33420fe)
- Remove Node-era comments from mqtt package (37dc7dc)
- Remove Node-era comments from auth package docs and helpers (d70dfd4)
- Remove Node-era comments from maintenance handlers, repository and service (9495e2c)
- Merge pull request #1301 from mxkissnr/ppops/1200-part-3b-7-remove-node-era-1790952868 (1074680)
- Remove Node-era comments from maintenance docs, model and service test (ac614f4)
- Remove Node-era comments from orders handlers and their tests (4809353)
- Remove Node-era comments from orders doc, tests and options (5ea6877)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-6-remove-node-era-1790952494 (2f406b0)
- Tidy remaining reference-implementation mention in proto wire decoder (f139d6d)
- Remove Node-era comments from the proto wire package (239b70b)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-7-remove-node-era-1790952868 (38f3bf8)
- Remove Node-era comments from machines adapters, live and WS clients (59652ce)
- Restore ComputeBeanRemaining signature removed while cleaning comments (f03bb0a)
- Remove Node-era comments from library sanitize, scan, service, ssrf and update (812732f)
- Merge pull request #1300 from mxkissnr/ppops/1200-part-3b-5-remove-node-era-1790951762 (bc536c6)
- Remove Node-era comments from library model, image, orders support and tests (e72b4c1)
- Remove Node-era comments from machines doc and GaggiMate adapters (0e72291)
- Remove Node-era comments from library HTTP handlers and geo (2a576ee)
- Remove Node-era comments from library package docs and create/contract (2ba8cb1)
- Remove Node-era comments from machines control and profile handlers (8011db5)
- Remove Node-era comments from machines registry, firmware check and handlers (90946b3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-5-remove-node-era-1790951762 (ca0b66d)
- Reword Upsert machineId fallback comment without migration and JS wording (3bb3273)
- Remove Node-era comments from machines model, adapter, ssrf and validation (5d19cee)
- Merge pull request #1299 from mxkissnr/ppops/1200-part-3b-4-remove-node-era-1790951520 (d9b8abc)
- Remove Node-era comments from remaining shots tests and palette (ffae683)
- Merge pull request #1298 from mxkissnr/ppops/1200-part-3b-3-remove-node-era-1790951332 (927db38)
- Remove Node-era comments from shots HTTP handlers (1118dbd)
- Remove Node-era comments from shots service, repository and validation (b0ede5f)
- Remove Node-era comments from shots model and score (06d06c1)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-4-remove-node-era-1790951520 (85047df)
- chore: gofmt auto-fix (ppops-harvest) (a7ef21d)
- Remove Node-era comments from system polling loop and its tests (019c239)
- Remove Node-era comments from shots card renderer and metrics (0f2b63b)
- Remove Node-era comments from system sync and sync_triggers (d7bd5c6)
- Remove Node-era comments from system handlers/helpers tests (d5403c0)
- Remove Node-era comments from system handlers.go (c56f828)
- Merge pull request #1297 from mxkissnr/ppops/1200-part-3b-1-remove-node-era-1790950569 (6f02e33)
- Remove Node-era comments from system options/version/preheat (7e0c887)
- Remove Node-era comments from system package docs/runtime/status (c559e5e)
- Remove Node-era comments from system demo/derive/contract tests (d6fb149)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-3-remove-node-era-1790951332 (4058c77)
- Merge pull request #1296 from mxkissnr/ppops/1200-part-3b-2-remove-node-era-1790950594 (e5abc42)
- Remove Node-era comments from system constants/switch/openapi (bdb7bcf)
- Use US spelling in internal/ratelimit doc comment (84be8a0)
- Remove Node-era comments from internal/httputil and internal/config (bb796db)
- Remove Node-era comments from internal/netguard and internal/webapp (80fb8dd)
- Remove Node-era comments from internal/img and internal/ratelimit (a56bcbe)
- Remove Node-era comments from internal/sse (9990602)
- Correct backup atomicity comments to describe per-section transactions (e7a0162)
- Revert CHANGELOG entry for the comment-only cleanup (0915459)
- Add CHANGELOG entry for Node-era comment cleanup (8a5c436)
- Revert the CHANGELOG entry: comment-only cleanup is not user-visible (6f4b094)
- Add CHANGELOG entry for the Node-era comment cleanup (0db809a)
- Drop remaining Node constant names from importer/backup comments (9babca2)
- Remove Node-era comments from backup handlers, image, restore and streaming (91b04f3)
- Remove Node-era comments from ha and cmd packages (2351e4f)
- Remove Node-era comments from backup bundle/crypto/kv/model docs (317e4d9)
- Remove Node-era comments from db package (6bcdc5e)
- Remove Node-era comments from importer package (c8f386a)
- Remove Node-era comments from achievements package (e358bf2)
- Merge pull request #1295 from mxkissnr/chore/1200-p3a-internal-web-comments (acc22e0)
- Remove stale internal/web references from comments (0f728d4)
- Merge pull request #1294 from mxkissnr/ppops/1288-m2b-document-the-mcp-sett-1790881764 (37b265f)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2b-document-the-mcp-sett-1790881764 (6620a9a)
- Merge pull request #1293 from mxkissnr/ppops/1288-m2a-mcp-settings-card-in-1790881712 (2082b29)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2b-document-the-mcp-sett-1790881764 (e8a0cd3)
- Part of #1288 (afeb23b)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2a-mcp-settings-card-in-1790881712 (fdc183a)
- Part of #1288 (6eb849e)
- Part of #1288: document that the MCP schemas come from the generated schema.gen.ts (f77307e)
- Part of #1288 (1834537)
- Merge pull request #1292 from mxkissnr/ppops/1286-r2-unlock-the-backup-and-1790881032 (0f4e478)
- Part of #1288: test the MCP settings card and update the changelog (baa5fc7)
- Part of #1288: add the MCP settings card and wire it into Settings (7b654f9)
- Part of #1288: add MCP settings API client (63c6394)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1286-r2-unlock-the-backup-and-1790881032 (437fba2)
- Merge pull request #1291 from mxkissnr/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (3616f3f)
- Part of #1286 (88a6586)
- Part of #1286 (c56f0c6)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (d36e200)
- Part of #1288 (7a72202)
- Part of #1286 (c068663)
- Part of #1288 (f377745)
- Part of #1288 (44e3b1c)
- Merge pull request #1290 from mxkissnr/ppops/1286-r1-unlock-the-profile-bad-1790879178 (10a22ee)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (e9f7763)
- Part of #1288: drop the CHANGELOG entry per review (c6ed3ed)
- Part of #1288: cite the plan's reference files, none of which need edits (b55f00a)
- Revert the internal-only CHANGELOG entry per review (9c14093)
- Part of #1288: mount MCP unconditionally and expose its settings API (cdb1ecb)
- Part of #1288: store MCP settings in the app database (0a6287b)
- Add CHANGELOG entry for the removed registry comment (720ae33)
- Part of #1286 (51ab8e5)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1286-r1-unlock-the-profile-bad-1790879178 (014c60c)
- Merge pull request #1289 from mxkissnr/ppops/1285-d1-delete-go-functions-th-1790879473 (c7d8326)
- Document why the profile badge predicates in registry.go are unchanged (dd12007)
- chore: gofmt auto-fix (ppops-harvest) (8945922)
- Revert the CHANGELOG entry per review (bfb7aa4)
- Add CHANGELOG entry for the removed dead Go helpers (2d6782b)
- #1285 D1: delete Go functions that nothing calls, not even tests (5d7aea2)
- Unlock the First Profile and Tinkerer badges again (cd46abb)
- Merge pull request #1287 from mxkissnr/ppops/1200-u4-delete-go-code-that-on-1790878686 (2838dde)
- Revert the CHANGELOG entry per review (plan scopes this to 8 files, no CHANGELOG) (57c49a0)
- Add CHANGELOG entry for removed /ui/-only Go code (d8df094)
- Point shots paging comments/tests at GetPage after GetRecent removal (50953e8)
- Remove shots.ComputeGrindAdvice and GetRecent/GetRecentTrash dead code (00b40b4)
- Remove machines/orders validators only the removed /ui/ pages called (af6562e)
- Merge pull request #1284 from mxkissnr/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (a86c023)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (64702be)
- Merge pull request #1283 from mxkissnr/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (1ea0b50)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (41a495e)
- Revert the CHANGELOG entry for the templ toolchain removal (6a3e24c)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (98b550f)
- Merge pull request #1282 from mxkissnr/cleanup/1200-workflows-drop-templ (10c5d9e)
- Add CHANGELOG entry for the templ toolchain removal (20e5e1e)
- Remove the dead templ toolchain and /ui/ docs (4f7bd34)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (ea03b9b)
- Revert the CHANGELOG entry (0e9957b)
- Drop the templ codegen steps from CI (5f16d2e)
- Add CHANGELOG entry; note main.go and README scope (b9a4a8f)
- Merge pull request #1281 from mxkissnr/ppops/1270-c1-port-viteconfigjs-and-1790872696 (16f933b)
- Remove the orphaned orders-update SSE event and HTML payload (4a9a464)
- Remove the orphaned orders OnQueueChanged hook (7380d12)
- Merge branch 'dev' into ppops/1270-c1-port-viteconfigjs-and-1790872696 (3db1cc2)
- Merge pull request #1280 from mxkissnr/cleanup/1200-u2-delete-internal-web (8f7cc53)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1270-c1-port-viteconfigjs-and-1790872696 (ac0a257)
- Part of #1270: scope notes for the process review (no file changes) (4732d5c)
- Drop the templ generate step from the E2E harness (2dc4b2c)
- Delete the unused internal/web package (29ed82b)
- Part of #1270: drop the CHANGELOG hunk per review (2a77bd3)
- Part of #1270: changelog the config port; scope #1200 U1 files out (26fc3d2)
- Part of #1270: declare node:fs cpSync/existsSync for the ported vite config (9b74dbe)
- Part of #1270: lint ported build configs and update references (b3d1324)
- Part of #1270: port vite.config.js and vitest.config.js to TypeScript (6aaec28)
- Merge pull request #1279 from mxkissnr/ppops/1200-part-1-u1-stop-serving-th-1790872003 (c6648c3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u1-stop-serving-th-1790872003 (26c6091)
- Part of #1200: update the smoke checks and changelog for the removed /ui/ pages (88bffdb)
- Part of #1200: correct the webapp route comments now that /ui/ is gone (bad046b)
- Part of #1200: stop serving the frozen /ui/ templ pages (ae7aed3)
- Merge pull request #1278 from mxkissnr/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (24d9e95)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (d9b6e91)
- Merge pull request #1277 from mxkissnr/ppops/1267-kc1-uikiosk-redirects-to-1790870601 (13aa294)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (6dbb627)
- Part of #1267: document the rebuilt kiosk page (d157833)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc1-uikiosk-redirects-to-1790870601 (691e8e7)
- Merge pull request #1276 from mxkissnr/ppops/1267-kb-the-ordering-kiosk-as-1790869612 (a475ed0)
- Add /ui/kiosk redirect check to the smoke script (e7e4aa1)
- Part of #1267: keep the kiosk fix scoped to kiosk.css and its test (c0a1dcd)
- Assert the /ui/kiosk redirect in the ingress smoke test (3da617b)
- Redirect /ui/kiosk to the built kiosk page; drop the old standalone one (4510be7)
- Part of #1267: document why machines-settings.ts is out of scope for the kiosk fix (972d06a)
- Part of #1267: add CHANGELOG entry for the kiosk light-theme fix (c8720e9)
- Part of #1267: fix kiosk light-theme accent contrast and drink-grid sizing (467e69a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kb-the-ordering-kiosk-as-1790869612 (2ccbcb9)
- Part of #1267: document the plan's reused modules as out of scope (d754ae5)
- Part of #1267: read the kiosk theme without a useless reassignment (8b7fdd4)
- Merge pull request #1274 from mxkissnr/ppops/1273-c1-annotation-writes-merg-1790868790 (35beb72)
- Part of #1267: keep e-ink disabled buttons distinguishable (a92e69d)
- Part of #1267: kiosk helper tests, token-contrast path, CHANGELOG (31bb2d6)
- Part of #1267: move design tokens to tokens.css and port the kiosk page (23181e9)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1273-c1-annotation-writes-merg-1790868790 (9f74ade)
- Merge pull request #1275 from mxkissnr/ppops/1267-kt-kiosk-translation-keys-1790868950 (c795eba)
- Part of #1267: drop the CHANGELOG entry for the kiosk keys (0ea3c58)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1273-c1-annotation-writes-merg-1790868790 (b3511ce)
- Part of #1267: add CHANGELOG entry for the kiosk translation keys (48a0854)
- Part of #1273: note the library writeMu pattern as the lock donor (3355bce)
- Part of #1267: add kiosk translation keys in all 6 languages (f9630bb)
- Part of #1273: document annotate merge semantics in the API types (9b3c18e)
- Part of #1273: add annotation patch/merge tests (5d17018)
- Part of #1273: merge annotation patches instead of replacing (326a2e7)
- Merge pull request #1272 from mxkissnr/ppops/1267-ka-second-frontend-entry-1790867612 (4086f56)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-ka-second-frontend-entry-1790867612 (6882521)
- Merge pull request #1271 from mxkissnr/ppops/1270-a1-record-go--typescript-1790867144 (88cae83)
- Part of #1267: drop the CHANGELOG entry — build-only, not user-visible (ce75474)
- Part of #1267: add the CHANGELOG entry and record the three untouched plan files (ee8792f)
- Part of #1267: add the kiosk page and register it with Vite (58336de)
- Part of #1267: build kiosk.html as a second frontend entry point (15d573c)
- Part of #1270: allowlist entries are deferred ports, not files this slice changes (82b6331)
- Part of #1270: record the Go + TypeScript only rule and enforce it with an allowlist test (ab7ccb4)
- Merge pull request #1268 from mxkissnr/ppops/1200-p2c-drop-i18n-keys-and-op-1790865997 (148b1bb)
- Part of #1200: drop the CHANGELOG entry for this internal cleanup (38d0446)
- Part of #1200: note why go/cmd/server/main.go stays untouched (df67780)
- Part of #1200: drop the syncProgress field from the API description (2fee7a4)
- Part of #1200: drop the orphaned shot-import progress i18n keys (0983906)
- Merge pull request #1266 from mxkissnr/ppops/1200-p2b-remove-the-dead-front-1790798514 (8b4a2b0)
- Part of #1200: add the CHANGELOG entry and note the Go scope (fee68ab)
- Part of #1200: drop the polling half of the dead sync progress bar (30cc297)
- Merge branch 'dev' into ppops/1200-p2b-remove-the-dead-front-1790798514 (5d4f6e7)
- Merge pull request #1265 from mxkissnr/ppops/1200-p2a-remove-the-never-publ-1790798274 (541bbbe)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2b-remove-the-dead-front-1790798514 (6831e9f)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2a-remove-the-never-publ-1790798274 (d2d287b)
- Merge pull request #1264 from mxkissnr/ppops/1262-upgrade-typescript-to-603-1790798066 (362f2af)
- test: raise the style-css-parses scan budget above vitest default (Part of #1200) (7e0717f)
- Drop the CHANGELOG entry for the sync-cleanup slice (Part of #1200) (e529c3d)
- Part of #1102, for #1262: keep the style.css scan test under its timeout (a5e7fcd)
- Add the CHANGELOG note and document the Go scope for the sync-cleanup slice (Part of #1200) (ef550c4)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2a-remove-the-never-publ-1790798274 (00a5c67)
- Remove the dead frontend sync-event handlers and the legacy sync progress bar (Part of #1200) (d623319)
- Part of #1200: drop the CHANGELOG entry for the internal-only change (ca413fc)
- Part of #1102, for #1262 (d9caae8)
- Part of #1200: add CHANGELOG entry for the SSE sync event constant removal (ed61839)
- Part of #1200: remove the never-published SSE sync event constants (Go side) (cad1839)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1262-upgrade-typescript-to-603-1790798066 (0091dba)
- Merge pull request #1263 from mxkissnr/ppops/c4-remove-the-last-domain-type-1790797467 (dd3ce3a)
- Part of #1102, for #1262: drop the CHANGELOG entry (dev tooling only) (33f5211)
- Part of #1102, for #1262: add CHANGELOG entry for the TypeScript 6 upgrade (9f7f08e)
- Part of #1102, for #1262: upgrade TypeScript 5.9.3 -> 6.0.3 (0aeebe3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c4-remove-the-last-domain-type-1790797467 (8b6c216)
- changelog: drop the cast-cleanup note to match the plan (Part of #1102) (1922a53)
- changelog: note the last unknown-cast cleanups (Part of #1102) (0ff15c2)
- Merge pull request #1261 from mxkissnr/ppops/d1-update-claudemd-and-docs-fo-1790796520 (3a52cb7)
- views: type bean lookups with the API Bean; drop the timer cast (Part of #1102) (7c4868f)
- shots: drop as-unknown-as casts in the library lookup and annotation save (Part of #1102) (7bae91e)
- state: type machine power state and registry with the API shapes (Part of #1102) (93752f6)
- docs: plan-named whats-new.ts needs no edit; DOCS references already point at it (004418e)
- Merge branch 'dev' into ppops/d1-update-claudemd-and-docs-fo-1790796520 (674de86)
- Merge pull request #1260 from mxkissnr/ppops/c3-remove-as-unknown-as-casts-1790796004 (7c39e4a)
- Part of #1102 (668bc47)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/d1-update-claudemd-and-docs-fo-1790796520 (357ac32)
- docs: point the last five frontend `.js` references at their `.ts` files (237d033)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c3-remove-as-unknown-as-casts-1790796004 (66567fa)
- Merge pull request #1259 from mxkissnr/ppops/x1-break-the-machines-settings-1790796012 (22f31dd)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/d1-update-claudemd-and-docs-fo-1790796520 (88fd143)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c3-remove-as-unknown-as-casts-1790796004 (403c7a0)
- docs: spell out the service-worker path in the frontend bullet (27d3068)
- changelog: drop internal cast-cleanup entry (Part of #1102) (683c4b5)
- docs: name the service worker by its real source path in CLAUDE.md (9daeaad)
- Merge branch 'dev' into ppops/x1-break-the-machines-settings-1790796012 (eef6de5)
- docs: align CLAUDE.md and CONTRIBUTING.md with the TypeScript frontend (e0499cb)
- Merge pull request #1258 from mxkissnr/ppops/1104-l1-eslint-error-rule-for-1790794057 (ff5363a)
- docs: add CHANGELOG entry for the cast cleanup (Part of #1102) (b1f25c3)
- views: drop redundant calcBrewRatio argument cast in dialin-wizard (Part of #1102) (8509400)
- views: drop remaining as-unknown-as casts in wizard/shot helpers (Part of #1102) (8accb20)
- library: drop as-unknown-as casts from bags/import/milk/recipes (Part of #1102) (09c7adc)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/x1-break-the-machines-settings-1790796012 (514ded4)
- #1102 X1: CHANGELOG entry for the import-cycle fix (Part of #1102) (5d67f09)
- Merge branch 'dev' into ppops/1104-l1-eslint-error-rule-for-1790794057 (1023064)
- Merge pull request #1257 from mxkissnr/ppops/1105-n6-fix-the-last-five-src-1790795382 (7d31b59)
- #1102 X1: break machines-settings -> status -> setup-wizard import cycle (Part of #1102) (f6173d1)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1104-l1-eslint-error-rule-for-1790794057 (186292f)
- #1104 L1: cover the sink shapes the review named in the fixture (69622d6)
- #1105 N6: add the CHANGELOG entry for the indexed-access slice (Part of #1105) (d07206a)
- #1105 N6: enable noUncheckedIndexedAccess in tsconfig (Part of #1105) (2b39772)
- Merge branch 'dev' into ppops/1105-n6-fix-the-last-five-src-1790795382 (5924afb)
- #1105 N6: noUncheckedIndexedAccess in library and shots/annotation (Part of #1105) (1785eb6)
- #1105 N6: noUncheckedIndexedAccess in constants/image-crop/machines-settings (Part of #1105) (1dea030)
- Merge pull request #1256 from mxkissnr/ppops/1105-t4-nouncheckedindexedacce-1790793550 (1c162be)
- #1104 L1: fix the html-sink test's marker matching and simplify the rule (4a543d1)
- Merge branch 'dev' into ppops/1105-t4-nouncheckedindexedacce-1790793550 (d2c0ed3)
- Merge pull request #1255 from mxkissnr/ppops/1105-t5-nouncheckedindexedacce-1790793612 (6e01e85)
- #1104 L1: lint the fixture through the real ESLint config in the rule test (fc3ced3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t5-nouncheckedindexedacce-1790793612 (c6ad603)
- Merge pull request #1254 from mxkissnr/ppops/1105-t3-nouncheckedindexedacce-1790793305 (f373320)
- #1104 L1: declare node:module in the test builtins shim (bc6238a)
- #1104 L1: load the test's TS parser without a static dependency edge (4d88ca1)
- #1104 L1: add the typed html-sink lint rule test and fixture (bdaa7f4)
- #1104 L1: type-check the Html brand at innerHTML sinks instead of matching syntax (efe8c04)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t3-nouncheckedindexedacce-1790793305 (79cf689)
- Merge pull request #1253 from mxkissnr/ppops/1105-t2-nouncheckedindexedacce-1790793079 (f3b8013)
- #1104 L1: add CHANGELOG entry for the innerHTML lint rule (4ae4961)
- #1104 L1: reject unescaped innerHTML/outerHTML/insertAdjacentHTML in ESLint (f03d48e)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t2-nouncheckedindexedacce-1790793079 (cc259c4)
- Merge pull request #1252 from mxkissnr/ppops/1105-t1-nouncheckedindexedacce-1790792858 (3ee9bbf)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t4-nouncheckedindexedacce-1790793550 (1a52689)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t5-nouncheckedindexedacce-1790793612 (cf653c4)
- Merge branch 'dev' into ppops/1105-t1-nouncheckedindexedacce-1790792858 (f1c3f60)
- #1105 N5: noUncheckedIndexedAccess in the last seven small src files… (#1251) (5dd0cd2)
- #1105 T5: noUncheckedIndexedAccess in the last four test files (Part of #1105) (8a159c8)
- #1105 T4: noUncheckedIndexedAccess in the remaining tiny test files (Part of #1105) (1d095c0)
- #1105 T4: noUncheckedIndexedAccess in tiny test files (Part of #1105) (e4f6aaa)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t3-nouncheckedindexedacce-1790793305 (29a2e87)
- #1105 T3: noUncheckedIndexedAccess in eight small test files (d00635e)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t1-nouncheckedindexedacce-1790792858 (05d197c)
- #1105 N4: noUncheckedIndexedAccess in eight small src files (Part of… (#1250) (85d4d0b)
- Part of #1105: guard indexed access in remaining four mid-size test files (e4bd5a0)
- Part of #1105: guard indexed access in four mid-size test files (31c2892)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t1-nouncheckedindexedacce-1790792858 (32233b3)
- Part of #1105: noUncheckedIndexedAccess in the other four test files (T1) (0db1daf)
- Part of #1105: noUncheckedIndexedAccess in four test files (T1) (b6b9ba0)
- #1105 N3: noUncheckedIndexedAccess in image-crop, grind, score, shots,… (#1249) (96e6457)
- #1104 V6: Html branding in library.ts and annotation.ts, drop… (#1248) (5ffb5d5)
- #1103 S5: sync dev, fix type error, open PR (Part of #1103) (#1247) (bf19e9e)
- #1104 V5: Html branding in shots/index, main and i18n (Part of #1104) (#1246) (a87f36c)
- #1104 V4: Html branding in the analytics view (#1245) (88699c0)
- #1104 V3: Html branding in orders, dial-in wizard and machine settings (#1244) (30db2d2)
- Add v3.2.0 What's New entry and test that it tracks the release version (#1243) (3c82054)
- #1104 V2: Html branding in the remaining small views (Part of #1104) (#1242) (e8d8078)
- #1104 V1: Html branding in library sub-views and profile editors (#1238) (eabd387)
- TS cleanup C1: remove avoidable as-unknown-as casts (Part of #1105) (#1237) (44a98c7)
- chore(ts): drop avoidable "as unknown as" casts in library/live/shot-defaults (#1235) (bae9b83)
- chore: brand innerHTML assignments in components/ with Html (first slice) (#1236) (abbfceb)
- Show the selected machine's on/off state in the top bar icon (#1234) (b4df058)
- main.ts TS slice M2: type-checked lint for main.ts, CHANGELOG, open PR… (#1233) (cfa12ff)
- OpenAPI route contract test without reflect/unsafe (Part of #1103,… (#1232) (e40f6fe)
- TypeScript migration: port the coffee library view (library.js) to TS (#1231) (f5eb784)
- Merge pull request #1229 from mxkissnr/feat/exact-optional-props-1105 (592c933)
- Merge pull request #1228 from mxkissnr/feat/library-tests-ts-1133 (2a4af18)
- Enable exactOptionalPropertyTypes in tsconfig (9d7edf0)
- test: convert five library Vitest files to TypeScript (24d8be3)
- Merge pull request #1204 from mxkissnr/renovate/go-dependencies (7ff4c1a)
- fix(deps): update go-dependencies (b576fe4)
- Merge pull request #1227 from mxkissnr/ppops/typescript-migration-port-view-1790694615 (962293b)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790694615 (8ab14ac)
- Merge pull request #1226 from mxkissnr/ppops/bean-dropdown-uses-server-rema-1790694819 (c6fae44)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790694615 (9925e3a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/bean-dropdown-uses-server-rema-1790694819 (6c18bed)
- Merge pull request #1224 from mxkissnr/ppops/typescript-migration-port-view-1790693843 (2be30e2)
- fix: drop unnecessary non-null assertions in the GaggiMate editor handler (1efa866)
- fix: annotate the GaggiMate phase transition fallback for strict tsc (6b2a14a)
- refactor: finish the GaggiMate profile editor TypeScript port; escape machine values (a286217)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790693843 (5dd096a)
- refactor: port the GaggiMate profile editor view to TypeScript (WIP) (22c6927)
- test: cover bean picker classification from server remainingG (#1225) (a53acbc)
- fix: bean dropdown uses the server-computed remaining stock (#1225) (ddbea3c)
- Merge pull request #1223 from mxkissnr/ppops/port-1122-bean-bag-queue (26410a1)
- docs: note why the plan's reference paths are unchanged by the live port (1f6137d)
- test: drop redundant assertions and async-without-await in the live port (342807c)
- test: type the live chart callbacks and mocks for strict tsc (5b7e9cc)
- test: port the live view and its five tests to TypeScript (dd945c1)
- revert: drop CHANGELOG entry for the internal types regeneration (#1122) (afd4a3f)
- docs: add CHANGELOG entry for the bean bag queue API types fix (#1122) (35704af)
- fix: regenerate schema.gen.ts for ThawPortionInput (#1122) (0a1ad21)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/port-1122-bean-bag-queue (68d2246)
- docs: record the bean bag queue and describe it in the library docs (e579db9)
- refactor: type the bag and reorder API from the generated spec (f595ecf)
- test: assert the newer profile body survives a stale ReplaceRemoteID (c46e079)
- fix: persist the profile remote id on create and share the per-machine lock (08b9925)
- fix: type the offline-save response in the profile editor (09e925f)
- fix: serialize concurrent profile pushes per machine, guard against lost updates (e4ddf03)
- fix: remove bean-bag-queue fields accidentally pulled into openapi.yaml (414e2b6)
- fix: bound live profile fetches so the offline cache fallback isn't starved by a hung DNS lookup (055833b)
- feat: save machine profiles locally (44e8a92)
- fix: reject unknown bag ids on reorder with 400 and test the queue (90648d1)
- test: pin bean remaining with one shared Go/JS fixture (93ecf55)
- fix: wire the Past bags toggle into the click dispatcher (91092ec)
- fix: address second review round on the bean bag queue port (9e348a9)
- fix: address review on the bean bag queue port (8545a24)
- Fix #1201: machine poll state per machine (#1221) (dcd3ec2)
- chore: record the #1122 bean bag queue port and add its CHANGELOG entry (15d3e6b)
- fix: address bean-bag-queue review — remaining consistency, reorder validation, newBag sync (328c1e7)
- fix: use typed API for bag PUT/reorder/toggle-active, fix gofmt and race-condition lint findings (aeeb229)
- fix: validateBagFloatField rejected an explicit JSON null instead of clearing the field (01d6043)
- fix: register missing PUT /api/library/bean/{id}/bag/{bagId} route (0e9dd7f)
- fix: use a Dutch label for the live setup toggle in nl.ts (e7bc5da)
- docs: document the live shot setup panel and correct its CHANGELOG line (4df271e)
- chore: record the #1120 port provenance and address the process-gap flags (4ef3217)
- fix: limit the live shot setup draft to finished brews (6c1e00b)
- chore: type the ported live-shot-setup grinder helpers for annotation.ts (3cc2735)
- fix: address live-shot-setup review — machine-scoped shot pick, minimal payload, defaults-safe apply (ab477f9)
- fix: use typed annotateShot API, remove undefined apiFetch call (c3e3361)
- fix: add missing grinder select-with-other helpers (8a5c25d)
- docs: bring the post-v3.2.0 documentation to main (#1207) (4c14e9e)
- Release v3.2.0 (#1168) (a7f7d23)
- Merge pull request #1099 from mxkissnr/release/v3.1.0 (c1d687b)
- Remove duplicate test after main resync merge (b802758)
- Merge remote-tracking branch 'origin/main' into release/v3.1.0 (653ab03)
- Regenerate screenshots/dev-stats after What's New trim (ffdde8e)
- Trim in-app What's New to MAX_ENTRIES after adding v3.1.0 (027e33a)
- Release v3.1.0: bump version, retitle CHANGELOG, regenerate docs (c05bfde)
- chore(deps): update docker/build-push-action digest to c3c9e26 (#1092) (a8d4713)
- chore(deps): update docker/setup-buildx-action digest to f87e599 (#1093) (1e6f671)
- chore(deps): update docker/setup-qemu-action digest to 9901266 (#1094) (4a3bcfc)
- chore(deps): update dev-dependencies to v5.0.1 (#1095) (85e3393)
- fix(deps): update module modernc.org/sqlite to v1.59.0 (#1096) (d66b986)
- chore(deps): update actions/github-script action to v9 (#1097) (5a727f5)
- fix(ui): name the firmware component in the update progress label (#1088) (0b34d57)
- ci: close issues referenced by PRs merged into dev (#1089) (dd9b5c7)
- fix: record the AppArmor profile's completed complain-mode validation (#1084) (45903c0)
- fix: describe the AppArmor profile as shipped and unvalidated (#1078) (8da0af6)
- chore: ignore .graphify_root symlink (#1082) (162c03b)
- build(frontend): bundle the SPA from Go with esbuild, drop the Node stage (#1080) (01137df)
- fix(deps): update go-dependencies (#1069) (d52e508)
- Migrate off deprecated nhooyr.io/websocket to coder/websocket (#1076) (cd61de7)
- Add per-route rate limits to GET /api/backup and image uploads (#1075) (4887d2c)
- fix: correct false claim in Go builder Dockerfile comment (#1074) (bc238b2)
- fix: guard SSRF-exposed HTTP clients, fix dev-only route gate, pin builder digest (#1072) (820aabd)
- Release v3.0.2 (#1041) (#1073) (69a71e0)
- fix: allow explicitly clearing a stored MQTT broker password (#1071) (4c00850)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1064) (ef95881)
- chore(deps): update github/codeql-action digest to b96794f (#1065) (4669f33)
- chore(deps): update alpine docker tag to v3.24 (#1066) (9bd77bd)
- chore(deps): update golang docker tag to v1.27 (#1068) (15a1ff9)
- chore(deps): lock file maintenance (#1070) (ac76a9d)
- chore(deps): update dependency vite to v8.3.0 (#1067) (54c2504)
- Escape world-map tooltip names and consolidate HTML-escaping helpers (#1059) (dd66853)
- Move Gaggiuino firmware update status/trigger onto the machines list row (#1047) (b537d5d)
- Add Gaggiuino firmware update UI and release-channel selector (#1045) (e6501ff)
- fix(go): log and fast-retry a silent firmware-release match miss (#1043) (4929e47)
- Release v3.0.2 (#1041) (d63a22f)
- docs: "app" terminology, trimmed armv7 note, README screenshot grid, machine valve fields (#1040) (7fe9efa)
- fix: machine firmware check degrades gracefully when GitHub is unreachable (#1038) (d0b2d59)
- Merge remote-tracking branch 'origin/main' into dev (efe5659)
- Release v3.0.1 (#1036) (fe6fa8b)
- Fix README screenshots, bump to Node 24, dev-stats SVG charts (#1035) (7a784bc)
- Resync dev with main after v3.0.0 release (de04591)
- Merge pull request #1030 from mxkissnr/release/v3.0.0 (4aabcf4)
- Release v3.0.0 (5c34e3e)
- Remove the legacy Node.js backend (Go-only for 3.0.0) (#1029) (ff18bc3)
- Merge pull request #1026 from mxkissnr/cutover/977-go-backend-flip (137ea62)
- Fix 7th round of code review findings on #977 backend cutover (9e07ccf)
- Fix 6th round of code review findings on #977 backend cutover (2243be0)
- Fix 5th round of code review findings on #977 backend cutover (df79ef0)
- Fix code review findings on #977 backend cutover (chown handling, config dedup) (4th review pass) (77efdec)
- Finish 3rd review-pass fixes (previous commit missed the modified files) (3fb6183)
- Atomic marker-based DB backup, cache registry debug check, drop dead go/ files (3rd review pass) (74729d4)
- Multi-arch docker-smoke, needs:go-test, required-checks fix (2nd review pass) (bdaf173)
- Fix code review findings on #977 backend cutover (WAL backup, CI smoke test, dedup) (fb9fdb2)
- Wire debug_logging, delete obsolete Go CI workflows, harden AppArmor notice (#977 follow-up) (4d463fa)
- Cutover production image to the Go backend (#977) (2d1c4a5)
- Merge pull request #1025 from mxkissnr/fix/1024-worldmap-light-theme (e7a79db)
- fix: resolve bean-label text-outline halo from theme too (484185e)
- fix: resolve world map colors from the active theme instead of dark literals (b297e39)
- Merge pull request #1023 from mxkissnr/fix/1021-accent-ink-contrast-audit (4cf4a1a)
- fix: sync DOCS.md wording, trim verbose CHANGELOG entry, drop redundant accent apply call (8dc5787)
- fix: light-theme --accent-ink contrast audit for the 8 THEME_PRESETS (ca7e56b)
- Merge pull request #1022 from mxkissnr/feat/1019-unify-accent-theme-presets (8f1ddb8)
- fix: remove dead unreachable-accent-clear branch in applyActiveMachineAccentTheme (74a1aed)
- feat: unify accent theme picker with the 8 named machine theme presets (fc52b49)
- fix: theme toggle active state + add Auto (system) option (#1020) (d3162a6)
- fix: detect mid-session SSE staleness, not just first-connect failure (#1017) (f1aa5fb)
- Merge pull request #1015 from mxkissnr/chore/go-preview-trigger-dev (3e2b654)
- chore(ci): trigger go-preview-publish from dev instead of go-migration (188f3f3)
- Merge pull request #1014 from mxkissnr/fix/codeql-alerts-94-95-96-98-100 (feebc6f)
- fix: resolve 5 pre-existing CodeQL alerts (#94, #95, #96, #98, #100) (4757b31)
- Merge pull request #1012 from mxkissnr/sync/dev-into-go-migration-0907 (7aae0f0)
- Merge remote-tracking branch 'origin/dev' into sync/dev-into-go-migration-0907 (6ae208b)
- docs: fix outdated 'Install via HACS' wording for bundled cards (#1008) (2b62d07)
- fix: resync package-lock.json to fix npm ci in CI (#1010) (b220306)
- chore(deps): lock file maintenance (#1006) (71cc1da)
- chore(deps): update dev-dependencies to v5 (#1005) (6fd7683)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1003) (3a1e763)
- chore(deps): update dev-dependencies (#1004) (2bd7a90)
- Feature/gaggimate profile editor (#996) (d05f594)
- docs(go): preserve SQLite driver spike decision doc (#958) (#1002) (d4d51cc)
- Security audit #977 round 3 follow-up: govulncheck gate (#998) + dedicated rate limits (#999) (#1001) (2f813cb)
- fix(go): security audit #977 round 3 — DB guard, toolchain pin, Docker digests (#1000) (3fb92a6)
- fix(go): GaggiMate parser hardening — index.bin cap, sampleSize floor, panic recovery (#994) (64b7285)
- fix(go): SSRF hardening round — reconnect revalidation, DNS-rebinding pin, MQTT guard, registry-facade doc (#990) (f5e8599)
- docs: fix uneven screenshot grid in README (#985) (d193d9a)
- docs: fix uneven screenshot grid in README (bda1c8f)
- feat(go): surface descale operation mode as isDescaling in MachineStatus/SSE (#984) (a2f5346)
- Revert "fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing" (51343bc)
- fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing (76afac3)
- style: gofmt four files flagged by CI (553cfaf)
- Merge branch 'mxkissnr:go-migration' into go-migration (9cff22a)
- fix(go): scale card-render pool with GOMAXPROCS instead of fixed size 2 (#982) (01777ab)
- docs(readme): update GaggiMate feature row — water sensor, weight label (e743923)
- fix: stop achievement re-evaluation storm from hanging bulk restore (#979) (7747a8f)
- docs: update GaggiMate capabilities — water sensor, weight label (c0af6dc)
- fix(ui): hide Live-Verbindung settings card for GaggiMate (3748026)
- perf(sidebar): debounce shot search input (#976) (117afd3)
- perf(sidebar): debounce shot search input (#975) (8f98c63)
- ci(go-preview): rebuild image on any non-doc push to go-migration (#974) (973367d)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (#972) (51ab6a3)
- perf(go): throttle sidebar rebuild during background shot-meta walk (#969) (#971) (0792d7a)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (6087de8)
- fix(ui): distinguish real vs estimated weight in shot chart (e33f12d)
- feat(ui): add water sensor setting and idle water level display (e6f17c0)
- fix(go/system): gate GaggiMate wl field on has_water_sensor (e116bbe)
- feat(go/machines): add has_water_sensor flag to machine model (5afc8e7)
- feat(go/machines): add GaggiMate binary shot-history sync (0fd094d)
- fix(go): report shots present in the streamed zip restore preview (#968) (d6c5b08)
- fix: build annotation library <select>s via DOM API, not innerHTML (#966) (801ca0b)
- feat: progress bars for backup/restore and dev-channel DB transfers (#960) (#965) (e3e6a67)
- feat(go): optimize stored entity images — downscale, strip EXIF, thumbnails (#961) (#964) (2ac18ec)
- ci: run the Go gate on pull requests, not just go-migration pushes (7f240f7)
- perf(go): streaming + atomic backup import, transactional structured restore (#959) (#963) (b313997)
- ci: CodeQL Go leg uses autobuild (no build-mode: none for Go) (8883f20)
- ci: add Go to the CodeQL language matrix (1c65cdb)
- perf(go): shrink warm RSS — resvg pool 3->2 + GOMEMLIMIT (#956) (23bee3b)
- feat: keyset-paginated GET /api/shots + lazy curve loading (#957) (#962) (e16c5cc)
- perf(go): gate the achievements full-context scan behind a change fingerprint (#956) (b2bc4bb)
- perf(go): concurrent WAL reader pool for SQLite, stop head-of-line blocking (#956) (e395706)
- fix: dispatch GaggiMate default machine live poll + sync by adapter type (#955) (40570ce)
- fix(go): match null-in-series scoring to the map path + keep resvg slots warm on render error (#951) (cf5c31e)
- feat(go): persistent GaggiMate live client, stop the per-tick WS hammer (#952) (29793ba)
- feat(go): port the automatic shot-sync triggers (#953) (92c1c2e)
- fix(go): coalesce buffered live-snapshot SSE frames on a slow consumer (#901) (6052714)
- test(bench): harden the Node-vs-Go harness against rate limiting + SSE false alarms (#951) (d707d7c)
- perf(go): fold grinder wear in one shot scan for GET /api/library (#951) (240356a)
- perf(go): pool warm resvg contexts for the share card (#951) (58bd8c6)
- perf(go): keep /shots.json datapoints raw + goccy encoder (#951) (54e7a01)
- test(go): add a live Node-vs-Go performance benchmark harness (#951) (ceacab5)
- fix(go): accept URL-safe HA ingress tokens in the path-prefix verdict (#901) (ff23165)
- feat(go): add an HA-ingress self-diagnostic to internal/debug (#901) (5d4c5d6)
- Merge remote-tracking branch 'origin/dev' into go-migration (f06313c)
- docs+ci: add PR guidelines and mandatory AI assistance disclosure (#950) (1a29543)
- refactor(go): extract buildApp + add an HA-ingress smoke test (#901) (af85e68)
- test(go): Node-vs-Go route-parity check, wired into CI (#901) (1f92bdd)
- test(go): extend Phase-2 contract-test coverage (#901) (2b2da64)
- feat(go): port the debug routes (#901) (2cd65b0)
- feat(go): port the share-card PNG renderer (#901) (2392282)
- feat(go): port the MQTT live-data transport (#901) (96d229b)
- feat(go): port the bean-import domain (#901) (f71e0cd)
- feat(go): port the achievements ("stamp card") domain (#901) (4a20791)
- feat(go): port geocodeBean + the trivial system/machine-control routes (#901) (3757898)
- build(go): add frontend build stage to the Docker image and Makefile (#901) (01c5bcf)
- feat(go): serve the Vite SPA from the binary, move templ pages under /ui/ (#901) (721491a)
- feat(go): port BREW_AUTO auto-stop, live idle stats + steam/flush states, milk restock (#901) (d9eb10f)
- Merge remote-tracking branch 'origin/dev' into go-migration (803b1b7)
- chore: hold Node v24 bump, announce armv7 deprecation (#945) (626e021)
- chore(deps): lock file maintenance (#938) (5c5dff5)
- fix(deps): update dependency zod to v4.5.4 (#936) (0440922)
- fix: audit follow-up — secret-safe gitignore, ready-by scope comment, coverage thresholds (#943) (94d75e5)
- Merge pull request #935 from mxkissnr/release/v2.36.1 (f76c652)
- Merge origin/main into release/v2.36.1 (0b53f90)
- release: v2.36.1 — bean/milk stock fixes, exhausted bean picker, dark-theme autofill (b1fcd35)
- fix: keep exhausted beans selectable in the shot annotator (#934) (95d689c)
- fix: correcting bean/milk stock now sets the actual amount, not an overwrite (#932) (dcbf4f4)
- chore(deps): lock file maintenance (#926) (e128003)
- chore(deps): update node.js to 83f487e (#923) (4e28a75)
- chore(deps): update dependency js-yaml to v5.4.1 (#925) (dc689f6)
- chore(deps): update github/codeql-action digest to cdf488f (#927) (ad844c5)
- fix(deps): update dependency axios to v1.20.0 (#928) (7e0926d)
- chore(config): migrate config renovate.json (#929) (ccc5ab6)
- chore(deps): update dependency eslint to v10.9.1 (#924) (ab524e5)
- fix: harden .lib-item-sub against WebView text-overflow ellipsis failures (#920) (6579ba6)
- fix: neutralize browser autofill white background on dark-theme inputs (#922) (0fe8e61)
- fix(go): deterministic tiebreak for comparative grind-advice bucket selection (#901) (3b0a488)
- fix(go): wire orders-update SSE publish onto the REST API's Service instance too (#901) (6d8de01)
- fix(go): reject null in boiler settings numeric fields (#901) (e0c06df)
- docs(go): update README Status/Frontend sections for this round's four packages (#901) (fd9f7d3)
- feat(go): A/B compare mode, ghost-curve overlay, score-delta chip, comparative grind-advice panel on shot detail (#901) (64a9d0e)
- feat(go): port calcComparativeGrindAdvice as internal/shots.ComputeComparativeGrindAdvice (#901) (6dfe07b)
- feat(go): real SSE live-update for the Orders queue, replacing 10s polling (#901) (15fecf2)
- feat(go): make boiler/system Settings editable with real field-level validation (#901) (3a96082)
- feat(go): freshness/firmware/ordered-by badges on the Shots list (#901) (fdacd83)
- feat(go): full Edit UI for Library and Machines pages (#901) (dbaa06f)
- refactor(go): extract library/machine PUT handlers into exported update.go service functions (#901) (54822b9)
- docs: add CHANGELOG entries for napi-rs/canvas and codeql-action bumps (#910, #909) (c946458)
- chore(deps): update github/codeql-action digest to db488dd (#909) (7581a72)
- chore(deps): update dependency @napi-rs/canvas to v1.0.8 (#910) (4722d81)
- Merge pull request #919 from mxkissnr/release/v2.36.0 (aafe7bd)
- Release v2.36.0: idle Live stats, steam/flush live states, docs/screenshots/dev-stats refresh (2be925b)
- Merge pull request #918 from mxkissnr/fix/913-live-catch-unreachable (9a680fb)
- Merge dev into fix/913-live-catch-unreachable (393d8dc)
- Merge pull request #917 from mxkissnr/fix/915-bean-picker-exhausted-stock (163d2f1)
- Merge dev into fix/915-bean-picker-exhausted-stock (3f6c553)
- Merge pull request #916 from mxkissnr/fix/914-mobile-power-button (5a536b5)
- fix: clear stale live data on a network-level fetch failure (d9b6aee)
- fix: hide exhausted beans from the shot-annotation bean picker (2f3d6ca)
- fix: add mobile topbar power toggle (#railPowerBtn) (c097fc7)
- feat: Live tab idle machine stats + steam/flush live states (#908) (07f778b)
- chore(deps): update dev-dependencies (#911) (57766c1)
- fix: end the live brew immediately on BREW_AUTO auto-stop (#907) (a4ed788)
- feat(go): Shots master-detail view with metrics, verdict, and chart (6bc68bb)
- fix(go): correct dangling README cross-reference in layout.templ (9a0bb7a)
- feat(go): fixed left icon sidebar replaces the top-tab menu (e383dd2)
- fix(go): correct README's stale Library/Settings "read-only" claims (#901) (ee08d44)
- feat(go): verdict-first default-machine status on the Machines page (#901) (5b0f644)
- feat(go): verdict-first due/soon/ok summary on the Maintenance page (#901) (f8a0ef9)
- feat(go): stock bars for Beans/Milks on the Library pages (#901) (8b0dd20)
- fix(go): restore styled htmx error fragments with a generic class (38d17bf)
- feat(go): Verdict header for Shots list + read-only tone for Settings (#901) (532a855)
- feat(go): port Instrument design-token system onto templ frontend (#901) (740ae98)
- fix(go): address code-review findings on Settings/Library/Machines forms (#901) (0bd9aad)
- feat(go): Create/Edit forms for Library, Machines, and all 5 Settings categories (#901) (35afcbc)
- fix(go): raise GET /api/token rate limit for genuine Ingress callers (#901) (fda1212)
- fix(go): X-Frame-Options DENY -> SAMEORIGIN, blocked HA sidebar panel embed (02affd9)
- fix(go): make every template href/src/hx-* path Ingress-safe (#901) (290dcfe)
- Merge pull request #902 from mxkissnr/dev (c116c3b)
- fix: revert Docker base image from node:24-slim to node:22-slim, restoring armv7 support (490ad6b)
- Merge main into dev: resolve release v2.35.0 conflicts (5120716)
- Release v2.35.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (118a9aa)
- chore(deps): update docker/setup-buildx-action digest to 37fe631 (#892) (ac2605c)
- chore(deps): update node.js to v24 (#900) (896641b)
- chore(deps): update node.js to d649c27 (#894) (e56db27)
- chore(deps): update github/codeql-action digest to ff2f1c6 (#893) (55cc5f4)
- chore(deps): update dependency node to v24 (#898) (e4d96a4)
- chore(deps): update dependency js-yaml to v5.3.0 (#897) (15f1a9f)
- chore(deps): update dev-dependencies (#896) (b535114)
- chore(deps): update dependency @napi-rs/canvas to v1.0.7 (#895) (8aae389)
- chore: bump version only at release time, not per dev commit (#891) (f443bb8)
- fix: RGB easter egg rotates the icon's own colour, clip topbar icon, floor bean stock display at 0 (#889) (2ec0976)
- fix: correct stale dependency-review-action version comment (#884) (939f036)
- chore: consolidate test.yaml and version-release-check.yaml (#881) (0e37101)
- chore: add job timeout, retry-wrap the Playwright Chromium install step (#883) (e11907a)
- fix: put Renovate config on main with baseBranches: dev (#879) (1a51367)
- chore: switch from Dependabot to Renovate (#876) (f61619e)
- Share card: band-system stats grid and corrected chart phase tint (#874) (abb62ce)
- fix: split Bohne & Mühle into two separate recipe cards (#872) (8ec7a2c)
- fix: replace ice-cube grid icon with a geometric snowflake (#870) (be67055)
- fix: drop basket/puck screen from shot detail bean/grinder line (#868) (5c90d6d)
- fix: move shot score between title and hero photo on mobile (#866) (b99d6f0)
- feat: show the shot hero photo on mobile instead of the tiny thumb (#864) (35b8a56)
- fix: push #main/#sidebar down below the dev-build banner on mobile (#862) (fbc2656)
- fix: wrap Coffee Library action buttons instead of overflowing off-screen on mobile (#860) (1cbcd4e)
- feat: show a visible paused-age badge on frozen coffee portions (#856) (#857) (21c444f)
- chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#854) (296bc46)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#853) (fd5ad8d)
- fix: shot hero photo panel renders as a circle again (ba2e14d)
- Add shot detail hero photo panel and split puck screen onto its own line (#852) (ecfd40a)
- fix: clip easter egg panel rainbow to icon, make colour uniform (#849) (2be28e0)
- fix: dedupe topbar machine icon, fix rainbow coverage (#847) (c3b958a)
- Remove redundant verdictSubline duplicating topTitle and beanGrinderVal (#844) (ddba421)
- style: render the steam knob black instead of chrome (#843) (0657e8e)
- fix: constrain topbar machine icon to 44px via ID specificity (#840) (865cf2c)
- Add animated machine icon as an ambient topbar widget + click easter egg (#837) (#838) (e2582f4)
- fix(docs): crop screenshots to view container instead of full viewport (#836) (4cbd9e9)
- chore: second empty commit for clean Gitea Actions guard verification (#834) (77c955e)
- chore: empty commit to verify Gitea Actions guard (#834) (86b3d31)
- fix: skip GitHub-only CI workflows on the local Gitea mirror (a0bc913)
- fix: migrate raw font-size:.85rem literals onto the type scale (#832) (#833) (0b64949)
- Reduce duplicate info on shot detail screen and sidebar (7426508)
- Close out #760: escape the one real gap the CodeQL false-positive audit surfaced (a183c79)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#828) (edabe36)
- chore(deps-dev): Bump globals (#827) (2908d82)
- Remove dead shot-count DOM lookups left over from the flap-board flattening (c28af70)
- Show last-used grind setting in the Library bean list (7e7cbc0)
- Merge pull request #826 from mxkissnr/release/v2.34.0 (dfb8342)
- Release v2.34.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (590e4f9)
- fix: flatten sidebar shot-count header from split-flap odometer to plain text (#823) (#825) (2754bce)
- Merge pull request #821 from mxkissnr/fix/820-chip-active-fill (b148878)
- Merge pull request #824 from mxkissnr/feat/822-static-machine-icon (4ea0e3d)
- Give static machine icons per-type geometry (Gaggiuino vs GaggiMate) (5a2326b)
- Convert three remaining filled-pill toggles to the bordered chip pattern (d6cc238)
- Merge pull request #819 from mxkissnr/fix/811-share-card-verdict (b0f3cb1)
- Merge pull request #818 from mxkissnr/fix/811-shots-view-boxes (98ae9cb)
- Share Card: score ring becomes typographic verdict, chart loses its box (6ec2f6d)
- Shots view: de-box the verdict line, grind-advice colors, sidebar avatar, topnav pill (581885d)
- Merge pull request #815 from mxkissnr/feat/811-instrument-tokens (8d37538)
- Catch the orders_types_saved sibling the icon sweep missed (550d94c)
- Replace the last text-glyph buttons and status glyphs with drawn icons (7108259)
- Add the missing CHANGELOG entry for the score-colour fix (f266d2d)
- Match the share card's score colour to the app's own rule (2febf53)
- Pull the share card onto the #811 tokens and always show an install code (357021e)
- Stop a comment from breaking the stylesheet, and guard the class (47fd1af)
- Add the stamp card view for the achievement catalogue (6e71ffd)
- Add achievement copy in six languages, and the tests that were missing (d73f9ad)
- Merge the chart theming work into the redesign branch (318ae9a)
- Wire the animated machine icon into the Live view (a851221)
- Add the achievements backend: schema, registry and event evaluation (2bac080)
- Add animated machine icon with live states (#811) (bbb98c3)
- Resolve chart and banner colours from the theme tokens (2e67197)
- Give the fill-styled buttons a themed surface (f091b87)
- Replace the shot view's tile walls and score ring with type (82aec2e)
- Replace the remaining emoji UI glyphs with drawn icons (03e0e3b)
- Regenerate the README screenshots for the new token layer (888d9f3)
- Make text on a semantic fill readable, and audit that direction (ee91032)
- docs: log the stylesheet token-application work in CHANGELOG (bde8f87)
- style: map padding/margin/gap onto the --sp spacing ladder (19bdfab)
- style: replace inline #52525b with the themed --gray-600 token (f9a13f3)
- style: collapse repeated font-family declarations to one inherited rule (fc1e7c3)
- style: border diet -- full borders only around clickable things (218d3a6)
- style: replace hardcoded #fff with themed role tokens (ba8236a)
- style: map font-size literals onto the --fs scale, drop uppercase labels (410c226)
- Move the token layer to cool graphite and fix the contrast failures under it (b5e665b)
- ci(dev-channel): retry the GHCR push once after a rate-limit failure (#810) (73129b9)
- Explain a closed direct port instead of showing a bare HTTP 401 (#808) (d882599)
- fix(dev-channel): sync options/schema into the dev manifest's config.yaml (#806) (8679840)
- Add expose_api_port option to close the token endpoint to the LAN (#804) (51faa32)
- fix: match X-Ingress-Path by prefix, not by pinned add-on slug (#802) (395c082)
- perf: lazy-load echarts/topojson-client/qrcode behind dynamic import() (#799) (f153ecb)
- test: add Playwright E2E smoke test on top of the screenshots harness (#798) (#800) (b5eb8a1)
- perf: split vendor libraries into separate chunks (#795) (#796) (8f13a79)
- fix: bundle Figtree locally instead of loading from fonts.bunny.net (#793) (#794) (c315be6)
- fix: resolve bag-scoped consumption with the same rule as remaining stock (#788) (#792) (6a66a9e)
- ci: sync apparmor.txt into the dev manifest repo (#790) (c9fa589)
- Add AppArmor profile for the add-on (needs complain-mode validation) (#787) (0deca1b)
- Hardening: bean-math parity test, apparmor.txt, coverage gate refresh, drop dead root lib/ (#786) (d58b239)
- chore: CI/build config hygiene — dependabot grouping, stale comment, dead root manifest (#781) (18e781e)
- fix: push LIVE_SNAPSHOT immediately on transport arrival, not just the 1s tick (df553bd)
- fix: remove redundant sidebar shot count, reorder flap counter before label (#777) (f3ba5a5)
- fix: theme swatch gradient clipping and overlapping sync-progress race (#774) (01d414f)
- chore: add local Docker smoke test for standalone install (#771) (3ba35c4)
- Bump the dev-dependencies group (#766) (6ae7f80)
- Bump better-sqlite3 from 13.0.2 to 13.0.3 in /gaggiuino-local-profiler (#767) (a7172b7)
- Bump express-rate-limit from 8.6.1 to 8.6.2 in /gaggiuino-local-profiler (#768) (023c0e1)
- Bump ws from 8.21.1 to 8.21.3 in /gaggiuino-local-profiler (#769) (1cd1856)
- feat: standalone Docker install support (Unraid, TrueNAS, HA Container) (#765) (6997c1c)
- Merge main into dev: resync after CHANGELOG duplicate-content fix (0d11f94)
- Merge pull request #763 from mxkissnr/fix/changelog-duplicate-content (db9263a)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (02092f3)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (0564055)
- Merge main into dev: resync after v2.32.0 release + CHANGELOG condense fix (3f5ad5d)
- Merge pull request #762 from mxkissnr/docs/760-changelog-condense-2.32.0 (4c25de9)
- docs: condense CHANGELOG.md's v2.32.0 entry, adopt short-entry convention (2a7219d)
- Merge pull request #761 from mxkissnr/fix/760-codeql-xss-suppression (d82845b)
- chore: add CodeQL in-source suppression comments for verified false positives (#760) (96c0834)
- Merge pull request #759 from mxkissnr/release/v2.32.0 (99a0593)
- fix: restore whats-new.js release history lost during dev-cycle squash (d4a1934)
- fix: use hostname parsing instead of substring match in GitHub API fetch stub (75c0453)
- release: v2.32.0 (8e5e12c)
- Fix syncInstallId() never actually firing on its first run (#758) (366f9ac)
- Merge pull request #756 from mxkissnr/feature/755-raw-db-import (801b4b7)
- Fix CodeQL type-confusion false positive in import-db route (b810356)
- Add raw database import counterpart to the dev-only DB export (6d93df2)
- Merge pull request #754 from mxkissnr/feature/753-machine-default-delete (8269a23)
- Allow changing the default machine and deleting any machine (76ede8d)
- Merge pull request #751 from mxkissnr/fix/750-wizard-install-id-reset (9249d8e)
- Fix setup wizard staying suppressed after an add-on data wipe (53984b8)
- Merge pull request #749 from mxkissnr/fix/748-wizard-test-connection-closes (67aa094)
- Fix setup wizard closing itself on Test connection, duplicate machine (#748) (dc796c0)
- Merge pull request #747 from mxkissnr/fix/746-wizard-trigger-empty-host (afd0656)
- Trim whats-new.js back to MAX_ENTRIES=8 (drop oldest, v2.27.3) (32d9574)
- Fix setup wizard never auto-opening on a real fresh install (#746) (a8c18e4)
- Merge pull request #745 from mxkissnr/feature/744-setup-wizard (e0338c8)
- Merge remote-tracking branch 'origin/dev' into feature/744-setup-wizard (b1c3cbd)
- Add guided first-run setup wizard (274e2de)
- Push Live view telemetry/preheat and shot counter over SSE (#743) (06bda45)
- Document multi-machine state invariant after third recurrence (823cb03)
- Try two SSE hardening techniques against HA Ingress buffering (#741) (0641e85)
- Fix SSE sync-progress still updating in blocks over HA Ingress (#739) (185fb51)
- Push shot-import progress over SSE, with automatic polling fallback (#737) (93c08ba)
- Fix machine settings follow-ups: keep test dialog open, fix stale shot count, catch backgrounded sync toasts (#734) (5e58da7)
- Fix machine setup UX follow-ups: sync only on explicit save, progress-bar layout, completion toast (#732) (8f719d0)
- Simplify machine test button to save-then-test, sync on every save, add import progress (#730) (657500b)
- Stop an out-of-range shot id from wedging default-machine sync forever (#720) (7f37676)
- Add "Save & test" combined action to the machine form (#728) (d4910f3)
- Trigger an immediate sync on reachability recovery and on machine-config save (#726) (a1aa12a)
- Add dev-channel-only raw SQLite DB export endpoint (#724) (adf12db)
- Skip permanently-missing (404) shot ids during backfill instead of aborting sync forever (#723) (2d3b95c)
- Merge main into dev: resync after v2.31.0 release + post-release CHANGELOG cleanup (93589b9)
- Allow an empty machine host, skip cleanly instead of a placeholder fallback (c049e11)
- Log raw /latest response body from the machine (a62b690)
- Log per-shot response time during backfill (e09da76)
- Add registry snapshot + full request tracing to debug logging (0a91814)
- Fix startup log's Machine URL line to read the registry, not raw options.json (7621f39)
- Show dev build tag in the startup log line (507adcf)
- Add periodic connectivity summary log for machine host (f5cdd56)
- Add debug-gated logging for sync 404s and brew-event flapping (db19341)
- Log options.json key set at startup for stale-schema diagnosis (#707) (24de8ea)
- ci: decouple dev manifest publish from armv7/aarch64 builds (6c92680)
- fix: suppress stable-release update banner on dev builds, show build id in dev banner (aaaf183)
- feat: expose each machine's theme in GET /api/status machines[] (954a40f)
- ci: build armv7 and aarch64 images for the dev channel too (81749ce)
- fix: getMachineUrl() always appends /api/shots regardless of input format (91077d0)
- fix: await loadLibrary() before loadData() to fix stale Basket/Puck Screen on first load (34f397c)
- fix: wire live pump-flow reading into the live-shot accumulator (24b1570)
- fix: bump nanoid to patch GHSA-2v37-7h3g-55p8 DoS vulnerability (4980db6)
- feat: deprecate machine_host/switch_entity add-on options (#662) (#697) (5297a84)
- docs: remove personal attribution from CHANGELOG entries (#696) (ae724be)
- docs: remove personal attribution from CHANGELOG entries (#695) (32ebc66)
- chore: firmware-check pagination + grinder-stats dedup (#673, #674) (#694) (d3c993a)
- Release v2.31.0 (41f6217)
- release: v2.31.0 (0ddc38d)
- fix: wire autocomplete onto the shot-defaults Grinder field (#692) (893849f)
- chore(dev): switch dev build version to a UTC timestamp (#690) (6fd52c3)
- fix: dev-banner overlay + wrong changelog path for GLP DEV updates (#688) (07f40c8)
- feat: on-duration status, edge-swipe drawer, dev-build banner, restore reload (#685) (1056bd1)
- refactor: consolidate resolveMachine()/requireSettingsProxySupport() into their canonical files (#680) (45f96f8)
- fix: allow same-origin camera access so the barcode/QR scanner works (#678) (f79ff6a)
- fix: add SIGTERM/SIGINT handler so add-on stop exits cleanly (#676) (0b59de4)
- docs: document dev-first branch workflow in CLAUDE.md (#672) (db0d708)
- Round 08-06: release-check retry, shot defaults, firmware version check, basket/puck-screen analytics (#669) (225da8a)
- Retry release-existence check to tolerate merge-to-publish gap (3d739e4)
- Merge pull request #664 from mxkissnr/release/v2.30.0 (1f51041)
- Use Array.isArray, not just Buffer.isBuffer, as the CodeQL barrier (#665) (788afc1)
- Add explicit type/format barriers for CodeQL false positives (#665) (e201f9c)
- Release v2.30.0 (93fec89)
- Retry the post-power-on sync a few times instead of a single attempt (#663) (8da82c7)
- Reconcile machine host/switch entity after backup restore (#661) (dbafc14)
- Add time to backup filenames, not just the date (8acdb2d)
- Clear backup modal passphrase fields on close, not just its bundle state (6f74993)
- Fix dev-9 regression: attribute-based file input selector broke on the new accept value (48d5c9e)
- Export backup as a real .zip instead of base64-embedding images in JSON (c2a6a9d)
- Fix Enter key in backup passphrase field; log skipped images in export (935c524)
- Back up shot photos too, by scanning the image directory instead of a hand-maintained entity list (1517cae)
- Show the dev-channel build tag next to the app version, on GLP DEV only (3435b47)
- Give the restore dry-run preview its own rate-limit budget (87700f6)
- Mirror the status dot's tooltip on the rail footer dot too (#655 follow-up) (8ab9be0)
- Fix status dot/Live tab never reflecting machine reachability (#655) (5b8bb42)
- Fix the API-token/MQTT-login checkbox not actually being included in an export (f24f571)
- Log what changed with every dev build (9467130)
- Complete the backup: missing tables, trash, photos, selective sections, encrypted secrets, dry-run preview (27ef29c)
- Document the absent-vs-cleared option distinction (fc0ce62)
- Distinguish an absent add-on option from a cleared one (a4b08d3)
- Don't fail the dev manifest job when the version is already current (1b80fac)
- Introduce a machine-config registry facade; end #638/#641/#643/#648's class of bugs (7d3e715)
- Point dev channel at the renamed glp-dev-app repository (52bcd35)
- Add dev channel build for testing on a real HA instance (df3c556)
- Adopt add-on option changes into the machine registry (38b6c89)
- Fix native <datalist> UX and non-scrolling mobile tab bars (e534b4b)
- Fix dead barcode scan (CSP block), German-only log timestamps, and German-default language fallback (c2a43ce)
- Merge pull request #650 from mxkissnr/release/v2.29.0 (1ec4367)
- Release v2.29.0: Baskets & Puck Screens, docs/screenshots/dev-stats refresh (031d8a5)
- Merge dev into release/v2.29.0 (f09cda8)
- test(library): cover Baskets/Puck Screens CRUD, images, and annotation roundtrip (4d3dd02)
- feat(library): add Baskets and Puck Screens frontend + i18n (#635) (229200f)
- feat(library): add Baskets and Puck Screens backend (#635) (8bab324)
- Merge main into dev (v2.28.0 release resync) (c8fb4eb)
- fix: resolve four low-severity audit findings (#648) (#649) (a5f02d2)
- fix(shots): guard loadData() against overlapping/out-of-order responses (#646) (91cc3c4)
- fix(switch-entity): resolve default machine's switch_entity from the registry, not stale options.json (#647) (d1e0c4a)
- fix: guard against unhandled promise rejections in background timers (#645) (5f4655a)
- Chore(deps): Bump better-sqlite3 in /gaggiuino-local-profiler (#630) (fe0f276)
- fix(sync): resolve default machine's host from the registry, not stale options.json (#641) (c973bc5)
- Chore(deps): Bump actions/upload-artifact from 4.6.2 to 7.0.1 (#632) (dd7edac)
- Chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#631) (ca7b55f)
- Chore(deps): Bump axios in /gaggiuino-local-profiler (#629) (19d98a6)
- Revert "docs: document standalone Docker install (non-HA-OS environment) (#640)" (c3e7c54)
- Chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#628) (ac457e8)
- Chore(deps-dev): Bump the dev-dependencies group across 1 directory with 2 updates (#627) (83c74c0)
- docs: add AI-generated-project disclaimer to README (#637) (e5e71f8)
- docs: document standalone Docker install (non-HA-OS environment) (#640) (db904fd)
- ci: fail loudly when config.yaml version has no matching GitHub release (#634) (774efd3)
- Downgrade version from 2.29.0 to 2.28.0 (#633) (392f2de)
- feat(dev-stats): real Claude Pro subscription cost + hours-of-development estimate (v2.29.0) (#625) (6032ec2)
- Merge main into dev (v2.28.0 release resync) (9b0ed91)
- Merge pull request #624 from mxkissnr/release/v2.28.0 (c4df24b)
- chore(release): v2.28.0 dev-stats + screenshot refresh (173bf5c)
- feat: in-app "What's New" changelog in Settings (v2.28.0) (#622) (be85faa)
- fix(machines): evict stale live-WS session on machine delete/host-change (#621) (5b36899)
- fix(machine-state): prefer live-transport sensorSnap over REST for temperature/pressure/weight (#619) (64794e8)
- Move preheat-ready/low-stock notify toggles to Settings page (#614) (#618) (33a094b)
- Merge remote-tracking branch 'origin/main' into dev (2e3dafe)
- chore(release): v2.27.1 dev-stats, CHANGELOG security entry, dependency bumps (#617) (77fbdc4)
- Transport logging + architecture diagram fix (#611, #612) (#613) (46b5831)
- Merge main into dev (v2.27.0 release resync) (6d5ee26)
- Regenerate screenshots and dev-stats for v2.27.0 (#609) (0c2ce3a)
- Chore(deps): Bump undici in /gaggiuino-local-profiler (#607) (4c9ea4f)
- MQTT as an alternative live-data transport with Supervisor broker auto-discovery (#608) (2731e65)
- Add per-notification-type toggles in Settings (#603) (#606) (f09d83b)
- Default machine's colour theme drives the whole app UI accent (#604) (#605) (aab0c1c)
- Chore(deps-dev): Bump postcss in /gaggiuino-local-profiler (#602) (1cd6679)
- Merge main into dev (v2.24.0 release resync) (c77f1f0)
- Merge pull request #601 from mxkissnr/release/v2.24.0 (d86ce29)
- release: bump to v2.24.0, regenerate screenshots and dev-stats (9d75372)
- Merge remote-tracking branch 'origin/main' into dev (fccc469)
- Add Gaggiuino settings + control API proxy (#597) (#599) (ef7921f)
- Merge remote-tracking branch 'origin/main' into dev (04eef92)
- Add per-machine colour theme + detailed Gaggia Classic machine icon (#595) (49ba7fd)
- Center logo.svg text block vertically in banner (#593) (0f77cdf)
- Center logo.svg text block vertically in banner (9ed559a)
- Merge pull request #592 from mxkissnr/release/v2.23.1 (e0d5a2c)
- release: regenerate screenshots and dev-stats for v2.23.1 (5902cde)
- Merge pull request #591 from mxkissnr/dev (2e73670)
- fix: fill remaining width in Bibliothek/Einstellungen, fix mobile power icon (a3edb48)
- Merge pull request #588 from mxkissnr/release/v2.23.0 (cf1c55e)
- release: regenerate screenshots and dev-stats for v2.23.0 (f6dc799)
- Merge pull request #587 from mxkissnr/dev (49e31a4)
- Merge origin/main into dev: reconcile v2.23.0 (REST profile-write, #580) with dial-in/settings UI fixes (#584, #585) (8f94902)
- Merge pull request #586 from mxkissnr/feat/580-rest-profile-write (84357c1)
- Profile create tries REST (POST /api/profile) before WebSocket fallback (23ec732)
- fix: persist dial-in shot count, make dial-in/settings grids fill window width (73fd805)
- Merge pull request #582 from mxkissnr/dev (4bd0eee)
- Release prep for v2.22.0: regen dev-stats/screenshots, fix release-notes rule (57c5733)
- Auto-sync descaling/backflush maintenance from machine's native Service Log (2decabc)
- Profile detail read: try REST GET /api/profile/:id, fall back to WebSocket (2736763)
- Fix package.json version drift from the 2.21.1 patch release (5391af1)
- Fix bean stock deduction for retroactively-assigned shots and mobile card overflow (61c1a34)
- Merge pull request #574 from mxkissnr/dev (0f14174)
- Scope write permissions to job level, not workflow top-level (60eab75)
- Merge pull request #572 from mxkissnr/dev (57d1380)
- Pin GitHub Actions and Docker base image by hash, add token permissions (f47211c)
- Pin ossf/scorecard-action to a real release SHA (#569) (#570) (114083a)
- Add dependency-review, npm cache, and OSSF Scorecard CI workflows (#568) (9ff5c65)
- Merge pull request #566 from mxkissnr/release-batch (fd27d7a)
- Release v2.21.0: beanId persistence, ecosystem-audit refactor batch, coverage gate (5f6e4ab)
- Persist beanId on POST /api/orders (#563) (#565) (a5ee1a9)
- Ecosystem-audit refactor batch: #548-#555 (8 issues, no behavior change) (#564) (9ccbc05)
- Update CONTRIBUTING.md code-notes table to the current architecture (#562) (6be07f3)
- Add vitest coverage-v8 provider and enforce coverage gate in CI (#561) (51b7ebd)
- Merge pull request #560 from mxkissnr/release/v2.20.1 (480b53a)
- Release v2.20.1: bump version, changelog, dev-stats (587cb9d)
- Chore(deps-dev): Bump playwright (#544) (e8d33f9)
- Chore(deps): Bump express-rate-limit in /gaggiuino-local-profiler (#545) (9bdd331)
- Order-mine identity check + port-8099-default doc warning (#547, #546) (#559) (82ab8b9)
- Merge pull request #543 from mxkissnr/release/v2.20.0 (3985776)
- Release v2.20.0: bump version, changelog, docs, screenshots, dev-stats (c6ebb84)
- Fix races on shared UI state, mobile sidebar overlap, and ready-by preheat backend (#542) (2630a8f)
- Merge branch 'main' into dev — release-check screenshot precision (#537/#539) (d0104bf)
- release-check: only flag screenshots stale for visually-relevant public-src/ changes (#539) (d3e2c29)
- Merge main into dev (v2.19.3 release resync) (df3a90b)
- chore(release): v2.19.3 (#538) (f8d777b)
- Merge branch 'main' into dev — render-race fix (#526) (8347662)
- fix: re-render library/analytics views once late-loading data arrives (#526) (#535) (2495f20)
- Merge remote-tracking branch 'origin/main' into dev (a4db3ab)
- Release v2.19.2: fix /api/token direct-port regression from v2.19.1 (#536) (0df0526)
- Serve /api/token to any caller that can reach the port (#534) (b0405ed)
- Merge branch 'main' into dev — v2.19.1 release (token-storage fix, dev-stats scope fix, ESLint 10 CI gate) (61cb965)
- docs: fix CHANGELOG.md, ESLint 10 not 9 (v2.19.1 entry) (#532) (879daab)
- Release v2.19.1 (#531) (99333b4)
- Fix historyScope() silently falling back to HEAD (#530) (9b6699b)
- Merge branch 'main' into dev — token-storage fix, screenshots, dev-stats scope (c2878db)
- Make dev-stats independent of the checked-out branch (#528) (c43c73e)
- chore: refresh screenshots and dev-stats for release gate (#525) (b7a18e2)
- Stop persisting the GLP API token to localStorage (#524) (4d43a19)
- Merge branch 'main' into dev — Lint-Gates (ESLint 10 + release:check) nach dev übernehmen (f79766c)
- Add ESLint 9 flat-config CI gate + release-check script (#520) (14677dc)
- Sync dev with main after v2.19.0 release (32bf819)
- Release v2.19.0 (#518) (8e88e82)
- fix: drop in-app add-on self-update, revert hassio_role: manager (#514/#515 unreleased) (#517) (695be2a)
- fix: grant hassio_role: manager so in-app add-on self-update stops 403ing (#515) (2c254eb)
- Sync dev with main after v2.18.2 release (701d633)
- Release v2.18.2 (#513) (b019990)
- fix: mobile shot search no longer force-closes drawer on keyboard open (#512) (96f67be)
- Vendor Chart.js/ECharts/topojson-client/QRCode instead of cdn.jsdelivr.net (#510) (435f128)
- Release v2.18.1 (#508) (15a7cf0)
- fix: resolve npm audit findings (body-parser DoS, js-yaml ReDoS) (2aa8d7d)
- Merge remote-tracking branch 'origin/main' into dev-sync (5e8ea1e)
- Release v2.18.0 (#507) (e1d805d)
- Add optional speciality/normal category field to bean model (#506) (0fcea6f)
- Merge branch 'main' into dev (5b60284)
- Release v2.17.0 (#504) (c90c682)
- Track which frozen portion a shot used, auto-deduct from the library (#503) (fd09a2c)
- Merge remote-tracking branch 'origin/main' into dev (6d3a087)
- Release v2.16.5 (#501) (735cc6d)
- Represent blend components fully and extract bullet-list brew recipes (#500) (49b3b28)
- Sync dev with main after v2.16.4 release (6b6a372)
- Release v2.16.4 (#497) (7a17a73)
- Extract flavor notes from an all-caps slash-separated .additional-info line (#496) (e18c481)
- Sync dev with main after v2.16.3 release (41c4bb6)
- Release v2.16.3 (#494) (4fa71ff)
- Fix the actual root cause: custom-shopify import path never ran HTML enrichment (#493) (80523a4)
- Sync dev with main after v2.16.2 release (950b6e1)
- Release v2.16.2 (#491) (bc40abf)
- Add opt-in ?debug=1 diagnostic field to the import response (#490) (c95eadb)
- Merge remote-tracking branch 'origin/main' into dev (da2abb9)
- Release v2.16.1 (#488) (2d309e2)
- Fix browser caching stale bean-import responses forever (#487) (84e1a83)
- Sync dev with main after v2.16.0 release (1225deb)
- Release v2.16.0 (#485) (9e3ea8a)
- Add a debug-logging add-on option, instrument the import flow with it (#484) (3d97934)
- Merge remote-tracking branch 'origin/main' into dev (7343776)
- Release v2.15.2 (#482) (1c79188)
- Log generic-Shopify HTML-enrichment fetch failures instead of swallowing them (#481) (946d478)
- Release v2.15.1 (#479) (d5a25a6)
- Release v2.15.0 (#476) (335283d)
- Release v2.14.0 (#468) (7583a3e)
- Release v2.13.5 (#465) (f845e8d)
- Release v2.13.2 (#460) (3ed448a)
- Merge pull request #458 from mxkissnr/release/v2.13.1 (6fc9c7c)
- Release prep v2.13.1: README features table + regenerated screenshots (e33174f)
- Correct #456: beanId-first matching must fall back to name for a truly-deleted bean (000a857)
- Show a hint when a shot's score used the bean's own brew target (v2.13.0) (40e9b77)
- Bump to 2.12.2, changelog entry for #456 (3ec1642)
- Backfill beanId on historical annotations, add #456 regression tests (fa170e5)
- Migrate bean<->shot matching from name-string to stable beanId (6b8e48f)
- Merge pull request #453 from mxkissnr/release/v2.12.0 (5871817)
- Regenerate dev-stats for v2.12.0 release (8342e9e)
- Regenerate README screenshots for v2.12.0 (7597399)
- Score shots against bean's own brew recommendation, offer Brew Guide extra recipes for import (v2.12.0) (#452) (d4ca206)
- Fix mobile drawer stale shot list and missing topbar machine name, add shot photo to header (v2.11.0) (#449) (cdb0864)
- merge: bring main's v2.10.0 release commit back into dev (b8b4114)
- Release v2.10.0 (#445) (35a9d87)
- Release v2.9.0 (#442) (59bc6a2)
- Regenerate dev-stats for v2.8.0 (236bdf9)
- Release v2.8.0 (#437) (1eb9002)
- Release v2.7.1 (#435) (67d17a0)

## dev-20261009_1025 — 2026-10-09

- Start a preheat session after switching the default to an off machine (#1552) (78104b8)

## dev-20261009_1003 — 2026-10-09

- v3.4.0 acceptance: small UI findings (#1548) (fd2e7ed)

## dev-20261009_0954 — 2026-10-09

- Go toolchain 1.27.2 and golang.org/x/net v0.60.0 for new govulncheck advisories (#1550) (14c4a4f)

## dev-20261008_2306 — 2026-10-08

- Live status badge says Ready during standby, heating and flushing; machine gauge shows 18° (#1546) (6f70acd)

## dev-20261008_2244 — 2026-10-08

- New bean with a roast date: Save and add bag leaves an empty past bag and a bag without roast date (#1545) (30526b9)
- Kiosk orders lose their milk and bean variant (variants array vs variant field) (#1544) (b4f800c)

## dev-20261008_1127 — 2026-10-08

- Barcode scan: say why the camera did not start, and offer a photo… (#1537) (c9d8dea)
- docs: current model names in trailer examples (#1535) (76c4a3c)

## dev-20261008_0900 — 2026-10-08

- Statistics show the period next to section counters and which machine… (#1533) (43a3ed3)

## dev-20261008_0835 — 2026-10-08

- Bean sheet Save button shows its label again (#1532) (74791b6)

## dev-20261007_2355 — 2026-10-07

- Barcode scan falls back to a self-hosted BarcodeDetector ponyfill, see… (#1530) (ac7a8f3)

## dev-20261007_2229 — 2026-10-07

- Restore skips ratings for shots missing from a backup (#1529) (e760a32)
- Backup: only bundle images that an entry refers to, and clean up orphaned image files (#1528) (df6a46e)

## dev-20261007_2158 — 2026-10-07

- Screenshots and demo: use the dev library with cut-out bean stickers (#1527) (5c659a1)

## dev-20261007_2135 — 2026-10-07

- docs: refresh screenshots and demo data from a new sanitized backup (#1513) (82a2225)
- Desktop topbar: show that the tab row scrolls when tabs are cut off (#1524) (74aba0e)
- Community: a form for new ideas in Discussions and a link from the issue chooser (#1522) (c2681de)

## dev-20261007_2132 — 2026-10-07

- Bug report form: use app wording, add machine firmware and install type (#1523) (b5a0dde)

## dev-20261007_2104 — 2026-10-07

- Desktop topbar: Settings is cut off at 1400 px; make it a fixed gear icon (#1515) (64e8135)
- Screenshot script and demo recorder still wait for the old bean list (#1512) (2fd7d9f)

## dev-20261007_2010 — 2026-10-07

- chore(deps): bump brace-expansion to 5.0.12 (GHSA-q2hr-2g5m-vwhr) (#1508) (d512396)
- ci(dev): mirror the app's translations folder into the dev manifest (#1506) (33645ed)
- App options show raw keys in Home Assistant: add option translations (#1510) (64392cb)
- Demo: achievements page is empty (fixture recorded without the lang query) (#1509) (af75579)

## dev-20261006_2356 — 2026-10-06

- Standby follow-up: stale countdown and unreachable preheat widget… (#1503) (47ed52c)

## dev-20261006_2327 — 2026-10-06

- Live view shows standby for a GaggiMate in standby, UI (#1498) (#1502) (2c201a8)

## dev-20261006_2234 — 2026-10-06

- Translate GaggiMate profile editor footer and sync html lang (#1499) (#1501) (366515d)

## dev-20261006_2059 — 2026-10-06

- Flavour wheel: no view transition (#1482) (#1494) (d66a85e)

## dev-20261006_2013 — 2026-10-06

- Sheets: Home Assistant style header bar (#1489) (#1493) (6b4b8f8)

## dev-20261006_2007 — 2026-10-06

- Statistics look cramped on phones with a long period (#1492) (06eceec)

## dev-20261006_1832 — 2026-10-06

- Bottom sheets: smooth slide and drag on phones (#1488) (#1491) (8d341e5)

## dev-20261006_1809 — 2026-10-06

- Flavour wheel: no root cross-fade on open/close (#1482) (#1487) (0e522d2)

## dev-20261006_1748 — 2026-10-06

- New achievements from the statistics facts (#1486) (5ece515)

## dev-20261006_1727 — 2026-10-06

- Statistics: open sections, two columns, more fold (part of #1467) (#1485) (c48d04f)

## dev-20261006_1703 — 2026-10-06

- Statistics: verdict header and one toolbar (part of #1467) (#1484) (5c1f772)

## dev-20261006_1630 — 2026-10-06

- Statistics: Did you know facts (part of #1467) (#1483) (13cc1f9)

## dev-20261006_1602 — 2026-10-06

- Flaky Go test: TestRequireKnownHostOnBuiltHandler races background sync on cleanup (#1481) (540c64c)

## dev-20261006_1549 — 2026-10-06

- Library bean sheet no longer throws on open (#1480) (29cf42c)
- Statistics: one bean shelf by score (part of #1467) (#1478) (ba32378)

## dev-20261006_1508 — 2026-10-06

- Statistics: origin map with routes, chips and details (part of #1467) (#1476) (dfe167b)

## dev-20261006_1433 — 2026-10-06

- Statistics: score trend in score colours, recipe on average (part of… (#1475) (1cd6a80)

## dev-20261006_1411 — 2026-10-06

- Statistics: coffee year with streaks and a shared detail popover/sheet… (#1474) (4b25f91)
- Sticker editor: after a pinch zoom, taps sometimes stop editing (#1473) (0c7d154)
- Sticker editor: clean active mode button and a visibly spinning tap ring (#1471) (4b5d8a1)

## dev-20261006_1337 — 2026-10-06

- Statistics: remove the month calendar (the activity graph already shows those days) (#1470) (6c5e47e)
- Write down the design language as project rules (#1468) (78b2b4b)

## dev-20261006_1305 — 2026-10-06

- Sticker cut-out editor is hard to use on a phone (#1463) (1c8b43d)

## dev-20261006_1241 — 2026-10-06

- Library: list toggle loses its left border, shelf text misaligned next to frozen beans (#1462) (90ecfcc)

## dev-20261006_1157 — 2026-10-06

- No blue tap highlight on mobile (#1459) (c972a6f)

## dev-20261006_1134 — 2026-10-06

- Show the machine name set in the Gaggiuino firmware instead of the hostname (#1457) (211a077)
- Shot annotation asks for milk on drinks without milk (#1456) (1991573)
- Opening a bean in the library flashes the whole screen (#1455) (8aa6431)

## dev-20261006_1009 — 2026-10-06

- Live tab: offer 'Set as default' for a non-default selected machine and hide foreign readings (#1451) (4e18786)

## dev-20261006_0947 — 2026-10-06

- GaggiMate v1.9.0: flush control and brew confirmation (#1450) (5d56bd4)

## dev-20261006_0824 — 2026-10-06

- MQTT live transport feeds Gaggiuino data to a GaggiMate default machine (#1448) (d7bc146)
- docs: GaggiMate simulator acceptance procedure and Gaggiuino firmware MQTT note (#1446) (22695ec)

## dev-20261006_0737 — 2026-10-06

- Go + TypeScript only: record the rule, enforce it, port the remaining JavaScript (#1445) (c4ac7d1)

## dev-20261005_1745 — 2026-10-05

- Run sync-dev-config as TypeScript in the dev build workflow (#1444) (2bd0de5)

## dev-20261005_1723 — 2026-10-05

- GaggiMate v1.9.0: instant shot sync, recorded phases, stop reason and machine warnings (#1443) (826e550)

## dev-20261005_1625 — 2026-10-05

- Split the bean library view and keep open inline forms on re-render (#1442) (4936acb)

## dev-20261005_1602 — 2026-10-05

- Move the #1411 frozen-portion comment out of the way of the #1412 split (#1441) (0db0e66)

## dev-20261005_1539 — 2026-10-05

- Move milk and frozen-portion bookkeeping to the server (#1436) (0ffbee8)

## dev-20261005_1226 — 2026-10-05

- Stop returning the MQTT broker password from the API (#1435) (c9753a2)
- Small hardening items from the dev review (#1434) (5c8e729)

## dev-20261005_1206 — 2026-10-05

- Stop returning the MQTT broker password from the API (#1433) (7c9f30e)
- Only serve requests for known host names (allowed_hosts) (#1432) (3d91af6)

## dev-20261005_1131 — 2026-10-05

- Renovate: automerge green lock file maintenance on dev (#1419) (#1429) (903bbaa)

## dev-20261005_1119 — 2026-10-05

- ci: track red dev with a self-closing dev-red issue (#1428) (b1a4eb7)

## dev-20261005_1058 — 2026-10-05

- Changelog fragments instead of editing CHANGELOG.md in every PR (#1427) (ae79253)

## dev-20261005_1040 — 2026-10-05

- dev-stats cost wording without a personal name (Part of #1407) (#1426) (25ce7e6)
- Docs review before the next release: CHANGELOG, DOCS, README, SECURITY (#1425) (18566f4)

## dev-20261005_1028 — 2026-10-05

- UI wording: say App instead of Add-on and drop the GaggiMate experimental label (#1424) (07bbbb3)

## dev-20261005_1014 — 2026-10-05

- Download cut-out models on first use instead of shipping them in every image (#1422) (131de3a)

## dev-20261005_0935 — 2026-10-05

- Analytics month calendar keeps the month from page load (#1420) (192686f)

## dev-20261005_0930 — 2026-10-05

- Restoring a backup clears the stale machine profile cache (#1417) (8038d49)

## dev-20261005_0925 — 2026-10-05

- UI preferences sync: persist pending changes, per-key rejection, no lost updates (#1415) (8052398)

## dev-20261005_0920 — 2026-10-05

- Machine profile writes: make retries after a timeout idempotent (#1416) (28a6b3d)

## dev-20261005_0906 — 2026-10-05

- fix(deps): update module github.com/goccy/go-json to v0.11.2 (#1396) (9345f38)
- ISO roast dates are not recognised, bean age stays empty (#1414) (14f17f1)

## dev-20261005_0851 — 2026-10-05

- chore(deps): update dev-dependencies (#1395) (a816175)

## dev-20261005_0847 — 2026-10-05

- gaggimate: parse v6/v7 shot logs (#1397) (#1413) (fee184e)
- Docs: bean-library swipe-to-close, shop reorder and frozen icicles (#1394) (7c9866c)

## dev-20261004_2040 — 2026-10-04

- Machine icon: unknown reachability counts as off (#1393) (4b9a6b0)

## dev-20261004_2030 — 2026-10-04

- Coffee history: only load bag photos that exist (#1392) (b6fadcc)

## dev-20261004_2011 — 2026-10-04

- Statistics month calendar: compact cells, day numbers, and a proper marker for days without a bean photo (#1390) (c7d8ab1)

## dev-20261004_2003 — 2026-10-04

- Shelf: icicles for frozen beans, no open label over the bag photo (#1388) (bd54ef1)

## dev-20261004_1954 — 2026-10-04

- Statistics: month calendar with bean thumbnails and summary line (#1384) (64d5326)

## dev-20261004_1951 — 2026-10-04

- Coffee history panel: show every used bean on the shelf and enlarge the layout (#1387) (0bf3de5)

## dev-20261004_1946 — 2026-10-04

- Machine icon shows accent colour while the machine is switched off (preheat event drops reachability) (#1385) (40890d3)

## dev-20261004_1938 — 2026-10-04

- Flavour wheel: the centre photo is off-centre in the large view (#1382) (b1da4ff)

## dev-20261004_1925 — 2026-10-04

- Remember view, filter and sort choices across devices (#1375, #1323) (#1380) (d6e6ada)

## dev-20261004_1919 — 2026-10-04

- Bean sheet on mobile: swipe to close and a growing flavour wheel (#1379) (3532731)

## dev-20261004_1904 — 2026-10-04

- Bound machine profile writes with a timeout (#1378) (b7c88bb)

## dev-20261004_1852 — 2026-10-04

- Bean sheet: desktop polish after the flavour wheel review (#1377) (f7585b8)

## dev-20261004_1843 — 2026-10-04

- Bean library: reorder opens the shop link, rename the freshest sort (#1376) (87eb653)

## dev-20261004_1701 — 2026-10-04

- Flavour wheel: show it in the bean detail sheet and polish the large view (#1371) (a1c6b9b)
- Follow-up to #1351: no easter egg hints in the docs (#1370) (7f31fe4)

## dev-20261004_1611 — 2026-10-04

- Follow-up to #1351: keep the coffee-history easter egg out of the CHANGELOG and docs (#1368) (809bde1)

## dev-20261004_1604 — 2026-10-04

- Easter egg: coffee history in the 7-tap machine panel (#1366) (2e4bab1)
- Bean library: open the bean form in the detail sheet (#1365) (99826aa)

## dev-20261004_1541 — 2026-10-04

- Bean library: single shelf with list toggle, detail sheet, bag stacks (#1363) (7476035)

## dev-20261004_1538 — 2026-10-04

- fix(frontend): revalidate library and shot photos with cache: 'no-cache' (#1364) (2784126)

## dev-20261004_1532 — 2026-10-04

- Sticker cut-out: show a progress bar while the photo is being cut out (#1362) (7ceede7)

## dev-20261004_1512 — 2026-10-04

- Implement part 1 of #1330: one bean shelf with stock bar, bag stacks… (#1360) (87d3936)
- Serve library and shot photos with a revalidation-only cache header (#1359) (cae7356)

## dev-20261004_1449 — 2026-10-04

- Sticker cut-out: the worker is not bundled in the image build (#1356) (ae65d9d)

## dev-20261004_1440 — 2026-10-04

- Sticker cut-out: crop shop images to the product before the models run (#1355) (77fb03d)

## dev-20261004_1418 — 2026-10-04

- Sticker cut-out: run inference in a worker and release model memory (#1353) (cc130af)

## dev-20261004_1348 — 2026-10-04

- Sticker cut-out: 3:4 crop for bean photos and 3:4 sticker export (#1352) (659b27a)

## dev-20261004_1135 — 2026-10-04

- Bean photos: on-device background removal to a bag sticker (#1345) (ddfcb08)

## dev-20261004_1117 — 2026-10-04

- Sticker cut-out slice 3a-2: pinch-zoom and pan in the sticker editor (#1344) (bb97438)

## dev-20261004_1103 — 2026-10-04

- Sticker cut-out slice 3a: the sticker editor overlay (#1342) (4a0cc58)

## dev-20261004_1042 — 2026-10-04

- Ship the cut-out models in the image, serve them, and a lazy on-device… (#1340) (bd5e3e5)

## dev-20261004_1016 — 2026-10-04

- Sticker cut-out slice 1: pure mask and tensor helpers (#1339) (eba8082)

## dev-20261004_1005 — 2026-10-04

- chore(deps): add onnxruntime-web 1.30.0 for on-device photo cut-out (#1337) (8eb6320)

## dev-20261004_0930 — 2026-10-04

- Bean library: shelf search, filter, sort and photo on create (#1335) (5ee7a8b)

## dev-20261004_0912 — 2026-10-04

- Bean library shelf layout with In use, Stock and Empty & archive… (#1334) (ad44bb7)

## dev-20261004_0851 — 2026-10-04

- UI: remove generic AI-look patterns (flat accents, tokens, no emoji icons) (#1333) (1ad089d)
- Merge pull request #1327 from mxkissnr/ppops/fix-1325-restructure-the-readm-1791039556 (550f2c3)
- docs(readme): explain that shots.png is referenced, not modified (f0d9223)
- docs: restructure README after popular self-hosted projects (77bee26)

## dev-20261002_2145 — 2026-10-02

- Merge pull request #1322 from mxkissnr/main (b7fcd5a)
- Merge pull request #1320 from mxkissnr/release/v3.3.0 (ab4fdef)
- fix: cap What's New at 8 entries (15e7656)
- docs: regenerate dev-stats for v3.3.0 (9ca2987)
- docs: refresh README screenshots for v3.3.0 (8174560)
- Merge origin/main into release/v3.3.0 (d08c917)
- chore(release): v3.3.0 (48565e8)
- docs: bring the post-v3.2.0 documentation to main (#1207) (4c14e9e)
- Release v3.2.0 (#1168) (a7f7d23)
- Merge pull request #1099 from mxkissnr/release/v3.1.0 (c1d687b)
- Remove duplicate test after main resync merge (b802758)
- Merge remote-tracking branch 'origin/main' into release/v3.1.0 (653ab03)
- Regenerate screenshots/dev-stats after What's New trim (ffdde8e)
- Trim in-app What's New to MAX_ENTRIES after adding v3.1.0 (027e33a)
- Release v3.1.0: bump version, retitle CHANGELOG, regenerate docs (c05bfde)
- chore(deps): update docker/build-push-action digest to c3c9e26 (#1092) (a8d4713)
- chore(deps): update docker/setup-buildx-action digest to f87e599 (#1093) (1e6f671)
- chore(deps): update docker/setup-qemu-action digest to 9901266 (#1094) (4a3bcfc)
- chore(deps): update dev-dependencies to v5.0.1 (#1095) (85e3393)
- fix(deps): update module modernc.org/sqlite to v1.59.0 (#1096) (d66b986)
- chore(deps): update actions/github-script action to v9 (#1097) (5a727f5)
- fix(ui): name the firmware component in the update progress label (#1088) (0b34d57)
- ci: close issues referenced by PRs merged into dev (#1089) (dd9b5c7)
- fix: record the AppArmor profile's completed complain-mode validation (#1084) (45903c0)
- fix: describe the AppArmor profile as shipped and unvalidated (#1078) (8da0af6)
- chore: ignore .graphify_root symlink (#1082) (162c03b)
- build(frontend): bundle the SPA from Go with esbuild, drop the Node stage (#1080) (01137df)
- fix(deps): update go-dependencies (#1069) (d52e508)
- Migrate off deprecated nhooyr.io/websocket to coder/websocket (#1076) (cd61de7)
- Add per-route rate limits to GET /api/backup and image uploads (#1075) (4887d2c)
- fix: correct false claim in Go builder Dockerfile comment (#1074) (bc238b2)
- fix: guard SSRF-exposed HTTP clients, fix dev-only route gate, pin builder digest (#1072) (820aabd)
- Release v3.0.2 (#1041) (#1073) (69a71e0)
- fix: allow explicitly clearing a stored MQTT broker password (#1071) (4c00850)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1064) (ef95881)
- chore(deps): update github/codeql-action digest to b96794f (#1065) (4669f33)
- chore(deps): update alpine docker tag to v3.24 (#1066) (9bd77bd)
- chore(deps): update golang docker tag to v1.27 (#1068) (15a1ff9)
- chore(deps): lock file maintenance (#1070) (ac76a9d)
- chore(deps): update dependency vite to v8.3.0 (#1067) (54c2504)
- Escape world-map tooltip names and consolidate HTML-escaping helpers (#1059) (dd66853)
- Move Gaggiuino firmware update status/trigger onto the machines list row (#1047) (b537d5d)
- Add Gaggiuino firmware update UI and release-channel selector (#1045) (e6501ff)
- fix(go): log and fast-retry a silent firmware-release match miss (#1043) (4929e47)
- Release v3.0.2 (#1041) (d63a22f)
- docs: "app" terminology, trimmed armv7 note, README screenshot grid, machine valve fields (#1040) (7fe9efa)
- fix: machine firmware check degrades gracefully when GitHub is unreachable (#1038) (d0b2d59)
- Merge remote-tracking branch 'origin/main' into dev (efe5659)
- Release v3.0.1 (#1036) (fe6fa8b)
- Fix README screenshots, bump to Node 24, dev-stats SVG charts (#1035) (7a784bc)
- Resync dev with main after v3.0.0 release (de04591)
- Merge pull request #1030 from mxkissnr/release/v3.0.0 (4aabcf4)
- Release v3.0.0 (5c34e3e)
- Remove the legacy Node.js backend (Go-only for 3.0.0) (#1029) (ff18bc3)
- Merge pull request #1026 from mxkissnr/cutover/977-go-backend-flip (137ea62)
- Fix 7th round of code review findings on #977 backend cutover (9e07ccf)
- Fix 6th round of code review findings on #977 backend cutover (2243be0)
- Fix 5th round of code review findings on #977 backend cutover (df79ef0)
- Fix code review findings on #977 backend cutover (chown handling, config dedup) (4th review pass) (77efdec)
- Finish 3rd review-pass fixes (previous commit missed the modified files) (3fb6183)
- Atomic marker-based DB backup, cache registry debug check, drop dead go/ files (3rd review pass) (74729d4)
- Multi-arch docker-smoke, needs:go-test, required-checks fix (2nd review pass) (bdaf173)
- Fix code review findings on #977 backend cutover (WAL backup, CI smoke test, dedup) (fb9fdb2)
- Wire debug_logging, delete obsolete Go CI workflows, harden AppArmor notice (#977 follow-up) (4d463fa)
- Cutover production image to the Go backend (#977) (2d1c4a5)
- Merge pull request #1025 from mxkissnr/fix/1024-worldmap-light-theme (e7a79db)
- fix: resolve bean-label text-outline halo from theme too (484185e)
- fix: resolve world map colors from the active theme instead of dark literals (b297e39)
- Merge pull request #1023 from mxkissnr/fix/1021-accent-ink-contrast-audit (4cf4a1a)
- fix: sync DOCS.md wording, trim verbose CHANGELOG entry, drop redundant accent apply call (8dc5787)
- fix: light-theme --accent-ink contrast audit for the 8 THEME_PRESETS (ca7e56b)
- Merge pull request #1022 from mxkissnr/feat/1019-unify-accent-theme-presets (8f1ddb8)
- fix: remove dead unreachable-accent-clear branch in applyActiveMachineAccentTheme (74a1aed)
- feat: unify accent theme picker with the 8 named machine theme presets (fc52b49)
- fix: theme toggle active state + add Auto (system) option (#1020) (d3162a6)
- fix: detect mid-session SSE staleness, not just first-connect failure (#1017) (f1aa5fb)
- Merge pull request #1015 from mxkissnr/chore/go-preview-trigger-dev (3e2b654)
- chore(ci): trigger go-preview-publish from dev instead of go-migration (188f3f3)
- Merge pull request #1014 from mxkissnr/fix/codeql-alerts-94-95-96-98-100 (feebc6f)
- fix: resolve 5 pre-existing CodeQL alerts (#94, #95, #96, #98, #100) (4757b31)
- Merge pull request #1012 from mxkissnr/sync/dev-into-go-migration-0907 (7aae0f0)
- Merge remote-tracking branch 'origin/dev' into sync/dev-into-go-migration-0907 (6ae208b)
- docs: fix outdated 'Install via HACS' wording for bundled cards (#1008) (2b62d07)
- fix: resync package-lock.json to fix npm ci in CI (#1010) (b220306)
- chore(deps): lock file maintenance (#1006) (71cc1da)
- chore(deps): update dev-dependencies to v5 (#1005) (6fd7683)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1003) (3a1e763)
- chore(deps): update dev-dependencies (#1004) (2bd7a90)
- Feature/gaggimate profile editor (#996) (d05f594)
- docs(go): preserve SQLite driver spike decision doc (#958) (#1002) (d4d51cc)
- Security audit #977 round 3 follow-up: govulncheck gate (#998) + dedicated rate limits (#999) (#1001) (2f813cb)
- fix(go): security audit #977 round 3 — DB guard, toolchain pin, Docker digests (#1000) (3fb92a6)
- fix(go): GaggiMate parser hardening — index.bin cap, sampleSize floor, panic recovery (#994) (64b7285)
- fix(go): SSRF hardening round — reconnect revalidation, DNS-rebinding pin, MQTT guard, registry-facade doc (#990) (f5e8599)
- docs: fix uneven screenshot grid in README (#985) (d193d9a)
- docs: fix uneven screenshot grid in README (bda1c8f)
- feat(go): surface descale operation mode as isDescaling in MachineStatus/SSE (#984) (a2f5346)
- Revert "fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing" (51343bc)
- fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing (76afac3)
- style: gofmt four files flagged by CI (553cfaf)
- Merge branch 'mxkissnr:go-migration' into go-migration (9cff22a)
- fix(go): scale card-render pool with GOMAXPROCS instead of fixed size 2 (#982) (01777ab)
- docs(readme): update GaggiMate feature row — water sensor, weight label (e743923)
- fix: stop achievement re-evaluation storm from hanging bulk restore (#979) (7747a8f)
- docs: update GaggiMate capabilities — water sensor, weight label (c0af6dc)
- fix(ui): hide Live-Verbindung settings card for GaggiMate (3748026)
- perf(sidebar): debounce shot search input (#976) (117afd3)
- perf(sidebar): debounce shot search input (#975) (8f98c63)
- ci(go-preview): rebuild image on any non-doc push to go-migration (#974) (973367d)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (#972) (51ab6a3)
- perf(go): throttle sidebar rebuild during background shot-meta walk (#969) (#971) (0792d7a)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (6087de8)
- fix(ui): distinguish real vs estimated weight in shot chart (e33f12d)
- feat(ui): add water sensor setting and idle water level display (e6f17c0)
- fix(go/system): gate GaggiMate wl field on has_water_sensor (e116bbe)
- feat(go/machines): add has_water_sensor flag to machine model (5afc8e7)
- feat(go/machines): add GaggiMate binary shot-history sync (0fd094d)
- fix(go): report shots present in the streamed zip restore preview (#968) (d6c5b08)
- fix: build annotation library <select>s via DOM API, not innerHTML (#966) (801ca0b)
- feat: progress bars for backup/restore and dev-channel DB transfers (#960) (#965) (e3e6a67)
- feat(go): optimize stored entity images — downscale, strip EXIF, thumbnails (#961) (#964) (2ac18ec)
- ci: run the Go gate on pull requests, not just go-migration pushes (7f240f7)
- perf(go): streaming + atomic backup import, transactional structured restore (#959) (#963) (b313997)
- ci: CodeQL Go leg uses autobuild (no build-mode: none for Go) (8883f20)
- ci: add Go to the CodeQL language matrix (1c65cdb)
- perf(go): shrink warm RSS — resvg pool 3->2 + GOMEMLIMIT (#956) (23bee3b)
- feat: keyset-paginated GET /api/shots + lazy curve loading (#957) (#962) (e16c5cc)
- perf(go): gate the achievements full-context scan behind a change fingerprint (#956) (b2bc4bb)
- perf(go): concurrent WAL reader pool for SQLite, stop head-of-line blocking (#956) (e395706)
- fix: dispatch GaggiMate default machine live poll + sync by adapter type (#955) (40570ce)
- fix(go): match null-in-series scoring to the map path + keep resvg slots warm on render error (#951) (cf5c31e)
- feat(go): persistent GaggiMate live client, stop the per-tick WS hammer (#952) (29793ba)
- feat(go): port the automatic shot-sync triggers (#953) (92c1c2e)
- fix(go): coalesce buffered live-snapshot SSE frames on a slow consumer (#901) (6052714)
- test(bench): harden the Node-vs-Go harness against rate limiting + SSE false alarms (#951) (d707d7c)
- perf(go): fold grinder wear in one shot scan for GET /api/library (#951) (240356a)
- perf(go): pool warm resvg contexts for the share card (#951) (58bd8c6)
- perf(go): keep /shots.json datapoints raw + goccy encoder (#951) (54e7a01)
- test(go): add a live Node-vs-Go performance benchmark harness (#951) (ceacab5)
- fix(go): accept URL-safe HA ingress tokens in the path-prefix verdict (#901) (ff23165)
- feat(go): add an HA-ingress self-diagnostic to internal/debug (#901) (5d4c5d6)
- Merge remote-tracking branch 'origin/dev' into go-migration (f06313c)
- docs+ci: add PR guidelines and mandatory AI assistance disclosure (#950) (1a29543)
- refactor(go): extract buildApp + add an HA-ingress smoke test (#901) (af85e68)
- test(go): Node-vs-Go route-parity check, wired into CI (#901) (1f92bdd)
- test(go): extend Phase-2 contract-test coverage (#901) (2b2da64)
- feat(go): port the debug routes (#901) (2cd65b0)
- feat(go): port the share-card PNG renderer (#901) (2392282)
- feat(go): port the MQTT live-data transport (#901) (96d229b)
- feat(go): port the bean-import domain (#901) (f71e0cd)
- feat(go): port the achievements ("stamp card") domain (#901) (4a20791)
- feat(go): port geocodeBean + the trivial system/machine-control routes (#901) (3757898)
- build(go): add frontend build stage to the Docker image and Makefile (#901) (01c5bcf)
- feat(go): serve the Vite SPA from the binary, move templ pages under /ui/ (#901) (721491a)
- feat(go): port BREW_AUTO auto-stop, live idle stats + steam/flush states, milk restock (#901) (d9eb10f)
- Merge remote-tracking branch 'origin/dev' into go-migration (803b1b7)
- chore: hold Node v24 bump, announce armv7 deprecation (#945) (626e021)
- chore(deps): lock file maintenance (#938) (5c5dff5)
- fix(deps): update dependency zod to v4.5.4 (#936) (0440922)
- fix: audit follow-up — secret-safe gitignore, ready-by scope comment, coverage thresholds (#943) (94d75e5)
- Merge pull request #935 from mxkissnr/release/v2.36.1 (f76c652)
- Merge origin/main into release/v2.36.1 (0b53f90)
- release: v2.36.1 — bean/milk stock fixes, exhausted bean picker, dark-theme autofill (b1fcd35)
- fix: keep exhausted beans selectable in the shot annotator (#934) (95d689c)
- fix: correcting bean/milk stock now sets the actual amount, not an overwrite (#932) (dcbf4f4)
- chore(deps): lock file maintenance (#926) (e128003)
- chore(deps): update node.js to 83f487e (#923) (4e28a75)
- chore(deps): update dependency js-yaml to v5.4.1 (#925) (dc689f6)
- chore(deps): update github/codeql-action digest to cdf488f (#927) (ad844c5)
- fix(deps): update dependency axios to v1.20.0 (#928) (7e0926d)
- chore(config): migrate config renovate.json (#929) (ccc5ab6)
- chore(deps): update dependency eslint to v10.9.1 (#924) (ab524e5)
- fix: harden .lib-item-sub against WebView text-overflow ellipsis failures (#920) (6579ba6)
- fix: neutralize browser autofill white background on dark-theme inputs (#922) (0fe8e61)
- fix(go): deterministic tiebreak for comparative grind-advice bucket selection (#901) (3b0a488)
- fix(go): wire orders-update SSE publish onto the REST API's Service instance too (#901) (6d8de01)
- fix(go): reject null in boiler settings numeric fields (#901) (e0c06df)
- docs(go): update README Status/Frontend sections for this round's four packages (#901) (fd9f7d3)
- feat(go): A/B compare mode, ghost-curve overlay, score-delta chip, comparative grind-advice panel on shot detail (#901) (64a9d0e)
- feat(go): port calcComparativeGrindAdvice as internal/shots.ComputeComparativeGrindAdvice (#901) (6dfe07b)
- feat(go): real SSE live-update for the Orders queue, replacing 10s polling (#901) (15fecf2)
- feat(go): make boiler/system Settings editable with real field-level validation (#901) (3a96082)
- feat(go): freshness/firmware/ordered-by badges on the Shots list (#901) (fdacd83)
- feat(go): full Edit UI for Library and Machines pages (#901) (dbaa06f)
- refactor(go): extract library/machine PUT handlers into exported update.go service functions (#901) (54822b9)
- docs: add CHANGELOG entries for napi-rs/canvas and codeql-action bumps (#910, #909) (c946458)
- chore(deps): update github/codeql-action digest to db488dd (#909) (7581a72)
- chore(deps): update dependency @napi-rs/canvas to v1.0.8 (#910) (4722d81)
- Merge pull request #919 from mxkissnr/release/v2.36.0 (aafe7bd)
- Release v2.36.0: idle Live stats, steam/flush live states, docs/screenshots/dev-stats refresh (2be925b)
- Merge pull request #918 from mxkissnr/fix/913-live-catch-unreachable (9a680fb)
- Merge dev into fix/913-live-catch-unreachable (393d8dc)
- Merge pull request #917 from mxkissnr/fix/915-bean-picker-exhausted-stock (163d2f1)
- Merge dev into fix/915-bean-picker-exhausted-stock (3f6c553)
- Merge pull request #916 from mxkissnr/fix/914-mobile-power-button (5a536b5)
- fix: clear stale live data on a network-level fetch failure (d9b6aee)
- fix: hide exhausted beans from the shot-annotation bean picker (2f3d6ca)
- fix: add mobile topbar power toggle (#railPowerBtn) (c097fc7)
- feat: Live tab idle machine stats + steam/flush live states (#908) (07f778b)
- chore(deps): update dev-dependencies (#911) (57766c1)
- fix: end the live brew immediately on BREW_AUTO auto-stop (#907) (a4ed788)
- feat(go): Shots master-detail view with metrics, verdict, and chart (6bc68bb)
- fix(go): correct dangling README cross-reference in layout.templ (9a0bb7a)
- feat(go): fixed left icon sidebar replaces the top-tab menu (e383dd2)
- fix(go): correct README's stale Library/Settings "read-only" claims (#901) (ee08d44)
- feat(go): verdict-first default-machine status on the Machines page (#901) (5b0f644)
- feat(go): verdict-first due/soon/ok summary on the Maintenance page (#901) (f8a0ef9)
- feat(go): stock bars for Beans/Milks on the Library pages (#901) (8b0dd20)
- fix(go): restore styled htmx error fragments with a generic class (38d17bf)
- feat(go): Verdict header for Shots list + read-only tone for Settings (#901) (532a855)
- feat(go): port Instrument design-token system onto templ frontend (#901) (740ae98)
- fix(go): address code-review findings on Settings/Library/Machines forms (#901) (0bd9aad)
- feat(go): Create/Edit forms for Library, Machines, and all 5 Settings categories (#901) (35afcbc)
- fix(go): raise GET /api/token rate limit for genuine Ingress callers (#901) (fda1212)
- fix(go): X-Frame-Options DENY -> SAMEORIGIN, blocked HA sidebar panel embed (02affd9)
- fix(go): make every template href/src/hx-* path Ingress-safe (#901) (290dcfe)
- fix(go): register GET / so HA Ingress's base URL stops 404ing (38d8aaa)
- Merge pull request #902 from mxkissnr/dev (c116c3b)
- fix: revert Docker base image from node:24-slim to node:22-slim, restoring armv7 support (490ad6b)
- Merge main into dev: resolve release v2.35.0 conflicts (5120716)
- Release v2.35.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (118a9aa)
- chore(deps): update docker/setup-buildx-action digest to 37fe631 (#892) (ac2605c)
- chore(deps): update node.js to v24 (#900) (896641b)
- chore(deps): update node.js to d649c27 (#894) (e56db27)
- chore(deps): update github/codeql-action digest to ff2f1c6 (#893) (55cc5f4)
- chore(deps): update dependency node to v24 (#898) (e4d96a4)
- chore(deps): update dependency js-yaml to v5.3.0 (#897) (15f1a9f)
- chore(deps): update dev-dependencies (#896) (b535114)
- chore(deps): update dependency @napi-rs/canvas to v1.0.7 (#895) (8aae389)
- chore: bump version only at release time, not per dev commit (#891) (f443bb8)
- fix: RGB easter egg rotates the icon's own colour, clip topbar icon, floor bean stock display at 0 (#889) (2ec0976)
- fix: correct stale dependency-review-action version comment (#884) (939f036)
- chore: consolidate test.yaml and version-release-check.yaml (#881) (0e37101)
- chore: add job timeout, retry-wrap the Playwright Chromium install step (#883) (e11907a)
- fix: put Renovate config on main with baseBranches: dev (#879) (1a51367)
- chore: switch from Dependabot to Renovate (#876) (f61619e)
- Share card: band-system stats grid and corrected chart phase tint (#874) (abb62ce)
- fix: split Bohne & Mühle into two separate recipe cards (#872) (8ec7a2c)
- fix: replace ice-cube grid icon with a geometric snowflake (#870) (be67055)
- fix: drop basket/puck screen from shot detail bean/grinder line (#868) (5c90d6d)
- fix: move shot score between title and hero photo on mobile (#866) (b99d6f0)
- feat: show the shot hero photo on mobile instead of the tiny thumb (#864) (35b8a56)
- fix: push #main/#sidebar down below the dev-build banner on mobile (#862) (fbc2656)
- fix: wrap Coffee Library action buttons instead of overflowing off-screen on mobile (#860) (1cbcd4e)
- feat: show a visible paused-age badge on frozen coffee portions (#856) (#857) (21c444f)
- chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#854) (296bc46)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#853) (fd5ad8d)
- fix: shot hero photo panel renders as a circle again (ba2e14d)
- Add shot detail hero photo panel and split puck screen onto its own line (#852) (ecfd40a)
- fix: clip easter egg panel rainbow to icon, make colour uniform (#849) (2be28e0)
- fix: dedupe topbar machine icon, fix rainbow coverage (#847) (c3b958a)
- Remove redundant verdictSubline duplicating topTitle and beanGrinderVal (#844) (ddba421)
- style: render the steam knob black instead of chrome (#843) (0657e8e)
- fix: constrain topbar machine icon to 44px via ID specificity (#840) (865cf2c)
- Add animated machine icon as an ambient topbar widget + click easter egg (#837) (#838) (e2582f4)
- fix(docs): crop screenshots to view container instead of full viewport (#836) (4cbd9e9)
- chore: second empty commit for clean Gitea Actions guard verification (#834) (77c955e)
- chore: empty commit to verify Gitea Actions guard (#834) (86b3d31)
- fix: skip GitHub-only CI workflows on the local Gitea mirror (a0bc913)
- fix: migrate raw font-size:.85rem literals onto the type scale (#832) (#833) (0b64949)
- Reduce duplicate info on shot detail screen and sidebar (7426508)
- Close out #760: escape the one real gap the CodeQL false-positive audit surfaced (a183c79)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#828) (edabe36)
- chore(deps-dev): Bump globals (#827) (2908d82)
- Remove dead shot-count DOM lookups left over from the flap-board flattening (c28af70)
- Show last-used grind setting in the Library bean list (7e7cbc0)
- Merge pull request #826 from mxkissnr/release/v2.34.0 (dfb8342)
- Release v2.34.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (590e4f9)
- fix: flatten sidebar shot-count header from split-flap odometer to plain text (#823) (#825) (2754bce)
- Merge pull request #821 from mxkissnr/fix/820-chip-active-fill (b148878)
- Merge pull request #824 from mxkissnr/feat/822-static-machine-icon (4ea0e3d)
- Give static machine icons per-type geometry (Gaggiuino vs GaggiMate) (5a2326b)
- Convert three remaining filled-pill toggles to the bordered chip pattern (d6cc238)
- Merge pull request #819 from mxkissnr/fix/811-share-card-verdict (b0f3cb1)
- Merge pull request #818 from mxkissnr/fix/811-shots-view-boxes (98ae9cb)
- Share Card: score ring becomes typographic verdict, chart loses its box (6ec2f6d)
- Shots view: de-box the verdict line, grind-advice colors, sidebar avatar, topnav pill (581885d)
- Merge pull request #815 from mxkissnr/feat/811-instrument-tokens (8d37538)
- Catch the orders_types_saved sibling the icon sweep missed (550d94c)
- Replace the last text-glyph buttons and status glyphs with drawn icons (7108259)
- Add the missing CHANGELOG entry for the score-colour fix (f266d2d)
- Match the share card's score colour to the app's own rule (2febf53)
- Pull the share card onto the #811 tokens and always show an install code (357021e)
- Stop a comment from breaking the stylesheet, and guard the class (47fd1af)
- Add the stamp card view for the achievement catalogue (6e71ffd)
- Add achievement copy in six languages, and the tests that were missing (d73f9ad)
- Merge the chart theming work into the redesign branch (318ae9a)
- Wire the animated machine icon into the Live view (a851221)
- Add the achievements backend: schema, registry and event evaluation (2bac080)
- Add animated machine icon with live states (#811) (bbb98c3)
- Resolve chart and banner colours from the theme tokens (2e67197)
- Give the fill-styled buttons a themed surface (f091b87)
- Replace the shot view's tile walls and score ring with type (82aec2e)
- Replace the remaining emoji UI glyphs with drawn icons (03e0e3b)
- Regenerate the README screenshots for the new token layer (888d9f3)
- Make text on a semantic fill readable, and audit that direction (ee91032)
- docs: log the stylesheet token-application work in CHANGELOG (bde8f87)
- style: map padding/margin/gap onto the --sp spacing ladder (19bdfab)
- style: replace inline #52525b with the themed --gray-600 token (f9a13f3)
- style: collapse repeated font-family declarations to one inherited rule (fc1e7c3)
- style: border diet -- full borders only around clickable things (218d3a6)
- style: replace hardcoded #fff with themed role tokens (ba8236a)
- style: map font-size literals onto the --fs scale, drop uppercase labels (410c226)
- Move the token layer to cool graphite and fix the contrast failures under it (b5e665b)
- ci(dev-channel): retry the GHCR push once after a rate-limit failure (#810) (73129b9)
- Explain a closed direct port instead of showing a bare HTTP 401 (#808) (d882599)
- fix(dev-channel): sync options/schema into the dev manifest's config.yaml (#806) (8679840)
- Add expose_api_port option to close the token endpoint to the LAN (#804) (51faa32)
- fix: match X-Ingress-Path by prefix, not by pinned add-on slug (#802) (395c082)
- perf: lazy-load echarts/topojson-client/qrcode behind dynamic import() (#799) (f153ecb)
- test: add Playwright E2E smoke test on top of the screenshots harness (#798) (#800) (b5eb8a1)
- perf: split vendor libraries into separate chunks (#795) (#796) (8f13a79)
- fix: bundle Figtree locally instead of loading from fonts.bunny.net (#793) (#794) (c315be6)
- fix: resolve bag-scoped consumption with the same rule as remaining stock (#788) (#792) (6a66a9e)
- ci: sync apparmor.txt into the dev manifest repo (#790) (c9fa589)
- Add AppArmor profile for the add-on (needs complain-mode validation) (#787) (0deca1b)
- Hardening: bean-math parity test, apparmor.txt, coverage gate refresh, drop dead root lib/ (#786) (d58b239)
- chore: CI/build config hygiene — dependabot grouping, stale comment, dead root manifest (#781) (18e781e)
- fix: push LIVE_SNAPSHOT immediately on transport arrival, not just the 1s tick (df553bd)
- fix: remove redundant sidebar shot count, reorder flap counter before label (#777) (f3ba5a5)
- fix: theme swatch gradient clipping and overlapping sync-progress race (#774) (01d414f)
- chore: add local Docker smoke test for standalone install (#771) (3ba35c4)
- Bump the dev-dependencies group (#766) (6ae7f80)
- Bump better-sqlite3 from 13.0.2 to 13.0.3 in /gaggiuino-local-profiler (#767) (a7172b7)
- Bump express-rate-limit from 8.6.1 to 8.6.2 in /gaggiuino-local-profiler (#768) (023c0e1)
- Bump ws from 8.21.1 to 8.21.3 in /gaggiuino-local-profiler (#769) (1cd1856)
- feat: standalone Docker install support (Unraid, TrueNAS, HA Container) (#765) (6997c1c)
- Merge main into dev: resync after CHANGELOG duplicate-content fix (0d11f94)
- Merge pull request #763 from mxkissnr/fix/changelog-duplicate-content (db9263a)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (02092f3)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (0564055)
- Merge main into dev: resync after v2.32.0 release + CHANGELOG condense fix (3f5ad5d)
- Merge pull request #762 from mxkissnr/docs/760-changelog-condense-2.32.0 (4c25de9)
- docs: condense CHANGELOG.md's v2.32.0 entry, adopt short-entry convention (2a7219d)
- Merge pull request #761 from mxkissnr/fix/760-codeql-xss-suppression (d82845b)
- chore: add CodeQL in-source suppression comments for verified false positives (#760) (96c0834)
- Merge pull request #759 from mxkissnr/release/v2.32.0 (99a0593)
- fix: restore whats-new.js release history lost during dev-cycle squash (d4a1934)
- fix: use hostname parsing instead of substring match in GitHub API fetch stub (75c0453)
- release: v2.32.0 (8e5e12c)
- Fix syncInstallId() never actually firing on its first run (#758) (366f9ac)
- Merge pull request #756 from mxkissnr/feature/755-raw-db-import (801b4b7)
- Fix CodeQL type-confusion false positive in import-db route (b810356)
- Add raw database import counterpart to the dev-only DB export (6d93df2)
- Merge pull request #754 from mxkissnr/feature/753-machine-default-delete (8269a23)
- Allow changing the default machine and deleting any machine (76ede8d)
- Merge pull request #751 from mxkissnr/fix/750-wizard-install-id-reset (9249d8e)
- Fix setup wizard staying suppressed after an add-on data wipe (53984b8)
- Merge pull request #749 from mxkissnr/fix/748-wizard-test-connection-closes (67aa094)
- Fix setup wizard closing itself on Test connection, duplicate machine (#748) (dc796c0)
- Merge pull request #747 from mxkissnr/fix/746-wizard-trigger-empty-host (afd0656)
- Trim whats-new.js back to MAX_ENTRIES=8 (drop oldest, v2.27.3) (32d9574)
- Fix setup wizard never auto-opening on a real fresh install (#746) (a8c18e4)
- Merge pull request #745 from mxkissnr/feature/744-setup-wizard (e0338c8)
- Merge remote-tracking branch 'origin/dev' into feature/744-setup-wizard (b1c3cbd)
- Add guided first-run setup wizard (274e2de)
- Push Live view telemetry/preheat and shot counter over SSE (#743) (06bda45)
- Document multi-machine state invariant after third recurrence (823cb03)
- Try two SSE hardening techniques against HA Ingress buffering (#741) (0641e85)
- Fix SSE sync-progress still updating in blocks over HA Ingress (#739) (185fb51)
- Push shot-import progress over SSE, with automatic polling fallback (#737) (93c08ba)
- Fix machine settings follow-ups: keep test dialog open, fix stale shot count, catch backgrounded sync toasts (#734) (5e58da7)
- Fix machine setup UX follow-ups: sync only on explicit save, progress-bar layout, completion toast (#732) (8f719d0)
- Simplify machine test button to save-then-test, sync on every save, add import progress (#730) (657500b)
- Stop an out-of-range shot id from wedging default-machine sync forever (#720) (7f37676)
- Add "Save & test" combined action to the machine form (#728) (d4910f3)
- Trigger an immediate sync on reachability recovery and on machine-config save (#726) (a1aa12a)
- Add dev-channel-only raw SQLite DB export endpoint (#724) (adf12db)
- Skip permanently-missing (404) shot ids during backfill instead of aborting sync forever (#723) (2d3b95c)
- Merge main into dev: resync after v2.31.0 release + post-release CHANGELOG cleanup (93589b9)
- Allow an empty machine host, skip cleanly instead of a placeholder fallback (c049e11)
- Log raw /latest response body from the machine (a62b690)
- Log per-shot response time during backfill (e09da76)
- Add registry snapshot + full request tracing to debug logging (0a91814)
- Fix startup log's Machine URL line to read the registry, not raw options.json (7621f39)
- Show dev build tag in the startup log line (507adcf)
- Add periodic connectivity summary log for machine host (f5cdd56)
- Add debug-gated logging for sync 404s and brew-event flapping (db19341)
- Log options.json key set at startup for stale-schema diagnosis (#707) (24de8ea)
- ci: decouple dev manifest publish from armv7/aarch64 builds (6c92680)
- fix: suppress stable-release update banner on dev builds, show build id in dev banner (aaaf183)
- feat: expose each machine's theme in GET /api/status machines[] (954a40f)
- ci: build armv7 and aarch64 images for the dev channel too (81749ce)
- fix: getMachineUrl() always appends /api/shots regardless of input format (91077d0)
- fix: await loadLibrary() before loadData() to fix stale Basket/Puck Screen on first load (34f397c)
- fix: wire live pump-flow reading into the live-shot accumulator (24b1570)
- fix: bump nanoid to patch GHSA-2v37-7h3g-55p8 DoS vulnerability (4980db6)
- feat: deprecate machine_host/switch_entity add-on options (#662) (#697) (5297a84)
- docs: remove personal attribution from CHANGELOG entries (#696) (ae724be)
- docs: remove personal attribution from CHANGELOG entries (#695) (32ebc66)
- chore: firmware-check pagination + grinder-stats dedup (#673, #674) (#694) (d3c993a)
- Release v2.31.0 (41f6217)
- release: v2.31.0 (0ddc38d)
- fix: wire autocomplete onto the shot-defaults Grinder field (#692) (893849f)
- chore(dev): switch dev build version to a UTC timestamp (#690) (6fd52c3)
- fix: dev-banner overlay + wrong changelog path for GLP DEV updates (#688) (07f40c8)
- feat: on-duration status, edge-swipe drawer, dev-build banner, restore reload (#685) (1056bd1)
- refactor: consolidate resolveMachine()/requireSettingsProxySupport() into their canonical files (#680) (45f96f8)
- fix: allow same-origin camera access so the barcode/QR scanner works (#678) (f79ff6a)
- fix: add SIGTERM/SIGINT handler so add-on stop exits cleanly (#676) (0b59de4)
- docs: document dev-first branch workflow in CLAUDE.md (#672) (db0d708)
- Round 08-06: release-check retry, shot defaults, firmware version check, basket/puck-screen analytics (#669) (225da8a)
- Retry release-existence check to tolerate merge-to-publish gap (3d739e4)
- Merge pull request #664 from mxkissnr/release/v2.30.0 (1f51041)
- Use Array.isArray, not just Buffer.isBuffer, as the CodeQL barrier (#665) (788afc1)
- Add explicit type/format barriers for CodeQL false positives (#665) (e201f9c)
- Release v2.30.0 (93fec89)
- Retry the post-power-on sync a few times instead of a single attempt (#663) (8da82c7)
- Reconcile machine host/switch entity after backup restore (#661) (dbafc14)
- Add time to backup filenames, not just the date (8acdb2d)
- Clear backup modal passphrase fields on close, not just its bundle state (6f74993)
- Fix dev-9 regression: attribute-based file input selector broke on the new accept value (48d5c9e)
- Export backup as a real .zip instead of base64-embedding images in JSON (c2a6a9d)
- Fix Enter key in backup passphrase field; log skipped images in export (935c524)
- Back up shot photos too, by scanning the image directory instead of a hand-maintained entity list (1517cae)
- Show the dev-channel build tag next to the app version, on GLP DEV only (3435b47)
- Give the restore dry-run preview its own rate-limit budget (87700f6)
- Mirror the status dot's tooltip on the rail footer dot too (#655 follow-up) (8ab9be0)
- Fix status dot/Live tab never reflecting machine reachability (#655) (5b8bb42)
- Fix the API-token/MQTT-login checkbox not actually being included in an export (f24f571)
- Log what changed with every dev build (9467130)
- Complete the backup: missing tables, trash, photos, selective sections, encrypted secrets, dry-run preview (27ef29c)
- Document the absent-vs-cleared option distinction (fc0ce62)
- Distinguish an absent add-on option from a cleared one (a4b08d3)
- Don't fail the dev manifest job when the version is already current (1b80fac)
- Introduce a machine-config registry facade; end #638/#641/#643/#648's class of bugs (7d3e715)
- Point dev channel at the renamed glp-dev-app repository (52bcd35)
- Add dev channel build for testing on a real HA instance (df3c556)
- Adopt add-on option changes into the machine registry (38b6c89)
- Fix native <datalist> UX and non-scrolling mobile tab bars (e534b4b)
- Fix dead barcode scan (CSP block), German-only log timestamps, and German-default language fallback (c2a43ce)
- Merge pull request #650 from mxkissnr/release/v2.29.0 (1ec4367)
- Release v2.29.0: Baskets & Puck Screens, docs/screenshots/dev-stats refresh (031d8a5)
- Merge dev into release/v2.29.0 (f09cda8)
- test(library): cover Baskets/Puck Screens CRUD, images, and annotation roundtrip (4d3dd02)
- feat(library): add Baskets and Puck Screens frontend + i18n (#635) (229200f)
- feat(library): add Baskets and Puck Screens backend (#635) (8bab324)
- Merge main into dev (v2.28.0 release resync) (c8fb4eb)
- fix: resolve four low-severity audit findings (#648) (#649) (a5f02d2)
- fix(shots): guard loadData() against overlapping/out-of-order responses (#646) (91cc3c4)
- fix(switch-entity): resolve default machine's switch_entity from the registry, not stale options.json (#647) (d1e0c4a)
- fix: guard against unhandled promise rejections in background timers (#645) (5f4655a)
- Chore(deps): Bump better-sqlite3 in /gaggiuino-local-profiler (#630) (fe0f276)
- fix(sync): resolve default machine's host from the registry, not stale options.json (#641) (c973bc5)
- Chore(deps): Bump actions/upload-artifact from 4.6.2 to 7.0.1 (#632) (dd7edac)
- Chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#631) (ca7b55f)
- Chore(deps): Bump axios in /gaggiuino-local-profiler (#629) (19d98a6)
- Revert "docs: document standalone Docker install (non-HA-OS environment) (#640)" (c3e7c54)
- Chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#628) (ac457e8)
- Chore(deps-dev): Bump the dev-dependencies group across 1 directory with 2 updates (#627) (83c74c0)
- docs: add AI-generated-project disclaimer to README (#637) (e5e71f8)
- docs: document standalone Docker install (non-HA-OS environment) (#640) (db904fd)
- ci: fail loudly when config.yaml version has no matching GitHub release (#634) (774efd3)
- Downgrade version from 2.29.0 to 2.28.0 (#633) (392f2de)
- feat(dev-stats): real Claude Pro subscription cost + hours-of-development estimate (v2.29.0) (#625) (6032ec2)
- Merge main into dev (v2.28.0 release resync) (9b0ed91)
- Merge pull request #624 from mxkissnr/release/v2.28.0 (c4df24b)
- chore(release): v2.28.0 dev-stats + screenshot refresh (173bf5c)
- feat: in-app "What's New" changelog in Settings (v2.28.0) (#622) (be85faa)
- fix(machines): evict stale live-WS session on machine delete/host-change (#621) (5b36899)
- fix(machine-state): prefer live-transport sensorSnap over REST for temperature/pressure/weight (#619) (64794e8)
- Move preheat-ready/low-stock notify toggles to Settings page (#614) (#618) (33a094b)
- Merge remote-tracking branch 'origin/main' into dev (2e3dafe)
- chore(release): v2.27.1 dev-stats, CHANGELOG security entry, dependency bumps (#617) (77fbdc4)
- Transport logging + architecture diagram fix (#611, #612) (#613) (46b5831)
- Merge main into dev (v2.27.0 release resync) (6d5ee26)
- Regenerate screenshots and dev-stats for v2.27.0 (#609) (0c2ce3a)
- Chore(deps): Bump undici in /gaggiuino-local-profiler (#607) (4c9ea4f)
- MQTT as an alternative live-data transport with Supervisor broker auto-discovery (#608) (2731e65)
- Add per-notification-type toggles in Settings (#603) (#606) (f09d83b)
- Default machine's colour theme drives the whole app UI accent (#604) (#605) (aab0c1c)
- Chore(deps-dev): Bump postcss in /gaggiuino-local-profiler (#602) (1cd6679)
- Merge main into dev (v2.24.0 release resync) (c77f1f0)
- Merge pull request #601 from mxkissnr/release/v2.24.0 (d86ce29)
- release: bump to v2.24.0, regenerate screenshots and dev-stats (9d75372)
- Merge remote-tracking branch 'origin/main' into dev (fccc469)
- Add Gaggiuino settings + control API proxy (#597) (#599) (ef7921f)
- Merge remote-tracking branch 'origin/main' into dev (04eef92)
- Add per-machine colour theme + detailed Gaggia Classic machine icon (#595) (49ba7fd)
- Center logo.svg text block vertically in banner (#593) (0f77cdf)
- Center logo.svg text block vertically in banner (9ed559a)
- Merge pull request #592 from mxkissnr/release/v2.23.1 (e0d5a2c)
- release: regenerate screenshots and dev-stats for v2.23.1 (5902cde)
- Merge pull request #591 from mxkissnr/dev (2e73670)
- fix: fill remaining width in Bibliothek/Einstellungen, fix mobile power icon (a3edb48)
- Merge pull request #588 from mxkissnr/release/v2.23.0 (cf1c55e)
- release: regenerate screenshots and dev-stats for v2.23.0 (f6dc799)
- Merge pull request #587 from mxkissnr/dev (49e31a4)
- Merge origin/main into dev: reconcile v2.23.0 (REST profile-write, #580) with dial-in/settings UI fixes (#584, #585) (8f94902)
- Merge pull request #586 from mxkissnr/feat/580-rest-profile-write (84357c1)
- Profile create tries REST (POST /api/profile) before WebSocket fallback (23ec732)
- fix: persist dial-in shot count, make dial-in/settings grids fill window width (73fd805)
- Merge pull request #582 from mxkissnr/dev (4bd0eee)
- Release prep for v2.22.0: regen dev-stats/screenshots, fix release-notes rule (57c5733)
- Auto-sync descaling/backflush maintenance from machine's native Service Log (2decabc)
- Profile detail read: try REST GET /api/profile/:id, fall back to WebSocket (2736763)
- Fix package.json version drift from the 2.21.1 patch release (5391af1)
- Fix bean stock deduction for retroactively-assigned shots and mobile card overflow (61c1a34)
- Merge pull request #574 from mxkissnr/dev (0f14174)
- Scope write permissions to job level, not workflow top-level (60eab75)
- Merge pull request #572 from mxkissnr/dev (57d1380)
- Pin GitHub Actions and Docker base image by hash, add token permissions (f47211c)
- Pin ossf/scorecard-action to a real release SHA (#569) (#570) (114083a)
- Add dependency-review, npm cache, and OSSF Scorecard CI workflows (#568) (9ff5c65)
- Merge pull request #566 from mxkissnr/release-batch (fd27d7a)
- Release v2.21.0: beanId persistence, ecosystem-audit refactor batch, coverage gate (5f6e4ab)
- Persist beanId on POST /api/orders (#563) (#565) (a5ee1a9)
- Ecosystem-audit refactor batch: #548-#555 (8 issues, no behavior change) (#564) (9ccbc05)
- Update CONTRIBUTING.md code-notes table to the current architecture (#562) (6be07f3)
- Add vitest coverage-v8 provider and enforce coverage gate in CI (#561) (51b7ebd)
- Merge pull request #560 from mxkissnr/release/v2.20.1 (480b53a)
- Release v2.20.1: bump version, changelog, dev-stats (587cb9d)
- Chore(deps-dev): Bump playwright (#544) (e8d33f9)
- Chore(deps): Bump express-rate-limit in /gaggiuino-local-profiler (#545) (9bdd331)
- Order-mine identity check + port-8099-default doc warning (#547, #546) (#559) (82ab8b9)
- Merge pull request #543 from mxkissnr/release/v2.20.0 (3985776)
- Release v2.20.0: bump version, changelog, docs, screenshots, dev-stats (c6ebb84)
- Fix races on shared UI state, mobile sidebar overlap, and ready-by preheat backend (#542) (2630a8f)
- Merge branch 'main' into dev — release-check screenshot precision (#537/#539) (d0104bf)
- release-check: only flag screenshots stale for visually-relevant public-src/ changes (#539) (d3e2c29)
- Merge main into dev (v2.19.3 release resync) (df3a90b)
- chore(release): v2.19.3 (#538) (f8d777b)
- Merge branch 'main' into dev — render-race fix (#526) (8347662)
- fix: re-render library/analytics views once late-loading data arrives (#526) (#535) (2495f20)
- Merge remote-tracking branch 'origin/main' into dev (a4db3ab)
- Release v2.19.2: fix /api/token direct-port regression from v2.19.1 (#536) (0df0526)
- Serve /api/token to any caller that can reach the port (#534) (b0405ed)
- Merge branch 'main' into dev — v2.19.1 release (token-storage fix, dev-stats scope fix, ESLint 10 CI gate) (61cb965)
- docs: fix CHANGELOG.md, ESLint 10 not 9 (v2.19.1 entry) (#532) (879daab)
- Release v2.19.1 (#531) (99333b4)
- Fix historyScope() silently falling back to HEAD (#530) (9b6699b)
- Merge branch 'main' into dev — token-storage fix, screenshots, dev-stats scope (c2878db)
- Make dev-stats independent of the checked-out branch (#528) (c43c73e)
- chore: refresh screenshots and dev-stats for release gate (#525) (b7a18e2)
- Stop persisting the GLP API token to localStorage (#524) (4d43a19)
- Merge branch 'main' into dev — Lint-Gates (ESLint 10 + release:check) nach dev übernehmen (f79766c)
- Add ESLint 9 flat-config CI gate + release-check script (#520) (14677dc)
- Sync dev with main after v2.19.0 release (32bf819)
- Release v2.19.0 (#518) (8e88e82)
- fix: drop in-app add-on self-update, revert hassio_role: manager (#514/#515 unreleased) (#517) (695be2a)
- fix: grant hassio_role: manager so in-app add-on self-update stops 403ing (#515) (2c254eb)
- Sync dev with main after v2.18.2 release (701d633)
- Release v2.18.2 (#513) (b019990)
- fix: mobile shot search no longer force-closes drawer on keyboard open (#512) (96f67be)
- Vendor Chart.js/ECharts/topojson-client/QRCode instead of cdn.jsdelivr.net (#510) (435f128)
- Release v2.18.1 (#508) (15a7cf0)
- fix: resolve npm audit findings (body-parser DoS, js-yaml ReDoS) (2aa8d7d)
- Merge remote-tracking branch 'origin/main' into dev-sync (5e8ea1e)
- Release v2.18.0 (#507) (e1d805d)
- Add optional speciality/normal category field to bean model (#506) (0fcea6f)
- Merge branch 'main' into dev (5b60284)
- Release v2.17.0 (#504) (c90c682)
- Track which frozen portion a shot used, auto-deduct from the library (#503) (fd09a2c)
- Merge remote-tracking branch 'origin/main' into dev (6d3a087)
- Release v2.16.5 (#501) (735cc6d)
- Represent blend components fully and extract bullet-list brew recipes (#500) (49b3b28)
- Sync dev with main after v2.16.4 release (6b6a372)
- Release v2.16.4 (#497) (7a17a73)
- Extract flavor notes from an all-caps slash-separated .additional-info line (#496) (e18c481)
- Sync dev with main after v2.16.3 release (41c4bb6)
- Release v2.16.3 (#494) (4fa71ff)
- Fix the actual root cause: custom-shopify import path never ran HTML enrichment (#493) (80523a4)
- Sync dev with main after v2.16.2 release (950b6e1)
- Release v2.16.2 (#491) (bc40abf)
- Add opt-in ?debug=1 diagnostic field to the import response (#490) (c95eadb)
- Merge remote-tracking branch 'origin/main' into dev (da2abb9)
- Release v2.16.1 (#488) (2d309e2)
- Fix browser caching stale bean-import responses forever (#487) (84e1a83)
- Sync dev with main after v2.16.0 release (1225deb)
- Release v2.16.0 (#485) (9e3ea8a)
- Add a debug-logging add-on option, instrument the import flow with it (#484) (3d97934)
- Merge remote-tracking branch 'origin/main' into dev (7343776)
- Release v2.15.2 (#482) (1c79188)
- Log generic-Shopify HTML-enrichment fetch failures instead of swallowing them (#481) (946d478)
- Sync dev with main after v2.15.1 release (5af1898)
- Release v2.15.1 (#479) (d5a25a6)
- Release v2.15.0 (#476) (335283d)
- Release v2.14.0 (#468) (7583a3e)
- Release v2.13.5 (#465) (f845e8d)
- Release v2.13.2 (#460) (3ed448a)
- Merge pull request #458 from mxkissnr/release/v2.13.1 (6fc9c7c)
- Release prep v2.13.1: README features table + regenerated screenshots (e33174f)
- Correct #456: beanId-first matching must fall back to name for a truly-deleted bean (000a857)
- Show a hint when a shot's score used the bean's own brew target (v2.13.0) (40e9b77)
- Bump to 2.12.2, changelog entry for #456 (3ec1642)
- Backfill beanId on historical annotations, add #456 regression tests (fa170e5)
- Migrate bean<->shot matching from name-string to stable beanId (6b8e48f)
- fix: prefer variant option label over unreliable Shopify weight field (447a040)
- Merge pull request #453 from mxkissnr/release/v2.12.0 (5871817)
- Regenerate dev-stats for v2.12.0 release (8342e9e)
- Regenerate README screenshots for v2.12.0 (7597399)
- Score shots against bean's own brew recommendation, offer Brew Guide extra recipes for import (v2.12.0) (#452) (d4ca206)
- Fix mobile drawer stale shot list and missing topbar machine name, add shot photo to header (v2.11.0) (#449) (cdb0864)
- merge: bring main's v2.10.0 release commit back into dev (b8b4114)
- Release v2.10.0 (#445) (35a9d87)
- Configurable mobile bottom nav (#443) (#444) (58d7c70)
- Release v2.9.0 (#442) (59bc6a2)
- Regenerate dev-stats for v2.8.0 (236bdf9)
- Release v2.8.0 (#437) (1eb9002)
- Release v2.7.1 (#435) (67d17a0)
- Release v2.7.0 (#427) (a74cd6f)

## dev-20261002_2023 — 2026-10-02

- ci: build and smoke-test the browser demo in PR CI (#1316) (cf953d1)

## dev-20261002_2017 — 2026-10-02

- fix(demo-fixtures): allow the loopback range in the leak check (#1318) (98c8687)

## dev-20261002_2002 — 2026-10-02

- Part of #1241: acceptance protocol format and release-check gate (#1314) (2443ee6)

## dev-20261002_1830 — 2026-10-02

- ci: watch GaggiMate and Gaggiuino for upstream firmware and API changes (#1313) (55239fd)

## dev-20261002_1640 — 2026-10-02

- Merge pull request #1310 from mxkissnr/ci/deadcode-gate-1285 (a57c950)
- ci: fail on unreachable Go functions (deadcode gate) (55ec7d4)

## dev-20261002_1635 — 2026-10-02

- Merge pull request #1309 from mxkissnr/ppops/remove-test-only-dead-go-funct-1790958146 (2a44904)
- #1285 D2: record why internal/machines/proto/messages.go is untouched (052405c)
- #1285 D2: delete test-only dead Go functions with no reachable callers (26861ca)
- #1285 D2: move test-only Go helpers into _test.go files (62468a2)

## dev-20261002_1619 — 2026-10-02

- Merge pull request #1308 from mxkissnr/ppops/gaggimate-v190-merge-partial-e-1790957171 (31553da)
- docs(machines): explain why GaggiMate GetStatus mapping is unchanged (52a75a8)
- fix(machines): merge partial GaggiMate v1.9.0 evt:status frames (c769798)

## dev-20261002_1605 — 2026-10-02

- Merge pull request #1307 from mxkissnr/ppops/1200-part-3b-11-last-node-era-1790956283 (20eed05)
- Address review: drop the CHANGELOG entry and reword the proto doc (d01ea10)
- Add CHANGELOG entry for the Node-era comment cleanup (0428c66)
- Drop the last Node file references from index.html and tokens.css (1571246)
- Drop go/RESEARCH.md and its Node-era provenance references (9c8e884)

## dev-20261002_1550 — 2026-10-02

- Merge pull request #1306 from mxkissnr/ppops/1200-part-3b-10-remove-the-las-1790955621 (079fd34)
- Remove Node-era comments from frontend modules and their tests (6a253a9)
- Remove Node-era comments from ingress, auth, ratelimit and machine tests (2d3f3f0)

## dev-20261002_1539 — 2026-10-02

- Merge pull request #1305 from mxkissnr/ppops/1200-part-3b-9-remove-node-era-1790953783 (798bf08)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-9-remove-node-era-1790953783 (778139a)
- Drop CHANGELOG entry for the OpenAPI description fix (b00ce77)
- Add CHANGELOG entry for the OpenAPI description fix (e8d68d1)
- Fix openapi.yaml descriptions to match generated API types (3614b8a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-9-remove-node-era-1790953783 (7de7db5)
- Tidy stale JS file names in backup-modal markup test comments (5b9e9bc)
- Remove Node-era comments from views and their tests (8a7c96a)
- Remove Node-era comments from i18n, machine icon and shared modules (db77cb4)
- Remove Node-era comments from frontend components and schema (bd345f0)

## dev-20261002_1523 — 2026-10-02

- Merge pull request #1304 from mxkissnr/ppops/1200-part-3b-8-remove-node-era-1790953546 (c089107)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-8-remove-node-era-1790953546 (af6fa6d)
- Remove Node-era comments from debug package (33420fe)
- Remove Node-era comments from mqtt package (37dc7dc)
- Remove Node-era comments from auth package docs and helpers (d70dfd4)
- Remove Node-era comments from maintenance handlers, repository and service (9495e2c)
- Remove Node-era comments from maintenance docs, model and service test (ac614f4)
- Remove Node-era comments from orders handlers and their tests (4809353)
- Remove Node-era comments from orders doc, tests and options (5ea6877)

## dev-20261002_1517 — 2026-10-02

- Merge pull request #1302 from mxkissnr/ppops/1200-part-3b-6-remove-node-era-1790952494 (0a75e2a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-6-remove-node-era-1790952494 (2f406b0)
- Tidy remaining reference-implementation mention in proto wire decoder (f139d6d)
- Remove Node-era comments from the proto wire package (239b70b)
- Remove Node-era comments from machines adapters, live and WS clients (59652ce)
- Remove Node-era comments from machines doc and GaggiMate adapters (0e72291)
- Remove Node-era comments from machines control and profile handlers (8011db5)
- Remove Node-era comments from machines registry, firmware check and handlers (90946b3)
- Remove Node-era comments from machines model, adapter, ssrf and validation (5d19cee)

## dev-20261002_1512 — 2026-10-02

- Merge pull request #1301 from mxkissnr/ppops/1200-part-3b-7-remove-node-era-1790952868 (1074680)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-7-remove-node-era-1790952868 (38f3bf8)
- Restore ComputeBeanRemaining signature removed while cleaning comments (f03bb0a)
- Remove Node-era comments from library sanitize, scan, service, ssrf and update (812732f)
- Remove Node-era comments from library model, image, orders support and tests (e72b4c1)
- Remove Node-era comments from library HTTP handlers and geo (2a576ee)
- Remove Node-era comments from library package docs and create/contract (2ba8cb1)

## dev-20261002_1501 — 2026-10-02

- Merge pull request #1300 from mxkissnr/ppops/1200-part-3b-5-remove-node-era-1790951762 (bc536c6)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-5-remove-node-era-1790951762 (ca0b66d)
- Reword Upsert machineId fallback comment without migration and JS wording (3bb3273)
- Remove Node-era comments from remaining shots tests and palette (ffae683)
- Remove Node-era comments from shots HTTP handlers (1118dbd)
- Remove Node-era comments from shots service, repository and validation (b0ede5f)
- Remove Node-era comments from shots model and score (06d06c1)
- Remove Node-era comments from shots card renderer and metrics (0f2b63b)

## dev-20261002_1450 — 2026-10-02

- Merge pull request #1299 from mxkissnr/ppops/1200-part-3b-4-remove-node-era-1790951520 (d9b8abc)
- Merge pull request #1298 from mxkissnr/ppops/1200-part-3b-3-remove-node-era-1790951332 (927db38)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-4-remove-node-era-1790951520 (85047df)
- chore: gofmt auto-fix (ppops-harvest) (a7ef21d)
- Remove Node-era comments from system polling loop and its tests (019c239)
- Remove Node-era comments from system sync and sync_triggers (d7bd5c6)
- Remove Node-era comments from system handlers/helpers tests (d5403c0)
- Remove Node-era comments from system handlers.go (c56f828)
- Remove Node-era comments from system options/version/preheat (7e0c887)
- Remove Node-era comments from system package docs/runtime/status (c559e5e)
- Remove Node-era comments from system demo/derive/contract tests (d6fb149)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-3b-3-remove-node-era-1790951332 (4058c77)
- Remove Node-era comments from system constants/switch/openapi (bdb7bcf)
- Use US spelling in internal/ratelimit doc comment (84be8a0)
- Remove Node-era comments from internal/httputil and internal/config (bb796db)
- Remove Node-era comments from internal/netguard and internal/webapp (80fb8dd)
- Remove Node-era comments from internal/img and internal/ratelimit (a56bcbe)
- Remove Node-era comments from internal/sse (9990602)

## dev-20261002_1438 — 2026-10-02

- Merge pull request #1297 from mxkissnr/ppops/1200-part-3b-1-remove-node-era-1790950569 (6f02e33)
- Correct backup atomicity comments to describe per-section transactions (e7a0162)
- Revert CHANGELOG entry for the comment-only cleanup (0915459)
- Add CHANGELOG entry for Node-era comment cleanup (8a5c436)
- Drop remaining Node constant names from importer/backup comments (9babca2)
- Remove Node-era comments from backup handlers, image, restore and streaming (91b04f3)
- Remove Node-era comments from backup bundle/crypto/kv/model docs (317e4d9)
- Remove Node-era comments from importer package (c8f386a)

## dev-20261002_1434 — 2026-10-02

- Merge pull request #1296 from mxkissnr/ppops/1200-part-3b-2-remove-node-era-1790950594 (e5abc42)
- Revert the CHANGELOG entry: comment-only cleanup is not user-visible (6f4b094)
- Add CHANGELOG entry for the Node-era comment cleanup (0db809a)
- Remove Node-era comments from ha and cmd packages (2351e4f)
- Remove Node-era comments from db package (6bcdc5e)
- Remove Node-era comments from achievements package (e358bf2)

## dev-20261001_1954 — 2026-10-01

- Merge pull request #1295 from mxkissnr/chore/1200-p3a-internal-web-comments (acc22e0)
- Remove stale internal/web references from comments (0f728d4)

## dev-20261001_1926 — 2026-10-01

- Merge pull request #1294 from mxkissnr/ppops/1288-m2b-document-the-mcp-sett-1790881764 (37b265f)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2b-document-the-mcp-sett-1790881764 (6620a9a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2b-document-the-mcp-sett-1790881764 (e8a0cd3)
- Part of #1288 (afeb23b)
- Part of #1288 (6eb849e)
- Part of #1288 (1834537)

## dev-20261001_1919 — 2026-10-01

- Merge pull request #1293 from mxkissnr/ppops/1288-m2a-mcp-settings-card-in-1790881712 (2082b29)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m2a-mcp-settings-card-in-1790881712 (fdc183a)
- Part of #1288: document that the MCP schemas come from the generated schema.gen.ts (f77307e)
- Part of #1288: test the MCP settings card and update the changelog (baa5fc7)
- Part of #1288: add the MCP settings card and wire it into Settings (7b654f9)
- Part of #1288: add MCP settings API client (63c6394)

## dev-20261001_1911 — 2026-10-01

- Merge pull request #1292 from mxkissnr/ppops/1286-r2-unlock-the-backup-and-1790881032 (0f4e478)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1286-r2-unlock-the-backup-and-1790881032 (437fba2)
- Part of #1286 (88a6586)
- Part of #1286 (c56f0c6)
- Part of #1286 (c068663)

## dev-20261001_1906 — 2026-10-01

- Merge pull request #1291 from mxkissnr/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (3616f3f)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (d36e200)
- Part of #1288 (7a72202)
- Part of #1288 (f377745)
- Part of #1288 (44e3b1c)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1288-m1-mcp-settings-in-the-ap-1790880070 (e9f7763)
- Part of #1288: drop the CHANGELOG entry per review (c6ed3ed)
- Part of #1288: cite the plan's reference files, none of which need edits (b55f00a)
- Part of #1288: mount MCP unconditionally and expose its settings API (cdb1ecb)
- Part of #1288: store MCP settings in the app database (0a6287b)

## dev-20261001_1857 — 2026-10-01

- Merge pull request #1290 from mxkissnr/ppops/1286-r1-unlock-the-profile-bad-1790879178 (10a22ee)
- Revert the internal-only CHANGELOG entry per review (9c14093)
- Add CHANGELOG entry for the removed registry comment (720ae33)
- Part of #1286 (51ab8e5)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1286-r1-unlock-the-profile-bad-1790879178 (014c60c)
- Document why the profile badge predicates in registry.go are unchanged (dd12007)
- chore: gofmt auto-fix (ppops-harvest) (8945922)
- Unlock the First Profile and Tinkerer badges again (cd46abb)

## dev-20261001_1844 — 2026-10-01

- Merge pull request #1289 from mxkissnr/ppops/1285-d1-delete-go-functions-th-1790879473 (c7d8326)
- Revert the CHANGELOG entry per review (bfb7aa4)
- Add CHANGELOG entry for the removed dead Go helpers (2d6782b)
- #1285 D1: delete Go functions that nothing calls, not even tests (5d7aea2)

## dev-20261001_1830 — 2026-10-01

- Merge pull request #1287 from mxkissnr/ppops/1200-u4-delete-go-code-that-on-1790878686 (2838dde)
- Revert the CHANGELOG entry per review (plan scopes this to 8 files, no CHANGELOG) (57c49a0)
- Add CHANGELOG entry for removed /ui/-only Go code (d8df094)
- Point shots paging comments/tests at GetPage after GetRecent removal (50953e8)
- Remove shots.ComputeGrindAdvice and GetRecent/GetRecentTrash dead code (00b40b4)
- Remove machines/orders validators only the removed /ui/ pages called (af6562e)

## dev-20261001_1816 — 2026-10-01

- Merge pull request #1284 from mxkissnr/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (a86c023)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (64702be)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3a-remove-the-tem-1790877566 (41a495e)
- Revert the CHANGELOG entry for the templ toolchain removal (6a3e24c)
- Add CHANGELOG entry for the templ toolchain removal (20e5e1e)
- Remove the dead templ toolchain and /ui/ docs (4f7bd34)

## dev-20261001_1811 — 2026-10-01

- Merge pull request #1283 from mxkissnr/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (1ea0b50)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (98b550f)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u3b-remove-the-orp-1790877174 (ea03b9b)
- Revert the CHANGELOG entry (0e9957b)
- Add CHANGELOG entry; note main.go and README scope (b9a4a8f)
- Remove the orphaned orders-update SSE event and HTML payload (4a9a464)
- Remove the orphaned orders OnQueueChanged hook (7380d12)

## dev-20261001_1804 — 2026-10-01

- Merge pull request #1282 from mxkissnr/cleanup/1200-workflows-drop-templ (10c5d9e)
- Drop the templ codegen steps from CI (5f16d2e)

## dev-20261001_1759 — 2026-10-01

- Merge pull request #1281 from mxkissnr/ppops/1270-c1-port-viteconfigjs-and-1790872696 (16f933b)
- Merge branch 'dev' into ppops/1270-c1-port-viteconfigjs-and-1790872696 (3db1cc2)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1270-c1-port-viteconfigjs-and-1790872696 (ac0a257)
- Part of #1270: scope notes for the process review (no file changes) (4732d5c)
- Part of #1270: drop the CHANGELOG hunk per review (2a77bd3)
- Part of #1270: changelog the config port; scope #1200 U1 files out (26fc3d2)
- Part of #1270: declare node:fs cpSync/existsSync for the ported vite config (9b74dbe)
- Part of #1270: lint ported build configs and update references (b3d1324)
- Part of #1270: port vite.config.js and vitest.config.js to TypeScript (6aaec28)

## dev-20261001_1750 — 2026-10-01

- Merge pull request #1280 from mxkissnr/cleanup/1200-u2-delete-internal-web (8f7cc53)
- Drop the templ generate step from the E2E harness (2dc4b2c)
- Delete the unused internal/web package (29ed82b)

## dev-20261001_1640 — 2026-10-01

- Merge pull request #1279 from mxkissnr/ppops/1200-part-1-u1-stop-serving-th-1790872003 (c6648c3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-part-1-u1-stop-serving-th-1790872003 (26c6091)
- Part of #1200: update the smoke checks and changelog for the removed /ui/ pages (88bffdb)
- Part of #1200: correct the webapp route comments now that /ui/ is gone (bad046b)
- Part of #1200: stop serving the frozen /ui/ templ pages (ae7aed3)
- Merge pull request #1278 from mxkissnr/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (24d9e95)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (d9b6e91)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc2-docs-for-the-rebuilt-1790871120 (6dbb627)
- Part of #1267: document the rebuilt kiosk page (d157833)

## dev-20261001_1618 — 2026-10-01

- Merge pull request #1277 from mxkissnr/ppops/1267-kc1-uikiosk-redirects-to-1790870601 (13aa294)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kc1-uikiosk-redirects-to-1790870601 (691e8e7)
- Add /ui/kiosk redirect check to the smoke script (e7e4aa1)
- Assert the /ui/kiosk redirect in the ingress smoke test (3da617b)
- Redirect /ui/kiosk to the built kiosk page; drop the old standalone one (4510be7)

## dev-20261001_1612 — 2026-10-01

- Merge pull request #1276 from mxkissnr/ppops/1267-kb-the-ordering-kiosk-as-1790869612 (a475ed0)
- Part of #1267: keep the kiosk fix scoped to kiosk.css and its test (c0a1dcd)
- Part of #1267: document why machines-settings.ts is out of scope for the kiosk fix (972d06a)
- Part of #1267: add CHANGELOG entry for the kiosk light-theme fix (c8720e9)
- Part of #1267: fix kiosk light-theme accent contrast and drink-grid sizing (467e69a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-kb-the-ordering-kiosk-as-1790869612 (2ccbcb9)
- Part of #1267: document the plan's reused modules as out of scope (d754ae5)
- Part of #1267: read the kiosk theme without a useless reassignment (8b7fdd4)
- Part of #1267: keep e-ink disabled buttons distinguishable (a92e69d)
- Part of #1267: kiosk helper tests, token-contrast path, CHANGELOG (31bb2d6)
- Part of #1267: move design tokens to tokens.css and port the kiosk page (23181e9)

## dev-20261001_1554 — 2026-10-01

- Merge pull request #1274 from mxkissnr/ppops/1273-c1-annotation-writes-merg-1790868790 (35beb72)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1273-c1-annotation-writes-merg-1790868790 (9f74ade)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1273-c1-annotation-writes-merg-1790868790 (b3511ce)
- Part of #1273: note the library writeMu pattern as the lock donor (3355bce)
- Part of #1273: document annotate merge semantics in the API types (9b3c18e)
- Part of #1273: add annotation patch/merge tests (5d17018)
- Part of #1273: merge annotation patches instead of replacing (326a2e7)

## dev-20261001_1548 — 2026-10-01

- Merge pull request #1275 from mxkissnr/ppops/1267-kt-kiosk-translation-keys-1790868950 (c795eba)
- Part of #1267: drop the CHANGELOG entry for the kiosk keys (0ea3c58)
- Part of #1267: add CHANGELOG entry for the kiosk translation keys (48a0854)
- Part of #1267: add kiosk translation keys in all 6 languages (f9630bb)

## dev-20261001_1535 — 2026-10-01

- Merge pull request #1272 from mxkissnr/ppops/1267-ka-second-frontend-entry-1790867612 (4086f56)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1267-ka-second-frontend-entry-1790867612 (6882521)
- Part of #1267: drop the CHANGELOG entry — build-only, not user-visible (ce75474)
- Part of #1267: add the CHANGELOG entry and record the three untouched plan files (ee8792f)
- Part of #1267: add the kiosk page and register it with Vite (58336de)
- Part of #1267: build kiosk.html as a second frontend entry point (15d573c)

## dev-20261001_1522 — 2026-10-01

- Merge pull request #1271 from mxkissnr/ppops/1270-a1-record-go--typescript-1790867144 (88cae83)
- Part of #1270: allowlist entries are deferred ports, not files this slice changes (82b6331)
- Part of #1270: record the Go + TypeScript only rule and enforce it with an allowlist test (ab7ccb4)

## dev-20261001_1459 — 2026-10-01

- Merge pull request #1268 from mxkissnr/ppops/1200-p2c-drop-i18n-keys-and-op-1790865997 (148b1bb)
- Part of #1200: drop the CHANGELOG entry for this internal cleanup (38d0446)
- Part of #1200: note why go/cmd/server/main.go stays untouched (df67780)
- Part of #1200: drop the syncProgress field from the API description (2fee7a4)
- Part of #1200: drop the orphaned shot-import progress i18n keys (0983906)

## dev-20260930_2033 — 2026-09-30

- Merge pull request #1266 from mxkissnr/ppops/1200-p2b-remove-the-dead-front-1790798514 (8b4a2b0)
- Part of #1200: add the CHANGELOG entry and note the Go scope (fee68ab)
- Part of #1200: drop the polling half of the dead sync progress bar (30cc297)
- Merge branch 'dev' into ppops/1200-p2b-remove-the-dead-front-1790798514 (5d4f6e7)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2b-remove-the-dead-front-1790798514 (6831e9f)
- test: raise the style-css-parses scan budget above vitest default (Part of #1200) (7e0717f)
- Drop the CHANGELOG entry for the sync-cleanup slice (Part of #1200) (e529c3d)
- Add the CHANGELOG note and document the Go scope for the sync-cleanup slice (Part of #1200) (ef550c4)
- Remove the dead frontend sync-event handlers and the legacy sync progress bar (Part of #1200) (d623319)

## dev-20260930_2024 — 2026-09-30

- Merge pull request #1265 from mxkissnr/ppops/1200-p2a-remove-the-never-publ-1790798274 (541bbbe)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2a-remove-the-never-publ-1790798274 (d2d287b)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1200-p2a-remove-the-never-publ-1790798274 (00a5c67)
- Part of #1200: drop the CHANGELOG entry for the internal-only change (ca413fc)
- Part of #1200: add CHANGELOG entry for the SSE sync event constant removal (ed61839)
- Part of #1200: remove the never-published SSE sync event constants (Go side) (cad1839)

## dev-20260930_2017 — 2026-09-30

- Merge pull request #1264 from mxkissnr/ppops/1262-upgrade-typescript-to-603-1790798066 (362f2af)
- Part of #1102, for #1262: keep the style.css scan test under its timeout (a5e7fcd)
- Part of #1102, for #1262 (d9caae8)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1262-upgrade-typescript-to-603-1790798066 (0091dba)
- Part of #1102, for #1262: drop the CHANGELOG entry (dev tooling only) (33f5211)
- Part of #1102, for #1262: add CHANGELOG entry for the TypeScript 6 upgrade (9f7f08e)
- Part of #1102, for #1262: upgrade TypeScript 5.9.3 -> 6.0.3 (0aeebe3)

## dev-20260930_1959 — 2026-09-30

- Merge pull request #1263 from mxkissnr/ppops/c4-remove-the-last-domain-type-1790797467 (dd3ce3a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c4-remove-the-last-domain-type-1790797467 (8b6c216)
- changelog: drop the cast-cleanup note to match the plan (Part of #1102) (1922a53)
- changelog: note the last unknown-cast cleanups (Part of #1102) (0ff15c2)
- Merge pull request #1261 from mxkissnr/ppops/d1-update-claudemd-and-docs-fo-1790796520 (3a52cb7)
- views: type bean lookups with the API Bean; drop the timer cast (Part of #1102) (7c4868f)
- shots: drop as-unknown-as casts in the library lookup and annotation save (Part of #1102) (7bae91e)
- state: type machine power state and registry with the API shapes (Part of #1102) (93752f6)
- docs: plan-named whats-new.ts needs no edit; DOCS references already point at it (004418e)
- Merge branch 'dev' into ppops/d1-update-claudemd-and-docs-fo-1790796520 (674de86)
- Part of #1102 (668bc47)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/d1-update-claudemd-and-docs-fo-1790796520 (357ac32)
- docs: point the last five frontend `.js` references at their `.ts` files (237d033)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/d1-update-claudemd-and-docs-fo-1790796520 (88fd143)
- docs: spell out the service-worker path in the frontend bullet (27d3068)
- docs: name the service worker by its real source path in CLAUDE.md (9daeaad)
- docs: align CLAUDE.md and CONTRIBUTING.md with the TypeScript frontend (e0499cb)

## dev-20260930_1943 — 2026-09-30

- Merge pull request #1260 from mxkissnr/ppops/c3-remove-as-unknown-as-casts-1790796004 (7c39e4a)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c3-remove-as-unknown-as-casts-1790796004 (66567fa)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/c3-remove-as-unknown-as-casts-1790796004 (403c7a0)
- changelog: drop internal cast-cleanup entry (Part of #1102) (683c4b5)
- docs: add CHANGELOG entry for the cast cleanup (Part of #1102) (b1f25c3)
- views: drop redundant calcBrewRatio argument cast in dialin-wizard (Part of #1102) (8509400)
- views: drop remaining as-unknown-as casts in wizard/shot helpers (Part of #1102) (8accb20)
- library: drop as-unknown-as casts from bags/import/milk/recipes (Part of #1102) (09c7adc)

## dev-20260930_1936 — 2026-09-30

- Merge pull request #1259 from mxkissnr/ppops/x1-break-the-machines-settings-1790796012 (22f31dd)
- Merge branch 'dev' into ppops/x1-break-the-machines-settings-1790796012 (eef6de5)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/x1-break-the-machines-settings-1790796012 (514ded4)
- #1102 X1: CHANGELOG entry for the import-cycle fix (Part of #1102) (5d67f09)
- #1102 X1: break machines-settings -> status -> setup-wizard import cycle (Part of #1102) (f6173d1)

## dev-20260930_1931 — 2026-09-30

- Merge pull request #1258 from mxkissnr/ppops/1104-l1-eslint-error-rule-for-1790794057 (ff5363a)
- Merge branch 'dev' into ppops/1104-l1-eslint-error-rule-for-1790794057 (1023064)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1104-l1-eslint-error-rule-for-1790794057 (186292f)
- #1104 L1: cover the sink shapes the review named in the fixture (69622d6)
- #1104 L1: fix the html-sink test's marker matching and simplify the rule (4a543d1)
- #1104 L1: lint the fixture through the real ESLint config in the rule test (fc3ced3)
- #1104 L1: declare node:module in the test builtins shim (bc6238a)
- #1104 L1: load the test's TS parser without a static dependency edge (4d88ca1)
- #1104 L1: add the typed html-sink lint rule test and fixture (bdaa7f4)
- #1104 L1: type-check the Html brand at innerHTML sinks instead of matching syntax (efe8c04)
- #1104 L1: add CHANGELOG entry for the innerHTML lint rule (4ae4961)
- #1104 L1: reject unescaped innerHTML/outerHTML/insertAdjacentHTML in ESLint (f03d48e)

## dev-20260930_1924 — 2026-09-30

- Merge pull request #1257 from mxkissnr/ppops/1105-n6-fix-the-last-five-src-1790795382 (7d31b59)
- #1105 N6: add the CHANGELOG entry for the indexed-access slice (Part of #1105) (d07206a)
- #1105 N6: enable noUncheckedIndexedAccess in tsconfig (Part of #1105) (2b39772)
- Merge branch 'dev' into ppops/1105-n6-fix-the-last-five-src-1790795382 (5924afb)
- #1105 N6: noUncheckedIndexedAccess in library and shots/annotation (Part of #1105) (1785eb6)
- #1105 N6: noUncheckedIndexedAccess in constants/image-crop/machines-settings (Part of #1105) (1dea030)

## dev-20260930_1913 — 2026-09-30

- Merge pull request #1256 from mxkissnr/ppops/1105-t4-nouncheckedindexedacce-1790793550 (1c162be)
- Merge branch 'dev' into ppops/1105-t4-nouncheckedindexedacce-1790793550 (d2c0ed3)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t4-nouncheckedindexedacce-1790793550 (1a52689)
- #1105 T4: noUncheckedIndexedAccess in the remaining tiny test files (Part of #1105) (1d095c0)
- #1105 T4: noUncheckedIndexedAccess in tiny test files (Part of #1105) (e4f6aaa)

## dev-20260930_1907 — 2026-09-30

- Merge pull request #1255 from mxkissnr/ppops/1105-t5-nouncheckedindexedacce-1790793612 (6e01e85)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t5-nouncheckedindexedacce-1790793612 (c6ad603)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t5-nouncheckedindexedacce-1790793612 (cf653c4)
- #1105 T5: noUncheckedIndexedAccess in the last four test files (Part of #1105) (8a159c8)

## dev-20260930_1902 — 2026-09-30

- Merge pull request #1254 from mxkissnr/ppops/1105-t3-nouncheckedindexedacce-1790793305 (f373320)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t3-nouncheckedindexedacce-1790793305 (79cf689)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t3-nouncheckedindexedacce-1790793305 (29a2e87)
- #1105 T3: noUncheckedIndexedAccess in eight small test files (d00635e)

## dev-20260930_1857 — 2026-09-30

- Merge pull request #1253 from mxkissnr/ppops/1105-t2-nouncheckedindexedacce-1790793079 (f3b8013)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t2-nouncheckedindexedacce-1790793079 (cc259c4)
- Part of #1105: guard indexed access in remaining four mid-size test files (e4bd5a0)
- Part of #1105: guard indexed access in four mid-size test files (31c2892)

## dev-20260930_1850 — 2026-09-30

- Merge pull request #1252 from mxkissnr/ppops/1105-t1-nouncheckedindexedacce-1790792858 (3ee9bbf)
- Merge branch 'dev' into ppops/1105-t1-nouncheckedindexedacce-1790792858 (f1c3f60)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t1-nouncheckedindexedacce-1790792858 (05d197c)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/1105-t1-nouncheckedindexedacce-1790792858 (32233b3)
- Part of #1105: noUncheckedIndexedAccess in the other four test files (T1) (0db1daf)
- Part of #1105: noUncheckedIndexedAccess in four test files (T1) (b6b9ba0)

## dev-20260930_1843 — 2026-09-30

- #1105 N5: noUncheckedIndexedAccess in the last seven small src files… (#1251) (5dd0cd2)

## dev-20260930_1836 — 2026-09-30

- #1105 N4: noUncheckedIndexedAccess in eight small src files (Part of… (#1250) (85d4d0b)

## dev-20260930_1829 — 2026-09-30

- #1105 N3: noUncheckedIndexedAccess in image-crop, grind, score, shots,… (#1249) (96e6457)

## dev-20260930_1813 — 2026-09-30

- #1104 V6: Html branding in library.ts and annotation.ts, drop… (#1248) (5ffb5d5)

## dev-20260930_1752 — 2026-09-30

- #1103 S5: sync dev, fix type error, open PR (Part of #1103) (#1247) (bf19e9e)
- #1104 V5: Html branding in shots/index, main and i18n (Part of #1104) (#1246) (a87f36c)

## dev-20260930_1744 — 2026-09-30

- #1104 V4: Html branding in the analytics view (#1245) (88699c0)

## dev-20260930_1729 — 2026-09-30

- #1104 V3: Html branding in orders, dial-in wizard and machine settings (#1244) (30db2d2)

## dev-20260930_1605 — 2026-09-30

- Add v3.2.0 What's New entry and test that it tracks the release version (#1243) (3c82054)

## dev-20260930_1554 — 2026-09-30

- #1104 V2: Html branding in the remaining small views (Part of #1104) (#1242) (e8d8078)

## dev-20260930_1523 — 2026-09-30

- #1104 V1: Html branding in library sub-views and profile editors (#1238) (eabd387)

## dev-20260930_1503 — 2026-09-30

- TS cleanup C1: remove avoidable as-unknown-as casts (Part of #1105) (#1237) (44a98c7)

## dev-20260930_0601 — 2026-09-30

- chore(ts): drop avoidable "as unknown as" casts in library/live/shot-defaults (#1235) (bae9b83)

## dev-20260930_0555 — 2026-09-30

- chore: brand innerHTML assignments in components/ with Html (first slice) (#1236) (abbfceb)

## dev-20260930_0542 — 2026-09-30

- Show the selected machine's on/off state in the top bar icon (#1234) (b4df058)
- main.ts TS slice M2: type-checked lint for main.ts, CHANGELOG, open PR… (#1233) (cfa12ff)

## dev-20260930_0528 — 2026-09-30

- OpenAPI route contract test without reflect/unsafe (Part of #1103,… (#1232) (e40f6fe)

## dev-20260929_1648 — 2026-09-29

- TypeScript migration: port the coffee library view (library.js) to TS (#1231) (f5eb784)

## dev-20260929_1559 — 2026-09-29

- Merge pull request #1229 from mxkissnr/feat/exact-optional-props-1105 (592c933)
- Enable exactOptionalPropertyTypes in tsconfig (9d7edf0)

## dev-20260929_1555 — 2026-09-29

- Merge pull request #1228 from mxkissnr/feat/library-tests-ts-1133 (2a4af18)
- test: convert five library Vitest files to TypeScript (24d8be3)

## dev-20260929_1545 — 2026-09-29

- Merge pull request #1204 from mxkissnr/renovate/go-dependencies (7ff4c1a)
- fix(deps): update go-dependencies (b576fe4)

## dev-20260929_1539 — 2026-09-29

- Merge pull request #1227 from mxkissnr/ppops/typescript-migration-port-view-1790694615 (962293b)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790694615 (8ab14ac)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790694615 (9925e3a)
- fix: drop unnecessary non-null assertions in the GaggiMate editor handler (1efa866)
- fix: annotate the GaggiMate phase transition fallback for strict tsc (6b2a14a)
- refactor: finish the GaggiMate profile editor TypeScript port; escape machine values (a286217)
- refactor: port the GaggiMate profile editor view to TypeScript (WIP) (22c6927)

## dev-20260929_1533 — 2026-09-29

- Merge pull request #1226 from mxkissnr/ppops/bean-dropdown-uses-server-rema-1790694819 (c6fae44)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/bean-dropdown-uses-server-rema-1790694819 (6c18bed)
- test: cover bean picker classification from server remainingG (#1225) (a53acbc)
- fix: bean dropdown uses the server-computed remaining stock (#1225) (ddbea3c)

## dev-20260929_1527 — 2026-09-29

- Merge pull request #1224 from mxkissnr/ppops/typescript-migration-port-view-1790693843 (2be30e2)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/typescript-migration-port-view-1790693843 (5dd096a)
- docs: note why the plan's reference paths are unchanged by the live port (1f6137d)
- test: drop redundant assertions and async-without-await in the live port (342807c)
- test: type the live chart callbacks and mocks for strict tsc (5b7e9cc)
- test: port the live view and its five tests to TypeScript (dd945c1)

## dev-20260929_1511 — 2026-09-29

- Merge pull request #1223 from mxkissnr/ppops/port-1122-bean-bag-queue (26410a1)
- revert: drop CHANGELOG entry for the internal types regeneration (#1122) (afd4a3f)
- docs: add CHANGELOG entry for the bean bag queue API types fix (#1122) (35704af)
- fix: regenerate schema.gen.ts for ThawPortionInput (#1122) (0a1ad21)
- Merge remote-tracking branch 'origin/dev' into sync/ppops/port-1122-bean-bag-queue (68d2246)
- docs: record the bean bag queue and describe it in the library docs (e579db9)
- refactor: type the bag and reorder API from the generated spec (f595ecf)
- fix: reject unknown bag ids on reorder with 400 and test the queue (90648d1)
- test: pin bean remaining with one shared Go/JS fixture (93ecf55)
- fix: wire the Past bags toggle into the click dispatcher (91092ec)
- fix: address second review round on the bean bag queue port (9e348a9)
- fix: address review on the bean bag queue port (8545a24)
- chore: record the #1122 bean bag queue port and add its CHANGELOG entry (15d3e6b)
- fix: address bean-bag-queue review — remaining consistency, reorder validation, newBag sync (328c1e7)
- fix: use typed API for bag PUT/reorder/toggle-active, fix gofmt and race-condition lint findings (aeeb229)
- fix: validateBagFloatField rejected an explicit JSON null instead of clearing the field (01d6043)
- fix: register missing PUT /api/library/bean/{id}/bag/{bagId} route (0e9dd7f)
- fix: bag edit pencil button did nothing (56de181)
- fix: 'Speichern und Packung hinzufügen' silently did nothing (4a91ecb)
- fix: review findings in bean-bag-queue (updateBag sync, validateBagFloatField, writeEnrichedBean) (8ec1c92)
- fix: remove dead toggleBagHistory references crashing app load (7888f0e)
- fix: add missing bag validation helpers and pending-toggle tracking (41b7b9d)
- feat: add bean bag queue tracking (913ae6c)

## dev-20260929_0529 — 2026-09-29

- test: assert the newer profile body survives a stale ReplaceRemoteID (c46e079)
- fix: persist the profile remote id on create and share the per-machine lock (08b9925)
- fix: type the offline-save response in the profile editor (09e925f)
- fix: serialize concurrent profile pushes per machine, guard against lost updates (e4ddf03)
- fix: remove bean-bag-queue fields accidentally pulled into openapi.yaml (414e2b6)
- fix: bound live profile fetches so the offline cache fallback isn't starved by a hung DNS lookup (055833b)
- feat: save machine profiles locally (44e8a92)
- Fix #1201: machine poll state per machine (#1221) (dcd3ec2)

## dev-20260928_1706 — 2026-09-28

- fix: use a Dutch label for the live setup toggle in nl.ts (e7bc5da)
- docs: document the live shot setup panel and correct its CHANGELOG line (4df271e)
- chore: record the #1120 port provenance and address the process-gap flags (4ef3217)
- fix: limit the live shot setup draft to finished brews (6c1e00b)
- chore: type the ported live-shot-setup grinder helpers for annotation.ts (3cc2735)
- fix: address live-shot-setup review — machine-scoped shot pick, minimal payload, defaults-safe apply (ab477f9)
- fix: use typed annotateShot API, remove undefined apiFetch call (c3e3361)
- fix: add missing grinder select-with-other helpers (8a5c25d)
- feat: add live shot setup panel (1bd6f62)

## dev-20260928_1645 — 2026-09-28

- Fix #1057: write the API token file with mode 0600 (#1219) (782a215)

## dev-20260928_1625 — 2026-09-28

- Concurrency: lost library updates and double order completion (#1218) (54e3807)

## dev-20260928_1605 — 2026-09-28

- Fix #1199 slice 3: library HTTP handlers via repo.Update (#1217) (9f67f92)
- Dev-stats charts: full width, light/dark variants, meaningful colours (#1215) (40a57ad)

## dev-20260928_1543 — 2026-09-28

- Fix #1199 slice 2: Create/Update library functions via repo.Update (#1216) (b35d30b)

## dev-20260928_1529 — 2026-09-28

- Audit fixes: order-shot matching, sync blocklist, firmware cache, backup/restore gaps (#1214) (d64b4e7)

## dev-20260928_1517 — 2026-09-28

- Fix #1199 part 1 slice 1: serialise library read-modify-write via… (#1211) (d9df0a9)
- docs(readme): tidy architecture diagrams, add MCP endpoint (#1213) (75baad1)

## dev-20260928_1507 — 2026-09-28

- Dev-stats charts: full width, light/dark variants, meaningful colours (#1212) (e836083)
- chore(deps): update dev-dependencies (#1203) (cac0ccb)

## dev-20260928_1449 — 2026-09-28

- Fix #1197 part A: order-shot time check, transient 404 on newest shot,… (#1209) (3a53d87)

## dev-20260927_1844 — 2026-09-27

- feat: built-in MCP server for shot history, library and analytics (#1208) (c75558c)

## dev-20260927_1738 — 2026-09-27

- demo: interactive GLP web UI demo on GitHub Pages (#1206) (665ab27)

## dev-20260927_1345 — 2026-09-27

- Server-side shot score ignores the bean target (#1202) (6fdf47c)

## dev-20260927_0828 — 2026-09-27

- fix(dev-stats): stack README charts and drop equal-height padding (#1195) (941335d)
- docs: route the cards through the integration proxy in the README diagram (#1192) (50f2501)

## dev-20260927_0755 — 2026-09-27

- docs: refresh screenshots from a sanitized real backup (#1190) (c6c9470)

## dev-20260927_0750 — 2026-09-27

- screenshots: keep seeded orders/live views in backup mode, report restored photos (#1188) (ae8d471)

## dev-20260926_2215 — 2026-09-26

- docs: readable coloured architecture diagrams, aligned dev-stats, updated AI note (#1186) (853d936)
- docs: slim down go/README.md, move migration history to docs/history (#1187) (f999874)

## dev-20260926_1753 — 2026-09-26

- screenshots: optional backup restore instead of seed data (#1183) (1ac9536)
- docs: present Shot Card and Order Card as part of GLP Integration (#1182) (7eb59b6)
- docs: Mermaid architecture diagrams, DOCS architecture fixes, README polish (#1178) (6a444c1)

## dev-20260926_1424 — 2026-09-26

- Treat ppops-oh as internal in close-dev-issues (#1175) (1747eb3)

## dev-20260926_1416 — 2026-09-26

- Merge pull request #1173 from mxkissnr/ppops/firmware-update-maintenance-lo-1790430104 (721d2d7)
- Add changelog entry and issue reference for firmware update maintenance log (f93682a)
- Record from/to firmware version and shot count in firmware update log (0480d17)

## dev-20260926_1312 — 2026-09-26

- Merge pull request #1171 from mxkissnr/sync/v3.2.0-to-dev (b009d7b)
- Sync main into dev after v3.2.0 release (7e2740d)
- Release v3.2.0 (#1168) (a7f7d23)
- Merge pull request #1099 from mxkissnr/release/v3.1.0 (c1d687b)
- Remove duplicate test after main resync merge (b802758)
- Merge remote-tracking branch 'origin/main' into release/v3.1.0 (653ab03)
- Regenerate screenshots/dev-stats after What's New trim (ffdde8e)
- Trim in-app What's New to MAX_ENTRIES after adding v3.1.0 (027e33a)
- Release v3.1.0: bump version, retitle CHANGELOG, regenerate docs (c05bfde)
- chore(deps): update docker/build-push-action digest to c3c9e26 (#1092) (a8d4713)
- chore(deps): update docker/setup-buildx-action digest to f87e599 (#1093) (1e6f671)
- chore(deps): update docker/setup-qemu-action digest to 9901266 (#1094) (4a3bcfc)
- chore(deps): update dev-dependencies to v5.0.1 (#1095) (85e3393)
- fix(deps): update module modernc.org/sqlite to v1.59.0 (#1096) (d66b986)
- chore(deps): update actions/github-script action to v9 (#1097) (5a727f5)
- fix(ui): name the firmware component in the update progress label (#1088) (0b34d57)
- ci: close issues referenced by PRs merged into dev (#1089) (dd9b5c7)
- fix: record the AppArmor profile's completed complain-mode validation (#1084) (45903c0)
- fix: describe the AppArmor profile as shipped and unvalidated (#1078) (8da0af6)
- chore: ignore .graphify_root symlink (#1082) (162c03b)
- build(frontend): bundle the SPA from Go with esbuild, drop the Node stage (#1080) (01137df)
- fix(deps): update go-dependencies (#1069) (d52e508)
- Migrate off deprecated nhooyr.io/websocket to coder/websocket (#1076) (cd61de7)
- Add per-route rate limits to GET /api/backup and image uploads (#1075) (4887d2c)
- fix: correct false claim in Go builder Dockerfile comment (#1074) (bc238b2)
- fix: guard SSRF-exposed HTTP clients, fix dev-only route gate, pin builder digest (#1072) (820aabd)
- Release v3.0.2 (#1041) (#1073) (69a71e0)
- fix: allow explicitly clearing a stored MQTT broker password (#1071) (4c00850)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1064) (ef95881)
- chore(deps): update github/codeql-action digest to b96794f (#1065) (4669f33)
- chore(deps): update alpine docker tag to v3.24 (#1066) (9bd77bd)
- chore(deps): update golang docker tag to v1.27 (#1068) (15a1ff9)
- chore(deps): lock file maintenance (#1070) (ac76a9d)
- chore(deps): update dependency vite to v8.3.0 (#1067) (54c2504)
- Escape world-map tooltip names and consolidate HTML-escaping helpers (#1059) (dd66853)
- Move Gaggiuino firmware update status/trigger onto the machines list row (#1047) (b537d5d)
- Add Gaggiuino firmware update UI and release-channel selector (#1045) (e6501ff)
- fix(go): log and fast-retry a silent firmware-release match miss (#1043) (4929e47)
- Release v3.0.2 (#1041) (d63a22f)
- docs: "app" terminology, trimmed armv7 note, README screenshot grid, machine valve fields (#1040) (7fe9efa)
- fix: machine firmware check degrades gracefully when GitHub is unreachable (#1038) (d0b2d59)
- Merge remote-tracking branch 'origin/main' into dev (efe5659)
- Release v3.0.1 (#1036) (fe6fa8b)
- Fix README screenshots, bump to Node 24, dev-stats SVG charts (#1035) (7a784bc)
- Resync dev with main after v3.0.0 release (de04591)
- Merge pull request #1030 from mxkissnr/release/v3.0.0 (4aabcf4)
- Release v3.0.0 (5c34e3e)
- Remove the legacy Node.js backend (Go-only for 3.0.0) (#1029) (ff18bc3)
- Merge pull request #1026 from mxkissnr/cutover/977-go-backend-flip (137ea62)
- Fix 7th round of code review findings on #977 backend cutover (9e07ccf)
- Fix 6th round of code review findings on #977 backend cutover (2243be0)
- Fix 5th round of code review findings on #977 backend cutover (df79ef0)
- Fix code review findings on #977 backend cutover (chown handling, config dedup) (4th review pass) (77efdec)
- Finish 3rd review-pass fixes (previous commit missed the modified files) (3fb6183)
- Atomic marker-based DB backup, cache registry debug check, drop dead go/ files (3rd review pass) (74729d4)
- Multi-arch docker-smoke, needs:go-test, required-checks fix (2nd review pass) (bdaf173)
- Fix code review findings on #977 backend cutover (WAL backup, CI smoke test, dedup) (fb9fdb2)
- Wire debug_logging, delete obsolete Go CI workflows, harden AppArmor notice (#977 follow-up) (4d463fa)
- Cutover production image to the Go backend (#977) (2d1c4a5)
- Merge pull request #1025 from mxkissnr/fix/1024-worldmap-light-theme (e7a79db)
- fix: resolve bean-label text-outline halo from theme too (484185e)
- fix: resolve world map colors from the active theme instead of dark literals (b297e39)
- Merge pull request #1023 from mxkissnr/fix/1021-accent-ink-contrast-audit (4cf4a1a)
- fix: sync DOCS.md wording, trim verbose CHANGELOG entry, drop redundant accent apply call (8dc5787)
- fix: light-theme --accent-ink contrast audit for the 8 THEME_PRESETS (ca7e56b)
- Merge pull request #1022 from mxkissnr/feat/1019-unify-accent-theme-presets (8f1ddb8)
- fix: remove dead unreachable-accent-clear branch in applyActiveMachineAccentTheme (74a1aed)
- feat: unify accent theme picker with the 8 named machine theme presets (fc52b49)
- fix: theme toggle active state + add Auto (system) option (#1020) (d3162a6)
- fix: detect mid-session SSE staleness, not just first-connect failure (#1017) (f1aa5fb)
- Merge pull request #1015 from mxkissnr/chore/go-preview-trigger-dev (3e2b654)
- chore(ci): trigger go-preview-publish from dev instead of go-migration (188f3f3)
- Merge pull request #1014 from mxkissnr/fix/codeql-alerts-94-95-96-98-100 (feebc6f)
- fix: resolve 5 pre-existing CodeQL alerts (#94, #95, #96, #98, #100) (4757b31)
- Merge pull request #1012 from mxkissnr/sync/dev-into-go-migration-0907 (7aae0f0)
- Merge remote-tracking branch 'origin/dev' into sync/dev-into-go-migration-0907 (6ae208b)
- docs: fix outdated 'Install via HACS' wording for bundled cards (#1008) (2b62d07)
- fix: resync package-lock.json to fix npm ci in CI (#1010) (b220306)
- chore(deps): lock file maintenance (#1006) (71cc1da)
- chore(deps): update dev-dependencies to v5 (#1005) (6fd7683)
- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1003) (3a1e763)
- chore(deps): update dev-dependencies (#1004) (2bd7a90)
- Feature/gaggimate profile editor (#996) (d05f594)
- docs(go): preserve SQLite driver spike decision doc (#958) (#1002) (d4d51cc)
- Security audit #977 round 3 follow-up: govulncheck gate (#998) + dedicated rate limits (#999) (#1001) (2f813cb)
- fix(go): security audit #977 round 3 — DB guard, toolchain pin, Docker digests (#1000) (3fb92a6)
- fix(go): GaggiMate parser hardening — index.bin cap, sampleSize floor, panic recovery (#994) (64b7285)
- fix(go): SSRF hardening round — reconnect revalidation, DNS-rebinding pin, MQTT guard, registry-facade doc (#990) (f5e8599)
- docs: fix uneven screenshot grid in README (#985) (d193d9a)
- docs: fix uneven screenshot grid in README (bda1c8f)
- feat(go): surface descale operation mode as isDescaling in MachineStatus/SSE (#984) (a2f5346)
- Revert "fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing" (51343bc)
- fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing (76afac3)
- style: gofmt four files flagged by CI (553cfaf)
- Merge branch 'mxkissnr:go-migration' into go-migration (9cff22a)
- fix(go): scale card-render pool with GOMAXPROCS instead of fixed size 2 (#982) (01777ab)
- docs(readme): update GaggiMate feature row — water sensor, weight label (e743923)
- fix: stop achievement re-evaluation storm from hanging bulk restore (#979) (7747a8f)
- docs: update GaggiMate capabilities — water sensor, weight label (c0af6dc)
- fix(ui): hide Live-Verbindung settings card for GaggiMate (3748026)
- perf(sidebar): debounce shot search input (#976) (117afd3)
- perf(sidebar): debounce shot search input (#975) (8f98c63)
- ci(go-preview): rebuild image on any non-doc push to go-migration (#974) (973367d)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (#972) (51ab6a3)
- perf(go): throttle sidebar rebuild during background shot-meta walk (#969) (#971) (0792d7a)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (6087de8)
- fix(ui): distinguish real vs estimated weight in shot chart (e33f12d)
- feat(ui): add water sensor setting and idle water level display (e6f17c0)
- fix(go/system): gate GaggiMate wl field on has_water_sensor (e116bbe)
- feat(go/machines): add has_water_sensor flag to machine model (5afc8e7)
- feat(go/machines): add GaggiMate binary shot-history sync (0fd094d)
- fix(go): report shots present in the streamed zip restore preview (#968) (d6c5b08)
- fix: build annotation library <select>s via DOM API, not innerHTML (#966) (801ca0b)
- feat: progress bars for backup/restore and dev-channel DB transfers (#960) (#965) (e3e6a67)
- feat(go): optimize stored entity images — downscale, strip EXIF, thumbnails (#961) (#964) (2ac18ec)
- ci: run the Go gate on pull requests, not just go-migration pushes (7f240f7)
- perf(go): streaming + atomic backup import, transactional structured restore (#959) (#963) (b313997)
- ci: CodeQL Go leg uses autobuild (no build-mode: none for Go) (8883f20)
- ci: add Go to the CodeQL language matrix (1c65cdb)
- perf(go): shrink warm RSS — resvg pool 3->2 + GOMEMLIMIT (#956) (23bee3b)
- feat: keyset-paginated GET /api/shots + lazy curve loading (#957) (#962) (e16c5cc)
- perf(go): gate the achievements full-context scan behind a change fingerprint (#956) (b2bc4bb)
- perf(go): concurrent WAL reader pool for SQLite, stop head-of-line blocking (#956) (e395706)
- fix: dispatch GaggiMate default machine live poll + sync by adapter type (#955) (40570ce)
- fix(go): match null-in-series scoring to the map path + keep resvg slots warm on render error (#951) (cf5c31e)
- feat(go): persistent GaggiMate live client, stop the per-tick WS hammer (#952) (29793ba)
- feat(go): port the automatic shot-sync triggers (#953) (92c1c2e)
- fix(go): coalesce buffered live-snapshot SSE frames on a slow consumer (#901) (6052714)
- test(bench): harden the Node-vs-Go harness against rate limiting + SSE false alarms (#951) (d707d7c)
- perf(go): fold grinder wear in one shot scan for GET /api/library (#951) (240356a)
- perf(go): pool warm resvg contexts for the share card (#951) (58bd8c6)
- perf(go): keep /shots.json datapoints raw + goccy encoder (#951) (54e7a01)
- test(go): add a live Node-vs-Go performance benchmark harness (#951) (ceacab5)
- fix(go): accept URL-safe HA ingress tokens in the path-prefix verdict (#901) (ff23165)
- feat(go): add an HA-ingress self-diagnostic to internal/debug (#901) (5d4c5d6)
- Merge remote-tracking branch 'origin/dev' into go-migration (f06313c)
- docs+ci: add PR guidelines and mandatory AI assistance disclosure (#950) (1a29543)
- refactor(go): extract buildApp + add an HA-ingress smoke test (#901) (af85e68)
- test(go): Node-vs-Go route-parity check, wired into CI (#901) (1f92bdd)
- test(go): extend Phase-2 contract-test coverage (#901) (2b2da64)
- feat(go): port the debug routes (#901) (2cd65b0)
- feat(go): port the share-card PNG renderer (#901) (2392282)
- feat(go): port the MQTT live-data transport (#901) (96d229b)
- feat(go): port the bean-import domain (#901) (f71e0cd)
- feat(go): port the achievements ("stamp card") domain (#901) (4a20791)
- feat(go): port geocodeBean + the trivial system/machine-control routes (#901) (3757898)
- build(go): add frontend build stage to the Docker image and Makefile (#901) (01c5bcf)
- feat(go): serve the Vite SPA from the binary, move templ pages under /ui/ (#901) (721491a)
- feat(go): port BREW_AUTO auto-stop, live idle stats + steam/flush states, milk restock (#901) (d9eb10f)
- Merge remote-tracking branch 'origin/dev' into go-migration (803b1b7)
- chore: hold Node v24 bump, announce armv7 deprecation (#945) (626e021)
- chore(deps): lock file maintenance (#938) (5c5dff5)
- fix(deps): update dependency zod to v4.5.4 (#936) (0440922)
- fix: audit follow-up — secret-safe gitignore, ready-by scope comment, coverage thresholds (#943) (94d75e5)
- Merge pull request #935 from mxkissnr/release/v2.36.1 (f76c652)
- Merge origin/main into release/v2.36.1 (0b53f90)
- release: v2.36.1 — bean/milk stock fixes, exhausted bean picker, dark-theme autofill (b1fcd35)
- fix: keep exhausted beans selectable in the shot annotator (#934) (95d689c)
- fix: correcting bean/milk stock now sets the actual amount, not an overwrite (#932) (dcbf4f4)
- chore(deps): lock file maintenance (#926) (e128003)
- chore(deps): update node.js to 83f487e (#923) (4e28a75)
- chore(deps): update dependency js-yaml to v5.4.1 (#925) (dc689f6)
- chore(deps): update github/codeql-action digest to cdf488f (#927) (ad844c5)
- fix(deps): update dependency axios to v1.20.0 (#928) (7e0926d)
- chore(config): migrate config renovate.json (#929) (ccc5ab6)
- chore(deps): update dependency eslint to v10.9.1 (#924) (ab524e5)
- fix: harden .lib-item-sub against WebView text-overflow ellipsis failures (#920) (6579ba6)
- fix: neutralize browser autofill white background on dark-theme inputs (#922) (0fe8e61)
- fix(go): deterministic tiebreak for comparative grind-advice bucket selection (#901) (3b0a488)
- fix(go): wire orders-update SSE publish onto the REST API's Service instance too (#901) (6d8de01)
- fix(go): reject null in boiler settings numeric fields (#901) (e0c06df)
- docs(go): update README Status/Frontend sections for this round's four packages (#901) (fd9f7d3)
- feat(go): A/B compare mode, ghost-curve overlay, score-delta chip, comparative grind-advice panel on shot detail (#901) (64a9d0e)
- feat(go): port calcComparativeGrindAdvice as internal/shots.ComputeComparativeGrindAdvice (#901) (6dfe07b)
- feat(go): real SSE live-update for the Orders queue, replacing 10s polling (#901) (15fecf2)
- feat(go): make boiler/system Settings editable with real field-level validation (#901) (3a96082)
- feat(go): freshness/firmware/ordered-by badges on the Shots list (#901) (fdacd83)
- feat(go): full Edit UI for Library and Machines pages (#901) (dbaa06f)
- refactor(go): extract library/machine PUT handlers into exported update.go service functions (#901) (54822b9)
- docs: add CHANGELOG entries for napi-rs/canvas and codeql-action bumps (#910, #909) (c946458)
- chore(deps): update github/codeql-action digest to db488dd (#909) (7581a72)
- chore(deps): update dependency @napi-rs/canvas to v1.0.8 (#910) (4722d81)
- Merge pull request #919 from mxkissnr/release/v2.36.0 (aafe7bd)
- Release v2.36.0: idle Live stats, steam/flush live states, docs/screenshots/dev-stats refresh (2be925b)
- Merge pull request #918 from mxkissnr/fix/913-live-catch-unreachable (9a680fb)
- Merge dev into fix/913-live-catch-unreachable (393d8dc)
- Merge pull request #917 from mxkissnr/fix/915-bean-picker-exhausted-stock (163d2f1)
- Merge dev into fix/915-bean-picker-exhausted-stock (3f6c553)
- Merge pull request #916 from mxkissnr/fix/914-mobile-power-button (5a536b5)
- fix: clear stale live data on a network-level fetch failure (d9b6aee)
- fix: hide exhausted beans from the shot-annotation bean picker (2f3d6ca)
- fix: add mobile topbar power toggle (#railPowerBtn) (c097fc7)
- feat: Live tab idle machine stats + steam/flush live states (#908) (07f778b)
- chore(deps): update dev-dependencies (#911) (57766c1)
- fix: end the live brew immediately on BREW_AUTO auto-stop (#907) (a4ed788)
- feat(go): Shots master-detail view with metrics, verdict, and chart (6bc68bb)
- fix(go): correct dangling README cross-reference in layout.templ (9a0bb7a)
- feat(go): fixed left icon sidebar replaces the top-tab menu (e383dd2)
- fix(go): correct README's stale Library/Settings "read-only" claims (#901) (ee08d44)
- feat(go): verdict-first default-machine status on the Machines page (#901) (5b0f644)
- feat(go): verdict-first due/soon/ok summary on the Maintenance page (#901) (f8a0ef9)
- feat(go): stock bars for Beans/Milks on the Library pages (#901) (8b0dd20)
- fix(go): restore styled htmx error fragments with a generic class (38d17bf)
- feat(go): Verdict header for Shots list + read-only tone for Settings (#901) (532a855)
- feat(go): port Instrument design-token system onto templ frontend (#901) (740ae98)
- fix(go): address code-review findings on Settings/Library/Machines forms (#901) (0bd9aad)
- feat(go): Create/Edit forms for Library, Machines, and all 5 Settings categories (#901) (35afcbc)
- fix(go): raise GET /api/token rate limit for genuine Ingress callers (#901) (fda1212)
- fix(go): X-Frame-Options DENY -> SAMEORIGIN, blocked HA sidebar panel embed (02affd9)
- fix(go): make every template href/src/hx-* path Ingress-safe (#901) (290dcfe)
- fix(go): register GET / so HA Ingress's base URL stops 404ing (38d8aaa)
- fix(go): wire GLP_DEV_BUILD through the go-preview image build (#901) (cbe833e)
- Merge pull request #902 from mxkissnr/dev (c116c3b)
- fix: revert Docker base image from node:24-slim to node:22-slim, restoring armv7 support (490ad6b)
- Merge main into dev: resolve release v2.35.0 conflicts (5120716)
- Release v2.35.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (118a9aa)
- chore(deps): update docker/setup-buildx-action digest to 37fe631 (#892) (ac2605c)
- chore(deps): update node.js to v24 (#900) (896641b)
- chore(deps): update node.js to d649c27 (#894) (e56db27)
- chore(deps): update github/codeql-action digest to ff2f1c6 (#893) (55cc5f4)
- chore(deps): update dependency node to v24 (#898) (e4d96a4)
- chore(deps): update dependency js-yaml to v5.3.0 (#897) (15f1a9f)
- chore(deps): update dev-dependencies (#896) (b535114)
- chore(deps): update dependency @napi-rs/canvas to v1.0.7 (#895) (8aae389)
- chore: bump version only at release time, not per dev commit (#891) (f443bb8)
- fix: RGB easter egg rotates the icon's own colour, clip topbar icon, floor bean stock display at 0 (#889) (2ec0976)
- fix: correct stale dependency-review-action version comment (#884) (939f036)
- chore: consolidate test.yaml and version-release-check.yaml (#881) (0e37101)
- chore: add job timeout, retry-wrap the Playwright Chromium install step (#883) (e11907a)
- fix: put Renovate config on main with baseBranches: dev (#879) (1a51367)
- chore: switch from Dependabot to Renovate (#876) (f61619e)
- Share card: band-system stats grid and corrected chart phase tint (#874) (abb62ce)
- fix: split Bohne & Mühle into two separate recipe cards (#872) (8ec7a2c)
- fix: replace ice-cube grid icon with a geometric snowflake (#870) (be67055)
- fix: drop basket/puck screen from shot detail bean/grinder line (#868) (5c90d6d)
- fix: move shot score between title and hero photo on mobile (#866) (b99d6f0)
- feat: show the shot hero photo on mobile instead of the tiny thumb (#864) (35b8a56)
- fix: push #main/#sidebar down below the dev-build banner on mobile (#862) (fbc2656)
- fix: wrap Coffee Library action buttons instead of overflowing off-screen on mobile (#860) (1cbcd4e)
- feat: show a visible paused-age badge on frozen coffee portions (#856) (#857) (21c444f)
- chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#854) (296bc46)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#853) (fd5ad8d)
- fix: shot hero photo panel renders as a circle again (ba2e14d)
- Add shot detail hero photo panel and split puck screen onto its own line (#852) (ecfd40a)
- fix: clip easter egg panel rainbow to icon, make colour uniform (#849) (2be28e0)
- fix: dedupe topbar machine icon, fix rainbow coverage (#847) (c3b958a)
- Remove redundant verdictSubline duplicating topTitle and beanGrinderVal (#844) (ddba421)
- style: render the steam knob black instead of chrome (#843) (0657e8e)
- fix: constrain topbar machine icon to 44px via ID specificity (#840) (865cf2c)
- Add animated machine icon as an ambient topbar widget + click easter egg (#837) (#838) (e2582f4)
- fix(docs): crop screenshots to view container instead of full viewport (#836) (4cbd9e9)
- chore: second empty commit for clean Gitea Actions guard verification (#834) (77c955e)
- chore: empty commit to verify Gitea Actions guard (#834) (86b3d31)
- fix: skip GitHub-only CI workflows on the local Gitea mirror (a0bc913)
- fix: migrate raw font-size:.85rem literals onto the type scale (#832) (#833) (0b64949)
- Reduce duplicate info on shot detail screen and sidebar (7426508)
- Close out #760: escape the one real gap the CodeQL false-positive audit surfaced (a183c79)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#828) (edabe36)
- chore(deps-dev): Bump globals (#827) (2908d82)
- Remove dead shot-count DOM lookups left over from the flap-board flattening (c28af70)
- Show last-used grind setting in the Library bean list (7e7cbc0)
- Merge pull request #826 from mxkissnr/release/v2.34.0 (dfb8342)
- Release v2.34.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (590e4f9)
- fix: flatten sidebar shot-count header from split-flap odometer to plain text (#823) (#825) (2754bce)
- Merge pull request #821 from mxkissnr/fix/820-chip-active-fill (b148878)
- Merge pull request #824 from mxkissnr/feat/822-static-machine-icon (4ea0e3d)
- Give static machine icons per-type geometry (Gaggiuino vs GaggiMate) (5a2326b)
- Convert three remaining filled-pill toggles to the bordered chip pattern (d6cc238)
- Merge pull request #819 from mxkissnr/fix/811-share-card-verdict (b0f3cb1)
- Merge pull request #818 from mxkissnr/fix/811-shots-view-boxes (98ae9cb)
- Share Card: score ring becomes typographic verdict, chart loses its box (6ec2f6d)
- Shots view: de-box the verdict line, grind-advice colors, sidebar avatar, topnav pill (581885d)
- Merge pull request #815 from mxkissnr/feat/811-instrument-tokens (8d37538)
- Catch the orders_types_saved sibling the icon sweep missed (550d94c)
- Replace the last text-glyph buttons and status glyphs with drawn icons (7108259)
- Add the missing CHANGELOG entry for the score-colour fix (f266d2d)
- Match the share card's score colour to the app's own rule (2febf53)
- Pull the share card onto the #811 tokens and always show an install code (357021e)
- Stop a comment from breaking the stylesheet, and guard the class (47fd1af)
- Add the stamp card view for the achievement catalogue (6e71ffd)
- Add achievement copy in six languages, and the tests that were missing (d73f9ad)
- Merge the chart theming work into the redesign branch (318ae9a)
- Wire the animated machine icon into the Live view (a851221)
- Add the achievements backend: schema, registry and event evaluation (2bac080)
- Add animated machine icon with live states (#811) (bbb98c3)
- Resolve chart and banner colours from the theme tokens (2e67197)
- Give the fill-styled buttons a themed surface (f091b87)
- Replace the shot view's tile walls and score ring with type (82aec2e)
- Replace the remaining emoji UI glyphs with drawn icons (03e0e3b)
- Regenerate the README screenshots for the new token layer (888d9f3)
- Make text on a semantic fill readable, and audit that direction (ee91032)
- docs: log the stylesheet token-application work in CHANGELOG (bde8f87)
- style: map padding/margin/gap onto the --sp spacing ladder (19bdfab)
- style: replace inline #52525b with the themed --gray-600 token (f9a13f3)
- style: collapse repeated font-family declarations to one inherited rule (fc1e7c3)
- style: border diet -- full borders only around clickable things (218d3a6)
- style: replace hardcoded #fff with themed role tokens (ba8236a)
- style: map font-size literals onto the --fs scale, drop uppercase labels (410c226)
- Move the token layer to cool graphite and fix the contrast failures under it (b5e665b)
- ci(dev-channel): retry the GHCR push once after a rate-limit failure (#810) (73129b9)
- Explain a closed direct port instead of showing a bare HTTP 401 (#808) (d882599)
- fix(dev-channel): sync options/schema into the dev manifest's config.yaml (#806) (8679840)
- Add expose_api_port option to close the token endpoint to the LAN (#804) (51faa32)
- fix: match X-Ingress-Path by prefix, not by pinned add-on slug (#802) (395c082)
- perf: lazy-load echarts/topojson-client/qrcode behind dynamic import() (#799) (f153ecb)
- test: add Playwright E2E smoke test on top of the screenshots harness (#798) (#800) (b5eb8a1)
- perf: split vendor libraries into separate chunks (#795) (#796) (8f13a79)
- fix: bundle Figtree locally instead of loading from fonts.bunny.net (#793) (#794) (c315be6)
- fix: resolve bag-scoped consumption with the same rule as remaining stock (#788) (#792) (6a66a9e)
- ci: sync apparmor.txt into the dev manifest repo (#790) (c9fa589)
- Add AppArmor profile for the add-on (needs complain-mode validation) (#787) (0deca1b)
- Hardening: bean-math parity test, apparmor.txt, coverage gate refresh, drop dead root lib/ (#786) (d58b239)
- chore: CI/build config hygiene — dependabot grouping, stale comment, dead root manifest (#781) (18e781e)
- fix: push LIVE_SNAPSHOT immediately on transport arrival, not just the 1s tick (df553bd)
- fix: remove redundant sidebar shot count, reorder flap counter before label (#777) (f3ba5a5)
- fix: theme swatch gradient clipping and overlapping sync-progress race (#774) (01d414f)
- chore: add local Docker smoke test for standalone install (#771) (3ba35c4)
- Bump the dev-dependencies group (#766) (6ae7f80)
- Bump better-sqlite3 from 13.0.2 to 13.0.3 in /gaggiuino-local-profiler (#767) (a7172b7)
- Bump express-rate-limit from 8.6.1 to 8.6.2 in /gaggiuino-local-profiler (#768) (023c0e1)
- Bump ws from 8.21.1 to 8.21.3 in /gaggiuino-local-profiler (#769) (1cd1856)
- feat: standalone Docker install support (Unraid, TrueNAS, HA Container) (#765) (6997c1c)
- Merge main into dev: resync after CHANGELOG duplicate-content fix (0d11f94)
- Merge pull request #763 from mxkissnr/fix/changelog-duplicate-content (db9263a)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (02092f3)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (0564055)
- Merge main into dev: resync after v2.32.0 release + CHANGELOG condense fix (3f5ad5d)
- Merge pull request #762 from mxkissnr/docs/760-changelog-condense-2.32.0 (4c25de9)
- docs: condense CHANGELOG.md's v2.32.0 entry, adopt short-entry convention (2a7219d)
- Merge pull request #761 from mxkissnr/fix/760-codeql-xss-suppression (d82845b)
- chore: add CodeQL in-source suppression comments for verified false positives (#760) (96c0834)
- Merge pull request #759 from mxkissnr/release/v2.32.0 (99a0593)
- fix: restore whats-new.js release history lost during dev-cycle squash (d4a1934)
- fix: use hostname parsing instead of substring match in GitHub API fetch stub (75c0453)
- release: v2.32.0 (8e5e12c)
- Fix syncInstallId() never actually firing on its first run (#758) (366f9ac)
- Merge pull request #756 from mxkissnr/feature/755-raw-db-import (801b4b7)
- Fix CodeQL type-confusion false positive in import-db route (b810356)
- Add raw database import counterpart to the dev-only DB export (6d93df2)
- Merge pull request #754 from mxkissnr/feature/753-machine-default-delete (8269a23)
- Allow changing the default machine and deleting any machine (76ede8d)
- Merge pull request #751 from mxkissnr/fix/750-wizard-install-id-reset (9249d8e)
- Fix setup wizard staying suppressed after an add-on data wipe (53984b8)
- Merge pull request #749 from mxkissnr/fix/748-wizard-test-connection-closes (67aa094)
- Fix setup wizard closing itself on Test connection, duplicate machine (#748) (dc796c0)
- Merge pull request #747 from mxkissnr/fix/746-wizard-trigger-empty-host (afd0656)
- Trim whats-new.js back to MAX_ENTRIES=8 (drop oldest, v2.27.3) (32d9574)
- Fix setup wizard never auto-opening on a real fresh install (#746) (a8c18e4)
- Merge pull request #745 from mxkissnr/feature/744-setup-wizard (e0338c8)
- Merge remote-tracking branch 'origin/dev' into feature/744-setup-wizard (b1c3cbd)
- Add guided first-run setup wizard (274e2de)
- Push Live view telemetry/preheat and shot counter over SSE (#743) (06bda45)
- Document multi-machine state invariant after third recurrence (823cb03)
- Try two SSE hardening techniques against HA Ingress buffering (#741) (0641e85)
- Fix SSE sync-progress still updating in blocks over HA Ingress (#739) (185fb51)
- Push shot-import progress over SSE, with automatic polling fallback (#737) (93c08ba)
- Fix machine settings follow-ups: keep test dialog open, fix stale shot count, catch backgrounded sync toasts (#734) (5e58da7)
- Fix machine setup UX follow-ups: sync only on explicit save, progress-bar layout, completion toast (#732) (8f719d0)
- Simplify machine test button to save-then-test, sync on every save, add import progress (#730) (657500b)
- Stop an out-of-range shot id from wedging default-machine sync forever (#720) (7f37676)
- Add "Save & test" combined action to the machine form (#728) (d4910f3)
- Trigger an immediate sync on reachability recovery and on machine-config save (#726) (a1aa12a)
- Add dev-channel-only raw SQLite DB export endpoint (#724) (adf12db)
- Skip permanently-missing (404) shot ids during backfill instead of aborting sync forever (#723) (2d3b95c)
- Merge main into dev: resync after v2.31.0 release + post-release CHANGELOG cleanup (93589b9)
- Allow an empty machine host, skip cleanly instead of a placeholder fallback (c049e11)
- Log raw /latest response body from the machine (a62b690)
- Log per-shot response time during backfill (e09da76)
- Add registry snapshot + full request tracing to debug logging (0a91814)
- Fix startup log's Machine URL line to read the registry, not raw options.json (7621f39)
- Show dev build tag in the startup log line (507adcf)
- Add periodic connectivity summary log for machine host (f5cdd56)
- Add debug-gated logging for sync 404s and brew-event flapping (db19341)
- Log options.json key set at startup for stale-schema diagnosis (#707) (24de8ea)
- ci: decouple dev manifest publish from armv7/aarch64 builds (6c92680)
- fix: suppress stable-release update banner on dev builds, show build id in dev banner (aaaf183)
- feat: expose each machine's theme in GET /api/status machines[] (954a40f)
- ci: build armv7 and aarch64 images for the dev channel too (81749ce)
- fix: getMachineUrl() always appends /api/shots regardless of input format (91077d0)
- fix: await loadLibrary() before loadData() to fix stale Basket/Puck Screen on first load (34f397c)
- fix: wire live pump-flow reading into the live-shot accumulator (24b1570)
- fix: bump nanoid to patch GHSA-2v37-7h3g-55p8 DoS vulnerability (4980db6)
- feat: deprecate machine_host/switch_entity add-on options (#662) (#697) (5297a84)
- docs: remove personal attribution from CHANGELOG entries (#696) (ae724be)
- docs: remove personal attribution from CHANGELOG entries (#695) (32ebc66)
- chore: firmware-check pagination + grinder-stats dedup (#673, #674) (#694) (d3c993a)
- Release v2.31.0 (41f6217)
- release: v2.31.0 (0ddc38d)
- fix: wire autocomplete onto the shot-defaults Grinder field (#692) (893849f)
- chore(dev): switch dev build version to a UTC timestamp (#690) (6fd52c3)
- fix: dev-banner overlay + wrong changelog path for GLP DEV updates (#688) (07f40c8)
- feat: on-duration status, edge-swipe drawer, dev-build banner, restore reload (#685) (1056bd1)
- refactor: consolidate resolveMachine()/requireSettingsProxySupport() into their canonical files (#680) (45f96f8)
- fix: allow same-origin camera access so the barcode/QR scanner works (#678) (f79ff6a)
- fix: add SIGTERM/SIGINT handler so add-on stop exits cleanly (#676) (0b59de4)
- docs: document dev-first branch workflow in CLAUDE.md (#672) (db0d708)
- Round 08-06: release-check retry, shot defaults, firmware version check, basket/puck-screen analytics (#669) (225da8a)
- Retry release-existence check to tolerate merge-to-publish gap (3d739e4)
- Merge pull request #664 from mxkissnr/release/v2.30.0 (1f51041)
- Use Array.isArray, not just Buffer.isBuffer, as the CodeQL barrier (#665) (788afc1)
- Add explicit type/format barriers for CodeQL false positives (#665) (e201f9c)
- Release v2.30.0 (93fec89)
- Retry the post-power-on sync a few times instead of a single attempt (#663) (8da82c7)
- Reconcile machine host/switch entity after backup restore (#661) (dbafc14)
- Add time to backup filenames, not just the date (8acdb2d)
- Clear backup modal passphrase fields on close, not just its bundle state (6f74993)
- Fix dev-9 regression: attribute-based file input selector broke on the new accept value (48d5c9e)
- Export backup as a real .zip instead of base64-embedding images in JSON (c2a6a9d)
- Fix Enter key in backup passphrase field; log skipped images in export (935c524)
- Back up shot photos too, by scanning the image directory instead of a hand-maintained entity list (1517cae)
- Show the dev-channel build tag next to the app version, on GLP DEV only (3435b47)
- Give the restore dry-run preview its own rate-limit budget (87700f6)
- Mirror the status dot's tooltip on the rail footer dot too (#655 follow-up) (8ab9be0)
- Fix status dot/Live tab never reflecting machine reachability (#655) (5b8bb42)
- Fix the API-token/MQTT-login checkbox not actually being included in an export (f24f571)
- Log what changed with every dev build (9467130)
- Complete the backup: missing tables, trash, photos, selective sections, encrypted secrets, dry-run preview (27ef29c)
- Document the absent-vs-cleared option distinction (fc0ce62)
- Distinguish an absent add-on option from a cleared one (a4b08d3)
- Don't fail the dev manifest job when the version is already current (1b80fac)
- Introduce a machine-config registry facade; end #638/#641/#643/#648's class of bugs (7d3e715)
- Point dev channel at the renamed glp-dev-app repository (52bcd35)
- Add dev channel build for testing on a real HA instance (df3c556)
- Adopt add-on option changes into the machine registry (38b6c89)
- Fix native <datalist> UX and non-scrolling mobile tab bars (e534b4b)
- Fix dead barcode scan (CSP block), German-only log timestamps, and German-default language fallback (c2a43ce)
- Merge pull request #650 from mxkissnr/release/v2.29.0 (1ec4367)
- Release v2.29.0: Baskets & Puck Screens, docs/screenshots/dev-stats refresh (031d8a5)
- Merge dev into release/v2.29.0 (f09cda8)
- test(library): cover Baskets/Puck Screens CRUD, images, and annotation roundtrip (4d3dd02)
- feat(library): add Baskets and Puck Screens frontend + i18n (#635) (229200f)
- feat(library): add Baskets and Puck Screens backend (#635) (8bab324)
- Merge main into dev (v2.28.0 release resync) (c8fb4eb)
- fix: resolve four low-severity audit findings (#648) (#649) (a5f02d2)
- fix(shots): guard loadData() against overlapping/out-of-order responses (#646) (91cc3c4)
- fix(switch-entity): resolve default machine's switch_entity from the registry, not stale options.json (#647) (d1e0c4a)
- fix: guard against unhandled promise rejections in background timers (#645) (5f4655a)
- Chore(deps): Bump better-sqlite3 in /gaggiuino-local-profiler (#630) (fe0f276)
- fix(sync): resolve default machine's host from the registry, not stale options.json (#641) (c973bc5)
- Chore(deps): Bump actions/upload-artifact from 4.6.2 to 7.0.1 (#632) (dd7edac)
- Chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#631) (ca7b55f)
- Chore(deps): Bump axios in /gaggiuino-local-profiler (#629) (19d98a6)
- Revert "docs: document standalone Docker install (non-HA-OS environment) (#640)" (c3e7c54)
- Chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#628) (ac457e8)
- Chore(deps-dev): Bump the dev-dependencies group across 1 directory with 2 updates (#627) (83c74c0)
- docs: add AI-generated-project disclaimer to README (#637) (e5e71f8)
- docs: document standalone Docker install (non-HA-OS environment) (#640) (db904fd)
- ci: fail loudly when config.yaml version has no matching GitHub release (#634) (774efd3)
- Downgrade version from 2.29.0 to 2.28.0 (#633) (392f2de)
- feat(dev-stats): real Claude Pro subscription cost + hours-of-development estimate (v2.29.0) (#625) (6032ec2)
- Merge main into dev (v2.28.0 release resync) (9b0ed91)
- Merge pull request #624 from mxkissnr/release/v2.28.0 (c4df24b)
- chore(release): v2.28.0 dev-stats + screenshot refresh (173bf5c)
- feat: in-app "What's New" changelog in Settings (v2.28.0) (#622) (be85faa)
- fix(machines): evict stale live-WS session on machine delete/host-change (#621) (5b36899)
- fix(machine-state): prefer live-transport sensorSnap over REST for temperature/pressure/weight (#619) (64794e8)
- Move preheat-ready/low-stock notify toggles to Settings page (#614) (#618) (33a094b)
- Merge remote-tracking branch 'origin/main' into dev (2e3dafe)
- chore(release): v2.27.1 dev-stats, CHANGELOG security entry, dependency bumps (#617) (77fbdc4)
- Transport logging + architecture diagram fix (#611, #612) (#613) (46b5831)
- Merge main into dev (v2.27.0 release resync) (6d5ee26)
- Regenerate screenshots and dev-stats for v2.27.0 (#609) (0c2ce3a)
- Chore(deps): Bump undici in /gaggiuino-local-profiler (#607) (4c9ea4f)
- MQTT as an alternative live-data transport with Supervisor broker auto-discovery (#608) (2731e65)
- Add per-notification-type toggles in Settings (#603) (#606) (f09d83b)
- Default machine's colour theme drives the whole app UI accent (#604) (#605) (aab0c1c)
- Chore(deps-dev): Bump postcss in /gaggiuino-local-profiler (#602) (1cd6679)
- Merge main into dev (v2.24.0 release resync) (c77f1f0)
- Merge pull request #601 from mxkissnr/release/v2.24.0 (d86ce29)
- release: bump to v2.24.0, regenerate screenshots and dev-stats (9d75372)
- Merge remote-tracking branch 'origin/main' into dev (fccc469)
- Add Gaggiuino settings + control API proxy (#597) (#599) (ef7921f)
- Merge remote-tracking branch 'origin/main' into dev (04eef92)
- Add per-machine colour theme + detailed Gaggia Classic machine icon (#595) (49ba7fd)
- Center logo.svg text block vertically in banner (#593) (0f77cdf)
- Center logo.svg text block vertically in banner (9ed559a)
- Merge pull request #592 from mxkissnr/release/v2.23.1 (e0d5a2c)
- release: regenerate screenshots and dev-stats for v2.23.1 (5902cde)
- Merge pull request #591 from mxkissnr/dev (2e73670)
- fix: fill remaining width in Bibliothek/Einstellungen, fix mobile power icon (a3edb48)
- Merge pull request #588 from mxkissnr/release/v2.23.0 (cf1c55e)
- release: regenerate screenshots and dev-stats for v2.23.0 (f6dc799)
- Merge pull request #587 from mxkissnr/dev (49e31a4)
- Merge origin/main into dev: reconcile v2.23.0 (REST profile-write, #580) with dial-in/settings UI fixes (#584, #585) (8f94902)
- Merge pull request #586 from mxkissnr/feat/580-rest-profile-write (84357c1)
- Profile create tries REST (POST /api/profile) before WebSocket fallback (23ec732)
- fix: persist dial-in shot count, make dial-in/settings grids fill window width (73fd805)
- Merge pull request #582 from mxkissnr/dev (4bd0eee)
- Release prep for v2.22.0: regen dev-stats/screenshots, fix release-notes rule (57c5733)
- Auto-sync descaling/backflush maintenance from machine's native Service Log (2decabc)
- Profile detail read: try REST GET /api/profile/:id, fall back to WebSocket (2736763)
- Fix package.json version drift from the 2.21.1 patch release (5391af1)
- Fix bean stock deduction for retroactively-assigned shots and mobile card overflow (61c1a34)
- Merge pull request #574 from mxkissnr/dev (0f14174)
- Scope write permissions to job level, not workflow top-level (60eab75)
- Merge pull request #572 from mxkissnr/dev (57d1380)
- Pin GitHub Actions and Docker base image by hash, add token permissions (f47211c)
- Pin ossf/scorecard-action to a real release SHA (#569) (#570) (114083a)
- Add dependency-review, npm cache, and OSSF Scorecard CI workflows (#568) (9ff5c65)
- Merge pull request #566 from mxkissnr/release-batch (fd27d7a)
- Release v2.21.0: beanId persistence, ecosystem-audit refactor batch, coverage gate (5f6e4ab)
- Persist beanId on POST /api/orders (#563) (#565) (a5ee1a9)
- Ecosystem-audit refactor batch: #548-#555 (8 issues, no behavior change) (#564) (9ccbc05)
- Update CONTRIBUTING.md code-notes table to the current architecture (#562) (6be07f3)
- Add vitest coverage-v8 provider and enforce coverage gate in CI (#561) (51b7ebd)
- Merge pull request #560 from mxkissnr/release/v2.20.1 (480b53a)
- Release v2.20.1: bump version, changelog, dev-stats (587cb9d)
- Chore(deps-dev): Bump playwright (#544) (e8d33f9)
- Chore(deps): Bump express-rate-limit in /gaggiuino-local-profiler (#545) (9bdd331)
- Order-mine identity check + port-8099-default doc warning (#547, #546) (#559) (82ab8b9)
- Merge pull request #543 from mxkissnr/release/v2.20.0 (3985776)
- Release v2.20.0: bump version, changelog, docs, screenshots, dev-stats (c6ebb84)
- Fix races on shared UI state, mobile sidebar overlap, and ready-by preheat backend (#542) (2630a8f)
- Merge branch 'main' into dev — release-check screenshot precision (#537/#539) (d0104bf)
- release-check: only flag screenshots stale for visually-relevant public-src/ changes (#539) (d3e2c29)
- Merge main into dev (v2.19.3 release resync) (df3a90b)
- chore(release): v2.19.3 (#538) (f8d777b)
- Merge branch 'main' into dev — render-race fix (#526) (8347662)
- fix: re-render library/analytics views once late-loading data arrives (#526) (#535) (2495f20)
- Merge remote-tracking branch 'origin/main' into dev (a4db3ab)
- Release v2.19.2: fix /api/token direct-port regression from v2.19.1 (#536) (0df0526)
- Serve /api/token to any caller that can reach the port (#534) (b0405ed)
- Merge branch 'main' into dev — v2.19.1 release (token-storage fix, dev-stats scope fix, ESLint 10 CI gate) (61cb965)
- docs: fix CHANGELOG.md, ESLint 10 not 9 (v2.19.1 entry) (#532) (879daab)
- Release v2.19.1 (#531) (99333b4)
- Fix historyScope() silently falling back to HEAD (#530) (9b6699b)
- Merge branch 'main' into dev — token-storage fix, screenshots, dev-stats scope (c2878db)
- Make dev-stats independent of the checked-out branch (#528) (c43c73e)
- chore: refresh screenshots and dev-stats for release gate (#525) (b7a18e2)
- Stop persisting the GLP API token to localStorage (#524) (4d43a19)
- Merge branch 'main' into dev — Lint-Gates (ESLint 10 + release:check) nach dev übernehmen (f79766c)
- Add ESLint 9 flat-config CI gate + release-check script (#520) (14677dc)
- Sync dev with main after v2.19.0 release (32bf819)
- Release v2.19.0 (#518) (8e88e82)
- fix: drop in-app add-on self-update, revert hassio_role: manager (#514/#515 unreleased) (#517) (695be2a)
- fix: grant hassio_role: manager so in-app add-on self-update stops 403ing (#515) (2c254eb)
- Sync dev with main after v2.18.2 release (701d633)
- Release v2.18.2 (#513) (b019990)
- fix: mobile shot search no longer force-closes drawer on keyboard open (#512) (96f67be)
- Vendor Chart.js/ECharts/topojson-client/QRCode instead of cdn.jsdelivr.net (#510) (435f128)
- Release v2.18.1 (#508) (15a7cf0)
- fix: resolve npm audit findings (body-parser DoS, js-yaml ReDoS) (2aa8d7d)
- Merge remote-tracking branch 'origin/main' into dev-sync (5e8ea1e)
- Release v2.18.0 (#507) (e1d805d)
- Add optional speciality/normal category field to bean model (#506) (0fcea6f)
- Merge branch 'main' into dev (5b60284)
- Release v2.17.0 (#504) (c90c682)
- Track which frozen portion a shot used, auto-deduct from the library (#503) (fd09a2c)
- Merge remote-tracking branch 'origin/main' into dev (6d3a087)
- Release v2.16.5 (#501) (735cc6d)
- Represent blend components fully and extract bullet-list brew recipes (#500) (49b3b28)
- Sync dev with main after v2.16.4 release (6b6a372)
- Release v2.16.4 (#497) (7a17a73)
- Extract flavor notes from an all-caps slash-separated .additional-info line (#496) (e18c481)
- Sync dev with main after v2.16.3 release (41c4bb6)
- Release v2.16.3 (#494) (4fa71ff)
- Fix the actual root cause: custom-shopify import path never ran HTML enrichment (#493) (80523a4)
- Sync dev with main after v2.16.2 release (950b6e1)
- Release v2.16.2 (#491) (bc40abf)
- Add opt-in ?debug=1 diagnostic field to the import response (#490) (c95eadb)
- Merge remote-tracking branch 'origin/main' into dev (da2abb9)
- Release v2.16.1 (#488) (2d309e2)
- Fix browser caching stale bean-import responses forever (#487) (84e1a83)
- Sync dev with main after v2.16.0 release (1225deb)
- Release v2.16.0 (#485) (9e3ea8a)
- Add a debug-logging add-on option, instrument the import flow with it (#484) (3d97934)
- Merge remote-tracking branch 'origin/main' into dev (7343776)
- Release v2.15.2 (#482) (1c79188)
- Log generic-Shopify HTML-enrichment fetch failures instead of swallowing them (#481) (946d478)
- Sync dev with main after v2.15.1 release (5af1898)
- Release v2.15.1 (#479) (d5a25a6)
- Scope frozen-portion freshness offset to the portion, not the whole bag (#478) (765a937)
- Release v2.15.0 (#476) (335283d)
- Release v2.14.0 (#468) (7583a3e)
- Release v2.13.5 (#465) (f845e8d)
- Release v2.13.2 (#460) (3ed448a)
- Merge pull request #458 from mxkissnr/release/v2.13.1 (6fc9c7c)
- Release prep v2.13.1: README features table + regenerated screenshots (e33174f)
- Correct #456: beanId-first matching must fall back to name for a truly-deleted bean (000a857)
- Show a hint when a shot's score used the bean's own brew target (v2.13.0) (40e9b77)
- Bump to 2.12.2, changelog entry for #456 (3ec1642)
- Backfill beanId on historical annotations, add #456 regression tests (fa170e5)
- Migrate bean<->shot matching from name-string to stable beanId (6b8e48f)
- fix: prefer variant option label over unreliable Shopify weight field (447a040)
- fix: mobile Shots tab opens shot detail, not list; enlarge photo thumb (533263e)
- Merge pull request #453 from mxkissnr/release/v2.12.0 (5871817)
- Regenerate dev-stats for v2.12.0 release (8342e9e)
- Regenerate README screenshots for v2.12.0 (7597399)
- Score shots against bean's own brew recommendation, offer Brew Guide extra recipes for import (v2.12.0) (#452) (d4ca206)
- Fix mobile drawer stale shot list and missing topbar machine name, add shot photo to header (v2.11.0) (#449) (cdb0864)
- merge: bring main's v2.10.0 release commit back into dev (b8b4114)
- Release v2.10.0 (#445) (35a9d87)
- Configurable mobile bottom nav (#443) (#444) (58d7c70)
- merge: reconcile CLAUDE.md versioning clarification with v2.9.0 back-merge (230ab7d)
- Release v2.9.0 (#442) (59bc6a2)
- Regenerate dev-stats for v2.8.0 (236bdf9)
- Release v2.8.0 (#437) (1eb9002)
- Release v2.7.1 (#435) (67d17a0)
- Release v2.7.0 (#427) (a74cd6f)
- chore: regenerate dev-stats for v2.6.1 (#421) (8b5fa4f)

## dev-20260926_1249 — 2026-09-26

- fix(system): bounds-check upTime conversion in rawStatusFrom (#1170) (a1d7476)

## dev-20260925_2133 — 2026-09-25

- Fix #1162: a Gaggiuino default machine with id != 1 stores its shots a (#1167) (889c3e5)

## dev-20260925_2112 — 2026-09-25

- chore(deps): update node.js to 0e0ff40 (#1141) (5ce341e)
- chore(deps): update golang:1.27-alpine docker digest to 8a5910f (#1140) (d719457)
- chore(deps): update alpine:3.24 docker digest to 294b683 (#1138) (77497cf)
- chore(deps): update github/codeql-action digest to 2892aa5 (#1139) (6792411)

## dev-20260925_2104 — 2026-09-25

- Fix #1153: sync right after startup and machine power-on (#1166) (c1e4d38)

## dev-20260925_2051 — 2026-09-25

- Package 4a: fix #1154, #1155 (#1165) (a473b57)

## dev-20260925_2048 — 2026-09-25

- ci: keep externally reported issues open until release (#1156) (#1164) (6e05bc0)

## dev-20260925_2029 — 2026-09-25

- Fix #1146: sync enabled non-default machines again (#1163) (b7d7a4f)

## dev-20260925_2004 — 2026-09-25

- Fix #1147: GaggiMate default machine with id != 1 syncs under its own  (#1161) (9265fa5)

## dev-20260925_1928 — 2026-09-25

- Fix #1159: blocklist shots removed by the 30-day trash purge (#1160) (7d769be)

## dev-20260925_1917 — 2026-09-25

- Fix #1150, #1151 and #1152 (read all three issues on GitHub for detail (#1158) (c717ddf)

## dev-20260925_1855 — 2026-09-25

- Fix #1149 and #1148 (read both issues on GitHub for full details). #11 (#1157) (c7ad187)

## dev-20260925_1810 — 2026-09-25

- Fix shot sync ignoring lastShotId sent as a JSON string (#1142) (#1145) (0a6ea18)
- docs: add CHANGELOG entry for firmware-update maintenance log (#1136) (#1144) (c993ff0)

## dev-20260925_1716 — 2026-09-25

- Implement #1136 slice 2 (frontend): localize firmware_update log title (#1143) (69eb4a6)
- Implement #1136 slice 1 (backend): log machine firmware updates in the (#1137) (90a3c9a)
- docs: link the ordering feature row to the kiosk page (#1132) (6a5f8c8)
- docs: drop the removed Go preview channel section (#1132) (d3d0e60)
- docs: document the kiosk ordering page (#1132) (a10c9c3)
- docs: record kiosk mode, profile duplication, the bottom-nav fix and the TypeScript test migration in the changelog (#1132) (2506e55)

## dev-20260920_2307 — 2026-09-20

- test: keep the fakeRow doc comment attached to its function (#1133, slice-14) (b40f60a)
- test: satisfy require-await on the library-profile-editor json stubs (#1133, slice-14) (0778448)
- test: type the library-profile-editor fake DOM and race fixtures (#1133, slice-14) (5fa2e73)
- test: type the machine-icon, sidebar-month and dialin-wizard fixtures (#1133, slice-14) (410503e)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-14) (f8fe993)
- test: type the bottom-nav and rail-status fake DOMs (#1133, slice-13) (a382171)
- test: type the world-map race, shots race and bean-filter fixtures (#1133, slice-13) (bd5dc66)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-13) (13e3c97)
- test: type the theme and world-map Vitest fixtures (#1133, slice-12) (a1360af)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-12) (2dedd95)
- test: declare the plain-JS sync-dev-config surface for the .ts fixture (#1133, slice-11) (afcd7ec)
- test: type the sync-progress-toast SSE/polling fixtures (#1133, slice-11) (98d02f3)
- test: type the suggest-grind-dose, sync-dev-config and theme-contrast fixtures (#1133, slice-11) (5137386)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-11) (f4c2571)
- test: satisfy the require-await/no-unsafe-return lint rules in the slice-10 fixtures (#1133, slice-10) (045df0d)
- test: type the sidebar swipe/lazy-group and SSE Vitest fixtures (#1133, slice-10) (2cbbff1)
- test: type the shot-defaults and shots pagination Vitest fixtures (#1133, slice-10) (acfd27d)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-10) (b87f93a)
- test: satisfy the typed lint rule on the shot-curves json stubs (#1133, slice-09) (52ad2f7)
- test: type the share-or-download, shot-count-header and shot-curves fixtures (#1133, slice-09) (34b75c0)
- test: type the score, setup-wizard and screenshot-freshness Vitest fixtures (#1133, slice-09) (5f182a0)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-09) (414c9bf)
- test: build frozen-portion roast dates in local time (#856, #1133) (eefe607)
- test: satisfy typed lint in the notify/rail-power-btn fetch mocks (#1133, slice-08) (71360f3)
- test: type the notify/dialin/profile-suggestion/rail-power-btn fixtures (#1133, slice-08) (885a2e6)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-08) (e4121f0)
- test: type the machines-settings, maint-dashboard and milk-deduct Vitest fixtures (#1133, slice-07) (cc44e1e)
- test: satisfy typed lint in the machine-form/on-duration/load mocks (#1133, slice-07) (2303b8c)
- test: type the machine-form, machine-on-duration and machines-load Vitest fixtures (#1133, slice-07) (64602a0)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-07) (9087d37)
- test: type the i18n, legacy-banner and machine-accent Vitest fixtures (#1133, slice-06) (6f3af76)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-06) (7709ac1)
- test: avoid require-await in the frozen-portion fetch mock (#1133, slice-05) (29316fc)
- test: type the grind-baseline Vitest fixture (#1133, slice-05) (dd3638c)
- test: type the flavor-match, freshness and frozen-portion Vitest fixtures (#1133, slice-05) (1ab2833)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-05) (c87ef14)
- test: type the dev-stats history-scope fixture, declare its script types (#1133, slice-04) (bfe1297)
- test: type the dev-banner and firmware-progress-stage Vitest fixtures (#1133, slice-04) (2b6064e)
- test: type the best-grind-combo and day-grouping Vitest fixtures (#1133, slice-04) (8b75718)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-04) (0e45cf0)
- test: register fake XHRs via a helper to satisfy no-this-alias (#1133) (d8cf91c)
- test: type the autocomplete fake-DOM harness (#1133, slice-03) (0b299f4)
- test: type the bean-library Vitest fixtures (#1133, slice-03) (d19065f)
- test: type the backup progress Vitest fixtures (#1133, slice-03) (024ff54)
- test: type the backup markup/wiring/reload Vitest files (#1133, slice-03) (6484c77)
- test: rename Vitest files to .ts, mechanical step (#1133, slice-03) (1c00a62)
- test: migrate annotation and API Vitest files to TypeScript (#1133) (a771855)
- fix: annotate the analytics stub calcShotScore parameter (#1133) (d80f4a0)
- test: migrate achievements and analytics Vitest files to TypeScript (#1133) (eee3df4)
- test: type Node builtins for the migrated Vitest files without @types/node (#1133) (ea7211d)
- test: migrate style-css-parses and glp-qr Vitest files to TypeScript (#1133) (502154a)
- test: migrate version-sync and whats-new Vitest files to TypeScript (#1133) (100bdba)
- test: migrate first batch of Vitest files to TypeScript (#1133) (72489c5)

## dev-20260920_1724 — 2026-09-20

- docs: document custom maintenance tasks in CHANGELOG, DOCS and README (b564449)
- fix: truncate maintenance log notes by rune, not byte (81fbe73)
- fix: address maintenance review — i18n, custom-task existence check, rune-safe truncation (5b36e0c)
- fix: typecheck/lint errors in ported maintenance view (162c2fd)
- fix: escape machineId in custom-maint-task button attribute (CodeQL DOM-XSS) (7931e5c)
- fix: use typed API for custom maintenance tasks, remove undefined apiFetch calls (8063441)
- fix: maintenance log shows raw task keys, log-entry form ignores custom/disabled tasks (e1c07e6)
- feat: improve maintenance tracking (d5bf422)

## dev-20260920_1716 — 2026-09-20

- fix: validate since, define duplicate-since behavior for retroactive zero-point (2e20a95)
- fix: escape grinder id/since in zero-point history delete button (CodeQL DOM-XSS) (5fdf2e4)
- feat: retroactive zero-point — optional since parameter for grinder zero-point history (eb1ced1)
- fix: regenerate schema.gen.ts to include zero-point route/field (21af0d8)
- fix: use typed API for grinder zero-point, remove undefined apiFetch call (96be49c)
- feat: grinder zero-point tracking for grind-setting suggestions (3affdee)

## dev-20260920_1211 — 2026-09-20

- TypeScript migration A6: convert top-level and shared modules to TS (#1128) (19844b4)

## dev-20260920_1202 — 2026-09-20

- TypeScript migration A5: convert views/ to TS (15 of 18 files) (#1127) (a84056b)

## dev-20260920_1150 — 2026-09-20

- feat: kiosk view (#1117) (b96adca)

## dev-20260920_1012 — 2026-09-20

- feat: duplicate machine profile (#1121) (01be407)
- fix: add bottom nav clearance padding to prevent content overlap (#1116) (4a2b5ea)

## dev-20260919_1803 — 2026-09-19

- Migrate components/ (~20 files) from JS to TS/TSX. See https://github. (#1114) (5ddebd0)

## dev-20260919_1222 — 2026-09-19

- TypeScript migration package A3: generated API types + typed client (#1112) (af5bdca)

## dev-20260918_1145 — 2026-09-18

- TypeScript migration package A2: core modules, state split, chart/timer registries (#1109) (5e81a81)

## dev-20260918_0728 — 2026-09-18

- Merge pull request #1107 from mxkissnr/ts-migration (d9cb552)
- Complete package A1: rename main.js to main.ts, wire CI typecheck gate (847620e)
- docs: main.ts in CONTRIBUTING.md's frontend source row (#1106) (47100f9)
- docs: main.ts in CONTRIBUTING.md's frontend source row (#1106) (4e8a0f6)
- test(frontend-build): expect main.ts as the entry point (#1106) (8780049)
- build(frontend): point the esbuild entry at public-src/main.ts (#1106) (fa35ea1)
- chore(lint): add TypeScript-aware ESLint blocks (#1106) (f41ca94)
- chore(frontend): add TS toolchain devDeps and typecheck/types:api scripts (#1106) (1e52794)
- Add tsconfig.json (TypeScript migration package A1, #1106) (4212aee)

## dev-20260917_2245 — 2026-09-17

- Merge pull request #1101 from mxkissnr/fix/1100-ai-model-breakdown (e4cfb70)
- Generalize dev-stats AI model breakdown beyond Claude (fcb6014)

## dev-20260917_1847 — 2026-09-17

- Merge pull request #1099 from mxkissnr/release/v3.1.0 (c1d687b)
- Remove duplicate test after main resync merge (b802758)
- Merge remote-tracking branch 'origin/main' into release/v3.1.0 (653ab03)
- Regenerate screenshots/dev-stats after What's New trim (ffdde8e)
- Trim in-app What's New to MAX_ENTRIES after adding v3.1.0 (027e33a)
- Release v3.1.0: bump version, retitle CHANGELOG, regenerate docs (c05bfde)
- Release v3.0.2 (#1041) (d63a22f)

## dev-20260917_1818 — 2026-09-17

- chore(deps): update docker/build-push-action digest to c3c9e26 (#1092) (a8d4713)
- chore(deps): update docker/setup-buildx-action digest to f87e599 (#1093) (1e6f671)
- chore(deps): update docker/setup-qemu-action digest to 9901266 (#1094) (4a3bcfc)
- chore(deps): update dev-dependencies to v5.0.1 (#1095) (85e3393)
- fix(deps): update module modernc.org/sqlite to v1.59.0 (#1096) (d66b986)
- chore(deps): update actions/github-script action to v9 (#1097) (5a727f5)

## dev-20260917_1436 — 2026-09-17

- fix(ui): name the firmware component in the update progress label (#1088) (0b34d57)

## dev-20260917_1314 — 2026-09-17

- ci: close issues referenced by PRs merged into dev (#1089) (dd9b5c7)

## dev-20260917_1256 — 2026-09-17

- fix: record the AppArmor profile's completed complain-mode validation (#1084) (45903c0)

## dev-20260917_1050 — 2026-09-17

- fix: describe the AppArmor profile as shipped and unvalidated (#1078) (8da0af6)

## dev-20260917_0909 — 2026-09-17

- chore: ignore .graphify_root symlink (#1082) (162c03b)
- build(frontend): bundle the SPA from Go with esbuild, drop the Node stage (#1080) (01137df)

## dev-20260915_1855 — 2026-09-15

- fix(deps): update go-dependencies (#1069) (d52e508)

## dev-20260915_1848 — 2026-09-15

- Migrate off deprecated nhooyr.io/websocket to coder/websocket (#1076) (cd61de7)

## dev-20260915_1842 — 2026-09-15

- Add per-route rate limits to GET /api/backup and image uploads (#1075) (4887d2c)
- fix: correct false claim in Go builder Dockerfile comment (#1074) (bc238b2)

## dev-20260914_1557 — 2026-09-14

- fix: guard SSRF-exposed HTTP clients, fix dev-only route gate, pin builder digest (#1072) (820aabd)

## dev-20260914_1552 — 2026-09-14

- Release v3.0.2 (#1041) (#1073) (69a71e0)
- fix: allow explicitly clearing a stored MQTT broker password (#1071) (4c00850)

## dev-20260914_1514 — 2026-09-14

- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1064) (ef95881)
- chore(deps): update github/codeql-action digest to b96794f (#1065) (4669f33)
- chore(deps): update alpine docker tag to v3.24 (#1066) (9bd77bd)
- chore(deps): update golang docker tag to v1.27 (#1068) (15a1ff9)
- chore(deps): lock file maintenance (#1070) (ac76a9d)

## dev-20260914_0841 — 2026-09-14

- chore(deps): update dependency vite to v8.3.0 (#1067) (54c2504)

## dev-20260913_1748 — 2026-09-13

- Escape world-map tooltip names and consolidate HTML-escaping helpers (#1059) (dd66853)

## dev-20260912_0548 — 2026-09-12

- Move Gaggiuino firmware update status/trigger onto the machines list row (#1047) (b537d5d)

## dev-20260911_1942 — 2026-09-11

- Add Gaggiuino firmware update UI and release-channel selector (#1045) (e6501ff)
- fix(go): log and fast-retry a silent firmware-release match miss (#1043) (4929e47)
- docs: "app" terminology, trimmed armv7 note, README screenshot grid, machine valve fields (#1040) (7fe9efa)

## dev-20260910_2022 — 2026-09-10

- fix: machine firmware check degrades gracefully when GitHub is unreachable (#1038) (d0b2d59)

## dev-20260910_1611 — 2026-09-10

- Merge remote-tracking branch 'origin/main' into dev (efe5659)
- Release v3.0.1 (#1036) (fe6fa8b)

## dev-20260910_1557 — 2026-09-10

- Fix README screenshots, bump to Node 24, dev-stats SVG charts (#1035) (7a784bc)

## dev-20260909_2007 — 2026-09-09

- Resync dev with main after v3.0.0 release (de04591)
- Merge pull request #1030 from mxkissnr/release/v3.0.0 (4aabcf4)
- Release v3.0.0 (5c34e3e)

## dev-20260909_1939 — 2026-09-09

- Remove the legacy Node.js backend (Go-only for 3.0.0) (#1029) (ff18bc3)

## dev-20260909_1810 — 2026-09-09

- Merge pull request #1026 from mxkissnr/cutover/977-go-backend-flip (137ea62)
- Fix 7th round of code review findings on #977 backend cutover (9e07ccf)
- Fix 6th round of code review findings on #977 backend cutover (2243be0)
- Fix 5th round of code review findings on #977 backend cutover (df79ef0)
- Fix code review findings on #977 backend cutover (chown handling, config dedup) (4th review pass) (77efdec)
- Finish 3rd review-pass fixes (previous commit missed the modified files) (3fb6183)
- Atomic marker-based DB backup, cache registry debug check, drop dead go/ files (3rd review pass) (74729d4)
- Multi-arch docker-smoke, needs:go-test, required-checks fix (2nd review pass) (bdaf173)
- Fix code review findings on #977 backend cutover (WAL backup, CI smoke test, dedup) (fb9fdb2)
- Wire debug_logging, delete obsolete Go CI workflows, harden AppArmor notice (#977 follow-up) (4d463fa)
- Cutover production image to the Go backend (#977) (2d1c4a5)

## dev-20260907_2040 — 2026-09-07

- Merge pull request #1025 from mxkissnr/fix/1024-worldmap-light-theme (e7a79db)
- fix: resolve bean-label text-outline halo from theme too (484185e)
- fix: resolve world map colors from the active theme instead of dark literals (b297e39)

## dev-20260907_1858 — 2026-09-07

- Merge pull request #1023 from mxkissnr/fix/1021-accent-ink-contrast-audit (4cf4a1a)
- fix: sync DOCS.md wording, trim verbose CHANGELOG entry, drop redundant accent apply call (8dc5787)
- fix: light-theme --accent-ink contrast audit for the 8 THEME_PRESETS (ca7e56b)

## dev-20260907_1818 — 2026-09-07

- Merge pull request #1022 from mxkissnr/feat/1019-unify-accent-theme-presets (8f1ddb8)
- fix: remove dead unreachable-accent-clear branch in applyActiveMachineAccentTheme (74a1aed)
- feat: unify accent theme picker with the 8 named machine theme presets (fc52b49)

## dev-20260907_1503 — 2026-09-07

- fix: theme toggle active state + add Auto (system) option (#1020) (d3162a6)

## dev-20260907_1410 — 2026-09-07

- fix: detect mid-session SSE staleness, not just first-connect failure (#1017) (f1aa5fb)

## dev-20260907_1358 — 2026-09-07

- fix: detect mid-session SSE staleness, not just first-connect failure (#1017) (f1aa5fb)

## dev-20260907_1046 — 2026-09-07

- Merge pull request #1015 from mxkissnr/chore/go-preview-trigger-dev (3e2b654)
- chore(ci): trigger go-preview-publish from dev instead of go-migration (188f3f3)

## dev-20260907_1040 — 2026-09-07

- Merge pull request #1014 from mxkissnr/fix/codeql-alerts-94-95-96-98-100 (feebc6f)
- fix: resolve 5 pre-existing CodeQL alerts (#94, #95, #96, #98, #100) (4757b31)

## dev-20260907_0940 — 2026-09-07

- Merge pull request #1012 from mxkissnr/sync/dev-into-go-migration-0907 (7aae0f0)
- Merge remote-tracking branch 'origin/dev' into sync/dev-into-go-migration-0907 (6ae208b)
- docs: fix outdated 'Install via HACS' wording for bundled cards (#1008) (2b62d07)
- Feature/gaggimate profile editor (#996) (d05f594)
- docs(go): preserve SQLite driver spike decision doc (#958) (#1002) (d4d51cc)
- Security audit #977 round 3 follow-up: govulncheck gate (#998) + dedicated rate limits (#999) (#1001) (2f813cb)
- fix(go): security audit #977 round 3 — DB guard, toolchain pin, Docker digests (#1000) (3fb92a6)
- fix(go): GaggiMate parser hardening — index.bin cap, sampleSize floor, panic recovery (#994) (64b7285)
- fix(go): SSRF hardening round — reconnect revalidation, DNS-rebinding pin, MQTT guard, registry-facade doc (#990) (f5e8599)
- docs: fix uneven screenshot grid in README (bda1c8f)
- feat(go): surface descale operation mode as isDescaling in MachineStatus/SSE (#984) (a2f5346)
- Revert "fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing" (51343bc)
- fix: record sync error on unreachable GaggiMate history + float-tolerant wl parsing (76afac3)
- style: gofmt four files flagged by CI (553cfaf)
- Merge branch 'mxkissnr:go-migration' into go-migration (9cff22a)
- fix(go): scale card-render pool with GOMAXPROCS instead of fixed size 2 (#982) (01777ab)
- docs(readme): update GaggiMate feature row — water sensor, weight label (e743923)
- docs: update GaggiMate capabilities — water sensor, weight label (c0af6dc)
- fix(ui): hide Live-Verbindung settings card for GaggiMate (3748026)
- perf(sidebar): debounce shot search input (#975) (8f98c63)
- ci(go-preview): rebuild image on any non-doc push to go-migration (#974) (973367d)
- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (#972) (51ab6a3)
- perf(go): throttle sidebar rebuild during background shot-meta walk (#969) (#971) (0792d7a)
- fix(ui): distinguish real vs estimated weight in shot chart (e33f12d)
- feat(ui): add water sensor setting and idle water level display (e6f17c0)
- fix(go/system): gate GaggiMate wl field on has_water_sensor (e116bbe)
- feat(go/machines): add has_water_sensor flag to machine model (5afc8e7)
- feat(go/machines): add GaggiMate binary shot-history sync (0fd094d)
- fix(go): report shots present in the streamed zip restore preview (#968) (d6c5b08)
- feat: progress bars for backup/restore and dev-channel DB transfers (#960) (#965) (e3e6a67)
- feat(go): optimize stored entity images — downscale, strip EXIF, thumbnails (#961) (#964) (2ac18ec)
- ci: run the Go gate on pull requests, not just go-migration pushes (7f240f7)
- perf(go): streaming + atomic backup import, transactional structured restore (#959) (#963) (b313997)
- ci: CodeQL Go leg uses autobuild (no build-mode: none for Go) (8883f20)
- ci: add Go to the CodeQL language matrix (1c65cdb)
- perf(go): shrink warm RSS — resvg pool 3->2 + GOMEMLIMIT (#956) (23bee3b)
- feat: keyset-paginated GET /api/shots + lazy curve loading (#957) (#962) (e16c5cc)
- perf(go): gate the achievements full-context scan behind a change fingerprint (#956) (b2bc4bb)
- perf(go): concurrent WAL reader pool for SQLite, stop head-of-line blocking (#956) (e395706)
- fix(go): match null-in-series scoring to the map path + keep resvg slots warm on render error (#951) (cf5c31e)
- feat(go): persistent GaggiMate live client, stop the per-tick WS hammer (#952) (29793ba)
- feat(go): port the automatic shot-sync triggers (#953) (92c1c2e)
- fix(go): coalesce buffered live-snapshot SSE frames on a slow consumer (#901) (6052714)
- test(bench): harden the Node-vs-Go harness against rate limiting + SSE false alarms (#951) (d707d7c)
- perf(go): fold grinder wear in one shot scan for GET /api/library (#951) (240356a)
- perf(go): pool warm resvg contexts for the share card (#951) (58bd8c6)
- perf(go): keep /shots.json datapoints raw + goccy encoder (#951) (54e7a01)
- test(go): add a live Node-vs-Go performance benchmark harness (#951) (ceacab5)
- fix(go): accept URL-safe HA ingress tokens in the path-prefix verdict (#901) (ff23165)
- feat(go): add an HA-ingress self-diagnostic to internal/debug (#901) (5d4c5d6)
- Merge remote-tracking branch 'origin/dev' into go-migration (f06313c)
- refactor(go): extract buildApp + add an HA-ingress smoke test (#901) (af85e68)
- test(go): Node-vs-Go route-parity check, wired into CI (#901) (1f92bdd)
- test(go): extend Phase-2 contract-test coverage (#901) (2b2da64)
- feat(go): port the debug routes (#901) (2cd65b0)
- feat(go): port the share-card PNG renderer (#901) (2392282)
- feat(go): port the MQTT live-data transport (#901) (96d229b)
- feat(go): port the bean-import domain (#901) (f71e0cd)
- feat(go): port the achievements ("stamp card") domain (#901) (4a20791)
- feat(go): port geocodeBean + the trivial system/machine-control routes (#901) (3757898)
- build(go): add frontend build stage to the Docker image and Makefile (#901) (01c5bcf)
- feat(go): serve the Vite SPA from the binary, move templ pages under /ui/ (#901) (721491a)
- feat(go): port BREW_AUTO auto-stop, live idle stats + steam/flush states, milk restock (#901) (d9eb10f)
- Merge remote-tracking branch 'origin/dev' into go-migration (803b1b7)
- fix(go): deterministic tiebreak for comparative grind-advice bucket selection (#901) (3b0a488)
- fix(go): wire orders-update SSE publish onto the REST API's Service instance too (#901) (6d8de01)
- fix(go): reject null in boiler settings numeric fields (#901) (e0c06df)
- docs(go): update README Status/Frontend sections for this round's four packages (#901) (fd9f7d3)
- feat(go): A/B compare mode, ghost-curve overlay, score-delta chip, comparative grind-advice panel on shot detail (#901) (64a9d0e)
- feat(go): port calcComparativeGrindAdvice as internal/shots.ComputeComparativeGrindAdvice (#901) (6dfe07b)
- feat(go): real SSE live-update for the Orders queue, replacing 10s polling (#901) (15fecf2)
- feat(go): make boiler/system Settings editable with real field-level validation (#901) (3a96082)
- feat(go): freshness/firmware/ordered-by badges on the Shots list (#901) (fdacd83)
- feat(go): full Edit UI for Library and Machines pages (#901) (dbaa06f)
- refactor(go): extract library/machine PUT handlers into exported update.go service functions (#901) (54822b9)
- feat(go): Shots master-detail view with metrics, verdict, and chart (6bc68bb)
- fix(go): correct dangling README cross-reference in layout.templ (9a0bb7a)
- feat(go): fixed left icon sidebar replaces the top-tab menu (e383dd2)
- fix(go): correct README's stale Library/Settings "read-only" claims (#901) (ee08d44)
- feat(go): verdict-first default-machine status on the Machines page (#901) (5b0f644)
- feat(go): verdict-first due/soon/ok summary on the Maintenance page (#901) (f8a0ef9)
- feat(go): stock bars for Beans/Milks on the Library pages (#901) (8b0dd20)
- fix(go): restore styled htmx error fragments with a generic class (38d17bf)
- feat(go): Verdict header for Shots list + read-only tone for Settings (#901) (532a855)
- feat(go): port Instrument design-token system onto templ frontend (#901) (740ae98)
- fix(go): address code-review findings on Settings/Library/Machines forms (#901) (0bd9aad)
- feat(go): Create/Edit forms for Library, Machines, and all 5 Settings categories (#901) (35afcbc)
- fix(go): raise GET /api/token rate limit for genuine Ingress callers (#901) (fda1212)
- fix(go): X-Frame-Options DENY -> SAMEORIGIN, blocked HA sidebar panel embed (02affd9)
- fix(go): make every template href/src/hx-* path Ingress-safe (#901) (290dcfe)
- fix(go): register GET / so HA Ingress's base URL stops 404ing (38d8aaa)
- fix(go): wire GLP_DEV_BUILD through the go-preview image build (#901) (cbe833e)
- feat(go): publish workflow + AppArmor profile for the Go preview beta channel (#901) (d7f0258)
- fix(go): stream real container logs and avoid per-tick docker cp in smoke-test.sh (31d094f)
- feat(go): Phase 4 multi-arch build-only CI for the Go rewrite (#901) (0cecd42)
- fix(web): parallelize settings page category fetches (#901) (8455530)
- feat(go): Phase 2e Maintenance/Settings/Backup frontend pages (#901) (2fee56a)
- fix(go): move order status HA-notify onto Service, not REST-only Handlers (#901) (5c02f61)
- feat(go): Phase 2d Orders-domain frontend pages (#901) (54271b4)
- feat(go): Phase 2c Machines-domain frontend pages + live shot chart (#901) (5e3f162)
- fix(go): address #901 Phase 2b code-review findings (#901) (ead6bba)
- feat(go): Phase 2b Library-domain frontend pages (#901) (bdcbdf6)
- Fix glp-token.js Ingress path resolution and htmx request race (#901) (a454956)
- Exclude vendored web assets from ESLint (#901) (033bdd3)
- fix(go): wire X-GLP-Token into htmx write requests structurally (#901) (cccdc7b)
- fix(go): address #901 code review findings on web frontend foundation (b86cf6c)
- Go migration Phase 2a: templ+htmx+Alpine frontend foundation + GET /shots (#901) (8b058f4)
- fix(go): address #901 code review findings on GET /api/status (4360aa7)
- Go migration Phase 3b: GET /api/token + GET /api/status, shared decodeJSONBody (#901) (3e89ec3)

## dev-20260907_0630 — 2026-09-07

- fix: resync package-lock.json to fix npm ci in CI (#1010) (b220306)
- chore(deps): lock file maintenance (#1006) (71cc1da)
- chore(deps): update dev-dependencies to v5 (#1005) (6fd7683)

## dev-20260907_0532 — 2026-09-07

- chore(deps): update docker/setup-qemu-action digest to 1f40c72 (#1003) (3a1e763)
- chore(deps): update dev-dependencies (#1004) (2bd7a90)
- docs: fix uneven screenshot grid in README (#985) (d193d9a)

## dev-20260905_0946 — 2026-09-05

- fix: stop achievement re-evaluation storm from hanging bulk restore (#979) (7747a8f)

## dev-20260905_0852 — 2026-09-05

- perf(sidebar): debounce shot search input (#976) (117afd3)

## dev-20260905_0825 — 2026-09-05

- perf: lazy-build collapsed month groups + index sidebar search by id (#969) (#970) (6087de8)

## dev-20260903_1835 — 2026-09-03

- fix: build annotation library <select>s via DOM API, not innerHTML (#966) (801ca0b)

## dev-20260903_0709 — 2026-09-03

- fix: dispatch GaggiMate default machine live poll + sync by adapter type (#955) (40570ce)

## dev-20260902_1208 — 2026-09-02

- docs+ci: add PR guidelines and mandatory AI assistance disclosure (#950) (1a29543)

## dev-20260831_1658 — 2026-08-31

- chore: hold Node v24 bump, announce armv7 deprecation (#945) (626e021)
- chore(deps): lock file maintenance (#938) (5c5dff5)

## dev-20260831_1637 — 2026-08-31

- fix(deps): update dependency zod to v4.5.4 (#936) (0440922)

## dev-20260831_1626 — 2026-08-31

- fix: audit follow-up — secret-safe gitignore, ready-by scope comment, coverage thresholds (#943) (94d75e5)

## dev-20260830_1725 — 2026-08-30

- Merge pull request #935 from mxkissnr/release/v2.36.1 (f76c652)
- Merge origin/main into release/v2.36.1 (0b53f90)
- release: v2.36.1 — bean/milk stock fixes, exhausted bean picker, dark-theme autofill (b1fcd35)
- chore(config): migrate config renovate.json (#929) (ccc5ab6)

## dev-20260830_1637 — 2026-08-30

- fix: keep exhausted beans selectable in the shot annotator (#934) (95d689c)

## dev-20260830_1633 — 2026-08-30

- fix: correcting bean/milk stock now sets the actual amount, not an overwrite (#932) (dcbf4f4)

## dev-20260830_1617 — 2026-08-30

- chore(deps): lock file maintenance (#926) (e128003)
- chore(deps): update node.js to 83f487e (#923) (4e28a75)
- chore(deps): update dependency js-yaml to v5.4.1 (#925) (dc689f6)
- chore(deps): update github/codeql-action digest to cdf488f (#927) (ad844c5)
- fix(deps): update dependency axios to v1.20.0 (#928) (7e0926d)

## dev-20260826_1813 — 2026-08-26

- chore(deps): update dependency eslint to v10.9.1 (#924) (ab524e5)

## dev-20260825_1355 — 2026-08-25

- fix: harden .lib-item-sub against WebView text-overflow ellipsis failures (#920) (6579ba6)

## dev-20260825_1352 — 2026-08-25

- fix: neutralize browser autofill white background on dark-theme inputs (#922) (0fe8e61)
- docs: add CHANGELOG entries for napi-rs/canvas and codeql-action bumps (#910, #909) (c946458)

## dev-20260824_1522 — 2026-08-24

- chore(deps): update github/codeql-action digest to db488dd (#909) (7581a72)
- chore(deps): update dependency @napi-rs/canvas to v1.0.8 (#910) (4722d81)

## dev-20260824_1141 — 2026-08-24

- Merge pull request #919 from mxkissnr/release/v2.36.0 (aafe7bd)
- Release v2.36.0: idle Live stats, steam/flush live states, docs/screenshots/dev-stats refresh (2be925b)

## dev-20260824_1112 — 2026-08-24

- Merge pull request #918 from mxkissnr/fix/913-live-catch-unreachable (9a680fb)
- Merge dev into fix/913-live-catch-unreachable (393d8dc)
- fix: clear stale live data on a network-level fetch failure (d9b6aee)

## dev-20260824_1110 — 2026-08-24

- Merge pull request #917 from mxkissnr/fix/915-bean-picker-exhausted-stock (163d2f1)
- Merge dev into fix/915-bean-picker-exhausted-stock (3f6c553)
- fix: hide exhausted beans from the shot-annotation bean picker (2f3d6ca)

## dev-20260824_1103 — 2026-08-24

- Merge pull request #916 from mxkissnr/fix/914-mobile-power-button (5a536b5)
- fix: add mobile topbar power toggle (#railPowerBtn) (c097fc7)

## dev-20260824_1023 — 2026-08-24

- feat: Live tab idle machine stats + steam/flush live states (#908) (07f778b)
- chore(deps): update dev-dependencies (#911) (57766c1)

## dev-20260824_1017 — 2026-08-24

- fix: end the live brew immediately on BREW_AUTO auto-stop (#907) (a4ed788)
- Merge pull request #902 from mxkissnr/dev (c116c3b)

## dev-20260820_0502 — 2026-08-20

- fix: revert Docker base image from node:24-slim to node:22-slim, restoring armv7 support (490ad6b)

## dev-20260819_2148 — 2026-08-19

- Merge main into dev: resolve release v2.35.0 conflicts (5120716)
- fix: put Renovate config on main with baseBranches: dev (#879) (1a51367)
- chore(deps): Bump js-yaml in /gaggiuino-local-profiler (#854) (296bc46)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#853) (fd5ad8d)
- chore(deps): Bump @napi-rs/canvas in /gaggiuino-local-profiler (#828) (edabe36)
- chore(deps-dev): Bump globals (#827) (2908d82)

## dev-20260819_2142 — 2026-08-19

- Release v2.35.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (118a9aa)

## dev-20260819_2121 — 2026-08-19

- chore(deps): update docker/setup-buildx-action digest to 37fe631 (#892) (ac2605c)

## dev-20260819_2104 — 2026-08-19

- chore(deps): update node.js to v24 (#900) (896641b)

## dev-20260819_2059 — 2026-08-19

- chore(deps): update node.js to d649c27 (#894) (e56db27)
- chore(deps): update github/codeql-action digest to ff2f1c6 (#893) (55cc5f4)

## dev-20260819_2050 — 2026-08-19

- chore(deps): update dependency node to v24 (#898) (e4d96a4)
- chore(deps): update dependency js-yaml to v5.3.0 (#897) (15f1a9f)
- chore(deps): update dev-dependencies (#896) (b535114)
- chore(deps): update dependency @napi-rs/canvas to v1.0.7 (#895) (8aae389)

## dev-20260819_2015 — 2026-08-19

- chore: bump version only at release time, not per dev commit (#891) (f443bb8)

## dev-20260819_1930 — 2026-08-19

- fix: RGB easter egg rotates the icon's own colour, clip topbar icon, floor bean stock display at 0 (#889) (2ec0976)

## dev-20260819_1749 — 2026-08-19

- fix: correct stale dependency-review-action version comment (#884) (939f036)

## dev-20260819_1738 — 2026-08-19

- chore: consolidate test.yaml and version-release-check.yaml (#881) (0e37101)

## dev-20260819_1735 — 2026-08-19

- chore: add job timeout, retry-wrap the Playwright Chromium install step (#883) (e11907a)

## dev-20260819_1518 — 2026-08-19

- chore: switch from Dependabot to Renovate (#876) (f61619e)

## dev-20260818_2104 — 2026-08-18

- Share card: band-system stats grid and corrected chart phase tint (#874) (abb62ce)

## dev-20260818_2001 — 2026-08-18

- fix: split Bohne & Mühle into two separate recipe cards (#872) (8ec7a2c)

## dev-20260818_1833 — 2026-08-18

- fix: replace ice-cube grid icon with a geometric snowflake (#870) (be67055)

## dev-20260818_1820 — 2026-08-18

- fix: drop basket/puck screen from shot detail bean/grinder line (#868) (5c90d6d)

## dev-20260818_1749 — 2026-08-18

- fix: move shot score between title and hero photo on mobile (#866) (b99d6f0)

## dev-20260818_1721 — 2026-08-18

- feat: show the shot hero photo on mobile instead of the tiny thumb (#864) (35b8a56)

## dev-20260818_1553 — 2026-08-18

- fix: push #main/#sidebar down below the dev-build banner on mobile (#862) (fbc2656)

## dev-20260818_1532 — 2026-08-18

- fix: wrap Coffee Library action buttons instead of overflowing off-screen on mobile (#860) (1cbcd4e)

## dev-20260818_1518 — 2026-08-18

- feat: show a visible paused-age badge on frozen coffee portions (#856) (#857) (21c444f)

## dev-20260818_1444 — 2026-08-18

- fix: shot hero photo panel renders as a circle again (ba2e14d)

## dev-20260817_2119 — 2026-08-17

- Add shot detail hero photo panel and split puck screen onto its own line (#852) (ecfd40a)

## dev-20260817_2052 — 2026-08-17

- fix: clip easter egg panel rainbow to icon, make colour uniform (#849) (2be28e0)

## dev-20260817_2040 — 2026-08-17

- fix: dedupe topbar machine icon, fix rainbow coverage (#847) (c3b958a)

## dev-20260817_1952 — 2026-08-17

- Remove redundant verdictSubline duplicating topTitle and beanGrinderVal (#844) (ddba421)

## dev-20260817_1938 — 2026-08-17

- style: render the steam knob black instead of chrome (#843) (0657e8e)

## dev-20260817_1913 — 2026-08-17

- fix: constrain topbar machine icon to 44px via ID specificity (#840) (865cf2c)

## dev-20260817_1904 — 2026-08-17

- Add animated machine icon as an ambient topbar widget + click easter egg (#837) (#838) (e2582f4)

## dev-20260817_1813 — 2026-08-17

- fix(docs): crop screenshots to view container instead of full viewport (#836) (4cbd9e9)
- chore: second empty commit for clean Gitea Actions guard verification (#834) (77c955e)
- chore: empty commit to verify Gitea Actions guard (#834) (86b3d31)

## dev-20260817_1635 — 2026-08-17

- fix: skip GitHub-only CI workflows on the local Gitea mirror (a0bc913)

## dev-20260816_1705 — 2026-08-16

- fix: migrate raw font-size:.85rem literals onto the type scale (#832) (#833) (0b64949)

## dev-20260816_1205 — 2026-08-16

- Reduce duplicate info on shot detail screen and sidebar (7426508)

## dev-20260816_1142 — 2026-08-16

- Close out #760: escape the one real gap the CodeQL false-positive audit surfaced (a183c79)

## dev-20260816_1128 — 2026-08-16

- Remove dead shot-count DOM lookups left over from the flap-board flattening (c28af70)
- Show last-used grind setting in the Library bean list (7e7cbc0)

## dev-20260816_1112 — 2026-08-16

- Merge pull request #826 from mxkissnr/release/v2.34.0 (dfb8342)
- Release v2.34.0: finalize CHANGELOG, bump version, refresh docs/screenshots/dev-stats (590e4f9)

## dev-20260816_0730 — 2026-08-16

- fix: flatten sidebar shot-count header from split-flap odometer to plain text (#823) (#825) (2754bce)

## dev-20260816_0725 — 2026-08-16

- Merge pull request #821 from mxkissnr/fix/820-chip-active-fill (b148878)
- Merge pull request #824 from mxkissnr/feat/822-static-machine-icon (4ea0e3d)
- Give static machine icons per-type geometry (Gaggiuino vs GaggiMate) (5a2326b)
- Convert three remaining filled-pill toggles to the bordered chip pattern (d6cc238)

## dev-20260816_0701 — 2026-08-16

- Merge pull request #819 from mxkissnr/fix/811-share-card-verdict (b0f3cb1)
- Share Card: score ring becomes typographic verdict, chart loses its box (6ec2f6d)

## dev-20260816_0657 — 2026-08-16

- Merge pull request #818 from mxkissnr/fix/811-shots-view-boxes (98ae9cb)
- Shots view: de-box the verdict line, grind-advice colors, sidebar avatar, topnav pill (581885d)

## dev-20260814_2041 — 2026-08-14

- Merge pull request #815 from mxkissnr/feat/811-instrument-tokens (8d37538)
- Catch the orders_types_saved sibling the icon sweep missed (550d94c)
- Replace the last text-glyph buttons and status glyphs with drawn icons (7108259)
- Add the missing CHANGELOG entry for the score-colour fix (f266d2d)
- Match the share card's score colour to the app's own rule (2febf53)
- Pull the share card onto the #811 tokens and always show an install code (357021e)
- Stop a comment from breaking the stylesheet, and guard the class (47fd1af)
- Add the stamp card view for the achievement catalogue (6e71ffd)
- Add achievement copy in six languages, and the tests that were missing (d73f9ad)
- Merge the chart theming work into the redesign branch (318ae9a)
- Wire the animated machine icon into the Live view (a851221)
- Add the achievements backend: schema, registry and event evaluation (2bac080)
- Add animated machine icon with live states (#811) (bbb98c3)
- Resolve chart and banner colours from the theme tokens (2e67197)
- Give the fill-styled buttons a themed surface (f091b87)
- Replace the shot view's tile walls and score ring with type (82aec2e)
- Replace the remaining emoji UI glyphs with drawn icons (03e0e3b)
- Regenerate the README screenshots for the new token layer (888d9f3)
- Make text on a semantic fill readable, and audit that direction (ee91032)
- docs: log the stylesheet token-application work in CHANGELOG (bde8f87)
- style: map padding/margin/gap onto the --sp spacing ladder (19bdfab)
- style: replace inline #52525b with the themed --gray-600 token (f9a13f3)
- style: collapse repeated font-family declarations to one inherited rule (fc1e7c3)
- style: border diet -- full borders only around clickable things (218d3a6)
- style: replace hardcoded #fff with themed role tokens (ba8236a)
- style: map font-size literals onto the --fs scale, drop uppercase labels (410c226)
- Move the token layer to cool graphite and fix the contrast failures under it (b5e665b)

## dev-20260812_1543 — 2026-08-12

- ci(dev-channel): retry the GHCR push once after a rate-limit failure (#810) (73129b9)

## dev-20260812_1530 — 2026-08-12

- Explain a closed direct port instead of showing a bare HTTP 401 (#808) (d882599)

## dev-20260812_1501 — 2026-08-12

- fix(dev-channel): sync options/schema into the dev manifest's config.yaml (#806) (8679840)

## dev-20260811_1919 — 2026-08-11

- Add expose_api_port option to close the token endpoint to the LAN (#804) (51faa32)

## dev-20260811_1841 — 2026-08-11

- fix: match X-Ingress-Path by prefix, not by pinned add-on slug (#802) (395c082)

## dev-20260811_1805 — 2026-08-11

- perf: lazy-load echarts/topojson-client/qrcode behind dynamic import() (#799) (f153ecb)

## dev-20260811_1801 — 2026-08-11

- test: add Playwright E2E smoke test on top of the screenshots harness (#798) (#800) (b5eb8a1)

## dev-20260811_1710 — 2026-08-11

- perf: split vendor libraries into separate chunks (#795) (#796) (8f13a79)
- fix: bundle Figtree locally instead of loading from fonts.bunny.net (#793) (#794) (c315be6)
- fix: resolve bag-scoped consumption with the same rule as remaining stock (#788) (#792) (6a66a9e)

## dev-20260811_1638 — 2026-08-11

- ci: sync apparmor.txt into the dev manifest repo (#790) (c9fa589)

## dev-20260811_1631 — 2026-08-11

- Add AppArmor profile for the add-on (needs complain-mode validation) (#787) (0deca1b)

## dev-20260811_1527 — 2026-08-11

- Hardening: bean-math parity test, apparmor.txt, coverage gate refresh, drop dead root lib/ (#786) (d58b239)

## dev-20260811_1338 — 2026-08-11

- chore: CI/build config hygiene — dependabot grouping, stale comment, dead root manifest (#781) (18e781e)

## dev-20260811_1233 — 2026-08-11

- fix: push LIVE_SNAPSHOT immediately on transport arrival, not just the 1s tick (df553bd)

## dev-20260811_1056 — 2026-08-11

- fix: remove redundant sidebar shot count, reorder flap counter before label (#777) (f3ba5a5)

## dev-20260811_1027 — 2026-08-11

- fix: theme swatch gradient clipping and overlapping sync-progress race (#774) (01d414f)

## dev-20260811_0833 — 2026-08-11

- chore: add local Docker smoke test for standalone install (#771) (3ba35c4)

## dev-20260811_0753 — 2026-08-11

- Bump the dev-dependencies group (#766) (6ae7f80)
- Bump better-sqlite3 from 13.0.2 to 13.0.3 in /gaggiuino-local-profiler (#767) (a7172b7)
- Bump express-rate-limit from 8.6.1 to 8.6.2 in /gaggiuino-local-profiler (#768) (023c0e1)
- Bump ws from 8.21.1 to 8.21.3 in /gaggiuino-local-profiler (#769) (1cd1856)

## dev-20260811_0722 — 2026-08-11

- feat: standalone Docker install support (Unraid, TrueNAS, HA Container) (#765) (6997c1c)
- Merge main into dev: resync after CHANGELOG duplicate-content fix (0d11f94)
- Merge pull request #763 from mxkissnr/fix/changelog-duplicate-content (db9263a)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (02092f3)
- fix: remove duplicated full-detail block left over in CHANGELOG.md's v2.32.0 entry (0564055)
- Merge main into dev: resync after v2.32.0 release + CHANGELOG condense fix (3f5ad5d)
- Merge pull request #762 from mxkissnr/docs/760-changelog-condense-2.32.0 (4c25de9)
- docs: condense CHANGELOG.md's v2.32.0 entry, adopt short-entry convention (2a7219d)

## dev-20260811_0633 — 2026-08-11

- Merge pull request #761 from mxkissnr/fix/760-codeql-xss-suppression (d82845b)
- chore: add CodeQL in-source suppression comments for verified false positives (#760) (96c0834)

## dev-20260811_0615 — 2026-08-11

- Merge pull request #759 from mxkissnr/release/v2.32.0 (99a0593)
- fix: restore whats-new.js release history lost during dev-cycle squash (d4a1934)
- fix: use hostname parsing instead of substring match in GitHub API fetch stub (75c0453)
- release: v2.32.0 (8e5e12c)

## dev-20260810_2111 — 2026-08-10

- Fix syncInstallId() never actually firing on its first run (#758) (366f9ac)

## dev-20260810_2054 — 2026-08-10

- Merge pull request #756 from mxkissnr/feature/755-raw-db-import (801b4b7)
- Fix CodeQL type-confusion false positive in import-db route (b810356)
- Add raw database import counterpart to the dev-only DB export (6d93df2)

## dev-20260810_2037 — 2026-08-10

- Merge pull request #754 from mxkissnr/feature/753-machine-default-delete (8269a23)
- Allow changing the default machine and deleting any machine (76ede8d)

## dev-20260810_2021 — 2026-08-10

- Merge pull request #751 from mxkissnr/fix/750-wizard-install-id-reset (9249d8e)
- Fix setup wizard staying suppressed after an add-on data wipe (53984b8)

## dev-20260810_1951 — 2026-08-10

- Merge pull request #749 from mxkissnr/fix/748-wizard-test-connection-closes (67aa094)
- Fix setup wizard closing itself on Test connection, duplicate machine (#748) (dc796c0)

## dev-20260810_1806 — 2026-08-10

- Merge pull request #747 from mxkissnr/fix/746-wizard-trigger-empty-host (afd0656)
- Trim whats-new.js back to MAX_ENTRIES=8 (drop oldest, v2.27.3) (32d9574)
- Fix setup wizard never auto-opening on a real fresh install (#746) (a8c18e4)

## dev-20260810_1750 — 2026-08-10

- Merge pull request #745 from mxkissnr/feature/744-setup-wizard (e0338c8)
- Merge remote-tracking branch 'origin/dev' into feature/744-setup-wizard (b1c3cbd)
- Add guided first-run setup wizard (274e2de)

## dev-20260810_1655 — 2026-08-10

- Push Live view telemetry/preheat and shot counter over SSE (#743) (06bda45)
- Document multi-machine state invariant after third recurrence (823cb03)

## dev-20260810_1554 — 2026-08-10

- Try two SSE hardening techniques against HA Ingress buffering (#741) (0641e85)

## dev-20260810_1515 — 2026-08-10

- Fix SSE sync-progress still updating in blocks over HA Ingress (#739) (185fb51)

## dev-20260810_1503 — 2026-08-10

- Push shot-import progress over SSE, with automatic polling fallback (#737) (93c08ba)

## dev-20260810_1217 — 2026-08-10

- Fix machine settings follow-ups: keep test dialog open, fix stale shot count, catch backgrounded sync toasts (#734) (5e58da7)

## dev-20260810_1141 — 2026-08-10

- Fix machine setup UX follow-ups: sync only on explicit save, progress-bar layout, completion toast (#732) (8f719d0)

## dev-20260810_1116 — 2026-08-10

- Simplify machine test button to save-then-test, sync on every save, add import progress (#730) (657500b)

## dev-20260810_1005 — 2026-08-10

- Stop an out-of-range shot id from wedging default-machine sync forever (#720) (7f37676)

## dev-20260810_1001 — 2026-08-10

- Add "Save & test" combined action to the machine form (#728) (d4910f3)

## dev-20260810_0625 — 2026-08-10

- Trigger an immediate sync on reachability recovery and on machine-config save (#726) (a1aa12a)

## dev-20260810_0559 — 2026-08-10

- Add dev-channel-only raw SQLite DB export endpoint (#724) (adf12db)

## dev-20260810_0550 — 2026-08-10

- Skip permanently-missing (404) shot ids during backfill instead of aborting sync forever (#723) (2d3b95c)

## dev-20260810_0519 — 2026-08-10

- Merge main into dev: resync after v2.31.0 release + post-release CHANGELOG cleanup (93589b9)
- docs: remove personal attribution from CHANGELOG entries (#696) (ae724be)
- Release v2.31.0 (41f6217)
- release: v2.31.0 (0ddc38d)

## dev-20260809_1827 — 2026-08-09

- Allow an empty machine host, skip cleanly instead of a placeholder fallback (c049e11)

## dev-20260809_1808 — 2026-08-09

- Log raw /latest response body from the machine (a62b690)

## dev-20260809_1801 — 2026-08-09

- Log per-shot response time during backfill (e09da76)

## dev-20260809_1728 — 2026-08-09

- Add registry snapshot + full request tracing to debug logging (0a91814)

## dev-20260809_1723 — 2026-08-09

- Fix startup log's Machine URL line to read the registry, not raw options.json (7621f39)

## dev-20260809_1620 — 2026-08-09

- Show dev build tag in the startup log line (507adcf)

## dev-20260809_1534 — 2026-08-09

- Add periodic connectivity summary log for machine host (f5cdd56)

## dev-20260809_1516 — 2026-08-09

- Add debug-gated logging for sync 404s and brew-event flapping (db19341)

## dev-20260809_0923 — 2026-08-09

- Log options.json key set at startup for stale-schema diagnosis (#707) (24de8ea)

## dev-20260809_0836 — 2026-08-09

- ci: decouple dev manifest publish from armv7/aarch64 builds (6c92680)

## dev-20260809_0817 — 2026-08-09

- fix: suppress stable-release update banner on dev builds, show build id in dev banner (aaaf183)
- feat: expose each machine's theme in GET /api/status machines[] (954a40f)
- ci: build armv7 and aarch64 images for the dev channel too (81749ce)

## dev-20260809_0737 — 2026-08-09

- fix: getMachineUrl() always appends /api/shots regardless of input format (91077d0)
- fix: await loadLibrary() before loadData() to fix stale Basket/Puck Screen on first load (34f397c)

## dev-20260808_1545 — 2026-08-08

- fix: wire live pump-flow reading into the live-shot accumulator (24b1570)

## dev-20260808_1540 — 2026-08-08

- fix: bump nanoid to patch GHSA-2v37-7h3g-55p8 DoS vulnerability (4980db6)

## dev-20260808_1533 — 2026-08-08

- feat: deprecate machine_host/switch_entity add-on options (#662) (#697) (5297a84)
- docs: remove personal attribution from CHANGELOG entries (#695) (32ebc66)

## dev-20260807_1040 — 2026-08-07

- chore: firmware-check pagination + grinder-stats dedup (#673, #674) (#694) (d3c993a)

## dev-20260807_1005 — 2026-08-07

- fix: wire autocomplete onto the shot-defaults Grinder field (#692) (893849f)

## dev-20260807_0625 — 2026-08-07

- chore(dev): switch dev build version to a UTC timestamp (#690) (6fd52c3)

## dev-22 — 2026-08-07

- fix: dev-banner overlay + wrong changelog path for GLP DEV updates (#688) (07f40c8)

## dev-21 — 2026-08-07

- feat: on-duration status, edge-swipe drawer, dev-build banner, restore reload (#685) (1056bd1)

## dev-20 — 2026-08-07

- refactor: consolidate resolveMachine()/requireSettingsProxySupport() into their canonical files (#680) (45f96f8)

## dev-19 — 2026-08-07

- fix: allow same-origin camera access so the barcode/QR scanner works (#678) (f79ff6a)

## dev-18 — 2026-08-07

- fix: add SIGTERM/SIGINT handler so add-on stop exits cleanly (#676) (0b59de4)
- docs: document dev-first branch workflow in CLAUDE.md (#672) (db0d708)
- Round 08-06: release-check retry, shot defaults, firmware version check, basket/puck-screen analytics (#669) (225da8a)

## dev-16 — 2026-08-06

- Retry release-existence check to tolerate merge-to-publish gap (3d739e4)

## dev-15 — 2026-08-06

- Merge pull request #664 from mxkissnr/release/v2.30.0 (1f51041)
- Use Array.isArray, not just Buffer.isBuffer, as the CodeQL barrier (#665) (788afc1)
- Add explicit type/format barriers for CodeQL false positives (#665) (e201f9c)
- Release v2.30.0 (93fec89)

## dev-14 — 2026-08-06

- Retry the post-power-on sync a few times instead of a single attempt (#663) (8da82c7)

## dev-13 — 2026-08-06

- Reconcile machine host/switch entity after backup restore (#661) (dbafc14)

## dev-12 — 2026-08-06

- Add time to backup filenames, not just the date (8acdb2d)

## dev-11 — 2026-08-06

- Clear backup modal passphrase fields on close, not just its bundle state (6f74993)

## dev-10 — 2026-08-06

- Fix dev-9 regression: attribute-based file input selector broke on the new accept value (48d5c9e)

## dev-9 — 2026-08-06

- Export backup as a real .zip instead of base64-embedding images in JSON (c2a6a9d)

## dev-8 — 2026-08-06

- Fix Enter key in backup passphrase field; log skipped images in export (935c524)

## dev-7 — 2026-08-05

- Back up shot photos too, by scanning the image directory instead of a hand-maintained entity list (1517cae)
- Show the dev-channel build tag next to the app version, on GLP DEV only (3435b47)

## dev-6 — 2026-08-05

- Give the restore dry-run preview its own rate-limit budget (87700f6)

## dev-5 — 2026-08-05

- Mirror the status dot's tooltip on the rail footer dot too (#655 follow-up) (8ab9be0)
- Fix status dot/Live tab never reflecting machine reachability (#655) (5b8bb42)
- Fix the API-token/MQTT-login checkbox not actually being included in an export (f24f571)

## dev-4 — 2026-08-05

- Log what changed with every dev build (9467130)

