# LogicFlow_DAW_Bridge_macOS.zip
Direct Download - LogicFlow  DAW Bridge 
LOGICFLOW PRO - macOS BRIDGE INSTALLATION & PERMISSION GUIDE
======================================================================

Welcome to LogicFlow! For the Apple Watch app to communicate with 
Logic Pro on your Mac, you must configure the free macOS companion bridge app.

Follow these simple steps for a flawless setup:

----------------------------------------------------------------------
1. DOWNLOAD & INSTALLATION OPTIONS
----------------------------------------------------------------------
OPTION A: MAC APP STORE (RECOMMENDED)
1. Search "LogicFlow DAW Bridge" on the Mac App Store or use this link:
   https://apps.apple.com/us/app/logicflow-daw-bridge/id6772103587
2. Click "Get" / "Install" to download and install.

OPTION B: DIRECT OFFLINE DOWNLOAD (.ZIP / .DMG)
If you download the companion server app directly as a .zip or .dmg:
1. Extract the file and drag "LogicFlow - DAW Bridge" to your "/Applications" folder.
2. BYPASSING macOS GATEKEEPER (Since it was downloaded outside the App Store):
   * Do NOT double-click the app normally at first launch.
   * Instead, RIGHT-CLICK the app icon and select "Open" from the context menu.
   * A prompt will ask: "macOS cannot verify the developer. Are you sure you want to open it?"
   * Click "Open" anyway. It will remember this exception forever.
   * Alternatively: Go to "System Settings" -> "Privacy & Security" and click "Open Anyway" at the bottom.
   * Terminal Command Bypass: If you get a "damaged" warning because of quarantine, run this in Terminal:
     sudo xattr -rd com.apple.quarantine /Applications/LogicFlow\ -\ DAW\ Bridge.app

Note on Interface: There is NO complex menu-bar app or status dropdown. 
Just keep the window open, or feel free to MINIMIZE (-) the app window to 
your Mac Dock. It runs quietly in the background as an active CoreMIDI service.

----------------------------------------------------------------------
2. SYSTEM & NETWORK CHECKLIST
----------------------------------------------------------------------
[ ] WIRELESS: Ensure your Mac, iPhone, and Apple Watch are all connected 
    to the EXACT SAME Wi-Fi network. Local discovery packets rely on this.
[ ] BLUETOOTH: Turn Bluetooth ON across all three devices.
[ ] CURRENT ACTIVE APP: Logic Pro must be open and running as the focused
    application on your Mac's screen.

----------------------------------------------------------------------
3. FIRST-RUN macOS PRIVACY PERMISSIONS
----------------------------------------------------------------------
When launching 'LogicFlow - DAW Bridge' for the first time, macOS may
request the following standard permission prompts:

- Local Network Permission: Required so the bridge can listen for and 
  broadcast network connectivity state packets to your Apple Watch.
-- Bluetooth Permission: Required for Bluetooth MIDI Low Energy (BLE MIDI)
  relays.

If you accidentally clicked "Don't Allow":
1. Open macOS "System Settings" -> "Privacy & Security".
2. Go to "Local Network" and verify "LogicFlow - DAW Bridge" is toggled ON.
3. Go to "Bluetooth" and verify "LogicFlow - DAW Bridge" is toggled ON.

----------------------------------------------------------------------
4. LOGIC PRO PROFESSIONAL SETUP (MACKIE CONTROL)
----------------------------------------------------------------------
By default, Logic Pro may treat any incoming wireless midi client as a 
standard piano keyboard. Follow these steps so your watch acts as an
official Control Surface:

1. Open Logic Pro.
2. Go to the top menu bar and navigate to:
   Logic Pro > Control Surfaces > Setup...
3. In the Control Surface Setup window, click:
   New > Install...
4. Scroll or search for "Mackie Designs" and select "Mackie Control".
5. Click "Add" and close the little install utility pop-up.
6. Look at the Inspector Panel on the left side of the Setup window:
   - Change "In Port" to:   LogicFlow Watch
   - Change "Out Port" to:  LogicFlow Watch Dest
7. (Optional) Turn on Haptic Tempo Metronome Tap:
   - Go to Logic Pro > Project Settings > MIDI > Sync.
   - Under MIDI Clock, check "Transmit MIDI Clock" (Destination 1).
   - Set the destination port to: LogicFlow Watch Dest

----------------------------------------------------------------------
5. MANUAL LEARN MODE ASSIGNMENTS (IF PROTOCOL PORT MISMATCHES)
----------------------------------------------------------------------
If you want to map custom knobs/parameters to the watch crown:
1. Press [Cmd + L] on your Mac keyboard to open Controller Assignments.
2. Click any slider, fader, or button inside Logic Pro with your mouse.
3. Move your Apple Watch Digital Crown or tap an active button.
4. Logic Pro will "Learn" the control instantly! Close Assignments window.

----------------------------------------------------------------------
NEED HELP?
----------------------------------------------------------------------
Feel free to contact our engineering support at:
Email: vishwasankalpa@gmail.com

Happy Recording! 🎸🎹🥁
======================================================================`;
