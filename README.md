# OCEAN Gamepad

Turn an Android phone or tablet into a wireless Bluetooth game controller for PC games, Steam and emulators. No USB receiver, desktop server, Wi-Fi or account required.

[Download the signed Android APK](https://github.com/RRSlider/OCEAN-Gamepad/releases/latest/download/OCEAN-Gamepad.apk) · [Release history](https://github.com/RRSlider/OCEAN-Gamepad/releases)

## What you can customize

- 30 gamepad layouts and a keyboard-based PC Shooter profile, with touch editing, JSON layout sharing and named game presets.
- Adjustable stick response, tablet spacing, gyro steering, programmable touch surfaces and local vibration.
- A local input tester, Bluetooth submission diagnostics, edge protection and optional dimming.

Start with **Tune → Local input test** to check controls without sending test presses to your computer. Exit test before starting a game. For game-driven vibration, see the experimental limitations below.

## Connect

1. Use Android 12 or newer with Bluetooth HID Device support and a computer with classic Bluetooth. Install the APK, launch in landscape, enable Bluetooth and grant Nearby devices.
2. Open **Devices → Pair a new computer**, approve temporary visibility, and select your phone from the computer. Confirm matching codes. Tap the paired computer under Devices.
3. In Steam, look under Settings → Controller for the phone's Bluetooth name. Games using SDL can usually use the default mapping. Games that require XInput may need Steam Input or manual mapping.
4. Tap the current controller name to browse profiles. Tap a preview to select it or use ☆ to favorite it. The app remembers the last choice. Settings lets you change the dead zone, haptics, analog triggers and Bluetooth keep-alive. The latter can increase battery usage. For partial pressure, enable analog triggers and drag down from LT or RT.
5. Use Stop to release Bluetooth. Automatic reconnection targets your last successful computer. The Touch shortcut is optional and requires the separate compatible OCEAN Touch app. Both apps share a Bluetooth identity. If only a mouse and keyboard appear after upgrading from an older Touch pairing, remove the old pairing on both devices and pair again with Gamepad open.

## Compatibility and privacy

These are original touchscreen layouts based on familiar control arrangements. The 30 gamepad profiles use the same Bluetooth HID gamepad report. The optional PC Shooter layout uses the paired keyboard interface. Profile names describe controls and do not imply affiliation, console compatibility or support for proprietary hardware features. Tune offers sensor steering and keyboard output. Host vibration is experimental and depends on the host. There is no hardware authentication, adaptive resistance or native console protocol. The app sends inputs to the selected host. It stores preferences and the last host locally, requests no Internet permission and includes no PC software.

Test setup uses Android 15, Linux, Steam and SDL. Performance depends on the phone, radio environment and game. This repository distributes signed APKs and documentation.

## Release history

See the [current release](https://github.com/RRSlider/OCEAN-Gamepad/releases/latest) for editor controls and keyboard compatibility.

## 0.3.0 · Modern controller library

Nine layouts with previews, favorites and last-selection recall. Xbox Series and Xbox 360 use offset sticks. DualSense, DualShock 4 and DualShock 3 use symmetric sticks and symbols. Switch Pro swaps face positions. Steam Controller uses a directional disc and right analog disc. Steam Deck places both sticks high. D-pad first favors directional play. Pad-shaped controls send joystick, D-pad or button inputs.

## 0.4.0 · Retro controllers

The Retro tab adds Atari 2600, NES, Game Boy, Game Boy Advance, SNES, Genesis three and six button, Saturn, Dreamcast, Nintendo 64, GameCube and PlayStation layouts. Use Steam Input or the emulator's mapping menu to assign the generic gamepad controls. Six-button layouts map A/B/C to A/B/LB and X/Y/Z to X/Y/RB. The Nintendo 64 C cluster uses the right stick. GameCube uses the right stick for C and RB for Z. Simplified profiles intentionally omit unused controls.

## 0.5.0 · Arcade and specialty layouts

Nine new profiles bring the total to 30. Arcade curve and Arcade straight use a stick and six action buttons. Fightpad uses a D-pad. Leverless supports diagonal combinations and cancels opposing directions. Pong and Racing steer with the left horizontal axis. Drag along the top half of the wheel. Racing pedals and Flight thrust vary with vertical position. Rhythm offers six lanes. Trackball translates swipe movement to the left stick.

These use standard gamepad inputs. Bind axes and buttons in your game or emulator as needed. The wheel uses touch, and Trackball does not send mouse events.

Controller previews and play surfaces now use profile-specific colors. Pressed controls have a bright outline. Layout spacing is checked for collisions.

## 0.6.0 · Layout editor

Choose a controller, open the library again and select Edit. Drag a control to move it. Tap it to change its size, label, color or button assignment. Invalid placements snap back. The top bar includes undo, more options, cancel and save. More offers opacity, hidden controls, reset, JSON export and import. Imported layouts open as a draft for the same profile. Only Save replaces the stored layout. Cancel or Back discards changes.

Edits stay separate for each of the 31 profiles. Sticks, directions, trigger axes and leverless direction buttons keep their input roles. Digital buttons support remapping. Use the original game settings to assign specialized actions. The game receives no input from editor touches.

### PC Shooter

The Arcade tab includes a keyboard profile for older PC games. It sends arrow keys, Z, X, Shift (Focus), Ctrl, Esc, Tab and Enter. Only select this profile when the intended game has focus. These keys have fixed assignments. Unlike the 30 controller layouts, it uses the paired keyboard interface. This can also help with launchers before switching back to a controller profile.

### Tested on Linux

Steam and SDL recognized the Moto G7 Power on Android 15. Game checks include Celeste and Balatro menus in earlier builds and live Stage 1 practice in Mountain of Faith with the Xbox Series layout. Start Gamepad before launching older games that enumerate controllers once. The keyboard profile can operate a launcher without giving up the Bluetooth connection. Not every profile has been evaluated in every game.

## 0.7.0 · Steering, touch surfaces and classic PC controls

Open **Tune** beside the connection status. Motion and surface settings follow the current profile.

- **Gyro steering** uses Android's game rotation sensor on compatible devices. Choose Racing or a layout with a left stick. Enable steering, hold the phone centered as the menu closes and turn it like a wheel. Adjust full lock from 20 to 90 degrees or reverse direction. Touching the stick overrides tilt. Returning to the app or closing a dialog recenters steering.
- **Programmable surfaces** replace compatible sticks with a floating stick, relative swipe aiming, a Bluetooth mouse or a scroll wheel. The Steam Controller layout also supports the left directional disc. Choose a tap action for mouse or scrolling, including no click. Swipe sensitivity is shared by the profile. The default remains Original.
- **Phone feedback** offers Off, Light, Medium and Strong, optional direction ticks and a test pulse. Strength uses pulse duration and amplitude where available. The Bluetooth profile does not advertise host-controlled force feedback. These are local touch effects.
- **PC output** switches the current controller to keyboard input for older games. Select Arrows for Z/X or WASD for Space/Enter on A/B. X and Y send Shift and Ctrl. Start sends Enter, Select sends Esc and LB sends Tab. Selecting a different profile or restarting returns to the default output. The dedicated PC Shooter profile keeps its fixed keyboard bindings.
- **Launcher keys** send Tab, Enter or Esc without disconnecting the controller. Start Gamepad before older games that only discover controllers at startup. Keyboard and mouse events go to the active computer window.

Tested on a Moto G7 Power and Linux with Steam. Tests covered a segment of Touhou 10 Stage 1 in Practice and menu navigation in Balatro. Steering tests used live sensor samples and simulated angles. Physical handling and host-specific game mappings can vary.

## 0.8.0 · Steering curves and Bluetooth lab

- Tune → Gyro steering now offers Linear, Precise center and Quick response. Settings follow the selected controller layout.
- Tune → Bluetooth lab adds optional experimental output and battery reports. Both standard pairing and local touch feedback work without these extensions. Host vibration defaults to Off, has independent strength and limits each pulse to one second. The packet counter records valid incoming effects.
- **Compatibility limitation** — this is experimental protocol support. On our paired Linux PC the cached standard descriptor remained active. Steam recognized ordinary input, but game-driven rumble and PC battery display were not verified. Leave extra reports off for normal play. Enabling them requires Stop and reopen. Re-pairing may be needed and does not guarantee host support.

For developers, output 5 carries an actuator mask, four magnitudes (0–100), duration in 10 ms units and two reserved timing bytes. Delay and repeat are ignored. Input 6 returns battery percentage on request. This is not a complete force-feedback driver.

## 0.9.0 · Game presets and tablet controls

- **Tune → Game presets** saves a named copy of the layout, mappings, output mode, steering, touch surfaces, trigger mode and stick settings. Select it manually before playing. Loading updates that controller's saved layout, global dead zone and trigger preference. Save your current setup first.
- **Tune → Stick response and tablet spacing** offers three stick curves and optional minimum output beyond the dead zone. Wide and Split use available side margins. The editor always shows the centered layout.
- In the editor tap a control for individual opacity. Remappable buttons support Turbo (hold to repeat) or Toggle (tap again to release). T and L markers identify repeat and latch controls. Opening Tune releases held controls. Use these options only where the game permits.
- Layout JSON includes button opacity and behavior. Older layouts still import. Review imported controls before saving. Named presets remain on this device.

## 1.0.0 · Test your controls and tune your display

- **Tune → Local input test** shows live stick coordinates, D-pad direction, triggers and a hexadecimal button mask. Test touches stay on the phone. Exit test to resume Bluetooth input.
- **Tune → Display and touch** offers a black background, optional rejection of touches starting within 8 dp of the pad edge and idle dimming after 30 seconds, one minute or three minutes. These options are off by default. Dimming affects only the Gamepad window.
- **Tune → Bluetooth diagnostics** shows submissions accepted and rejected by Android and the mean time spent submitting a report. This is a local measurement. It cannot measure delivery to a game.
- **Tune → Setup help** covers pairing, older games and cached device layouts.

The standard Bluetooth profile remains the default. Experimental feedback is optional. Do not rely on Steam rumble or a host battery indicator.

### Tested on Android 15 and Linux

- Physical Moto G7 Power over Bluetooth with the display off. Automated touch checks covered all 31 profiles, simultaneous sticks and buttons, release to neutral, layout round trips, presets, turbo, toggle and local test isolation. Steering used simulated angles during this run.
- Steam mapped the controller. A small DOSBox joystick probe detected button input. These checks cover recognition and input, not a full playthrough or every emulator.
- In one 100-event test the median from injected Android touch dispatch to Linux input was 19.52 ms, with 95% at or below 27.24 ms and a maximum of 51.76 ms. This excludes physical touchscreen scanning, game logic and rendering. Results vary by host and radio conditions.
- Physical tablet ergonomics and host-generated rumble remain unverified.
