# Changelog

All notable changes to WSPR Logger are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [2026-12-11]

### Changed
- **License: MIT → GNU General Public License v3.0** — `LICENSE` now holds the GPLv3 text, and
  the README's License section is rewritten as in MODE-S Wind: the copyright notice
  (© 2026 Otso Laakso, OH2GAX), what the GPLv3 allows and requires, the third-party parts that
  keep their own licenses (Leaflet, Chart.js, map tiles, Natural Earth, the data sources),
  *Credit and commercial use*, and a note that copies obtained before 11 December 2026 remain
  under the MIT License.
- **About shows the license** — a *License* row after *Source code* in the full page's About
  (`info.js` `aboutHtml()`) and the phone app's About sheet (`app.html`): GPLv3 with a link to
  gnu.org, the copyright notice and what it allows and requires in one sentence.

---

## [2026-11-13]

### Fixed
- **Typical day showed the previous day's line in the morning** — before the first station of
  the day (and while the transmitter is off) `analysis.tx_on()` leaves out the whole day so far
  ("a day with no reception"), so `analysis.build()` took the newest day with data, yesterday, as
  the orange line (labelled *Latest day* on the full page; on the phone it looked like today).
  The line is now always today's: empty until a station is heard. Seen on 13 Nov 2026 at
  05 UTC (the transmitter was off until 14:48 UTC). The full page's panel and the phone's Now
  card also say *no stations today yet*. Applies to the Analysis page's Typical day card too.

---

## [2026-11-12]

### Fixed
- **Phone app did not always refresh when opened again** — an installed app is often frozen in the
  background and resumed without a `visibilitychange`, so the data stayed old. `wake()` now also
  runs on `focus` and `online`, and a 15-second heartbeat notices a freeze (a timer more than a
  minute late) or data more than three minutes old on the Live map, Now or Reporters view
  (`LV.gotAt`); several events of one return count once (3 s). Away for over an hour (by the
  freeze, the hidden time or the age of the data) still reloads the app; a new build too. The
  regular refresh timer is restarted after a wake.

### Added
- **Phone app: ⟳ Reload and the time of the data** — under ☰ → General: *⟳ Reload* loads the app
  again at once (newest data and version), and *Data updated HH:MM UTC* shows the last
  successful `/api/latest`. Mobile app user guide 1.9.

---

## [2026-11-09]

### Added
- **Unusual DX openings** — new `core/unusual.py`: a region beyond 6000 km (North / South America,
  Africa, Asia, Oceania; Europe left out) heard at an hour when, at this time of year (the days
  within ±45 days of the date in any year, the day itself left out; the whole history when fewer
  than 20), it is heard on fewer than 2.5 % of days (`P_OPEN`; shrunk share (hits + 0.5) / (n + 1))
  with at least 2 stations or 1 station in two hours running → *opening*; a usual region heard by
  more stations than its 99 % level (`STRONG_Q`) on at least 10 comparable days, at least 4
  (`STRONG_MIN`) and twice the median → *strong*. Stations by base callsign (`base_call`: K1RA-4
  = K1RA-PI = K1RA). Chances = the transmitter-on hours (`analysis.tx_on`). Server:
  `_unusual_model()` (whole history, cached an hour, renewed by the warm-up), `_dx_hits()`,
  `_unusual_now()` → `/api/latest` `prop.unusual` [{zone, name, kind, stations, calls, p, median,
  hour, basis}]; `_openings()` → `/api/analysis/more` `openings` {events, per_week, p_open,
  season_days} (`unusual.history()`: consecutive hours of one region and kind joined). Calibrated
  on the history (495 days): 66 events, 0.93 a week (25 strong North America, 14 Africa, 10
  Oceania + 2 strong, 10 South America, 5 North America openings); P_OPEN 3 % gave 1.1, 2 % 0.74.
- **Where they show** — full page: a purple *★ Unusual opening: …* or green *▲ Unusually strong:
  …* line on the Propagation card (`updatePropUnusual()`, live only) and those stations' Reporter
  Plot arcs in the same colour (`unusualColorOf()`); the Analysis card *Unusual DX openings*
  (`drawOpenings()`, after *Unusual days*; ▶ opens the History Player at the half hour); phone:
  the status card line, the Now view block, the Live map arcs and the same Analysis card.
  User guide: a section and two figures; Mobile app user guide 1.8.
- **Propagation compared with usual** — the Propagation card (full page; the phone's status card
  and Now view) shows, below the level, how the stations heard in the last 60 minutes compare
  with the 30 days before today at this UTC hour and a similar MUF: *Much below usual* (< p10),
  *Below usual* (< p25), *Typical for this hour*, *Above usual* (> p75), *Exceptional for this
  hour* (> p90); a difference below max(2, √median) stays typical. A gauge shows p10–p90,
  p25–p75, the median and the live count. Server: `analysis.prop_verdict()`,
  `analysis.build_expect()` (now also used by the Analysis page; `_stats()` adds p10 / p90),
  `_prop_baseline()` (30 days, cached 30 min and rebuilt by the warm-up) and `prop_state()`
  (cached 60 s) → `/api/latest` `prop` (null until the warm-up has run, so `/api/latest` never
  waits). MUF bins: `analysis.muf_bin()` — 2 MHz, 24 MHz and above as one (on 20 m the count
  levels off at about 22 MHz: in 2026, 09–13 UTC, median 98 stations at 22–24 MHz, 100–109 from
  24 to 34 MHz), also for the Analysis page's *Right now*. Live only; hidden in the History
  Player (`updatePropRel(null)`).
- **Transmitter warning by the usual hours** — `prop.tx_suspect`: the last two polls heard nobody
  at a busy hour → *No reports for 20 min — transmitter off? Check the battery* (amber), at any
  hour of any season. *No propagation or TX Fail* (an hour without spots) now uses the same busy
  hours (`prop.busy_now`) instead of 20 m between 06 and 15 UTC (kept as the fallback without
  the replay database). `prop.warming`: no comparison in the hour after the transmitter came
  back (*Transmitter back on*), while the 60-minute count fills up.
