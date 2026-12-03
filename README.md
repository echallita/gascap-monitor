# GasCap Monitor: step-by-step guide

GasCap Monitor is a small app that runs in the phone's web browser. A GasCap (the green tag receiver board) is plugged into the phone with a cable. The app shows which tags the GasCap hears, how strong each one is, and helps you walk towards a tag.

- Works on: **Android phones with Chrome**, and laptops with Chrome or Edge.
- Does **not** work on iPhone (iPhones do not let web pages use USB devices).
- The app sends nothing to the internet. Everything you record stays on the phone until you save it.

---

## 1. What you need

| Item | Notes |
|------|-------|
| An Android phone | With the **Chrome** browser (other browsers such as Samsung Internet or Firefox will not work) |
| A GasCap running the "HikeLogger" firmware | Its battery charged or fitted; it has a small slide switch to turn it on |
| A **USB OTG cable**: USB-C (phone end) to **Micro-USB** (GasCap end) | "OTG" matters: a normal charging cable may not work. A USB-C OTG adapter plus a normal Micro-USB cable also works |
| A laptop with internet | Once, to put the app online (section 2) |
| A free GitHub account | Make one at github.com if you do not have one |
| Optional: a power bank | The GasCap draws power from the phone while plugged in |

---

## 2. Put the app online (once, on a laptop)

The phone can only use USB from a web page that comes from a secure (https) web address. GitHub Pages gives you one for free. You do this once; afterwards the phone keeps a copy and works without internet.

You need the app's files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `mbe_relief.jpg`, this guide (`README.md`), and the **`leaflet` folder** (the map library: `leaflet.js`, `leaflet.css`, `LICENSE` and an `images` folder).

### Way A: with the GitHub website (no commands, easiest)

1. Go to **github.com** and sign in.
2. Top right, click **+** → **New repository**.
3. Repository name: `gascap-monitor`. Choose **Public** (free GitHub Pages needs a public repository; the files contain no data, only the app). Leave "Add a README file" **unticked**. Click **Create repository**.
4. On the next page, click the link **uploading an existing file**.
5. Open the folder with the app files on your laptop, select all the files **and the `leaflet` folder**, and drag them into the browser window. Wait until they are all listed (the `leaflet` folder shows as `leaflet/...` entries).
6. At the bottom, click **Commit changes**.
7. Click **Settings** (top of the repository page) → **Pages** (left menu).
8. Under "Build and deployment": Source **Deploy from a branch**, Branch **main**, folder **/ (root)**. Click **Save**.
9. Wait 1-2 minutes, then refresh the Pages settings page. It shows: "Your site is live at `https://YOUR-GITHUB-NAME.github.io/gascap-monitor/`". Write this address down: this is the app.
10. Check: open that address on the laptop. You should see "GasCap Monitor" with a **Connect GasCap (USB)** button.

### Way B: with git commands (for people used to the command line)

1. Do steps 1-3 of Way A (create the empty `gascap-monitor` repository, no README).
2. On the laptop, open **PowerShell** and go to the folder with the app files, for example:

   ```powershell
   cd "$env:USERPROFILE\Claude_repo_local\gascap-monitor"
   ```

3. Only the first time on this laptop, tell git your name and email. Because the repository is public, use GitHub's private email (GitHub → Settings → Emails → "Keep my email addresses private" shows an address ending in `@users.noreply.github.com`):

   ```powershell
   git config --global user.name "Your Name"
   git config --global user.email "12345678+yourname@users.noreply.github.com"
   ```

4. Send the files to GitHub (replace `YOUR-GITHUB-NAME`):

   ```powershell
   git init -b main
   git add .
   git commit -m "GasCap Monitor app"
   git remote add origin https://github.com/YOUR-GITHUB-NAME/gascap-monitor.git
   git push -u origin main
   ```

   The first time, a browser window opens to sign in to GitHub. Sign in and allow it.
5. Do steps 7-10 of Way A (turn on Pages and check the address).

---

## 3. Install the app on the Android phone (once, with internet)

1. On the phone, open **Chrome** and type the app address from step 2.9 (`https://YOUR-GITHUB-NAME.github.io/gascap-monitor/`).
2. Tap the **⋮** menu (top right) → **Add to Home screen** (or **Install app**) → **Install** / **Add**.
3. Close Chrome. Open **GasCap Monitor** from the new icon on the home screen.
4. When it asks to use your **location**, tap **Allow**. (The walk then records where each tag was heard.)
5. Test that it works without internet: turn on **airplane mode**, close the app fully, and open it again from the icon. It should open normally. Turn airplane mode off.

---

## 4. Before each walk (checklist)

