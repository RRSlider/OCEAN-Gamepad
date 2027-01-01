# OCEAN Gamepad

Turn an Android phone or tablet into a wireless Bluetooth game controller for PC games, Steam and emulators. No USB receiver, desktop server, Wi-Fi or account required.

[Download the signed Android APK](https://github.com/RRSlider/OCEAN-Gamepad/releases/latest/download/OCEAN-Gamepad.apk) · [Release history](https://github.com/RRSlider/OCEAN-Gamepad/releases)

## Connect

1. Use Android 12 or newer with Bluetooth HID Device support and a computer with classic Bluetooth. Install the APK, launch in landscape, enable Bluetooth and grant Nearby devices.
2. Open **Devices → Pair a new computer**, approve temporary visibility, and select your phone from the computer. Confirm matching codes. Tap the paired computer under Devices.
3. In Steam, look under Settings → Controller for the phone's Bluetooth name. Games using SDL can usually use the default mapping. Games that require XInput may need Steam Input or manual mapping.
4. Tap the current controller name to browse profiles. Tap a preview to select it or use ☆ to favorite it. The app remembers the last choice. Settings lets you change the dead zone, haptics, analog triggers and Bluetooth keep-alive. The latter can increase battery usage. For partial pressure, enable analog triggers and drag down from LT or RT.
5. Use Stop to release Bluetooth. Automatic reconnection targets your last successful computer. The Touch shortcut is optional and requires the separate compatible OCEAN Touch app. Both apps share a Bluetooth identity. If only a mouse and keyboard appear after upgrading from an older Touch pairing, remove the old pairing on both devices and pair again with Gamepad open.

## Compatibility and privacy

These are original touchscreen layouts based on familiar control arrangements. The 30 gamepad profiles use the same Bluetooth HID gamepad report. The optional PC Shooter layout uses the paired keyboard interface. Profile names describe controls and do not imply affiliation, console compatibility or support for proprietary hardware features. There is no hardware authentication, adaptive resistance, gyro, host rumble or native console protocol. The app sends inputs to the selected host. It stores preferences and the last host locally, requests no Internet permission and includes no PC software.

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