- **Analysis without the transmitter-off time** — `replay_db.get_poll_rows()` adds the polls that
  heard nobody (from `solar_log`, one row per poll since 2026-05-08; `reporters_log` only has
  the stations heard) and `analysis.tx_on()` leaves out days with no reception, empty polls at
  busy hours (`analysis.busy_hours()`: the polls that heard someone usually heard ≥ 4 stations
  and fewer than 40 % of the hour's polls were empty, or they usually heard ≥ 20) and the 60
  minutes after such a break or after a gap of over 25 minutes. Empty polls at quiet hours (the
  closed autumn nights on 20 m) now count as real silence, so the Typical day medians at night
  drop to 0 instead of the median of the polls that heard someone. Used for every Analysis card
  and `/api/typical_day`. Backtest on 2026-05-08 … 2026-11-06 (26 768 polls): 75 % kept; with a
  30-day baseline the verdicts fell 13 / 10 / 52 / 10 / 15 % (much below … exceptional), and
  hour + MUF predicted the station count 15 % better than the hour alone.
- **Guides** — User guide: *Compared with usual* with a figure of the card's states, the
  transmitter warning and the transmitter-off filter of the Analysis page; Mobile app user guide
  1.7.
- **Live map: Typical Day graph** — a new Map Layers switch *Typical Day Graph* (`#swTyp`,
  `toggleTyp()`, stored as `typ` / `typDays` in `wspr_layers`) shows `#typPanel` at the bottom
  left: the Analysis page's *Typical day (UTC)* chart (25–75 % range as floating bars, median,
  today) with 7d / 14d / 30d / 90d buttons (`setTypDays()`), fetched with every poll
  (`fetchTypData()`, a newer request wins) and repainted at once on a theme change. New endpoint
  `/api/typical_day?days=&band=` returns `profile`, `latest`, `from`, `to` and `n_days` from the
  cached analysis (`_analysis_payload()`, 14 and 90 days kept warm), about 1.7 kB.
- **Resizable panels** — a panel with a `.panel-grip` can be resized from its lower right corner
  (`panelGripDown()`, at least 300 × 170 px, within the map); the size is saved with the place in
  `wspr_panel_pos` (`h` beside `x`, `y`, `w`) and cleared by double-click / *Reset panel
  positions*. Moving and resizing share `panelPin()`. Used by the Typical Day graph.
