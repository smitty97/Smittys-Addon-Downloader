![Smitty's Addon Downloader & Flight Plan Manager](screenshots/splash2.png)

# Smitty's Addon Downloader

A web browser for **Microsoft Flight Simulator 2020 and 2024** addons. Download an addon from
flightsim.to, Hangar Addons or any other site, and it is unpacked and installed into the right
folder for you. Updates go where the old version is.

**[⬇ Download the latest version](../../releases/latest)** · [☕ Support it on Ko-fi](https://ko-fi.com/smitty97)

## Contents

- [Why use it instead of a regular browser](#why-use-it-instead-of-a-regular-browser)
- [Installing](#installing)
- [Getting started](#getting-started)
- [What happens to a download](#what-happens-to-a-download)
- [Flight plans window](#flight-plans-window)
- [Addons Linker mode](#addons-linker-mode)
- [The Library](#the-library)
- [Handy to know](#handy-to-know)
- [Where things are](#where-things-are)
- [Support](#support)
- [Credits](#credits)

## Why use it instead of a regular browser

- Installs the right addon folder straight from the download: no manual unzipping.
- Updates go where the old version lives, without asking.
- Old versions go to the Recycle Bin, so the sim never loads both. Or turn on **Zip the old addon if
  no download is found in the downloads folder** (Settings > Download folders): an old version whose
  download you no longer have is kept as `addon-name-20251027.zip` right where it was (the download
  date, or else the folder's modified date).
- Handles version numbers in folder names: replace the old one or keep both.
- Scans your library so existing addons update in place.
- Works with Addons Linker and can make Community links.
- Hovering a link shows whether you have that addon and where.
- Built-in ad blocker, kept logins and addon-site bookmarks.
- Keeps your flight plans in one folder and shows them all on a map or globe, with your aircraft
  on it while the sim is running.

## Installing

1. Download `AddonDownloader-Setup-<version>.zip` from [Releases](../../releases/latest).
2. Unzip it (right-click > **Extract All...**), or just open the zip.
3. Run the setup program in it (`AddonDownloader-Setup-<version>.exe`).
   - No administrator rights needed: it installs for your Windows account only.
   - The program goes into `%LocalAppData%\Programs\AddonDownloader`, with Start menu and desktop shortcuts
     if you want them. Your settings, library and bookmarks are kept separately, in `%AppData%\AddonDownloader`
     (see [Where things are](#where-things-are)).
   - It also puts the [sim bridge](#sending-a-plan-to-msfs-2024) (for Open in MSFS 2024) in the program's
     folder and, unless you untick it, links it into MSFS 2024's Community folder. Uninstalling removes both.
4. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**.
   The setup isn't signed with a paid certificate, so SmartScreen doesn't know it yet.
5. On first start the read me opens in the app (find it again in **Help > Read me**), with Settings beside it.
   See [Getting started](#getting-started).

| | |
|---|---|
| **Updating** | Run the newer setup the same way. Settings, remembered addons and bookmarks are kept. If the app is running, setup offers to close it. Version 0.9.4 and earlier kept the program in `%AppData%\AddonDownloader` and the browser profile, ad blocker and sim bridge in `%LocalAppData%\AddonDownloader`; 0.9.5 moves them all into the program's folder (sign-ins kept) and points your shortcuts and taskbar pins at it. |
| **Removing** | Windows Settings > Apps > Installed apps > Addon Downloader > Uninstall. |
| **Needs** | Windows 10 or 11, 64-bit, and the Microsoft Edge WebView2 runtime (part of Windows 11 and current Windows 10; if missing, get it from [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/)). |

## Getting started

1. On first start, Settings opens (later: **Tools > Settings**). It has four tabs:

   | | |
   |---|---|
   | **Community folders** | Where your addons go: straight into the Community folder of MSFS 2020 or 2024 (found automatically), or into one or more Addons Linker library folders. |
   | **Download folders** | The download folder, the **Installers & tools** folder and the **Flight plans** folder, and what happens to old versions and downloaded files. |
   | **Browser** | Home page, ad blocker, where the app's own links open, and the theme. |
   | **MSFS** | SimConnect (your aircraft on the flight plans map, Open in MSFS 2024) and the sim bridge's link into MSFS 2024's Community folder. |
2. Your addon folders are scanned, and every addon found is remembered with its folder.
   From now on, an update of one of them is installed into the same place.
3. Sign in to your addon's download site in the browser and download as usual.
   The example bookmarks for flightsim.to and Hangar Addons go straight to your downloads that have updates.

A new addon opens a small window asking where to put it (a suggestion is filled in).
An update of an addon you already have goes straight back to its folder.

![A new addon: pick the folder it goes in](screenshots/new-addon.png)

## What happens to a download

### Addons

- An MSFS addon is a folder with both `layout.json` and `manifest.json` in it. It is found even
  when wrapped in other folders with manuals or extras.
- An archive with builds for 2020 and 2024: the one for your simulator is picked.
- An archive with several addons: you're asked which to install (and, in Addons Linker mode,
  which to link into Community).
- Manuals and other files packed beside the addon go to the download folder, in a folder named
  after the archive. A message says where.

![Several addons in one download](screenshots/screenshot-install-dialog.png)

![Pick which addons to install and link](screenshots/multiple-addons.png)

### Installers and tools

- An archive with no addon in it is unpacked into the **Installers & tools** folder (set in
  Settings > Download folders) without asking.
- If there's an installer inside (`.msi` / `.exe`), you're asked whether to run it.
- Installers downloaded on their own are saved there too, and you're asked whether to run them.

![An installer is saved to Installers & tools](screenshots/installer.png)

### Flight plans

- A `.pln` or Little Navmap `.lnmpln` file is moved into the **Flight plans** folder (set in Settings > Download folders). Nothing else.
- A download with flight plans inside (a tour with its plans and a PDF, say): you're asked
  whether to copy that folder into the flight plans folder or one of its subfolders, under a
  name you can change.
- Unless **Keep downloaded files** is on (Settings > Download folders), the unpacked folder then goes
  to the Recycle Bin, so it's moved rather than copied.
- Right-click a finished flight plan download, or a scenery download with airports, > **Show on map**
  to see it in the Flight plans window.

## Flight plans window

**Library > Flight plans** (Ctrl+Shift+F, or the globe button next to Library) lists every plan in the
flight plans folder and its subfolders (`.pln`, and Little Navmap `.lnmpln` unless a `.pln` of the same
name is beside it), and draws them on a world map (the map needs internet). The map opens where you
left it.

A plan saved as both `.pln` and `.lnmpln` shows once, as `name.pln / .lnmpln`. **Open in...**
then lets you pick which file Little Navmap opens, and moving the plan takes both files.

![Flight plans on the map](screenshots/screenshot-flightplans.png)

### Finding plans

- **Search box:** matches titles, file and folder names, and airports, VORs and fixes anywhere
  on the route, not just the two ends. Several words show plans matching any of them
  (`KSEA KBFI`: plans with either); put `"words in quotes"` to find them together.
- **Keywords** narrow the list down and combine with each other and with words:
  `dep:KSPB` (departure), `dest:KSPB` (destination), `min:100` and `max:200` (length in nm).
  For example `dep:KSPB min:100 max:200`. An airport can also be part of its name
  (`dest:scappoose`); the same keyword twice means either (`dep:KSPB dep:KHIO`).

![Search with keywords](screenshots/screenshot-plan-search.png)

- **Folders on the left** (like the Library): pick one to see only the plans in it and its
  subfolders. *(in top level)* shows only the plans right in the flight plans folder.
- Click a column header to sort. The columns clicked before it (up to 3) decide the order
  within it.
- **Waypts** counts the waypoints between the airports ("direct" for a plan that goes straight
  from one airport to the other). **Stops** counts the airports between departure and destination.

### On the map

- Click a line to find its row; click a row to highlight its line. Where lines overlap, click
  again to pick the next one.
- Double-click a line, or a plan in the list, to zoom to that plan.
- Rest the pointer on a line for a second to see its plan.
- A selected plan shows its departure as a green dot, its destination red, airports it stops at
  as purple airport marks, and VORs as blue hexagons. Point at any of them to see its code.
- Right-click a line where plans lie on top of each other > **Plans with leg AYLA – AYWO**:
  every plan in the list that flies that leg between those two airports (either way). Select
  them all, or pick one.

### Selecting several plans

- Ctrl+click or Shift+click in the list, or Ctrl+click on the map.
- Hold **Shift** and drag a box on the map (blue): every line through it is selected.
- Hold **Ctrl+Shift** and drag (green box): only the lines wholly inside it are selected.
- Right-click > **Zoom map to plans:** zooms the map to the selected plans.
- To unselect: press Esc, or click an empty spot on the map.

### Right-click a plan

- **Select chain:** also selects the plans that continue it: one departing where it arrives, one
  arriving where it departs, and so on both ways until none is left (a whole tour from one leg).
  A leg in the same folder wins; elsewhere the chain only goes on when exactly one plan fits.
- **Move to:** move the selected plans into another subfolder (or any folder). You can also drag
  them onto a folder on the left.
- **Open in...:** a small window. At the top, pick **Full plan** or one leg (a plan with stops at
  other airports: KSPB > KEUG > KHIO offers Full plan, KSPB > KEUG and KEUG > KHIO). Then tick where it
  goes (the ticks are remembered for next time) and click **Open**:

  | | |
  |---|---|
  | MSFS 2024 | Loads the plan into the sim: the aircraft's GPS / FMS, the EFB and ATC (see [Sending a plan to MSFS 2024](#sending-a-plan-to-msfs-2024)). Needs a `.pln` and a flight loaded. |
  | PMS50 GTN 750 | Puts the plan in the GTN's own plan file (`pms50-instrument-gtn750\fpl\gtn750\fpl.pln`). |
  | Little Navmap | Opens the file (found automatically; if not, you're asked where `littlenavmap.exe` is). For a `.pln` / `.lnmpln` pair, pick which. |
  | Navigraph Charts | Makes a flight in Navigraph Charts from the route. |
  | SimBrief | Opens SimBrief's planner in your web browser (or this one: Settings > Browser) with the airports and route filled in. |
  | SkyVector | Opens skyvector.com in your web browser (or this one: Settings > Browser) with the route drawn on its chart. |

  A place that can't take the plan is greyed out with the reason, such as "(not installed)" or
  "(needs a .pln)". A leg sent to the sim, the GTN or Little Navmap is written as a `.pln` of its own.
  SimBrief, SkyVector and Navigraph get the route as airport, navaid and fix names, so waypoints you
  made yourself in a planner are left out.

  ![One plan opened in SimBrief, SkyVector, Little Navmap, Navigraph Charts and MSFS 2024 at once](screenshots/open-in-everywhere.png)
- **Show ... in addon library:** shows the Library with the addons that add the plan's airports.
  Right-click an airport mark on the map to look up just that airport.
- **Copy route string:** the plan as an ATC-style route, e.g.
  `EGKB/21 KONAN CIV SPA ... BEGLA KUVE2U LZIB/22`.
  Runways, SID, airways and STAR as the plan has them. A STAR's entry fix is included only when
  the plan lists it. A plan with stops offers the full plan and then each leg.
- **Folder color:** the color of that folder's lines.

Right-click a folder > **Move folder...** moves the whole folder somewhere else.

### New plan from route string (button, or Ctrl+N)

- Paste a route string such as `EGKB/21 KONAN CIV SPA ... BEGLA KUVEX KUVE2U LZIB/22` and save it
  as a `.pln`, in the folder picked on the left (or another).
- Each name is placed with Little Navmap's navigation database (Navigraph's if you have it).
  A name found in several places is taken nearest the point before it. Airways are filled in
  with every fix along them.
- Runways, SID and STAR are written by name for the sim to build. The plan is written for the
  simulator chosen in Settings (MSFS 2020 or 2024).
- The window lists every point it placed, and anything it couldn't find (left out).
- IFR/VFR, cruise altitude and the file name prefix are remembered for next time. The prefix
  (a tour's name, say) goes in front of the file name, so a series of plans sorts together.
- Needs Little Navmap for fixes, VORs and airways. Without it, only airports can be placed.

![A new plan from a route string](screenshots/screenshot-plan-from-route.png)

### Map menu (the Map button)

- **Map style:** OpenStreetMap, OpenTopoMap, Esri and Stadia need no key. CARTO, Thunderforest
  and MapTiler need a free API key (Map > API keys). Until a CARTO key is entered, the map shows
  Esri Topographic.
- **openAIP aviation overlay:** airspaces and airports (free key).
- **Projection:** Flat or Globe. Long routes follow the earth's curve (great circles).
- **Plan lines:** color by top-level folder (the color also shows beside the folder name; deeper
  subfolders share their top folder's color), or by type (VFR, IFR). This menu also sets those
  colors, the selected plan's color and the line width.

### Your aircraft

While MSFS (2020 or 2024) is running a flight, a small white plane shows where your aircraft is and
which way it's heading, updated every 30 seconds (through SimConnect). **Center on ✈** at the right
end of the top bar moves the map to it. Without the sim, or at its main menu, the plane is hidden and the button is
greyed out. A sim that restarts is found again by itself. **Settings > MSFS > Enable SimConnect**
turns this off: no plane, no button, no Open in MSFS 2024, and the app never connects to the sim.

### Sending a plan to MSFS 2024

**Open in... > MSFS 2024** hands the plan (or one leg of it) to the aircraft's avionics, the EFB and ATC,
in MSFS 2024 with a flight loaded. The sim only takes plans this way from inside itself, so it uses
the **sim bridge**: a small package (`smitty-addondownloader-simbridge`) that setup puts in the
program's folder and links into the 2024 Community folder. The sim loads it when it starts. It runs in
the background of the EFB with nothing on screen, and only talks to this app on this PC (localhost
port 48713). **Settings > MSFS > Link the sim bridge** shows whether it's linked; untick it to remove
the link (the package stays in the program's folder), tick it to link it again. **Open in... > MSFS
2024** offers to link it when it isn't.

**Waypoint names.** The plan's own waypoints (WP1, Cannes, ...) keep their names in the EFB. The sim's
Garmin units throw them away and number them FPL000, FPL001 and so on; the app can't change that. A
community patch, [Garmin v2 - Named user waypoints](https://devsupport.flightsimulator.com/t/msfs-2024-garmin-avionics-replace-named-user-waypoints-with-fplnnn/18837)
(`zz-wt-named-user-waypoints`), makes them keep the names:

| | |
|---|---|
| GNS 430 / 530 (v2), G1000 (v2) | The names show (tested on the GNS 530; the G1000 per the patch's author), cut to 5 letters and digits (Cannes7 > CANNE). A name already used in the plan, or one that can't be made into an ident, still gets an FPL number. |
| G3000 | Not covered by the patch (it has its own copy of the Garmin code), so it keeps the sim's behaviour (not tested here). |
| PMS50 GTN 750 | Not changed: it reads the sim's older ATC plan, with FPL numbers. |

> The patch replaces the GNS's whole Garmin library file, so **don't use it together with CCM's GNS mod
> (`zz-wt-gns-tweaks`)**, which replaces the same file: only one of them would work, and the GNS would
> lose the other's changes.

### Plans that only name their airports

Some plans name just their two airports, with no waypoints in between (Little Navmap can save them
like that). They're drawn as a straight line between the two airports, with "direct" in the Waypts
column. The airports are looked up in your addons first (an addon can add an airport the sim doesn't
have, such as a historical field, and when two addons share a code the one nearest the route is
taken), then in Little Navmap's database if it's installed, then in a built-in airport list
(OurAirports).

## Addons Linker mode

- Addons go into your library folders instead of Community. Addons Linker finds them there.
- With several library folders, the app suggests a folder for a new addon: beside addons with
  similar folder names (same creator and kind), or else the library folder named for its type
  (airports, aircraft, liveries, utilities).
- Optional (Settings > Community folders): link each **new** addon into the Community folder, so
  it's in the sim right away without switching it on in Addons Linker. Updates never make a link. The install window
  lets you change this for one download.

## The Library

**Library** menu: every remembered addon, its version and folder.

![The addon library](screenshots/screenshot-library.png)

- **Type** is the addon's kind from its manifest (Scenery, Aircraft, Livery...). **ICAO** lists
  the airports a scenery addon adds, read from its scenery files the first time it's scanned (in
  the background) and again after an update. World-wide packs with hundreds of scenery files are
  skipped. Search finds addons by these too, e.g. `KSEA`.
- An ICAO in red: another addon adds the same airport at the same place (two sceneries of it).
  Hover it to see which. **Only show problems** includes these.
- Search: several words find entries with any of them, so a list of codes works; put
  `"words in quotes"` to find them together.
- Right-click an addon with airports > **Show flight plans:** the Flight plans window lists the
  plans that use any of its airports.
- Right-click an addon with airports > **Show on map:** the Flight plans map zoomed to them, their
  stars highlighted, with the addon picked under Addon scenery.

![A scenery addon's airports on the map](screenshots/screenshot-library-map.png)
- **Rescan** (F5) any time (after moving addons around, say). The library is also rescanned
  quietly each time the app starts; the status bar says so only if something changed.
- The scan repairs Community links whose addon folder was moved, and says which ones.
- An addon folder found in more than one place shows as **Duplicate** (hover it to see where).
  Its link is never repaired, since there's no telling which copy is the right one.
- Moving addons to another folder from the Library also updates their Community links.
- The folder tree on the left starts from the Community folder, each library folder, and the
  flight plans, installers and download folders. Anything elsewhere is under *Other folders*.
- The button at the far left (in the Flight plans window too) shows or hides the tree. In
  Community folder mode it starts hidden.
- Right-click a folder in the tree > **Move folder...** moves it, with everything in it, into
  another folder. Its entries follow, and Community links into it are updated.
- Drag a column header sideways to move the column. Widths and order are remembered.

## Handy to know

### Downloads

- Right-click a finished download in the Downloads list to install it again, or as a new version
  beside the old one, or **Show in Library** to see its entry. The list keeps the last 3 days of downloads.
- Right-click a download in progress to pause, resume or cancel it. A cancelled or failed
  download (or one paused when the app was closed) can be downloaded again from the start.
- A finished install flashes green; errors show in red, skipped and cancelled downloads in grey.
- **Tools > Download history** (Ctrl+H): every download ever made, with its date and result.
- Closing the app while something is downloading or installing asks first.

![Every download, remembered](screenshots/screenshot-history.png)

### Other

- Replaced versions go to the Recycle Bin (or are zipped in place), never deleted outright.
- **Tools > Ad blocker settings:** fine-tune or switch off the ad blocker per site.
- **Settings > Browser > Clear site data:** a site that won't open or sign in can be started afresh. This
  removes its cookies, cache and stored data in this browser (you sign in there again); other sites keep theirs.
- Bookmarks show the site's larger icon (up to 64 px), so they stay sharp on the bookmarks bar.
- **Settings > Browser > Open app links in:** links the app opens itself (SimBrief, SkyVector, Ko-fi,
  credits) go to your default browser or to this one. Links clicked on a page always stay in this browser.
- **Help > Support the developer** opens the [Ko-fi page](https://ko-fi.com/smitty97).
- **Tools > Reset window positions** puts all windows and the Library and Flight plans columns
  back to the start.
- **Help > About** shows the version and build number, and what the app is made with.

## Where things are

`%LocalAppData%\Programs\AddonDownloader` (the program):

| Folder / file | What it is |
|---|---|
| `AddonDownloader.exe` | the app |
| `Uninstall.exe` | removes it (also in Windows Settings > Apps > Installed apps) |
| `README.txt` | the read me (also Help > Read me) |
| `WebView2\` | the browser profile (sign-ins, cookies, cache) |
| `Extensions\` | the ad blocker |
| `SimConnect.dll` | talks to the sim (your aircraft on the flight plans map) |
| `SimBridge\` | the [sim bridge](#sending-a-plan-to-msfs-2024) (`smitty-addondownloader-simbridge`), linked into MSFS 2024's Community folder for Open in MSFS 2024 |

`%AppData%\AddonDownloader` (your own files):

| File | What it is |
|---|---|
| `settings.xml` | your settings |
| `addons.xml` | the remembered addons and their folders |
| `bookmarks.xml` | your bookmarks |
| `download-history.xml` | every download, its date and what happened to it |
| `log.txt` | this week's log, useful when something goes wrong |
| `log-yyyyMMdd.zip` | earlier weeks' logs (named by the week's first day) |

Registry (`HKEY_CURRENT_USER\Software\AddonDownloader`): window sizes and positions, the Library
and Flight plans columns, whether the folder trees show, and where the flight plans map was left.

**File > Backup data folder** zips the `%AppData%\AddonDownloader` files into your Downloads folder as
`<username>-addonsdownloader-data-<date>-<time>.zip`, to send along when reporting a problem.
The zip leaves out your map API keys and the `.bak` copies.

Uninstalling never touches your installed addons. It removes the program, the ad blocker, the sim
bridge and its link. It asks whether to keep your settings, remembered addons and browser sign-ins
for a later reinstall: keep them, and `%AppData%\AddonDownloader` and the browser profile (`WebView2\`)
stay; otherwise both go.

## Support

The app is free. If it saves you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/smitty97).
It's optional, and you don't need a Ko-fi account: pay by card or PayPal.

## Credits

| | |
|---|---|
| Ad blocking | [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home), by Raymond Hill and contributors (GPLv3) |
| Browser engine | Microsoft Edge WebView2 |
| Archives | [SharpCompress](https://github.com/adamhathcock/sharpcompress) (MIT): zip, 7z, rar |
| Flight plans map | [MapLibre GL JS](https://maplibre.org) (BSD-3) |
| Map data | © OpenStreetMap contributors (ODbL). Map styles from OpenTopoMap, Esri, Stadia Maps, OpenMapTiles, CARTO, Thunderforest and MapTiler, credited on the map. |
| Aviation overlay | [openAIP](https://www.openaip.net) |
| Airport list | [OurAirports](https://ourairports.com/data/) (public domain). When installed, Little Navmap's airport and navigation data is used (Little Navmap by Alexander Barthel, GPLv3). |
| Aircraft position | SimConnect.dll from the Microsoft Flight Simulator SDK (Microsoft SDK terms). |

By smitty.