- [ ] Phone charged (and a power bank if the walk is long).
- [ ] GasCap battery fitted / charged.
- [ ] OTG cable packed.
- [ ] Open the app once at home: it shows **not connected** and the Connect button (this also updates the app if a new version was put online).
- [ ] Phone sound on (not silent) if you want beeps.

---

## 5. On the walk

### Connect

1. Turn the GasCap **on** (slide switch). Its blue light blinks 3 times, then briefly every 5 seconds.
2. Plug the cable into the phone and the GasCap.
3. Open **GasCap Monitor** and tap **Connect GasCap (USB)**.
4. A list appears: tap **Cricket** (that is the GasCap's USB name), then **Connect**. If Android asks "Allow ... to access the USB device?", tap **OK** (tick "always" if offered).
5. At the top you now see a green **connected** label, the GasCap's number and battery voltage, and **listening 868**.

> If you see a red message instead, unplug the cable, wait 3 seconds, plug it in again and tap Connect again.

### See the tags

- Tags send a short radio signal ("beacon") about every 1-2 minutes when resting. **Stand still for 2 minutes** where you expect a tag.
- When a tag is heard: a **beep**, a **vibration**, and a **card** with the tag's number (for example `1526`) and its signal, like **-97 dBm**.
- **Reading the signal:** a number closer to zero means a stronger signal, so you are closer. -60 is strong (close); -100 is medium; -120 is very weak (far, or blocked). The orange bar grows with the signal. Watch how it changes rather than the exact number: the ground, trees and your own body change it.
- The card also says **▲ warmer** (stronger than before), **▼ colder** (weaker) or **▶ same**, when it was last heard, and the tag's battery.

### Find a tag

1. Tap the tag's card. A big screen shows the signal number and a small graph.
2. If the tag has a GPS fix, the screen shows the **tag's own position** (e.g. `6.260280, 9.078060`), its height, when it was heard, and, with phone GPS on, **"143 m to the NE"**: walk that way.
   - **Copy** puts the position on the clipboard (paste it into a map app or a message to the team, privately).
   - **Open in map app** (phone) opens it in Google Maps, OsmAnd or another installed map app. With offline maps downloaded in that app, it works without internet.
   - **Save point (GPX)** (laptop) saves the position as a small GPX file for Google Earth, QGIS or another map program.
   - The tag cards in the list show the position too, and the Feed says **"new position"** when a tag's position moves more than 15 m.
3. If not, follow the signal: walk 20-50 steps in one direction, then **stop and wait for the next beacon** (up to 2 minutes).
   - **Warmer:** keep going that way.
   - **Colder:** go back and try a direction at right angles.
4. Hold the GasCap up, in the open, away from your body. Your body and the ground block the signal.
5. Tap **Close** to go back to the list.

### Wake a tag: a beacon every 3 seconds (GasCap firmware 1.2)

At rest a tag beacons only about once a minute, so homing is slow. **Wake** asks it to beacon **every ~3 seconds for 10 minutes**.

1. On the find screen tap **Wake: beacons every 3 s**. For a tag you haven't heard yet, type its number (e.g. `650D`) in **Wake a tag** at the top of the Tags screen and tap **Wake**.
2. The GasCap sends the request up to 16 times (up to ~22 seconds) and stops as soon as the tag answers. **"Tag 650D is awake"** means it worked: you now get a beep every ~3 s. A higher pitch means a stronger signal.
3. **"No answer"** means the tag is out of range, deep in a burrow, or the number is wrong. Move closer and try again after a minute.
- One wake a minute at most (radio rules), only on the **868** band, and not while a scan is running.
- Each wake costs the tag a little battery (about 2 mAh). Use it when you are close, not all day.

### Download a tag's data (GasCap firmware 2.0)

The GasCap can read a tag's own memory (its positions, air pressure, battery and times), the way the drone does.

1. Get close to the tag (tens of metres is best). On the find screen tap **Download its data**. For a tag you haven't heard yet, type its number in **Wake a tag** and tap **Download**.
2. The GasCap wakes the tag (up to 10 s), asks for its memory and reads it page by page. The screen shows the progress, e.g. **"Downloading 1526: 120 records"**. A big memory takes a minute or two: stay still and keep the screen on.
3. **"Done: N records"**: they are saved in the GasCap and on the phone. **More → Save tag data CSV** gives you the file.
4. **"Did not answer"** or **"link kept failing"**: move closer and try again after a minute. What arrived is kept.
- Tap **Stop** to end a download. One download start a minute, only on the **868** band, not while a scan runs.
- A download tells the tag that those pages are collected, so the drone will not fetch them again (they stay in the tag's memory).
- The data shows where the animal has been: never post the CSV anywhere public.

### Map (offline Mbe map, your points, distances)

- **Map** tab: the map of the Mbe Mountains is **built into the app** (terrain colours, shading, 50 m contour lines, villages and summits), so it works with **no internet**. With internet, **Map: auto** shows satellite imagery instead; choose **Mbe relief** to always use the built-in map. The relief comes from 30 m elevation data: it is not a photo, and it looks soft when zoomed in very close.
- **You** are the blue dot (with the GPS accuracy circle). **◎ Me** centres the map on you and follows you.
- **Tags with a GPS fix** show as circles with their ID and distance from you: **green** = fix heard in the last 5 minutes, **orange** = an older fix ("last fix 12 min ago").
- **Add a point:** type coordinates (`6.2610, 9.0446` or `6°15'40"N 9°02'41"E`) and tap **Add point**; or **Pick on map** and tap the spot; or **My position** to save where you stand. Each point shows its distance and direction from you, updated as you walk. **Go** draws a line from you to the point; **◎** shows it on the map.
- **Tap the map** anywhere: its coordinates and distance from you, with **Add point here**, **Measure from here** and **Copy**.
- **Measure:** tap points on the map; it shows each leg and the total. It starts at your position when the GPS is on (**Do not start at me** to change).
- Points stay on the phone. Distances are straight lines, not walking distances. The phone app does not know where the drone is: for the drone, use the PangoTag Field Tracker on the laptop.

### Other tabs (optional)

- **Survey:** **Start scan** looks for any other LoRa radio signals around you and shows them in a grid. While scanning, tags are heard **less reliably**: tap **Stop scan** before looking for tags.
- **Feed:** a list of everything heard, newest first.
- **More:** the GasCap's battery and settings, saving the walk, alerts.
  - **Band:** keep **868 (Nigeria)**. Do not choose 916 in Nigeria: the tags would not be heard.
  - **keep screen on:** leave ticked. If the screen still turns off, set the phone's screen timeout to 10 minutes for the walk (Settings → Display → Screen timeout). When the screen is off, the app pauses.

---

## 6. After the walk

1. Go to **More** → **This walk (on this phone)**.
2. Tap **Save CSV** (a table, opens in Excel) and **Save GPX** (positions, opens in map apps). Both go to the phone's **Downloads** folder.
3. Copy the two files to the laptop (USB cable, or share them privately with the project lead).
4. Only after the files are saved: tap **Clear** to start the next walk fresh.
5. Unplug the GasCap and switch it off to save its battery.
6. The GasCap also keeps its own record of the walk. **More → Download GasCap's log (CSV)** saves it (this can take a few minutes for a long log); or the project lead reads it with the laptop.

---

## 7. If something goes wrong

| Problem | What to do |
|---------|-----------|
| Tapping Connect shows an empty list (no "Cricket") | Check the GasCap is switched on. Unplug and plug in again. Try another OTG cable or adapter (charging-only cables do not work). Use Chrome, not another browser. |
| Red "connect: ..." message | Unplug, wait 3 s, plug in, tap Connect again. Close and reopen the app if it repeats. |
| Connected, but no tags after 3-4 minutes | Check the top says **listening 868** (More → Band → 868). Stop the scan if it says **scanning**. Move to an open spot or higher ground. The tag may be too far away. |
| No beep | Phone not on silent; sound is ticked in More. Tap the screen once after opening the app. |
| "phone GPS: User denied Geolocation" | Android Settings → Apps → Chrome → Permissions → Location → Allow. |
| The app does not open without internet | Open it once with internet from the home-screen icon (section 3, step 5). |
| The app looks old after an update | Open it with internet, close it fully, open it again (twice if needed). |
| The phone battery drops fast | The GasCap takes power from the phone while plugged in. Use a power bank, and unplug when not needed. |

---

## 8. Keep it safe

- The saved walk files (CSV, GPX) and the GasCap's log show **where tags, and so animals, were found**. Never post them on GitHub, social media or group chats. Share them only privately with the project team.
- Only the 7 app files go on GitHub. Never upload walk files or project data there.

---

## 9. Updating the app later

When someone gives you new app files:

1. Put the new files over the old ones in your app folder. In `sw.js`, the line `const VERSION = "gascap-monitor-…"` must have a new number (the person who changed the app usually does this), otherwise phones keep the old copy.
2. **Way A:** in the GitHub repository, **Add file** → **Upload files**, drag in the changed files, **Commit changes**.
   **Way B:** in PowerShell in the app folder: `git add .`, then `git commit -m "Update"`, then `git push`.
3. Wait 1-2 minutes. On each phone, open the app with internet, close it, and open it again.
