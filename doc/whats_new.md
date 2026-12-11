# What's new in WSPR Logger

Short notes for users of the web page, newest first. Each version is one day of development
(v.DDMMYYYY). The full technical history is in CHANGELOG.md. The newest heading gives the
version shown under the page title.

## v.11122026 — WSPR Logger is now under the GPLv3

- **New license** — WSPR Logger is now free software under the GNU General Public License v3.0 (before: the MIT License). You may still use, study, change and share it, also commercially; a version you distribute must stay open source under the same license. *About* (on the full page and in the phone app) now shows the license too; the details are under *License* in the README.

## v.13112026 — Today's line in the Typical day

- **Typical day shows today** — early in the morning, before anybody had heard the car, the Typical day chart showed the previous day's orange line. It now shows today's line, empty until the first station of the day, with a note *no stations today yet*.

## v.12112026 — The phone app refreshes itself reliably, and a Reload button

- **Fresh data when you open the app** — a phone often freezes an installed app in the background and wakes it up without telling it, so the app could show old data. It now notices that too, and also refreshes when it gets the focus or comes back online; after more than an hour away it loads itself again completely.
- **⟳ Reload** — under ☰ → *General* there is now a *⟳ Reload* button that loads the app again at once, and a line telling when the data was last updated.

## v.09112026 — Unusual DX openings, propagation compared with usual, a smarter transmitter warning, the typical day on the live map and in the phone app, foF2 in the MUF graph, two-way sorting and the phone's MUF card over a week

- **Unusual DX openings** — when a far region (North or South America, Africa, Asia, Oceania) is heard at an hour when it is seldom heard at this time of year, the Propagation card says so in purple (*★ Unusual opening: North America*), and those stations' arcs on the Reporter Plot turn purple; a green *▲ Unusually strong* line means a usual region heard by many more stations than ever usual. The new Analysis card *Unusual DX openings* lists every such moment of the whole history — about one a week — with ▶ to replay it. The same in the phone app.
- **Propagation compared with usual** — under the level, the Propagation card now says how good the band is *for this time of day*: *Typical for this hour*, *Above usual*, *Exceptional*, *Below usual* or *Much below usual*, against the last 30 days at the same hour and a similar MUF, with a small gauge of the usual range. 8 stations at 3 UTC can be an excellent night, 25 at noon a weak day. The same is in the phone's status card and Now view.
- **A smarter transmitter warning** — when nobody has heard the car for 20 minutes at an hour when the band is usually open, the card says *No reports for 20 min — transmitter off? Check the battery*, day or night, in any season. After a break it says *Transmitter back on* for an hour before comparing again.
- **Analysis without the transmitter-off time** — the Analysis page and the Typical day graphs now leave out the days and hours when the transmitter was evidently off (a battery not swapped, the antenna removed for a garage), and count the really closed autumn nights as silence.
- **Typical day in the phone app** — the Now view has a *Typical day (UTC)* card under Solar conditions: how many stations usually hear the car at each UTC hour, with today in orange; tap it for an hour's values, and choose 7, 14, 30 or 90 days under *Now options*. The Live map can show it too, as a small *Typical day card* over the map (switch under *Live map options*), with this hour against the usual in its corner.