- **Live map: foF2 in the MUF graph** — a *foF2* button (`#mufBtnFof2`, `toggleMufFof2()`, stored
  as `mufFof2`) before the period buttons adds an amber foF2 line on the MUF axis; the title and
  axis name say so. `/api/muf` takes `fof2=1` and then also returns `fof2` from the new
  `replay_db.get_fof2_last(days)` (the polls' foF2 in `solar_log`, readings > 0). An answer for an
  older request is ignored (`_mufSeq`).
- **Reporter list: sort both ways** — a click on the sorted column (*SNR* or *Dist*) reverses the
  order (▾ largest first, ▴ smallest first); the other column starts largest first. Ties are
  sorted by callsign. Stored as `rlSortDir`; the header arrows are now set at start-up too (both
  showed ▾ before).
- **Phone app: MUF card range** — chips *MUF card range* (`#m-o-mufcd`: 24 h, 2 days, 3 days,
  1 week; stored as `wspr_app_mufcd`, default 24 h) under *Live map options*. `loadMufCard()`
  fetches `/api/muf?days=N` (again after 5 min for 24 h, 15 min for 2–3 days, 30 min for a week,
  or at once on a range or band change; an answer for an older range or band is ignored).
  `drawMufCard()` shows 24 h as before; longer ranges by the UTC hour (the hour's mean MUF and its
  most reporters), every hour from the first to the last so gaps stay empty (the MUF line does
  not bridge more than three missing hours), with the weekday at each midnight and 12:00 up to
  three days on the time axis. The header names the range.
- **Phone app: Typical day** — a *Typical day (UTC)* card in the Now view (`#m-now-typ`, below
  Solar conditions; `loadTyp()` / `drawTyp()`, legend and tap tooltips) and a *Typical day card*
  on the Live map (`#m-typc-card` in `.app-map-cards` between the MUF and status cards, switch
  `#m-o-typc`, stored as `typ`; `drawTypCard()`: no legend, the corner compares the latest hour of
  today with its median). Both use `/api/typical_day`, fetched again after 5 minutes or at once on
  a period or band change, and repaint on a theme change. The period chips *Typical day over*
  (7 / 14 / 30 / 90 days, `wspr_app_typd`, default 14) are under Now options and Live map options,
  kept in step. In landscape the solar card takes more of the row (`flex-grow 1.4`, at least
  250 px) and the card titles shorten with an ellipsis, so four cards fit side by side.
- **Mobile app user guide 1.4** — the Typical day in the Now and Live map sections, a new figure
  (Now card, options, light theme), the four-card Live map figure, the menu screenshot, the
  quick reference and the data-use note.
- **Mobile app user guide 1.3** — the range in the Live map section and the data-use note; the
  options screenshot; `doc/guides.json` date.
- **User guide 1.2** — the Typical Day graph (new subsection and figure), the foF2 button, the
  two-way sort and resizing in the live map section; `doc/guides.json` date.

### Added (continued)
- **Reporter List and Reporter Countries keep their size** — both panels have a corner grip
  (`.panel-grip`; Reporter Countries height only, `data-grip="h"`). A size chosen with it is kept
  however many stations come in, and the list scrolls inside (`.sized`: flex column, the list
  `flex: 1`). These panels (`data-size-only`) are resized in place: they stay in the automatic
  stacking and the panels below follow; the size is stored in `wspr_panel_size` and cleared by
  double-click / *Reset panel positions*. Unsized, Reporter Countries now also scrolls beyond
  300 px (before it grew with the list). The panels are shown as `flex` instead of `block`.
- **Phone app: foF2 on the MUF card** — the switch *foF2 on MUF card* (`#m-o-mfof2`, stored as
  `mufFof2`) adds an amber foF2 line on the MHz scale (hourly means for the longer ranges) from
  `/api/muf?fof2=1`; the card header then reads *MUF D=3000 · foF2 & reporters*.
- **Guides** — User guide: resizing the lists; Mobile app user guide 1.5: the foF2 option and the
  menu screenshot.

### Added (continued)
- **Phone app: Remember position** — a Live map option (`#m-o-keep`, stored as `keepView`, off
  by default): the map centre is saved after every move (`wspr_app_center`) and the Live map
  opens there instead of at the car; the zoom was already remembered (`wspr_app_zoom`). ⌂ still
  returns to the car, and *Follow beacon* still moves the map with each fix. Mobile app user
  guide 1.6.

### Changed
- **See-through zoom buttons on every map** — the full page's `+` / `−` buttons on the live map,
  the History map and the WPRS map (`.leaflet-bar`) are now translucent glass as in the phone app:
  dark glass in the dark theme, light glass in the light theme, so the map shows through. The old
  light-theme rule for `.leaflet-control-zoom` is removed.
- **Shorter age label at the car** — the label beside the car marker (Last Fix Label on the full
  page, Last fix label in the phone app) now says just "15 min ago" instead of "last fix 15 min
  ago"; the Current Position box, the left pane and the phone's status card keep "last fix …".
- **Shorter Locator block in the sidebar** — the Latitude / Longitude row (`#infoLat`,
  `#infoLon`) is removed, leaving more room for the Map Layers switches; the locator, reporters,
  Max DX and last spot stay. The locator is set smaller (`.val.mono` 16 px instead of 20 px,
  letter spacing 2 px), the Reporters / Max DX values too (13 px instead of 15 px), the labels of
  the block closer (`.info-panel .lbl` 3 px) and the switch rows 1 px closer (`.toggle-row` margin
  3 px), so all the Map Layers switches, the History Player and Today fit without scrolling from
  a window about 890 px high.
- **MUF graph follows the theme at once** — a theme change refetches the MUF graph so its axis
  and grid colours change immediately instead of at the next poll.

---

## [2026-11-08]

### Added
- **Phone app: solar card on the Live map** — the switch *Solar card* (`#m-o-solar`, stored as
  `solar` in `wspr_app_map`, off by default) shows `#m-sol-card` over the map: the ten values of
  the Now view's Solar conditions (`/api/solar`), filled by `loadSolar()`, which now takes the
  id prefix of its tiles ('m-sol' for Now, 'm-ms' for the card). Refreshed with the map every
  minute and repainted on a theme change; the yellow and green values use darker shades in the
  light theme (`SOL_LIGHT`), also in the Now view.
- **Phone app: MUF card on the Live map** — the switch *MUF card* (`#m-o-mufc`, stored as `muf`)
  shows `#m-mufc-card`: a 92 px Chart.js chart of `/api/muf?days=1` (the Juliusruh MUF D=3000 km
  as a line on the left scale, the reporters of each transmission as bars on the right scale,
  no legend or tooltips) with the latest MUF and its time in the header. `loadMufCard()` fetches
  again after five minutes or on a band change; `drawMufCard()` redraws on a theme change with
  light-theme shades of the two colours.
- **Phone app: card stack** — the status, solar and MUF cards sit in one `.app-map-cards` box at
  the bottom of the Live map (solar, MUF, status from the top; side by side in landscape, each
  card's header on one line); it ignores taps (`pointer-events: none`), so the map stays
  draggable under it.
- **Mobile app user guide 1.2** — the cards in the Live map section, a new figure (upright dark
  and sideways light), the updated options screenshot, the refresh and data-use notes, the quick
  reference; `doc/guides.json` date.

### Changed
- **`suspect_dx()` never keeps a visitor waiting** — the background warm-up calls it with
  `refresh=True` (rescanned after `_OUTLIER_TTL`, an hour); requests accept the cached result up
  to two hours old, so `/api/latest` on a freshly started server no longer waits about 2 s for
  the scan once the warm-up has run.

---

## [2026-11-07]

### Fixed
- **False all-time Best DX (17 038 km)** — a transmission of 16 July 2024 had its farthest distance
  from SM4HVP, whose stale locator (JP70od) is 538 km away. The Analysis page already left such
  reports out; now `suspect_dx()` (the distances the implausible reporters of `find_outliers()`
  gave beyond what their grid allows, from the new `replay_db.get_pair_distances()`, cached an hour
  and refreshed by the background warm-up) is left out of `db.get_stats_by_date()`,
  `get_all_time_stats()` and `get_daily_summary()` (`exclude_dx`, via `db._max_dx()`), and such a
  distance is given as 0 (unknown) in `/api/positions`, `/api/latest` and the WPRS days, trips and
  tracks. The databases are not changed. The record is now 15 619 km; only that one transmission
  is affected in the station's data.
- **Odd reporter country names** — `callsign_to_country()` gave the first two characters of an
  unknown prefix ("14", "27", "HF", "EU") and coarse regions for SWL names and mismatched prefixes
  ("W. Europe", "UK/Ireland", and "N. Africa" for Greek stations). It now uses the new
  `core/grid_country.py` (every 4-character Maidenhead square and its countries, generated by
  `tools/make_grid_country.py` from the Natural Earth 1:50m borders, with each 6-character
  subsquare of the 1 706 border squares): the prefix's country is kept when it is at the
  locator, otherwise the locator's country is used; a region only at sea. New prefixes: EU, EV
  (Belarus), HF (Poland), YT (Serbia), 5P, 5Q (Denmark), 9H (Malta), JW (Svalbard), JX (Jan Mayen),
  BD, BZ (China), BW, BX (Taiwan), AH, AJ (USA), UU–UW (Ukraine), UO (Kazakhstan), DE, DI (Germany),
  SB–SI (Sweden). Labels are worked out when read, so Replay of earlier days shows them too.
- **History / Statistics showed the wrong day** — a slower answer for an earlier date could
  replace the date chosen last (`views.js` `loadHistory()`, `loadStats()`, the phone's History);
  older answers are now ignored.
- **Papers: version line** — the title line of the propagation study and the WPRS paper said
  version 1.1 while the page header and the version history said 1.2; both now say 1.2 (rebuilt,
  otherwise unchanged).
- **Unused imports** — `statistics` in `doc/src/analyze.py`, `wspr_logger` in
  `doc/src/analyze_wprs.py`.
- **README** — the Theme button row stood below the sidebar table (shown as plain text); it is in
  the table now, with rows for *What's new* and *Phone app*; the clone address is
  `https://github.com/oh2gax/wspr_logger.git`.

### Changed
- **History Player card** — the History Player is no longer a Map Layers switch but a card of its
  own at the bottom of the left pane, above Today (`index.html` `#replayCard`, `history-player.js`
  `syncReplayCard()`, `replayFromCard()`): a date (today) and **▶ Replay**; while playing, the
  replayed moment and frame, play / pause (in step with the bar), previous / next day and **Live ✕**.
  A day without data now opens the nearest earlier day with data (before: the newest). The left
  pane's upper part (position card and Map Layers, `.sb-scroll`) scrolls on a short window, so the
  card and Today always stay in view.
- **The Current Position box follows the History Player** — its date and time show the replayed
  moment in amber under *⏪ REPLAY* (`main.js` `updateClock()`), and the position card, the box and
  the car marker show the car at that moment (`live.js` `showPosition()`, shared with the live
  view; the age line says how old the fix was then). A replayed day without any logged position
  shows dashes and hides the marker (`showNoPosition()`) instead of the live position. Before, the
  box kept the live clock and the last live position, and the marker stayed at the live position
  while the arcs started from the replayed one.
- **Phone app: Replay clock** — in the Replay view the top-bar clock shows the replayed moment, in
  amber and labelled *REPLAY*.
- **Phone app: Back** — every step is a history entry (`m-app.js`: the menu open, a sheet open, a
  view chosen; a view or sheet chosen in the menu takes over the menu's entry, choosing the shown
  view only closes the menu). The phone's Back closes the menu or the sheet, otherwise returns to
  the previous view (Replay opened from History, Analysis or WPRS goes back there); in the first
  view it leaves the app. Before, Back only closed the sheets and otherwise left the app.
- **User guides 1.1** — both guides: the 7 d / 14 d periods and the opening at 14 days, the
  implausible reports left out of the records (the limitation is gone), the History Player card and
  the replayed moment in the Current Position box (the phone guide: the Replay clock and Back); the
  main guide has new screenshots of the live map (country names, *Phone app* link, the History
  Player card), the History Player, Statistics and the info window, the phone guide of its
  Statistics, Reporters and Replay views.

### Added
- **Phone app `/app`** — a view for phones with the user interface of the Mode-S Wind phone view:
  `templates/app.html`, `static/css/m-app.css` (on top of `app.css`, its colour variables mapped to
  the full page's, `html.light` for the light theme) and `static/js/m-app.js`. A slim top bar (☰ with
  a dot for unread notes, title and subtitle, UTC clock, Dark → Light → Auto theme button sharing
  `wspr_theme_mode` with the full page, beacon status dot), one view at a time, and a ☰ menu with
  the views as tiles and one folding options section per view (selects marked `data-chips` shown as
  chips, switches, date steppers), plus General: What's new, About, User guides and Full site in a
  full-screen sheet closed by ×, Esc or Back. Views: *Live map* (fix age, status card, trail,
  reporter arcs, day / night, follow), *Now* (propagation, position, today / last hour, coloured
  solar tiles, the Analysis *Right now* comparison), *Reporters* (search, sort, countries,
  distribution), *MUF graph*, *Replay* (its own map, slider, play, ±10 min, day steps; opened at a
  moment from History, the Analysis tables and WPRS), *History*, *Statistics*, *Analysis* and *WPRS*.
  Only the shown view refreshes, nothing while hidden; options in `localStorage` (`wspr_app_*`).
  Back after an hour away, or when `/api/app/build` reports a newer build, the page reloads itself.
- **Analysis on the phone** — the Analysis page's cards moved unchanged into
  `templates/_analysis_body.html`, included by `index.html` (the full page renders byte-identically)
  and `app.html`. `static/js/m-shim.js` provides the globals `analysis.js` and `analysis-more.js`
  use (`currentBand`, `isDark`, `escHtml`, `showToast`, `todayStr`, `showView`, `enterReplay`, …), so
  both scripts run unchanged on the phone; their ▶ links open the phone's Replay.
- **Home-screen app** — `/app/manifest.webmanifest` (standalone, start `/app`) and the icons
  `static/icons/app-192.png`, `app-512.png`, `apple-touch-icon.png` (a beacon sending waves).
- **`/api/app/build`** — the newest modification time of `static/` and the phone templates, never cached.
- **Link to the phone app** — *📱 Phone app* under *What's new* in the sidebar header of the full page.
- **Mobile app user guide** — `doc/WSPR_Logger_Mobile_App_User_Guide.pdf` (10 pages, version 1.0):
  opening the app and adding it to the home screen, the top bar, the menu, every view and its
  options, staying up to date, the phone view against the full page and a quick reference, with
  phone screenshots of the station's data. Source `doc/src/mobile_guide.tex`, screenshots in
  `doc/src/guide_img_m/`. Second in the Guides list, after the user guide.

### Changed
- **Analysis: 7 d and 14 d, opening at 14 days** — `_ANALYSIS_DAYS` is now 7, 14, 30, 90, 180, 365
  (and 0 = all); `_analysis_body.html` and the phone menu have *7 d* and *14 d*, and the page opens
  at 14 days (`analysis.js` `_anDays`). Until a period is chosen by hand, a period without reports
  (the transmitter is off, usually November–March) steps on to the next longer one, and the dates
  line says why (*no reports in the last 14 days (transmitter off) — showing 30 days*); a period
  chosen by hand that has no reports says so instead of *No replay data stored yet*.
- **Analysis: computed ahead, and a loading message** — `_warm_analysis()` computes the periods
  opened without a choice — 14 days (the page) and 90 days (the phone's Now view), plus the longer
  periods the page would step to when 14 days are empty — of `/api/analysis` and
  `/api/analysis/more`, and the DX outlook model, in a background thread after the start-up fetch
  and after every poll (about 3–7 s of CPU every 10 minutes). Those entries are kept 20 minutes
  instead of 10, so a visitor always
  gets the ready one (before: 4–8 s on the first opening in each 10 minutes, the usual case on a
  quiet site). The caches go through `_cached()`, which also lets concurrent requests for the same
  key wait for one computation instead of each running it; the route bodies moved into
  `_build_analysis()` / `_build_more()` (output byte-identical, checked for 90 d, 30 d and all).
  `analysis.js`: while waiting, the first opening shows a spinner and a message with the seconds
  waited; a period change keeps the cards dimmed with *Loading …* beside the period buttons; an
  older, slower answer no longer replaces the period chosen last; a failed load leaves the old cards.
- **About: Availability** — a new row in the About window (`static/js/info.js`) and the phone's
  About sheet (`templates/app.html`): data comes only while the car's WSPR transmitter is running
  (30 000 mAh batteries, so sometimes off); typically on 24/7 in the summer season (March–November)
  and off in the winter season.
- **`/api/reporter_list`** — each reporter also carries its `country` (used by the phone's
  Reporters search and country bars).

- **WPRS: 150 km and 200 km filters** — the *Days with movement or distance from home of at least*
  list has 150 km and 200 km steps after 100 km, for picking out the long trips only.
- **User guide** — `doc/WSPR_Logger_User_Guide.pdf` (25 pages, version 1.0), in the style of the
  Mode-S Wind user guides: WSPR in a nutshell and how the logger collects its data, the page and the
  menu, the live map and every layer, the History Player, the History and Statistics pages, the
  Propagation Analysis page card by card (what each chart shows, how to read it, what this
  station's data says, what to watch out for), the WPRS page, questions and where to look,
  limitations and a quick reference. All figures are screenshots of the page with the station's
  own data. Source `doc/src/user_guide.tex`, screenshots in `doc/src/guide_img/`. The Guides list
  is now in a fixed order: the user guide, the WPRS two-page summary, the WPRS paper and the
  propagation study.
- **Analysis: seven new cards** — computed by the new module `core/analysis_more.py` and the
  endpoint `/api/analysis/more` (cached 10 minutes; the whole-history inputs for an hour), drawn by
  the new script `static/js/analysis-more.js`. They load separately from the rest of the page.
  - *Where you are heard* — polar chart of the stations by direction from the home square
    (16 sectors) and distance (rings at 1000, 2000, 3000, 6000 and 10 000 km), stations or reports,
    with hover details and a summary of the busiest directions.
  - *Distance distribution* — stations per 500 km (logarithmic) and the share of reports.
  - *Band opening and closing* — the first and last transmission of each UTC day heard by 3 or
    more stations, with sunrise and sunset at the home square.
  - *Season against season* — the same months of each year side by side: median daytime
    (08–17 UTC) stations per snapshot or the share of snapshots with DX beyond 6000 km.
  - *Stations per month* — different stations per month and stations never heard before.
  - *Signal strength* — SNR median and 25–75 % range by UTC hour and by 1000 km of distance.
  - *Unusual days* — the eight best and worst days of the period, daytime stations against what is
    typical for that month of the year and hour, with ▶ links into the History Player.
  - *Most loyal reporters* — the 15 stations heard in the largest share of snapshots, with
    distance, average and best SNR and the first day heard.
  New queries `replay_db.get_station_stats()`, `get_month_stations()`, `get_snr_table()`.
- **Day / Night in the History Player** — the Day / Night layer drew the terminator of the
  present moment even while an old snapshot was replayed. It now follows the replayed time
  (`dayNightTime()`), redraws with every frame, and returns to the present on *Live ✕*.
- **Analysis: 6 m and 1 yr periods** — the period buttons of the Propagation Analysis page are
  now 30 d, 90 d, 6 m, 1 yr and All. `/api/analysis` rounds `days` up to 30, 90, 180 or 365
  (was 30, 90, 180 or 400), so the *1 yr* button is exactly one year; the *Farthest reporters*
  title names the period ("last 6 months", "last year").
- **Analysis: Ionosonde view over longer periods** — the *Ionosonde day view* became the
  *Ionosonde view* with its own buttons: *Day* (as before, every snapshot of one day), *30 d*,
  *90 d*, *6 m*, *1 yr*, *All* and *Custom* (first and last day). Longer periods are averaged
  over buckets of 1 h, 3 h, 6 h, 12 h, 1 day or 2 days so that there are at most 500 bars; empty
  buckets stay empty, so gaps such as the winters show. New endpoint
  `/api/iono?from=&to=` / `?days=` (cached 10 minutes) and `replay_db.get_iono_series()`,
  `replay_db.get_first_timestamp()`. Polls that heard no station now count as 0 stations
  (before, the day view skipped them), so the MUF line no longer breaks off at night.
- **WPRS two-page summary under Guides** — `doc/WPRS_Two_Page_Summary.pdf`: the idea, how
  a fix travels, the station, a table of the key measurements, the position map and the
  availability figure, where WPRS fits, limitations and operating tips. Built from the new
  `doc/src/wprs_brief.tex`, which uses the same macros (`out/numbers.tex`,
  `out/wprs_numbers.tex`) and figures as the full paper, so it stays in step when the
  analysis is re-run. Listed in `doc/guides.json` right after the full paper.

### Changed
- **Hiding the menu hides it completely** — the ◀ button used to leave a 36 px strip of the menu
  visible (half-cut icons and text). The menu now folds to zero width, and a large ▶ handle
  (30 × 84 px) appears on the left edge of the page, vertically centred, clear of the map's zoom
  buttons and the left-hand panels, on every page. The ◀ and theme buttons in the menu header are
  a little larger (26 px). After the menu opens or closes the maps are resized, moved panels are
  kept inside the map and the Analysis heatmap is redrawn to the new width.

- **Analysis: new card order at the top** — *Right now*, then the *Ionosonde view*, the
  *Band-open heatmap* and the *DX outlook*; the other cards follow in their earlier order, with
  *Farthest reporters* last.
- **Analysis: Farthest reporters below the Ionosonde view** — the card moved to the bottom of the
  page and is now full width, so the *When (UTC)* column and the ▶ replay buttons are no longer cut off.

### Fixed
- **Mini-stats title said "Last 1h" while showing today** — the page starts on the *Today* tab
  (the default), but the card title said *Last 1h* until a tab was clicked. The README also called
  the 1-hour view the default.
- **History Player bar on four rows** — a general rule that makes date fields and select boxes
  full width also stretched the date and speed fields of the History Player bar, which then
  wrapped onto four rows (166 px high instead of 49 px). In the History Player and drive replay
  bars those fields now take their natural width.
- **Code audit, 7 November** — findings of a review of the whole program, each tested with the
  real databases:
  - *Invalid locators became positions* — `maidenhead_to_latlon()` converted anything six
    characters long, so a garbled locator such as `ZZ99zz` gave latitude 170°. It now accepts only
    valid locators (A–R, digits, A–X) and returns nothing otherwise; the live poll and
    `tools/backfill.py` skip such spots.
  - *`/api/iono` crashed on extreme dates* (`to=9999-12-31` gave a 500) and a range of centuries
    produced 10,000+ empty points. Bad dates are a 400, and the range is limited to the data
    (first snapshot to today).
  - *A stale MUF was shown as the present one* — `/api/solar` (J-MUF in the Solar panel) and
    ⚡ HIGH MUF used the newest stored reading however old (16 hours in the test). A reading older
    than 3 hours is now shown as —, the same rule the Analysis page already used
    (`_latest_muf()`, shared by `/api/latest`, `/api/solar` and `/api/analysis`).
  - *"& DX" and ⚡ HIGH MUF depended on other switches* — the Propagation card counted reporters
    beyond 6000 km from the reporter list, which was only fetched with the Reporter List, Plot or
    Histogram on, and took the MUF from the Solar panel. `/api/latest` now carries `dx6` and `muf`,
    so both work with any layers.
  - *The History Player skipped every poll that heard nobody* — 51 of 96 frames on 6 November; the
    slider jumped over the night and the Solar panel had no night values. Such polls are now frames
    with an empty reporter list (`replay_db.get_day_frames()`).
  - *Reporter Plot put 4-character locators in the corner of their square* — the subsquare offset
    was added to a square without a subsquare; they are now placed at the centre of the 2° × 1° square.
  - *One wspr.live query fewer per poll* — the reporter countries were fetched with a separate
    query for exactly the same stations as the reporter list; they are now worked out from the list
    (`countries_of()` replaces `fetch_reporter_countries()`).
  - The beacon's locator in map popups and WPRS tooltips goes through `escHtml()` like other
    text from wspr.live.
- **Analysis left out 42 ordinary stations (about 19 % of the reports)** — on 7 May 2025
  (10:08–15:58 UTC, a season rebuilt from wspr.live) wspr.live delivered a distance of 0 for 98
  reports. The outlier check took 0 km as a reported distance, found it contradicting the
  stations' own locators and excluded those 42 European stations (DL7KST, G4FUI, HB9VQQ, …) from
  the whole history: 581,947 of 3.09 million reports. `replay_db.get_reporter_pairs()` now leaves
  distances of 0 out of the check, so only the three real contradictions remain excluded
  (G8LZI/2, SM4HVP, SV1CDN, the same three as in the papers, whose `analyze.py` was not
  affected). Effect on the page, whole history: average stations heard per snapshot 46.6 → 56.3,
  snapshots 53,914 → 54,868; last 90 days 57.8 → 65.2.
- **Reporter Countries window too wide after it was moved** — a moved window is restored with the
  width saved together with its position, and older versions of the page saved a wider one
  (before the right-hand column got its fixed width). A moved Reporter Countries window now always
  has the width of the column, 238 px, the same as the Current Position and Propagation cards.

---

## [2026-11-06]

### Added
- **What's new under the title, in plain prose** — *What's new* is now a link with the
  version label under the *WSPR Logger* title instead of a menu item. The window reads
  `doc/whats_new.md` (new, hand-written, Mode-S Wind style: version heading, headline,
  bullets with a bold lead) through `core/changelog.py` instead of listing Added / Changed /
  Fixed entries from this file.
- **Last fix age in the Locator area** — the left pane shows *Last fix N min ago* below
  *Last Spot (UTC)*, which now has minute resolution (`2026-11-06 16:42`).
- **WPRS page — the car's movements** — new sidebar page **WPRS** (Whisper Position
  Reporting System). Every transmission carries the locator the transmitter computed from
  its GPS fix, so the logged spots are a position track. A *drive detector* lists the days
  on which the car moved: per day the squares used, the largest distance between two squares
  (moved), the path length and the farthest distance from the home square (the most
  frequent locator), so days parked far from home are caught too. A filter (any change of
  square, 5, 10 — the default —, 25 or 100 km) and a 1 / 2 / 3 / 5-day span select what is
  shown. The map draws the visited Maidenhead squares (shaded by number of fixes), the
  track line with a dot per fix (hover for time, locator, reporters and best DX), start,
  end and home. A *drive replay* bar plays the fixes in order (1–16 fixes per second, slider,
  to start) with the trail so far, and **History Player** opens the shown moment in the
  History Player on the live map. New module `wprs.py`, endpoints `/api/wprs/days` and
  `/api/wprs/track?from=&to=` (up to 7 days), `db.get_all_spots()`.
- **Guides — PDF documents on the page** — new sidebar entry **Guides** opens a window
  that lists the PDF files of the new `doc/` folder with *Open* and *Download* links.
  Titles, descriptions and dates come from `doc/guides.json` (a PDF without an entry is
  listed under its file name). New module `guides.py`, endpoints `/api/guides` and
  `/doc/<file>` (only plain `*.pdf` names inside `doc/` are served). *What's new* and
  *User guides* are two tabs of one window, as on the Mode-S Wind page: both sidebar
  entries open it, on the tab of the entry.
- **Movable map panels** — the History / reporter list, the histogram and the country
  overlay can be dragged by their title bar anywhere on the map (kept inside the map; the
  position is remembered, double-click the title to reset). The date/time card, the
  Propagation overlay and the MUF D=3000 graph stay where they were.
- **Fix age on the live map** — a label beside the car marker and a line in the Current
  Position card say how old the latest fix is (for example "last fix 38 min ago"), so a stale
  position is not mistaken for the present one. The new **Last Fix Label** switch in Map Layers
  hides the label on the map (remembered; the line in the card stays).
- **Share links** — the address of the page follows the view: a day, a moment in the
  History Player or a WPRS day and fix can be copied and opened by someone else
  (`#...` links; WPRS has a *Copy link* button).
- **WPRS trip summary cards** — consecutive days away from home (gap of at most 36 h, at
  least 25 km from home) are grouped into trips with dates, duration, squares, path length
  and farthest point. A *Days / Trips* switch in the list; selecting a trip draws it on the
  map and replays it. `wprs.build_trips()`, `trips` in `/api/wprs/days`.
- **Analysis: outlier filter** — a reporter whose distance contradicts its own locator by
  more than 500 km (a mistyped or stale grid) is dropped from the analysis and the records,
  and listed in a collapsible *Excluded reports* card. `excluded` in `/api/analysis`.
- **Analysis: grey-line card** — whether long-distance reports cluster around the sunrise
  and sunset at the far end or at home, with the hour of the day held fixed, compared with
  the share expected by chance (z score). New modules `sun.py` and `greyline.py`;
  `greyline` in `/api/analysis`.
- **Analysis: DX outlook card** — for the next 12 hours the chance of a report beyond
  6000 km, from the hour-of-day history with shrinkage towards the average, adjusted for the
  present MUF and K only if that adjustment beat the hour of the day alone in a
  chronological back-test (otherwise the card says so). New module `outlook.py`;
  `outlook`, `outlook_model` in `/api/analysis`. Always fitted on the whole history.
- **History backfill from wspr.live** — `tools/backfill.py` fills the replay database with
  the snapshots of earlier seasons by reconstructing, from the spots wspr.live holds for
  the callsign, what the :08 poll would have listed. Run it on the server:
  `venv/bin/python tools/backfill.py --test 2025-08-15`, then for example
  `venv/bin/python tools/backfill.py --from 2024-07-01`. Existing snapshots are
  never overwritten; solar and MUF data are not backfilled. `--compare DATE` checks rebuilt snapshots against the live ones of the same days. See README.
- **Two scientific PDF notes in `doc/`** — *Twenty-metre WSPR propagation study*
  (three seasons, 2024–2026, 495 days with data, the first two rebuilt from wspr.live: diurnal and seasonal patterns, season comparison, geography, DX windows,
  space-weather effects, a storm case study) and *WPRS – Whisper Position Reporting
  System* (position beaconing over HF with the 200 mW GPS transmitter and the
  car-roof antenna: locator resolution, fix availability, tracks, power reach, battery
  budget). Every figure, table and number is generated from the databases by
  `doc/src/analyze.py` and `doc/src/analyze_wprs.py`; the LaTeX sources are in `doc/src/`.
- **Propagation Analysis page** — new sidebar page **Analysis**, computed from the
  replay database (no wspr.live queries, cached 10 minutes). A *band-open heatmap*
  (UTC hour by date, coloured by average reporters or farthest distance, with
  hover details), a *typical day* chart (median and 25–75 % range per UTC hour with
  the latest day on top), reporters versus Juliusruh *MUF*, *K-index* and *SFI*, and
  a table of *geomagnetic storm days* (K ≥ 5). Period buttons 30 d / 90 d / All.
  The bin charts show an index (100 = typical number of reporters for that UTC
  hour) so the day/night rhythm does not masquerade as a space-weather effect;
  solar readings of 0 (feed glitches) are ignored. New module `analysis.py`,
  endpoint `/api/analysis?days=&band=`, `replay_db.get_snapshot_rows()`.
- **Analysis: "Right now" comparison** — the live number of stations heard is shown
  next to what is usual for this UTC hour (median and 25–75 % range) and, when
  there is enough history, for a similar Juliusruh MUF (same 2 MHz bin), with a
  verdict: better than usual / typical / below usual. A MUF reading older than
  3 hours is ignored, and no verdict is given while wspr.live is down.
- **Analysis: DX windows** — share of snapshots with a reporter beyond 6000 km and
  the average farthest reporter by UTC hour, plus a month-by-month chart of average
  stations heard and DX share (tooltips show days, snapshots and average SFI).
- **Analysis: farthest reporters and replay links** — table of the ten farthest
  stations of the period (one row per station, with country and grid), and a ▶ button
  on every row of it and of the storm-day table that opens that exact moment in the
  History Player. `replay_db.get_top_distances()`; the player now accepts a start
  moment (`openReplayAt()`).
- **Analysis: Ionosonde day view** — pick any day and see Juliusruh MUF (and foF2,
  for days where it was collected) as lines over the stations heard through that
  day; foF2 history builds up from the day the new foF2 source went live.
- **History player on the live map** — new sidebar switch **History Player** opens
  a player bar at the bottom of the map: play/pause, time slider, date picker with
  previous/next day that has data, 1/2/4/8/16 frames per second, and **Live ✕** to
  return to live data. One frame per stored poll snapshot (~every 10 minutes).
  While replaying, the normal layer switches decide what is shown: Reporter List,
  SNR / Dist Histogram, Reporter Plot (great-circle arcs from the beacon position
  logged at that time), Reporter Countries, and the Solar Conditions panel
  (SFI, K, A, X-ray, Bz, wind, aurora, proton flux, foF2, MUF). The Propagation
  overlay uses the spot logged at that time, or "No propagation" if none was
  logged within 25 minutes. Live refreshes are paused during replay and the page
  repaints from live data on exit. New endpoints `/api/replay/dates` and
  `/api/replay/day?date=YYYY-MM-DD` (a whole day in one ~300 KB response);
  `replay_db.get_day_frames()`; solar panel rendering split into `renderSolar()`.
- **Map Layer toggles are remembered per browser** — the sidebar switches and their
  sub-settings (MUF period, histogram SNR/Dist tab, reporter-list sort, 1h/Today tab)
  are saved to `localStorage` (key `wspr_layers`) on every change and restored on
  page load through the normal toggle functions. Missing or corrupt storage falls
  back to the defaults.
- **What's new and About** — two new entries in the sidebar. *What's new* lists the
  changes of the last 10 days (read from this CHANGELOG by `changelog.py`, endpoint
  `/api/whatsnew`) and shows the version as `v.DDMMYYYY` (date of the newest
  entry), with a NEW marker until it has been opened. *About* shows the station:
  operator, transmitter (200 mW), antenna, home locator and a link to the public
  GitHub repository.
- **Statistics page redesign** — day navigation with previous/next arrows and a
  weekday label, an *average reporters* card, a *Longest DX* card that shows the
  percentage of the all-time record (or a trophy on a record day), a *Through the
  day* chart (reporters per transmission and farthest distance), a *Best DX per
  day* chart (30 d / 90 d / All; click a bar to open that day), all-time records
  with the date each was set, and a clickable list of logged dates. New endpoint
  `/api/daily_summary`.
- **`update.sh` — one-command server update** — pulls the latest version from
  GitHub on a git-clone installation (such as the AWS server), restarts the
  systemd service, and verifies that the web page answers with HTTP 200 again.
  It shows the new commits and changed files first and asks for confirmation
  (`-y` skips the question). `bash update.sh --rollback` returns to the version
  that ran before the last update.
- **Safety checks in `update.sh`** — only fast-forwards (`git merge --ff-only`)
  and never runs `git reset`, `stash`, or `checkout`, so server-local files
  (`config.ini` with `host = 127.0.0.1`, `api_keys.py`, the databases) are never
  overwritten; if GitHub changes a file that is also modified locally, the script
  stops and explains what to do. Changed `.py` files and templates are
  syntax-checked straight from git before anything is touched, so a broken or
  truncated push cannot take the running service down. Both SQLite databases are
  copied to `<install folder>_backups/` with SQLite's online backup before every
  update (the 7 newest copies are kept), and `pip install -r requirements.txt`
  runs only when `requirements.txt` changed.
- **README: Updating on a Server** — a step-by-step recipe for converting a folder
  that was copied rather than cloned into a git checkout without touching
  `config.ini`, `api_keys.py`, the databases or `venv/`; `update.sh` added to the
  project structure.

### Changed
- **Papers v1.2 — measured rebuild bias** — `tools/backfill.py --compare` on six live-logged
  days (995 snapshots) gave 41.0 stations per snapshot both stored and rebuilt (ratio 1.001), so
  the rebuilt seasons are comparable with the live one. Both papers now state the measured
  numbers instead of a general caveat.
- **Tighter left pane** — less vertical spacing in the menu, the Locator block, the Map
  Layers switches and the Last 1h / Today cards, so the whole pane (including the stats cards
  at the bottom) fits a 1920 × 1080 screen without scrolling.
- **About is a tab of the What's new window** — the *About* menu entry is removed; the
  station information is the third tab next to *What's new* and *User guides* (same fixed-size
  window).
- **Page split into files** — `templates/index.html` (4,300 lines) is now only the markup;
  the styles are in `static/css/app.css` and the scripts in ten files under `static/js/`,
  loaded in a fixed order. The text is unchanged (checked by comparing the joined files with
  the old page, and by running the page in a test browser against the old and the new
  version: identical behaviour). The settings from `config.ini` reach the scripts through one
  `WSPR_CONFIG` block, and the file URLs carry a version so a browser loads new files after an
  update.
- **Repository tidied** — the screenshot moved to `doc/images/`; old scratch files left the
  top level.
- **Helper modules in a `core/` package** — `db`, `replay_db`, `analysis`, `greyline`,
  `outlook`, `sun`, `wprs`, `guides` and `changelog` moved from the program folder into
  `core/`, so the top level holds only the entry point `wspr_logger.py`, the tools and the
  data. Nothing changes for the service or for `config.ini`; `tools/backfill.py` and the
  analysis scripts use the new places. Behaviour is identical (all pages and endpoints were
  checked, the numbers of the papers regenerate unchanged).
- **Databases in a `data/` folder** — `wspr_data.db` and `wspr_replay.db` now live in
  `data/` (created automatically; the folder is gitignored). Installations that still have
  the files next to `wspr_logger.py` keep working: the program finds them there and logs a
  note. `bash update.sh --migrate-data` moves them in one step (backup first, service
  stopped for a moment, `config.ini` paths updated, automatic undo if the service does not
  come back). The analysis scripts in `doc/src` look in `data/` first.
- **`config.ini` is a local file** — it is no longer in git; the repository has
  `config.ini.example` and the program creates `config.ini` from it when it is missing.
  Updates therefore never conflict with server settings such as `host = 127.0.0.1`, and
  `update.sh --rollback` keeps the local `config.ini`. Inline `; comments` after a value are
  now accepted. The one update that introduces this needs a short manual step, described
  in the README.
- **Theme selector: Auto / Dark / Light** — the *Dark Mode / Light Mode* entry of the
  left menu is replaced by one icon button (🌓 / 🌙 / ☀️) beside the sidebar title, next to the
  collapse arrow. Each click cycles Auto, Dark and Light. *Auto* follows the system setting and
  switches live when it changes; it is the default (stored under the new key `wspr_theme_mode`, so every browser starts in Auto
  until a mode is chosen). The page no longer flashes the wrong theme while loading.
- **More reliable foF2 source** — foF2 is now read first from the Juliusruh Space
  Weather Monitor page (`ionosonde.iap-kborn.de/actuellz.htm`, "ION" row, updated
  every 15 minutes, 10 s timeout) and GIRO DIDBase is only tried if that fails,
  because GIRO frequently returned nothing. The HTML is reduced to plain text before
  matching, so the parser does not depend on the table markup. The MUF source is
  unchanged (GIRO first, Juliusruh page as fallback).
- **Empty "Band" block removed from the sidebar** — it never showed a value (the
  template variable was never supplied); the band is still shown in the 1h / Today
  card.
- **`.gitignore` updated** — it now ignores `wspr_replay.db*` (large, server-local), and its line
  endings were normalised.

### Fixed
- **Reporter callsigns, grids and country names are escaped** — strings that come from
  wspr.live (reporter list table, Reporter Plot popups, country list) were put into the page as
  HTML. A reporter that uploaded a callsign containing markup could have run script in a
  visitor's browser. They now go through `escHtml()` (moved to `core.js`).
- **Unknown `band` values are rejected, caches are bounded** — `?band=` accepts only the WSPR
  bands and the configured band (otherwise `400`), where a huge value used to fail with a 500
  inside SQLite. `/api/analysis` rounds `days` up to 30, 90, 180 or 400, and the analysis,
  outlier and outlook caches keep at most 16 entries, so crafted parameters can no longer grow
  memory or trigger endless recomputation.
- **No missed polls** — the update thread now sleeps until the next `:08` / `:18` / … minute
  instead of checking the clock every 60 s, which drifted by the time each poll took and
  occasionally stepped over the minute (a lost snapshot). The first fetch at startup is
  protected too: an error there can no longer stop the polling thread.
- **Callsign check at startup** — `config.ini` callsigns other than letters, digits and `/`
  are refused, because the callsign is put into the wspr.live queries.
- Cleanups: unused `math` import, an f-string without placeholders, an unused variable.
- **What's new / User guides window keeps its size** — switching to the *User guides* tab
  shrank the window and moved it; both tabs now share one fixed-size window.
- **Reporter Countries window hidden after a reload** — a window that had been moved lost
  its stacking order when its saved place was restored and went behind the map. Moved
  windows now always stay above the map.
- **MUF graph under the Date/Time card** — the "last fix … ago" text had widened the card on
  the right; it now has its own line and the right-hand column keeps a fixed width.
- **Best DX / reporter count under-reported long-distance spots** — each poll only
  queried the single newest transmission slot, six minutes after it was sent.
  Distant reporters (USA, Asia, Pacific) upload to wspr.live later, and by the next
  poll the newest slot was a different one, so the earlier slot was never refreshed;
  the `ON CONFLICT` update added earlier only helped after a backend restart.
  Comparing the databases showed that on 67 of 163 days the farthest reporter in the
  replay data was farther than the stored Best DX (e.g. 15,614 km vs 4,553 km on
  2026-10-07). The poll query now covers the last 45 minutes / 5 slots (still one
  query per cycle, no extra wspr.live load), and every poll raises the stored
  `max_distance` / `reporter_count` of the recent slots (values are never lowered).
  New helpers: `fetch_recent_spots()`, `store_spots()`, `db.get_spot_at()`; the
  log shows `Updated: <slot> reporters a->b max_dx x->y km` when a slot improves.
  Days already stored are not corrected retroactively.
- **Statistics: All-Time Records and Logged Dates were always empty** — the
  `/api/stats` route returned only the day's numbers while the page also expected
  `all_time` and `available_dates`; both are now included.
- **SNR / Dist Histogram was empty when it was the only layer switched on** — the
  reporter data was only fetched when the Reporter List or Reporter Plot was
  enabled. The histogram now triggers the fetch itself.
- **MUF panel title said "Last 24 h" at start-up** although the default period is
  2 days; the title now matches the active period button.

---

## [2026-09-06]

### Added
- **CARTO Basemaps API key support** — CARTO now requires a free API key on its
  raster tile service to remove the "API key required" watermark. The key is
  loaded from a local, gitignored `api_keys.py` file (`CARTO_API_KEY = "..."`)
  following the same local-secrets pattern used in other projects:
  `api_keys.py` holds the real key and is excluded via `.gitignore`;
  `api_keys.py.example` is the committed template with an empty placeholder.
  `wspr_logger.py` imports the key with a graceful fallback (empty string plus
  a console warning) so the server still starts on a machine where the file
  hasn't been configured yet — the map just keeps the watermark until it is.
  The key is passed through `render_template()` to the frontend and appended
  as a `?key=` query parameter on both the dark and light CARTO tile URLs in
  `makeTiles()`.

---

## [2026-05-23]

### Added
- **wspr.live health check** — a dedicated `check_wsprlive_health()` function runs
  `SELECT count() AS cnt FROM wspr.rx WHERE time > subtractMinutes(now(), 5)` once
  per poll cycle (and immediately on startup). Because there are always thousands of
  WSPR spots globally every few minutes, a count of zero reliably indicates that the
  ClickHouse database is broken or lagging, even when the HTTP connection itself
  succeeds. The `_wspr_live_down` flag is set `True` on either a network failure
  (exception) or an empty count, and cleared only when the health check confirms live
  data is present.
- **"DB Timeout!" propagation indicator** — when `_wspr_live_down` is `True` the
  Propagation overlay shows **DB Timeout!** in amber with a "wspr.live unreachable"
  subtitle, distinguishing a data source outage from "No propagation or TX Fail" and
  making it immediately clear the silence is external rather than a transmission
  problem. The indicator clears automatically on the next successful health check.
- `/api/latest` response now includes a `wspr_down` boolean field so the frontend
  can react to backend connectivity state without any extra API calls.

---

## [2026-05-21]

### Fixed
- **Page returned "Not Found"** — the entire Flask routes section
  (`/`, `/api/latest`, `/api/positions`, `/api/reporters`, `/api/reporter_list`,
  `/api/muf`, `/api/solar`, `/api/stats`) was missing from `wspr_logger.py` and
  was reconstructed in full.
- **Map not displayed after page load** — `render_template()` was passing
  `band=DEFAULT_BAND` but the Jinja2 template referenced `{{ default_band }}`.
  Parameter renamed to `default_band=DEFAULT_BAND`.
- **Reporter Countries panel showed "No data"** — `/api/reporters` was returning
  a raw JSON array (`jsonify(countries)`) but the frontend `toggleCountries()`
  handler expected `data.countries`. Response changed to
  `jsonify({"countries": countries})`.
- **Duplicate `if __name__ == "__main__":` block** — the entry point was
  duplicated at the end of `wspr_logger.py`, causing `db.init()` and the update
  thread to be started twice on launch. The redundant block was removed.

### Changed
- **`db.insert_spot()` — late-arriving WSPR data now updates stored distance** —
  `INSERT OR IGNORE` replaced with
  `INSERT … ON CONFLICT(timestamp) DO UPDATE SET` so that if a subsequent poll
  finds a higher `max_distance` or `reporter_count` for an already-stored
  transmission slot (because distant reporters upload to wspr.live with a delay),
  the local database record is updated rather than silently ignored. This fixes
  "Today Best DX" underreporting in the statistics sidebar.
