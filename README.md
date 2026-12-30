# Westy releases

Signed builds of the Westy TV launcher. Boxes check here once a day and
update themselves when nobody is using the TV. New builds start as betas
(pre-releases) and become releases once they've been tested. Newest first.

## v0.21.2 · 2026-12-30
- **Smooth, steady live doorbell indicator.** Fixed the doorbell PiP badge flickering between
  live and stalled by tracking rendered frames directly on the video surface, tuning Wi-Fi buffer
  headroom to match Cast, and removing the hair-trigger 2.5 s stall threshold.

## v0.21.1 · 2026-12-30
- **Live stream-driven timestamp & Back to dismiss.** The doorbell picture-in-picture badge now
  displays a timestamp driven by real incoming decoded video frames (`LIVE · Front Door · h:mm:ss`
  with a green dot — it freezes and flags `STALLED` if frames ever stop arriving), and pressing
  Back on the remote dismisses the popup early without leaving your show.

## v0.21.0 · 2026-12-30
- **Live doorbell picture-in-picture.** When someone rings the front doorbell while the TV is on,
  a small muted live video of the front door floats in the lower-right corner for 20 seconds
  without pausing or interrupting what you're watching.

## v0.20.2 · 2026-12-19
- **Fixed Prime Video banner cropping on Fire TV.** Fixed an Android bitmap density-scaling bug
  that zoomed 16:9 banners (like Fire TV's Prime Video icon) to 2× into the bottom-right corner,
  and extended banner edge strips seamlessly so gradient backdrops fill the square tile cleanly.

## v0.20.1 · 2026-12-19
- **Minimal background footprint.** Releases cached app lists, icons, and background textures
  when Android asks for memory while you're watching a movie (`onTrimMemory`), loads the full
  installed-apps list only while Settings is open, skips redundant Home reloads on resume,
  eliminates idle worker threads in `AnswerServer` and redundant polling timers on Fire TV and
  Home's clock, and removes the dead on-TV `FireTvCleanup`/`LocalAdb` client entirely.

## v0.20.0 · 2026-12-19
- **Way faster on Fire TV.** Stopped Westy's accessibility service from subscribing to
  system-wide `TYPE_WINDOW_CONTENT_CHANGED` events on Fire TV, moved Home icon decoding to lazy
  on-demand loading (saving 30–50 MB RAM on startup), and cached the ambient glow background as
  a single lightweight texture instead of re-shading 4 full-screen gradients every frame. Also
  updated `firetv-cleanup.sh` to dial Fire TV animation scales down to `0.5×`.
- **Aspect-correct, razor-sharp app icons.** Prefers true square app icons over wide 16:9 TV
  banners, renders non-square banners (like Prime Video and Netflix) at their real aspect ratio
  over their matched backdrop color instead of squishing them horizontally, renders
  `AdaptiveIconDrawable` layers full-bleed without circle cutouts, and converts Westy, Cast, and
  Live TV icons to crisp full-bleed adaptive icons.
- **Fire TV & Launcher reliability fixes.** Fixed Android 11 (Fire TV) self-update confirmation
  hanging behind Curtain/BAL, reset idle timers when returning from apps, fixed removed-app
  focus crashes and Hold-OK menu focus/clipping, added Fire TV Wi-Fi signal/band fallback, hid
  the dead-end Inputs chip on Fire TV Sticks, smoothed HDMI handshakes, upgraded the 4K
  screensaver to 32-bit color with smooth dual-animator crossfades, and polished empty Home,
  Connect, Startup, TV Setup, Clock, and voice dial overlays.
- **Live TV v3 & Cast v6.** Added aspect-ratio preservation (no more stretched 4:3 channels) in
  both Live TV and Cast; added `STATE_ENDED` recovery, buffering stall watchdog,
  `BehindLiveWindow` retry, extensionless HLS fallback, non-blocking startup cache, and Fire TV
  `wlan0`/`eth0` QR IP priority in Live TV; added audio focus and broadcast-based `/cast/stop`
  (no more flashing Cast open over other apps) in Cast.

## v0.19.1 · 2026-12-19
- **Sharper Home screen icons.** Loads each app's highest-resolution (`xxxhdpi` / vector) icon
  at 512×512 with high-quality filtering instead of upscaling low-res TV-density icons.
- **Clean screensaver & sleep times.** Maps Android/Fire TV's "never" timeout sentinel cleanly to
  **Never** (instead of `35791 min`), adds **Never** to Photos after, and removes non-standard
  factory timer values (like `14 min`) once you pick a standard time.

## v0.19.0 · 2026-12-19
- **Redesigned Settings.** Consolidated 9 scattered menus into 5 clean, icon-labeled sections
  (**Home & Apps**, **Remote & TV**, **Display & Power**, **Network & Account**, and **Updates**)
  with consistent translucent cards and a live version + IP address footer.
- **Show on Home first.** Toggling Home apps is now right at the top of Home & Apps instead of
  buried below extra buttons.
- **Unified Update Hub.** Check and install updates for Westy, Cast, Live TV, and your TV system
  (Fire TV / Google TV) in one place, with an **Update ready** badge in the sidebar whenever any
  Westy app has a newer build.

## v0.18.2 · 2026-12-19
- **Update Westy apps on demand.** Settings › Apps now shows installed Westy apps (like Cast
  and Live TV) with their current version, an **Update** button whenever a newer build is ready,
  and a **Check for Westy app updates** button — works on both onn boxes and Fire TVs.

## v0.18.1 · 2026-12-19
- **Multi-TV casting and auto-discovery.** Westy now responds with its name and Cast status on
  the home network so the cast server can find every TV automatically, and supports stopping
  Cast on individual TVs independently.
- **Cast v4: smoother playback and recovery.** Larger Wi-Fi buffers, a buffering stall watchdog
  that reconnects automatically if the picture freezes, and clean recovery from brief drops.

## v0.18.0 · 2026-12-19
- **Local network hardening.** The box's answer server and Live TV's setup page now check the
  `Host` header to block DNS-rebinding requests from outside the home network.
- **Snappier launcher and smoother screensaver.** Home remembers which app was focused when you
  come back from Settings, background accessibility work is throttled and cleaned up cleanly,
  and screensaver artwork loading and voice replies are lighter and more reliable.
- **Live TV v2.** Faster lineup loading and parsing, smoother playback recovery, safer setup page
  handling, and smaller minified APKs for both Westy and Live TV.

## v0.17.8 · 2026-12-05
- **Fire TV sets: no screensaver or sleep while on an input.** Watching an HDMI input (a games
  console, say) no longer counts as the TV sitting idle.

## v0.17.7 · 2026-12-05
- **Fire TV sets: an Inputs button.** Home has a new Inputs button at the top right, next to the
  clock. It lists the TV's HDMI inputs; choose one to watch it, and press Back to come back.

## v0.17.6 · 2026-11-27
- **Fire TVs: Westy tries again to turn off Amazon's extras itself.** v0.17.5 gave up on this
  before it was proven impossible. It's back, it no longer covers the TV's "Allow USB
  debugging?" question, and it records exactly where each try stops.

## v0.17.5 · 2026-11-26
- **Fire TVs: Westy no longer tries to turn off Amazon's extras itself.** Amazon doesn't let an
  app on the TV do that, so v0.17.3's attempt never worked. A computer on the home network
  does it instead.

## v0.17.4 · 2026-11-26
- **Fire TVs: the Appstore opens.** Amazon shows its store inside its own home screen, which
  Westy was covering straight away. Westy now leaves it alone while you're in the store; press
  Home to come back.

## v0.17.3 · 2026-11-26
- **Fire TVs: Amazon's extras stay off.** Each time the TV starts, Westy turns off Amazon's ads,
  tracking, shopping, telemetry and Alexa, including the parts the TV switches back on by
  itself. The first time, the TV asks "Allow USB debugging?": tick Always allow.

## v0.17.2 · 2026-11-26
- **Fire TVs: the Appstore, not the Play Store.** On a Fire TV, Settings › Apps now talks about
  Amazon's Appstore and opens it, and the Google account page is gone.

## v0.17.1 · 2026-11-26
- **A first try on Amazon Fire TVs.** Westy now installs on Fire TVs (Fire OS 8). Amazon's home
  screen can't be removed, so Westy steps in front of it. On a Fire TV, updates ask on screen
  before installing. Nothing changes on other boxes.

## v0.17.0 · 2026-11-26
- **Cast from the home server.** A new Cast app (add it in Settings › Apps) shows a web page
  from the home server's browser on the TV, with sound. Pick the page and press Cast on the
  server's cast page from a phone or computer; press Back on the remote to stop.

## v0.16.0 · 2026-11-08
- **Listening, then thinking.** After "Hey Sprinkles", the spinning dial shows while you talk. Once
  you've finished, it turns into three pulsing dots while Sprinkles works it out, until the answer
  (spoken, shown, or an emoji).

## v0.15.1 · 2026-11-08
- **The show comes back after Sprinkles talks.** In v0.15.0 a spoken reply could leave the show
  silent until you restarted the app, and the reply was much louder than the show. Now it speaks
  at the TV's normal volume and the show's sound always comes back.

## v0.15.0 · 2026-11-08
- **Sprinkles can talk through the TV.** Pick "The TV says it" for a room on the home server's
  Voice › Replies page, and its answers are spoken through the TV as well as shown. Whatever is
  playing gets quieter for the reply and comes back after.

## v0.14.3 · 2026-11-07
- **The happy emoji shows.** v0.14.2's "it worked" emoji never appeared; now it does.

## v0.14.2 · 2026-11-07
- **It worked.** When a "Hey Sprinkles" request goes through, the listening dial flashes a happy
  emoji for a second (the puzzled face is still there when it doesn't). Pick the TV for "It worked,
  or didn't" on the home server's Voice › Replies page.

## v0.14.1 · 2026-11-07
- **It's listening.** Say "Hey Sprinkles" in a room with a TV and a small spinning dial shows in the
  corner until the request is done, so a missed wake word is obvious. If it couldn't work out what
  you wanted, the dial turns into a puzzled face for a couple of seconds. Switch it per room on the
  home server's page (Voice › Replies).

## v0.14.0 · 2026-11-06
- **Answers on the TV.** Ask "Hey Sprinkles" a question in a room with a TV ("how many touchdowns
  does the Packers' quarterback have?") and the answer pops up in the corner for a few seconds,
  over whatever is playing, without pausing it.

## v0.13.11 · 2026-11-05
- **Skip around by asking.** The home server can move what Plex plays: "forward 5 minutes",
  "back 30 seconds", "go to 42 minutes".

## v0.13.10 · 2026-11-05
- **Plex already open stays put.** Putting on a show while Plex was in front reopened Plex, which
  brought back what it had paused and then turned the new show away ("item failed to play").
- **Opening an app that's already on screen leaves it alone.** Plex used to reload the show.

## v0.13.9 · 2026-11-05
- **Asleep is fine.** Asking the home server to put something on while the TV is asleep or showing
  the screensaver now wakes it first and then plays, instead of Plex closing straight away.

## v0.13.8 · 2026-11-05
- **Where you left off, even from cold.** When Plex wasn't open, the show started from the
  beginning; Westy now checks it got to your spot and tries again if it didn't.

## v0.13.7 · 2026-11-05
- **Switching shows, for real.** Also when Plex was paused in the background: opening it brought
  the paused show back, which then turned the new one away.

## v0.13.6 · 2026-11-05
- **Switching shows while Plex is playing.** Putting on a show while something else is playing or
  paused in Plex stops that first, so Plex doesn't turn the new one away with an error.

## v0.13.5 · 2026-11-05
- **No double start.** Putting on a show while Plex is already open starts it once, at your spot,
  without Plex first replaying what was on.

## v0.13.4 · 2026-11-05
- **Right where you left off.** Asking the home server to put on a show starts the episode in
  Plex at the spot you stopped, even when Plex wasn't open yet.

## v0.13.3 · 2026-11-05
- **Picking up where you left off, for real.** Asking the home server to put on a show now
  starts the episode in Plex, instead of opening Plex's home screen.

## v0.13.2 · 2026-11-05
- **Picking up where you left off.** The home server can now open a show in Plex at the episode
  you're on, not just open Plex.

## v0.13.1 · 2026-11-05
- **Opening apps from the home server.** Asking the home server (or Claude in the Westy Home
  app) to open an app on this TV now opens it. If the app isn't on this box, the TV says so.

## v0.13.0 · 2026-10-26
- **Westy apps.** Settings > Apps has a new "Westy apps" list of apps made for this box. Press
  Install, then OK when the TV asks. The app goes on Home and opens, and Westy keeps it up to
  date from then on, like itself.
- **Live TV**, the first Westy app: free local channels from an HDHomeRun antenna tuner,
  playlists from your own media server or TV service, and single streams. Set up the channels
  from your phone or computer: Live TV shows a code to scan and the address to type. On the
  TV, Up and Down change channel and Back shows the channel list.

## v0.12.7 · 2026-10-23
- **Force quit can't leave the remote stuck any more.** If it ever seems frozen, press any
  button: Westy stops straight away and shows Home with that app still selected. Before,
  only the Home button got you out, and it moved the selection back to the first app.
- Force quit and Update keep checking the screen they're working on, so they no longer stall
  when the box is slow to fill it in.

## v0.12.6 · 2026-10-23
- **Fixed:** after a force quit or an update from the hold-OK menu, the remote could stop
  moving the selection on Home, or the selection jumped back to the first app. It now always
  lands back on the app you chose, and the arrows work straight away.

## v0.12.5 · 2026-10-23
- **Update** in an app's hold-OK menu only shows up when that app really has an update.
  Every few hours, once Home has sat untouched for 3 minutes, Westy looks at each Home app's
  Play Store page behind a still picture of Home. Pressing any button stops it straight away.
- Choosing **Update** presses Update in the Play Store for you and stays on Home, the same
  way Force quit works: the tile greys out with a spinning ring until the update is installed.

## v0.12.4 · 2026-10-23
- **Settings:** the on-screen back arrow is gone; press Back on the remote. The menu now
  wraps around: up from the top goes to the bottom, and down from the bottom to the top.
- **Power** is one button, **Turn off or restart**, which opens the box's power menu,
  instead of two buttons that both ended up there anyway.
- **Update** in an app's hold-OK menu now stays on Home: Westy checks the app's Play Store
  page behind the scenes and either starts the update (the tile greys out with a spinning
  ring until it's installed) or shows "Up to date" under the tile.
- After a force quit or update, focus comes back to that app instead of the first one.

## v0.12.3 · 2026-10-23
- **The remote always works during a force quit.** Version 0.12.2 ignored it for those few
  seconds; now only the Home button does anything special (it cancels).
- Behind the scenes: Westy picks its own download by name, so the update helper can later
  be published alongside each release.

## v0.12.2 · 2026-10-23
- **Update an app:** hold OK on it on Home and choose **Update**. It opens the app's Play
  Store page, which has an Update button when there's one.
- **Settings > Apps > App updates** explains where to choose automatic or manual app
  updates in the Play Store, with a button to open it.
- **Fixed:** force quit could leave the screen frozen at the end. It now always finishes
  within a few seconds, and the Home button cancels it straight away.

## v0.12.1 · 2026-10-23
- **Force quit** no longer flashes a full-screen "Closing…" message. The app's tile greys out
  and a little ring fills in on it, like an app updating on a phone, then the tile turns back
  to normal when it's done.
- **Fixed:** the Westy logo could play again when coming back from Google's screens (like
  Manage accounts) after an update. It now plays once per update or restart.

## v0.12.0 · 2026-10-23
- **Settings is tidier:**
  - The menu is in groups: Home, the TV, connections, updates, then Power.
  - **Screensaver & sleep** is now one page, with both choices side by side.
  - "Set up TV control" is now just **TV control**.
  - **Updates** is shorter, and says when you're on the beta channel.
  - **Power** has its two buttons side by side.

## v0.11.3 · 2026-10-23
- **Force quit** now happens behind a "Closing …" screen, instead of showing Android's
  App info screen while Westy presses its buttons.
- **Force quit on an app that isn't open** goes straight back to Home, instead of stopping on
  Android's App info screen.
- **Settings > Developer:**
  - The channel choice now just says **Release** or **Beta**.
  - A **Check for updates** button checks on that channel and refreshes the version list.
  - Picking a beta in the list offers **Make public**, which makes it the version every
    box gets.

## v0.11.2 · 2026-10-23
- **New name: Westy.**
- **Updates no longer flash the last app you used** while Westy restarts. A plain "Installing
  update" screen covers the gap instead. Needs the small "Westy updater" helper app, which
  setup-box.sh now installs.
- **Settings > Developer** marks the version every box gets as **Public**, next to the betas.

## v0.11.1 · 2026-10-23
- **Hold OK on an app** now opens a small dropdown right under it, like a right-click menu,
  instead of a box in the middle of the screen.
- **Settings > Updates** shows exactly when it last checked, for example "checked at
  Oct 23, 5:10 AM".

## v0.11.0 · 2026-10-23
- **New name: WestyBox.**
- **Hold OK on an app** on Home for a menu:
  - **Force quit** closes an app that's stuck, then comes back to Home.
  - **Move** lets you slide the app left or right with the arrows; press OK to drop it, or
    Back to leave it where it was.
- **Settings > Apps** has a new choice, **Order on Home**: **Most watched first** (as before)
  or **In my order**. Moving an app switches to "In my order".
- **Restarting the box** stays on Home instead of reopening the last app.
- **Sleep after** now lists the time the box was already set to (Google's default is
  20 minutes), so the current choice is always ticked.

## v0.10.0 · 2026-10-23
- **Settings > Developer** (only on the developer's own box): try new versions as betas
  before everyone else gets them, and go back to any earlier version.
- New versions now reach the other boxes only after they've been tested.

## v0.9.1 · 2026-10-23
- **After an update** you asked for, Westy-ku restarts with its logo animation and
  "Updated to version …" underneath, then lands on Home. If an update fails, Settings >
  Updates opens to show why.

## v0.9.0 · 2026-10-23
- **Installing an update** now shows an "Installing…" screen, then Westy-ku restarts and
  opens Settings > Updates saying "Updated to version …" (or why it didn't install).
- **Google account:** just one button now, **Manage accounts**.
- **Back from Google's screens** (Wi-Fi, accounts and so on) now always returns to Westy-ku,
  instead of sometimes to another Google screen opened earlier.

## v0.8.0 · 2026-10-23
- **Google account:** new Settings section to switch, add or remove the Google account the
  box and Play Store use (it opens Google's own account screens).
- **Buttons all look the same:** see-through with an outline, turning solid white when the
  remote is on them. The white button is always the one OK presses.
- **Settings:** moving right from the menu always lands on the first option in a section
  (for example "Check for updates", not the Google system button).
- **After an update:** Westy-ku starts straight back up on Home, and turning the TV back on
  shows Home instead of the last app.

## v0.7.0 · 2026-10-23
- **Install updates automatically** (Settings > Updates, on by default). Updates install by
  themselves whenever nobody is using the TV: after Home sits untouched for 3 minutes, once
  the screensaver has been on for 2 minutes, or when the TV turns off. Never while an app
  like Netflix is open. Turn it off to only install when you choose.
- **Check for updates** in Settings > Updates asks "Install it now?" when it finds one, and
  the button becomes **Install update**: press it and Westy-ku restarts on the new version
  within seconds.

## v0.6.2 · 2026-10-23
- **Settings:** pressing Back inside a section (like Apps or Network) now returns to the
  Settings menu instead of to Home. Back from the menu still goes Home.

## v0.6.1 · 2026-10-23
- **Remote buttons:** pressing Back while choosing an app for a button, or while waiting
  for a button press, now goes back to the list of buttons instead of to Home.
- **Waking up:** turning the TV back on always shows Westy-ku's Home, instead of sometimes
  returning to the last app that was open.

## v0.6.0 · 2026-10-23
- **Remote buttons:** new Settings section to choose which app each app button on the
  remote opens. Choose "Add a button", press the button on the remote, then pick the app.
  Pick "Nothing" to turn a button off again. The buttons work from anywhere, even inside
  other apps.

## v0.5.0 · 2026-10-23
- **Settings reordered:** Apps, Set up TV control, Screensaver after, Sleep after, Network,
  Updates, Power.
- **About removed:** the Westy-ku version now shows on the Updates row.

## v0.4.0 · 2026-10-23
The first published release.
- **Home:** your apps, most watched first, six to a row (more wrap into centered rows), with
  the Westy-ku name, a clock, a "No internet" warning and a gear for Settings.
- **Startup:** "Westy-ku" bounces in letter by letter after the box boots.
- **Settings:**
  - **Apps:** tick any installed app to show it on Home; "Get more apps" opens the Play Store.
  - **Network:** connection type, signal, IP address, router and DNS.
  - **Set up TV control:** a music test to make sure the remote controls the TV.
  - **Screensaver after** and **Sleep after** timers.
  - **Updates:** checks for Westy-ku updates, and opens Google's system update screen.
  - **Power:** turn the box and TV off, or open the power menu to restart.
- **Screensaver:** public-domain landscape paintings, slowly crossfading and panning.
- **Updates itself:** checks once a day and installs when the TV turns off.
