![Smitty's Addon Downloader & Flight Plan Manager](screenshots/splash2.png)

# Smitty's Addon Downloader & Flight Plan Manager

A web browser for Microsoft Flight Simulator 2020 and 2024 addons. Download an addon from
flightsim.to, Hangar Addons or any other site, and it is unpacked and installed into the
right folder for you. Updates go where the old version is.

The Flight Plan Manager keeps all your flight plans (MSFS 2020 and 2024, FSX/P3D and Little
Navmap) in one folder and shows them on a map or globe, with your aircraft on it while the sim
is running. Search by airport, title or route, and filter by folder or type. Make a plan from
a route string, or import one from SimBrief or Raven (SayIntentions.AI). Edit a plan, convert it to your sim's
format, and find duplicates. Then send it to MSFS 2024, the PMS50 GTN 750, Little Navmap,
Navigraph, NB21 Logger, SimBrief, Raven or SkyVector. Plans you download are filed into the folder for you. See
[Flight Plan Manager](#flight-plan-manager).

**[⬇ Download the latest version](../../releases/latest)** · [☕ Support it on Ko-fi](https://ko-fi.com/smitty97)

This document can be found again in the Help ▸ Read me menu.


## Installing

1. Download `AddonDownloader-Setup-<version>.zip` from [Releases](../../releases/latest).
2. Unzip it (right-click it > Extract All...), or just open the zip.
3. Run the setup program in it (`AddonDownloader-Setup-<version>.exe`).
   - No administrator rights needed: it installs for your Windows account only.
   - The program goes into `%LocalAppData%\Programs\AddonDownloader`, with Start menu and
     desktop shortcuts if you want them. Your settings, library and bookmarks are kept
     separately, in `%AppData%\AddonDownloader` (see [Where things are](#where-things-are)).
   - It also puts the sim bridge (for Open in MSFS 2024) in the program's folder and,
     unless you untick it, links it into MSFS 2024's Community folder. Uninstalling
     removes both.
4. If Windows says "Windows protected your PC", click "More info", then "Run anyway".
   (The setup isn't signed with a paid certificate, so SmartScreen doesn't know it yet.)
5. Settings opens on first start - see [Getting started](#getting-started) below.

**Updating:** when a new version is out, "Click to Update" shows at the bottom right, left of
the version number (checked on GitHub at program start or after 12h). Click it: the new setup is
downloaded to your installers folder and started. To look right away: Tools > Check for Update
(its Release notes button shows what's new). Help > Release notes lists what changed in each version.
Settings, remembered addons and bookmarks are kept. If the app is running, setup offers to
close it.

**Removing:** Windows Settings > Apps > Installed apps > Addon Downloader > Uninstall.

**Needs:** Windows 10 or 11, 64-bit, and the Microsoft Edge WebView2 runtime (part of
Windows 11 and current Windows 10; if missing, get it from
https://developer.microsoft.com/microsoft-edge/webview2/).


## Getting started

1. On first start, Settings opens (find it later in: Tools > Settings) and walks you through its
   four pages with Next (Back goes back); the last page's button is Save. The pages:
   - **Community folders:** choose where your addons go - straight into the Community folder
     of MSFS 2020 or 2024 (found automatically), or into one or more Addons Linker library
     folders.
   - **Download folders:** the download folder, the "Installers & tools" folder and the
     flight plans folder, and what happens to old versions and downloaded files.
   - **Browser:** home page, ad blocker, where the app's own links open, the app theme, and units
     (nm / kt or km / kph, for flight plan distances, the cruise TAS and the aviation overlay's
     heights: feet or metres), and the list text size (Normal to Largest: the Library, the Flight
     plans list and folders, and the download lists).
   - **Apps:** MSFS - Enable SimConnect (your aircraft on the flight plans map) and the sim
     bridge's link into MSFS 2024's Community folder (needed for Open in MSFS 2024, which
     works with SimConnect on or off). NB21 Logger - where `NB21_logger.exe` is (found by
     itself when it can be), for Open in NB21 Logger.

   Leaving Addons Linker mode with no library folder, or leaving the flight plans folder empty,
   asks first whether to continue without it (on Next, and on OK in Tools > Settings).
2. Your addon folders are scanned, and every addon found is remembered with its folder.
   From now on, an update of one of them is installed into the same place.
3. Sign in to your addon's download site in the browser and download as usual.
   The example bookmarks for flightsim.to and Hangar Addons go straight to your downloads
   that have updates; a third one opens Discord, where many addons and liveries are shared.

A new addon opens a small window asking where to put it (a suggestion is filled in).
An update of an addon you already have goes straight back to its folder.
It's recognised by the addon folder inside the download, so a page or Discord channel offering
several files (an aircraft and its livery pack, say) keeps them apart.


## Addon Downloader & Library

### Why use it instead of a regular browser

- Installs the right addon folder straight from the download - no manual unzipping.
- Updates go where the old version lives, without asking.
- Old versions go to the Recycle Bin, so the sim never loads both. Or tick "Zip the old addon if
  no download is found in the downloads folder" (Settings > Download folders): an old version
  whose download you no longer have is kept as `addon-name-20251027.zip` right where it was
  (the download date, or else the folder's modified date).
- Handles version numbers in folder names: replace the old one or keep both.
- Scans your library so existing addons update in place.
- Works with Addons Linker and can make Community links.
- Hovering a link shows whether you have that addon and where.
- Built-in ad blocker, kept logins and addon-site bookmarks.
- Keeps your flight plans in one folder and shows them all on a map or globe, with your
  aircraft on it while the sim is running.


### What happens to a download

#### Addons

- An MSFS addon is a folder with both `layout.json` and `manifest.json` in it. It is found even
  when wrapped in other folders with manuals or extras.
- An archive with builds for 2020 and 2024: the one for your simulator is picked.
- An archive with several addons: you're asked which to install (and, in Addons Linker
  mode, which to link into Community).
- Manuals and other files packed beside the addon go to the download folder, in a folder
  named after the archive. A message says where.

![A new addon: pick the folder it goes in](screenshots/new-addon.png)

![Several addons in one download](screenshots/screenshot-install-dialog.png)

![Pick which addons to install and link](screenshots/multiple-addons.png)

#### Installers and tools

- An archive with no addon in it is unpacked into the "Installers & tools" folder (set in
  Settings > Download folders) without asking. An update goes where the last version is.
- If the Library only has an imported folder for it and the tool isn't found there, you're asked
  where to put it, with that folder filled in.
- If there's an installer inside (.msi / .exe), you're asked whether to run it.
- Installers downloaded on their own are saved there too, and you're asked whether to
  run them.

![An installer is saved to Installers & tools](screenshots/installer.png)

#### Flight plans

- A .pln or .lnmpln (Little Navmap) file is moved into the "Flight plans" folder (set in
  Settings > Download folders), and remembered in the Library (Kind: Flight plan) with its link.
  Hovering that link again shows it in green with where the plan is now, even after it was
  moved or renamed in the Flight plans window (or elsewhere in the flight plans folder).
- Right-click that link on the page, or the plan's Library entry, > **Show on map** (the plan
  selected in the Flight plans window) or **Show in Library**.
- A download with flight plans inside (a tour with its plans and a PDF, say): you're asked
  whether to copy that folder into the flight plans folder or one of its subfolders, under
  a name you can change.
- Unless "Keep downloaded files" is on (Settings > Download folders), the unpacked folder
  then goes to the Recycle Bin - so it's moved rather than copied.
- Right-click a finished flight plan download, or a scenery download with airports, > Show on
  map to see it in the Flight plans window.

#### A file you already downloaded

A .zip, .7z or .rar (or a flight plan) already on your PC is installed the same way:

- Drag it onto the app's window.
- Or right-click it in Explorer > **Install with Addon Downloader** (Windows 11: Show more
  options), or **Open with > Addon Downloader**.


### Addons Linker mode

- Addons go into your library folders instead of Community. Addons Linker finds them there.
- With several library folders, the app suggests a folder for a new addon: beside addons
  with similar folder names (same creator and kind), or else the library folder named for
  its type (airports, aircraft, liveries, utilities).
- Optional (Settings > Community folders): link each NEW addon into the Community folder,
  so it's in the sim right away without switching it on in Addons Linker. Updates never
  make a link. The install window lets you change this for one download.


### The Library

Library menu: every remembered addon, its version and folder.

![The addon library](screenshots/screenshot-library.png)

- **Type** is the addon's kind from its manifest (Scenery, Aircraft, Livery...). **ICAO** lists the
  airports a scenery addon adds, read from its scenery files the first time it's scanned
  (in the background) and again after an update. World-wide packs with hundreds of scenery
  files are skipped. Search finds addons by these too, e.g. KSEA.
- An ICAO in red: another addon adds the same airport at the same place (two sceneries of
  it). Hover it to see which. "Only show problems" (Filter) includes these.
- **Filter** (the funnel button beside the search box; pressed while something is filtered out):
  - **Kind:** tick the kinds to list (Addon, Installer, Archive, File, Flight plan). All are ticked at first.
  - **Show unlinked addons** (Addons Linker mode only, ticked at first): untick it to hide the
    addons that aren't linked into Community, so the list shows what's active in the sim.
  - **Only show problems:** missing folders, duplicates, and airports another addon adds too.
  - **Clear** ticks everything again.
- **Linked** (Addons Linker mode): tick or untick to link an addon into Community or remove its
  link. An addon installed in a Community folder itself shows a greyed tick: it's active, with
  no link to change.
- **SimObjects:** how many aircraft, helicopters, boats, vehicles and other objects the addon has
  (each folder in its SimObjects folder). Hover it for their names. The line at the top adds
  them up for the whole library, and in Addons Linker mode also says how many are active
  (linked into Community, or installed in it).
- **Search:** several words find entries with any of them, so a list of codes works; put
  "words in quotes" to find them together.
- Right-click an addon with airports > **Show flight plans:** the Flight plans window lists the
  plans that use any of its airports.
- Right-click an addon with airports > **Show on map:** the Flight plans map zoomed to them, their
  stars highlighted and the addon picked under Addon scenery.

  ![A scenery addon's airports on the map](screenshots/screenshot-library-map.png)

- **Rescan** any time (after moving addons around, say). The library is also rescanned quietly
  each time the app starts; the status bar says so only if something changed. In the Community
  folder only what's right there (each addon or link) is looked at, never inside. Downloaded
  flight plans moved outside the app (in Explorer, say) are found again in the flight plans
  folder, by their contents.
- The scan repairs Community links whose addon folder was moved, and says which ones.
- An addon folder found in more than one place shows as "Duplicate" (hover it to see where).
  Its link is never repaired, since there's no telling which copy is the right one.
- Moving addons to another folder from the Library also updates their Community links.
- Right-click an entry > **Paste link onto this entry:** copy an addon's page or download link
  first; the entry gets that link (asks before replacing one it has), so the addon's link shows
  green and its updates install in place.
- Right-click an entry > **Rename...** renames its folder on disk (an entry with several folders
  lists them). A Community link to it is pointed at the new name and renamed with it, since
  the sim knows an addon by that name. Beware: a renamed addon might not be swapped out for
  its update.
- The folder tree on the left starts from the Community folder, each library folder, and
  the flight plans, installers and download folders. Anything elsewhere is under
  "Other folders".
- The button at the far left (in the Flight plans window too) shows or hides the tree. In
  Community folder mode it starts hidden.
- Right-click a folder in the tree > **Move folder...** moves it, with everything in it, into
  another folder. Its entries follow, and Community links into it are updated.
- Drag a column header sideways to move the column. Widths and order are remembered.


### Optional: From your own browser

Right-click a link or page.

A small extension for Chrome, Edge and Firefox adds "Open in Addon Downloader" when you
right-click a link or a page. It opens here, in this app's browser (signed in as here): a
page opens, a download link downloads and installs as usual. Its toolbar button sends the
page you're on. Tools > Browser extension shows the steps and opens the extension's folder:
`%LocalAppData%\Programs\AddonDownloader\BrowserExtension`

- **Chrome or Edge:** open `chrome://extensions` (Edge: `edge://extensions`), turn on Developer
  mode switch, click Load unpacked and pick that folder. Keep the folder where it is.
- **Firefox:** install it from [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/addon-downloader-link/)
  (Add to Firefox).

The first time, the browser asks to open Addon Downloader: tick Always allow. The extension
sends nothing anywhere else.

It works through `addondownloader://` links, which the app registers in Windows for you (no
admin needed). Any such link opens a page here, from a web page, a shortcut or Run (Win+R):

    addondownloader://open?url=https://flightsim.to/file/...

If the app isn't running, it starts and opens the page.


## Flight Plan Manager

Library > Flight plans (Ctrl+Shift+F, or the globe button next to Library) lists every plan
in the flight plans folder and its subfolders (.pln, and Little Navmap .lnmpln unless a .pln
of the same name is beside it), and draws them on a world map (the map needs internet). The
map opens where you left it.

A plan saved as both .pln and .lnmpln shows once, as "name.pln / .lnmpln". Open in...
then lets you pick which file Little Navmap opens, and moving the plan takes both files.

![Flight plans on the map](screenshots/screenshot-flightplans.png)

### Finding plans

- **Search box:** matches titles, file and folder names, and airports, VORs and fixes anywhere
  on the route, not just the two ends. Several words show plans matching any of them
  (`KSEA KBFI`: plans with either); put "words in quotes" to find them together.
- **Search keywords** narrow the list down, and combine with each other and with words:
  `dep:KSPB` (departure), `dest:KSPB` (destination), `min:100` and `max:200` (length, in nm or km as
  set in Settings > Browser > Units), `tmin:60` and `tmax:120` (minutes, or `1:30`, at the Cruise
  TAS; ignored without one), and `type:vfr` or `type:ifr`.
  For example `dep:KSPB min:100 max:200`. An airport can also be part of its name
  (`dest:scappoose`); the same keyword twice means either (`dep:KSPB dep:KHIO`).

  ![Search with keywords](screenshots/screenshot-plan-search.png)

- **Folders on the left** (like the Library): pick one to see only the plans in it and its
  subfolders. "(in top level)" shows only the plans right in the flight plans folder. The
  button at the far left shows or hides the folders; hidden, the list shows every folder.
- **Filter** (the funnel right of the search): a window with each of these in a box of its own -
  Words, Departure and Destination (one or more airports), VFR and IFR, Distance and Time from / to.
  OK writes them into the search box; **Clear** empties them all. The funnel shows as pressed while
  a keyword or VFR / IFR only is narrowing the list.
- **Rescan** (F5) reads the folder again, for plans added from outside the app. Plans the
  app downloads, saves or moves show by themselves.
- **Duplicates** (below All plans): the plans that have a copy - same departure, destination and
  route, every point within about 1 nm, in any folder (title, file name and altitude don't
  matter). Each set of copies is listed together, with an empty line between sets.
- Click a column header to sort. The columns clicked before it (up to 3) decide the order
  within it.
- **Format:** which sim the .pln was saved for - MSFS 2024, MSFS 2020 or FSX/P3D (from the
  version written in the file) - or Little Navmap for its own format. Empty when the file
  doesn't say. Type "2024" in the search box to list only those.
- **Waypts** counts the waypoints between the airports ("DCT", direct, for a plan that goes straight
  from one airport to the other).
- **Stops** counts the airports between departure and destination.
- **Dist** is the plan's length, in nm or km (Settings > Browser > Units).
- **HH:MM:** the time for the plan's length at the **Cruise TAS** typed in the box at the top (kt
  or kph, remembered), in still air. Empty until a TAS is typed. A SimBrief import fills the
  box with that plan's cruise TAS.

### On the map

- Click a line to find its row; click a row to highlight its line. Where lines overlap,
  click again to pick the next one.
- Double-click a line, or a plan in the list, to zoom to that plan.
- Rest the pointer on a line for a second to see its plan.
- Right-click a line where plans lie on top of each other > **Plans with leg AYLA – AYWO**:
  every plan in the list that flies that leg between those two airports (either way). Select
  them all, or pick one by name.
- A selected plan shows its departure as a green dot, its destination red, airports it
  stops at as purple airport marks, VORs as blue hexagons, and named GPS waypoints (five
  letters, such as KONAN) as small purple triangles. Point at any of them to see its code.

### Selecting several plans

- Ctrl+click or Shift+click in the list, or Ctrl+click on the map.
- Ctrl+right-click adds a plan and opens the menu, so you can Select chain, then Ctrl+right-click
  another plan > Select chains to add its chain too.
- Hold Shift and drag a box on the map (blue): every line through it is selected.
- Hold Ctrl+Shift and drag (green box): only the lines wholly inside it are selected.
- Right-click > Zoom map to plans: zooms the map to all of them.
- To unselect: press Esc, or click an empty spot on the map.

### Right-click a plan

- **Zoom map to plan:** zooms the map to the selected plans.
- **Select chain:** also selects the plans that continue it - one departing where it arrives,
  one arriving where it departs, and so on both ways until none is left (a whole tour from
  one leg). A leg in the same folder wins; elsewhere the chain only goes on when exactly one
  plan fits.
- **Rename...** (or F2): renames the plan's file, and its .lnmpln with it.
- **Edit plan...:** opens the plan in the [Create/Import](#createimport)
  window, its route placed again (its own user points as positions), with its type, altitude,
  folder and file name.
  - Saved under the same name with a changed route, it asks: update the plan (the old version
    goes to the Recycle Bin) or save it as a new plan under the suggested name.
  - It's written for the simulator chosen in Settings; a Little Navmap .lnmpln beside it isn't
    changed.
  - A plan in another format (MSFS 2020 or 2024, FSX/P3D, Little Navmap) says so at the bottom.
    Edit plan, then Save, asks: convert it (a Little Navmap plan gets a .pln beside its
    .lnmpln) or save it as a new plan and keep this one.
- **Create plan KSEA > KPDX...:** right-click a line on the map, on a plan with stops at other
  airports: that leg as a new plan, in the [Create/Import](#createimport) window, with the
  plan's type and altitude, in its folder. **Include Next Stop in Plan** (at the top of that
  window) adds the plan's next leg, so the stop is kept; click again for the one after. See
  [Splitting and joining plans](#splitting-and-joining-plans).
- **Delete** (or the Del key): moves the selected plans to the Recycle Bin, with Little Navmap's
  .lnmpln beside them (after asking).
- **Move to:** move the selected plans into another subfolder (or any folder). You can also
  drag them onto a folder on the left.
- **Open in...:** a small window. At the top, pick Full plan or one leg (a plan with stops at
  other airports: KSPB > KEUG > KHIO offers Full plan, KSPB > KEUG and KEUG > KHIO). Then
  tick where it goes - the ticks are remembered for next time - and click Open (Clear
  checkboxes unticks them all):

  | Target | What it does |
  |---|---|
  | Little Navmap | Opens the file (found automatically; if not, you're asked where `littlenavmap.exe` is). For a .pln / .lnmpln pair, pick which. |
  | MSFS 2024 | Loads the plan into the sim: the aircraft's GPS / FMS, the EFB and ATC (see [Sending a plan to MSFS 2024](#sending-a-plan-to-msfs-2024) below). Needs a flight loaded. |
  | Navigraph Charts | Makes a flight in Navigraph Charts from the route. |
  | NB21 Logger | Makes the plan the soaring task NB21 Logger logs your flight against (scored in the IGC file). Starts the logger if it isn't running (found automatically; if not, you're asked where `NB21_logger.exe` is, or set it in Settings > Apps). Get NB21 Logger from [xp-soaring.github.io/logging](https://xp-soaring.github.io/logging/index.html). |
  | PMS50 GTN 750 | Puts the plan in the GTN's own plan file (`pms50-instrument-gtn750\fpl\gtn750\fpl.pln`). |
  | Raven | Puts the plan in Raven's Preflight (SayIntentions.AI), with its aircraft, altitude and alternate (connect first: see [Raven import](#raven-import)). |
  | SimBrief | Opens SimBrief's planner (web browser) with the airports, route, aircraft type and altitude filled in. |
  | SkyVector | Opens skyvector.com (web browser) with the route drawn on its chart. |

  A place that can't take the plan is greyed out with the reason, such as (not installed).
  A Little Navmap plan without a .pln beside it is converted to a .pln on the way to MSFS 2024,
  NB21 Logger and the GTN, which read only that (with its own positions; the file isn't
  changed). A leg sent to the sim, the GTN or Little Navmap is written as a .pln
  of its own. SimBrief, SkyVector and Navigraph get the route as airport, navaid and fix
  names, so waypoints you made yourself in a planner are left out. SimBrief and SkyVector
  open in your default browser, or in this one (Settings > Browser > Open app links in).

  ![One plan opened in SimBrief, SkyVector, Little Navmap, Navigraph Charts and MSFS 2024 at once](screenshots/open-in-everywhere.png)

- **Show ... in addon library:** shows the Library with the addons that add the plan's airports.
  Right-click an airport mark on the map to look up just that airport.
- **Copy route string:** the plan as an ATC-style route, e.g.
  `EGKB/21 KONAN CIV SPA ... BEGLA KUVE2U LZIB/22`.
  Runways, SID, airways and STAR as the plan has them. A STAR's entry fix is included only
  when the plan lists it. A plan with stops offers the full plan and then each leg.
- **Merge...** (several selected, after Select chain, say): one plan with every point of them, in
  chain order, opened in Create/Import to save. Warns where they don't connect. See
  [Splitting and joining plans](#splitting-and-joining-plans).
- **Folder color:** the color of that folder's lines.
- **Show in Explorer** and **Copy file path** (several selected: all their paths).

### Right-click a folder

- **Open folder** in Explorer.
- **Move folder...** moves the whole folder somewhere else.
- **Color of ...** / **Automatic color:** the color of a top-level folder's lines (subfolders
  share their top folder's color).

### Addon scenery

Below the folders, the airports your scenery addons add (from the Library) show as gold stars
on the map. Tick or untick an addon (or a group) to show or hide its stars; world-wide packs
start unticked. Click an addon to highlight its stars, double-click to go there. Right-click >
Show in addon library or Show on map. The divider between folders and Addon scenery can be
dragged.

### Create/Import

The button, or Ctrl+N. A route string on the clipboard is filled in for you, or click
**SimBrief import...** in the window for your latest SimBrief plan.

- Paste a route string such as `EGKB/21 KONAN CIV SPA ... BEGLA KUVEX KUVE2U LZIB/22` and save
  it as a .pln, in the folder picked on the left (or another).
- **Save in** lists the flight plans folder and the last 10 folders you saved plans in.
  **Browse...** picks any other folder.
- Each name is placed with Little Navmap's navigation database (Navigraph's if you have it).
  A name found in several places is taken nearest the point before it. Airways are filled in
  with every fix along them.
- Runways, SID and STAR are written by name for the sim to build. The plan is written for the
  simulator chosen in Settings (MSFS 2020 or 2024).
- The window lists every point it placed, and anything it couldn't find (left out), with what
  to try: an airport from an addon scenery may need downloading, installing or enabling / linking
  (then Load Scenery Library in Little Navmap); fixes and airways need Little Navmap's navigation
  data up to date. The map
  beside the list shows the route as you type, zoomed to fit it, with the same map style,
  overlay, projection, line colors and radar as the Flight plans map. Point at a row, or
  select rows, to ring those points on the map.
- Drag points in the list up or down to change their order. Drag an airport to the top or
  bottom to make it the departure or destination (the first and last must be airports); the
  old one becomes a point on the way. Each airport keeps its runway; a SID or STAR goes when
  its airport is no longer at that end. A moved point is flown to direct, not along its
  airway. Editing the route text places it again from the text.
- **Invert route:** flies it the other way. The airports swap (each keeps its runway), the points
  and airways go in reverse; a SID or STAR is left out, as procedures don't fly backwards.
- **The suggested file name:** "Name includes" Airport names ("Scappoose (KSPB)" or "KSPB") and
  Route (the named points in between, "via BTG UBG"). Clicking either makes the name follow
  the route again after it was typed. So does a change of departure or destination (Invert
  too), even for a plan being edited.
- **Don't Save, Open in...:** sends the plan as it is to Open in... (see [Flight Plan Manager](#flight-plan-manager)): MSFS 2024,
  SimBrief, the GTN, NB21 Logger and the rest, without saving it to your plans folder. A temporary .pln is
  used, and the window stays open, so you can change the route and send it again, or save it.
- IFR/VFR, cruise altitude, the name choices and the file name prefix are remembered for next
  time. The prefix (a tour's name, say) goes in front of the file name, so a series of plans
  sorts together.
- **Tags...** the plan's extra details (aircraft, airline, callsign, alternate...), kept in its
  description as `aircraft_icao:B36T airline:DAL`. Imports fill them in; click an empty tag cell
  for the usual ones. The luggage tag beside the button is yellow when the plan has tags.
- Needs Little Navmap for fixes, VORs and airways. Without it, only airports can be placed.

![A new plan from a route string](screenshots/screenshot-plan-from-route.png)

### SimBrief import

**SimBrief import...** in the Create/Import window lists your SimBrief plans: the latest OFP on
top, then your Dispatch History. Pick one and it's placed with SimBrief's own positions (Little
Navmap isn't needed), ready to save. Exists ticks the plans you already have.

- Sign in once at Settings > Apps > SimBrief > **Sign in...** (in the app's browser) for the
  Dispatch History. Not signed in, you get only the latest plan, by your username or Pilot ID.

### Raven import

SayIntentions.AI's Raven. Turn it on and Connect at
Settings > SayIntentions.AI. **Raven import...** in Create/Import lists the routes in Raven
Cloud now (Preflight, Active, Filed), then your logbook flights.

### Splitting and joining plans

For group flight organisers turning one route into a series of legs, or the other way round.

- **Split a long plan:** right-click a line between two stops > **Create plan KSEA > KPDX...**
  makes that leg its own plan. **Include Next Stop in Plan** stretches it to the next stop, for
  legs of two stops or more; the distance and estimated time (at the Cruise TAS) at the bottom
  update with each stop added, to size the legs. Save each, a prefix (the event's name) keeps
  them together.
- **Join legs:** select one leg, right-click > **Select chain** finds the rest of the tour
  (Ctrl+right-click another plan > Select chains to add more). Then **Merge...** makes one
  plan with every point, in order. Gaps between legs are listed first.

### One leg at a time

SimBrief, Navigraph, SkyVector and most EFBs plan one flight: one departure, one destination.
A plan with stops (KSPB > KEUG > KHIO) can't go to them whole, so Open in... offers each leg
(KSPB > KEUG, KEUG > KHIO) to send on its own; Create plan from leg saves one as a plan.

### Map menu

The Map button.

- **Map style:** OpenStreetMap, OpenTopoMap, Esri and Stadia need no key. CARTO, Thunderforest
  and MapTiler need a free API key (Map > API keys). Until a CARTO key is entered, the map
  shows Esri Topographic.
- **openAIP aviation overlay:** airspaces and airports (free key). Heights and runway lengths
  on its labels are in feet with Settings > Browser > Units on nm / kt (openAIP gives metres).
- **Weather radar** (RainViewer): rain and snow from weather radars over the map, the newest
  picture, looked for again every 10 minutes. The opacity slider under it sets how strong
  it shows (0% = not seen, 100% = solid). No key needed; free for personal use. Sharp up
  to about country size, softer when zoomed in closer.
- **SIGMETs / AIRMETs:** thunderstorms, turbulence, icing, volcanic ash and more, worldwide,
  as colored areas (AIRMETs dashed). Hover for the hazard, levels and valid times.
- **METARs** (flight category): reporting airports as dots, green VFR, blue MVFR, red IFR,
  magenta LIFR. Hover for the METAR. Fewer are shown when zoomed far out.
- **Winds aloft:** wind barbs at a flight level you pick (FL050 to FL390), from the GFS
  weather model. Hover for direction, speed and temperature.

  SIGMETs and METARs come from aviationweather.gov, winds from Open-Meteo; all free, no
  key, refreshed every 10 minutes and when the map moves. For flight sim use, not for
  real-world flying.
- **Projection:** Flat or Globe. Long routes follow the earth's curve (great circles).
- **Plan lines:** color by top-level folder (the color also shows beside the folder name;
  deeper subfolders share their top folder's color), or by type (VFR, IFR). This menu
  also sets those colors, the selected plan's color and the line width.

### Your aircraft

While MSFS (2020 or 2024) is running a flight, a small white plane shows where your aircraft
is and which way it's heading, updated every 30 seconds (through SimConnect). "Center on"
at the right end of the top bar moves the map to it. Without the sim, or at its main menu,
the plane is hidden and the button is greyed out. A sim that restarts is found again by
itself.

Settings > Apps > MSFS > "Enable SimConnect" turns this off: no plane, no Center on, and the app
doesn't connect to the sim. Open in MSFS 2024 isn't affected (it uses the sim bridge).

### Sending a plan to MSFS 2024

Open in... > MSFS 2024 hands the plan (or one leg of it) to the aircraft's avionics, the EFB
and ATC, in MSFS 2024 with a flight loaded. The sim only takes plans this way from inside
itself, so it uses the "sim bridge": a small package (`smitty-addondownloader-simbridge`)
that setup puts in the program's folder and links into the 2024 Community
folder. The sim loads it when it starts. It runs in the background of the EFB with nothing
on screen, and only talks to this app on this PC (localhost port 48713). Settings > Apps > MSFS >
"Link the sim bridge" shows whether it's linked; untick it to remove the link (the package
stays in the program's folder), tick it to link it again. Open in... > MSFS 2024
offers to link it when it isn't.

**Waypoint names:** the plan's own waypoints (WP1, Cannes, ...) keep their names in the EFB.
The sim's Garmin units throw them away and number them FPL000, FPL001 and so on; the app
can't change that. A community patch, "Garmin v2 - Named user waypoints"
(`zz-wt-named-user-waypoints`), makes them keep the names:
https://devsupport.flightsimulator.com/t/msfs-2024-garmin-avionics-replace-named-user-waypoints-with-fplnnn/18837

- GNS 430 / 530 (v2), and the G1000 (v2) per the patch's author: the names show, cut to
  5 letters and digits (Cannes7 > CANNE). A name already used in the plan, or one that
  can't be made into an ident, still gets an FPL number.
- G3000: not covered by the patch (it has its own copy of the Garmin code), so it keeps
  the sim's behaviour (not tested here).
- PMS50 GTN 750: not changed; it reads the sim's older ATC plan, with FPL numbers, or you
  can send directly to the GTN750's flight plan folder and import that.

The community patch replaces the GNS's whole Garmin library file, so don't use it together with
CCM's GNS mod (`zz-wt-gns-tweaks`), which replaces the same file: only one of them would
work, and the GNS would lose the other's changes.

### Plans that only name their airports

Some plans name just their two airports, with no waypoints in between (Little Navmap can
save them like that). They're drawn as a straight line between the two airports, with
"DCT" in the Waypts column. The airports are looked up in your addons first (an addon
can add an airport the sim doesn't have, such as a historical field, and when two addons
share a code the one nearest the route is taken), then in Little Navmap's database if
it's installed, then in a built-in airport list (OurAirports).


## Handy to know

### Downloads

- Right-click a finished download in the Downloads list to install it again, or as a new
  version beside the old one, or **Show in Library** to see its entry. The list keeps the
  last 3 days of downloads.
- Right-click a download link on a page > **Download as a new version (keep the installed
  one)**: installs it beside the version you have instead of replacing it. A link to something
  you already have also offers **Show in Library**, and **Show on map** for a flight plan or a
  scenery with airports.
- Right-click a download in progress to pause, resume or cancel it. A cancelled or failed
  download (or one paused when the app was closed) can be downloaded again from the start.
- A finished install flashes green; errors show in red, skipped and cancelled downloads in
  grey.
- Tools > Download history (Ctrl+H): every download ever made, with its date and result.
- Closing the app while something is downloading or installing asks first.

![Every download, remembered](screenshots/screenshot-history.png)

### Other

- Replaced versions go to the Recycle Bin (or are zipped in place), never deleted outright.
- Tools > Ad blocker settings: fine-tune or switch off the ad blocker per site.
- Settings > Browser > Clear site data: a site that won't open or sign in can be started afresh. This
  removes its cookies, cache and stored data in this browser (you sign in there again); other sites keep theirs.
- Links the app opens itself (SimBrief, SkyVector, Ko-fi, credits) go to your default
  browser, or to this one: Settings > Browser > Open app links in. Links clicked on a page
  always stay in this browser.
- Help > Support the developer opens the Ko-fi page (https://ko-fi.com/smitty97). Donating
  is optional, and donors don't need a Ko-fi account.
- Tools > Reset window positions puts all windows and the Library and Flight plans columns
  back to the start.
- Help > About shows the version and build number, and what the app is made with.


## Where things are

### `%LocalAppData%\Programs\AddonDownloader` (the program)

| File or folder | What it is |
|---|---|
| `AddonDownloader.exe` | the app |
| `Uninstall.exe` | removes it (also in Windows Settings > Apps > Installed apps) |
| `README.txt` | this read me (also Help > Read me) |
| `WebView2\` | the browser profile (sign-ins, cookies, cache) |
| `Extensions\` | the ad blocker |
| `SimConnect.dll` | talks to the sim (your aircraft on the flight plans map) |
| `SimBridge\` | the sim bridge (`smitty-addondownloader-simbridge`), linked into MSFS 2024's Community folder for Open in MSFS 2024 |
| `BrowserExtension\` | the browser extension, for Load unpacked (see [From your own browser](#optional-from-your-own-browser)) |

### `%AppData%\AddonDownloader` (your own files)

| File | What it is |
|---|---|
| `settings.xml` | your settings |
| `addons.xml` | the remembered addons and their folders |
| `bookmarks.xml` | your bookmarks |
| `download-history.xml` | every download, its date and what happened to it |
| `log.txt` | this week's log, useful when something goes wrong |
| `log-yyyyMMdd.zip` | earlier weeks' logs (named by the week's first day) |

### Registry

| Key | What it holds |
|---|---|
| `HKEY_CURRENT_USER\Software\AddonDownloader` | window sizes and positions, the Library and Flight plans columns, whether the folder trees show, and where the flight plans map was left |
| `HKEY_CURRENT_USER\Software\Classes\addondownloader` | the `addondownloader://` links |
| `HKEY_CURRENT_USER\Software\Classes\SystemFileAssociations\.zip` (.7z, .rar), `AddonDownloader.Archive` | Explorer's Install with / Open with Addon Downloader |

### Backup and uninstall

File > Backup data folder zips the `%AppData%\AddonDownloader` files into your Downloads
folder as `<username>-addonsdownloader-data-<date>-<time>.zip`, to send along when reporting
a problem. The zip leaves out your map API keys and the .bak copies.

Uninstalling never touches your installed addons. It removes the program, the ad blocker,
the sim bridge and its link, the browser extension's folder, the `addondownloader://` links
and the Explorer menu entries
(remove the extension from your browser yourself). It asks whether to keep your settings,
remembered addons and browser sign-ins for a later reinstall: keep them, and
`%AppData%\AddonDownloader` and the browser profile (`WebView2\`) stay; otherwise both go.


## Support

The app is free. If it saves you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/smitty97).
It's optional, and you don't need a Ko-fi account: pay by card or PayPal.


## Credits

| What | By |
|---|---|
| Ad blocking | uBlock Origin Lite, by Raymond Hill and contributors (GPLv3) - https://github.com/uBlockOrigin/uBOL-home |
| Browser engine | Microsoft Edge WebView2 |
| Archives | SharpCompress (MIT) - zip, 7z, rar - https://github.com/adamhathcock/sharpcompress |
| Flight plans map | MapLibre GL JS (BSD-3), https://maplibre.org |
| Map data | (c) OpenStreetMap contributors (ODbL). Map styles from OpenTopoMap, Esri, Stadia Maps, OpenMapTiles, CARTO, Thunderforest and MapTiler, credited on the map. |
| Aviation overlay | openAIP, https://www.openaip.net |
| Weather radar | RainViewer, https://www.rainviewer.com |
| Aviation weather | NOAA Aviation Weather Center, https://aviationweather.gov |
| Winds aloft | Open-Meteo.com (CC BY 4.0), https://open-meteo.com |
| Airport list | OurAirports (public domain), https://ourairports.com/data/. When installed, Little Navmap's airport and navigation data is used (Little Navmap by Alexander Barthel, GPLv3). |

By smitty.