- **Typical day on the live map** — the new *Typical Day Graph* switch under Map Layers shows the *Typical day (UTC)* chart of the Analysis page at the bottom left of the map: how many stations usually hear the car at each UTC hour over the last 7, 14, 30 or 90 days, with today on top, so you see at once whether the band is better or worse than usual. Drag it by its title anywhere and make it bigger or smaller from its lower right corner; it keeps its place and size.
- **foF2 in the MUF graph** — the *foF2* button beside *1d / 2d / 3d / 1wk* adds the foF2 of Juliusruh to the MUF / Reports graph as an amber line on the same MHz scale. foF2 has been stored since early November 2026, so the line starts there.
- **Lists that keep their size** — the Reporters list and Reporter Countries on the live map can be resized from their lower right corner; they keep that size however many stations come in, and the rest scrolls inside. *Reset panel positions* restores them.
- **The phone remembers where you looked** — with *Remember position* under *Live map options*, the Live map opens where you left it instead of at the car (the zoom has always been remembered). ⌂ still takes you to the car.
- **foF2 on the phone's MUF card** — *foF2 on MUF card* under *Live map options* adds the foF2 line to the MUF card, as the foF2 button does on the full page.
- **See-through zoom buttons** — the + and − buttons on the live map, the History map and the WPRS map are now transparent, so the map shows through them.
- **A shorter label at the car** — the age label beside the car on the map now just says "15 min ago".
- **A tidier menu** — the latitude and longitude are gone from the Locator block on the left and the locator, stations and Max DX are a little smaller, so all the Map Layers switches fit without scrolling in a window about 890 pixels high.
- **Reporter list both ways** — click *SNR* or *Dist* in the Reporters list on the live map to sort by it, largest first; click again for smallest first (▴) — the weakest stations, or the nearest ones. The order is remembered.

- **MUF card range** — under *Live map options*, *MUF card range* now sets how far back the MUF card on the phone's Live map looks: *24 h* (as before), *2 days*, *3 days* or *1 week*. The longer periods are shown hour by hour, with the weekday at each midnight, so the daily rise and fall of the MUF and the reporters stands out even in the small card; hours without data stay empty. Remembered on the phone.
- **Mobile app user guide** — updated (version 1.3).

## v.08112026 — Solar conditions and the MUF graph on the phone's Live map

- **Solar card** — in the phone app, *Solar card* under *Live map options* puts the space weather of the Now view (SFI, K and A index, X-ray, Bz, solar wind, aurora, proton flux, foF2 and the Juliusruh MUF) on a card at the bottom of the Live map, in the same colours, above the status card.
- **MUF card** — *MUF card* adds a small version of the MUF graph to the Live map: the MUF D=3000 km (the blue line) and the stations that heard each transmission (the green bars) over the last 24 hours, with the latest MUF in the corner.
- **Cards that stay out of the way** — the cards are off at first and remembered on the phone; upright they stand one above the other, with the phone turned sideways side by side, and the map under them can still be moved. Their colours follow the Dark / Light theme.
- **Mobile app user guide** — updated with the new cards (version 1.2).

## v.07112026 — A phone app, user guides, seven new Analysis cards, longer analysis periods, a cleaner full-screen map and WPRS in two pages

- **WSPR Logger on your phone** — open *wspr.oh2gax.org/app* (or tap *📱 Phone app* under *What's new*): one view at a time filling the screen and every choice in the ☰ menu, as in the Mode-S Wind phone view. Nine views — Live map, Now, Reporters, MUF graph, Replay, History, Statistics, the whole Analysis page and WPRS. A tap on a day's transmission, on ▶ in an Analysis table or on *Replay* in WPRS opens that very moment in Replay. Add it to the home screen and it opens like an app; it keeps itself up to date.
- **Analysis over 7 or 14 days, and at once** — the Analysis page now also has *7 d* and *14 d*, and it opens at the last 14 days, which the server prepares in the background every ten minutes, so the page (on the full page and in the phone app) no longer keeps you waiting. In winter, when the transmitter is off, it opens at the first longer period that has data and tells you so. The other periods are still computed when you choose them; meanwhile the page says what it is doing — a message with the seconds waited on the first opening, and *Loading …* beside the period buttons, with the old cards dimmed, when you switch periods.
- **The true all-time Best DX** — the record on the Statistics page (and in the phone app) was 17 038 km, from a station that reported with a wrong locator. Such reports are now left out everywhere, as the Analysis page already did; the record is 15 619 km, to Tasmania.
- **Real country names** — reporters are now placed in the country of their locator when the callsign cannot tell (listeners, CB numbers, unusual prefixes): no more "W. Europe", "N. Africa" for Greece, or "14" and "HF" in the Reporter countries list.
- **History Player at hand** — the History Player now has its own card at the bottom of the menu, above *Today*: pick a day and press *▶ Replay*. While it plays, the card shows the replayed moment with play / pause, the day steps and *Live ✕*.
- **Replay shows its own time** — while the History Player runs, the box at the top right of the map shows the replayed date and time in amber under *REPLAY*, with the car's position and stations at that moment, and the car marker moves with it — no more present time over a replayed map. In the phone app the clock at the top does the same in Replay.
- **Back in the phone app** — the phone's Back now works as in an app: it closes the menu, or goes back to the view you came from — for example from Replay to the day in History you opened it from.
- **When is there data?** — *About* (on the full page and in the phone app) now says that data comes only while the car's WSPR transmitter is running: it runs on 30 000 mAh batteries and can sometimes be off, and typically it runs around the clock in the summer season (March–November) and is off in the winter.
- **A user guide for the phone** — *Guides* now has the *Mobile app user guide* right after the user guide: how to open the app, the menu and every view.
- **WPRS in two pages** — *Guides* now also has a two-page summary of the WPRS paper: how the car reports its position over HF and the key results of three seasons, for a quick read.
- **WPRS: only the long trips** — the day filter on the WPRS page now also has *150 km* and *200 km*.
- **A user guide** — *Guides* now starts with a 25-page user guide: how WSPR and the logger work, every part of the live map, the History Player, the History and Statistics pages, and above all how to read each chart of the Analysis page, with examples from this station's own data.
- **Seven new things to look at on the Analysis page** — a compass chart of *where* you are heard (direction and distance), how the stations spread over distance, when the band opens and closes each day next to sunrise and sunset, the seasons side by side month by month, how many stations (and how many new ones) hear you each month, signal strength by hour and by distance, the most unusual days with a button to replay them, and the stations that hear you most faithfully.
- **Analysis in a new order** — *Right now* is followed by the Ionosonde view, the band-open heatmap and the DX outlook, so the present conditions and the ionosphere come first.
- **Ionosonde view over any period** — the MUF and foF2 chart on the Analysis page can now show one day, the last 30 days, 90 days, 6 months, a year, all history or any range of days you choose. Longer periods are shown as averages, and the night-time MUF is no longer missing on the day view.
- **Day and night in the History Player** — with the *Day / Night* layer on, the History Player now shows where the terminator was at the replayed moment, so you can watch the grey line move across the map. The player bar also fits on one line again.
- **Analysis over 6 months or a year** — next to 30 d, 90 d and All, the Propagation Analysis page now has *6 m* and *1 yr* buttons.
- **Fixes from a code review** — *& DX* and ⚡ *HIGH MUF* on the Propagation card now work whatever layers are switched on; an old MUF reading is no longer shown as the present one; the History Player no longer skips the hours when nobody heard the car; reporters with a four-character locator appear at the right place on the Reporter Plot; and the logger asks wspr.live one question less every ten minutes.
- **Fixed: Analysis missed many stations** — a few hours of reports with an unknown distance in May 2025 made 42 ordinary European stations look implausible, and the Analysis page left them out of everything. They are counted again, so the averages are now higher and correct; only three genuinely inconsistent stations stay excluded. The *Farthest reporters* table now sits at the bottom of the page, full width.
- **Reporter Countries the same width as Propagation** — a Reporter Countries window that had been moved could be wider than the cards above it; it now always matches them.
- **Hide the menu completely** — the ◀ button at the top of the menu now hides the whole menu, so the map gets the full window. A large ▶ handle on the left edge of the page opens it again.

## v.06112026 — The WPRS page and trips, three seasons of history, grey line and DX outlook in Analysis, movable windows, an Auto / Dark / Light button, and an easier installation

- **WPRS page — where the car has been** — a new page that turns the logged positions into a track. A list shows the days on which the car moved (how many squares, how far, how far from home), a map draws the squares, the track line and every fix, and a replay bar plays a drive back. Switch between *Days* and *Trips*: consecutive days away from home become one trip card with its dates, length and farthest point. *Copy link* gives an address that opens the same day and fix.
- **Three summers of history** — the Analysis page now covers 2024, 2025 and 2026. The two earlier seasons were rebuilt from wspr.live, so they have no solar or MUF data and appear in the heatmap and the DX statistics but not in the space-weather charts.
- **Two scientific papers under Guides** — a study of 20 m propagation as seen by a 200 mW beacon, and a paper on position reporting with WSPR (WPRS), both written from this station's own data and updated for all three seasons. *Guides* and *What's new* share one window.
- **Analysis: grey line and DX outlook** — the grey-line card tests whether long-distance reports cluster around sunrise and sunset, at either end of the path. The DX outlook card gives, for the next 12 hours, the chance of a report beyond 6000 km, from this station's own history; the MUF and K-index adjustment is used only when a back-test showed that it helps, and the card says so.
- **Analysis: odd reporters left out** — a station whose distance contradicts its own locator by more than 500 km is no longer counted in the analysis and the records, and is listed under *Excluded reports*.
- **Analysis: more to look at** — a *Right now* comparison with what is usual for this hour, DX windows by hour and month, the farthest reporters with a replay button, a day view of the Juliusruh MUF against your reporters, and a storm-day table.
- **Move the windows yourself** — the History / reporter list, the histogram and the country list can be dragged by their titles; the place is remembered and a double-click on the title puts a window back. The date and time card, the Propagation card and the MUF graph stay where they are.
- **How old is the position?** — the car marker says *last fix 9 min ago* (green, amber after 25 minutes, red after an hour), and the left pane shows the same line under the time of the last spot, which now shows minutes only. The *Last Fix Label* switch in Map Layers hides the label on the map.
- **Auto / Dark / Light** — one icon button next to the page title cycles Auto (follow the system), Dark and Light. Auto is the default, and the page no longer flashes the wrong colours while it loads.
- **Share a view** — the address of the page follows what you look at, so a day, a moment in the History Player or a WPRS fix can be sent to someone else.
- **Settings are remembered** — the Map Layers switches, the MUF period, the histogram tab and the reporter-list sorting are kept in your browser.
- **A redesigned Statistics page, the History Player on the live map, and the What's new / About windows** — the day at a glance, all-time records with their dates, and a replay of stored snapshots on the live map.
- **Fixes** — the Reporter Countries window no longer disappears after a reload, the MUF graph no longer slides under the date and time card, the histogram shows when it is the only layer switched on, and the records and logged dates of the Statistics page work again.
- **Fixed: Best DX too low** — distant stations upload to wspr.live later than the nearby ones; the page now keeps refreshing the last 45 minutes and raises the stored value when late reports arrive.
- **For whoever runs the server** — one command, `bash update.sh`, updates from GitHub with a backup and a health check; the databases live in a `data/` folder, `config.ini` is a local file that updates never touch, and the code is split into a `core/` package and the page into separate style and script files. `bash update.sh --migrate-data` moves an older installation's databases into `data/`.

## v.06092026 — Map tiles with your own CARTO key

- **CARTO Basemaps key** — put your key into `api_keys.py` and the map tiles lose the "API key required" watermark. Without a key the page works as before.

## v.23052026 — A warning when wspr.live is not answering

- **DB Timeout!** — the Propagation card shows *DB Timeout!* in amber when wspr.live does not answer or returns no spots at all, so a silent map is not mistaken for a transmitter that has stopped. It clears by itself when the data is back.

## v.21052026 — Repairs: the page, the map, the country list and late reports

- **Fixed: the page and the map** — the page returned *Not Found* and, after that, no map was shown; both are repaired.
- **Fixed: Reporter Countries** — the list showed "No data" even when stations were being heard.
- **Better Best DX** — a later poll that finds a farther reporter for an earlier transmission now updates it, so today's Best DX in the sidebar is no longer too low.
