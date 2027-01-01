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

These are original touchscreen layouts based on familiar control arrangements. All send one standard Bluetooth HID gamepad report. Profile names describe controls and do not imply affiliation, console compatibility or support for proprietary hardware features. There is no hardware authentication, adaptive resistance, gyro, host rumble or native console protocol. The app sends inputs to the selected host. It stores preferences and the last host locally, requests no Internet permission and includes no PC software.

Test setup uses Android 15, Linux, Steam and SDL. Performance depends on the phone, radio environment and game. This repository distributes signed APKs and documentation.

## 0.3.0 · Modern controller library

Nine layouts with previews, favorites and last-selection recall. Xbox Series and Xbox 360 use offset sticks. DualSense, DualShock 4 and DualShock 3 use symmetric sticks and symbols. Switch Pro swaps face positions. Steam Controller uses a directional disc and right analog disc. Steam Deck places both sticks high. D-pad first favors directional play. Pad-shaped controls send joystick, D-pad or button inputs.

## 0.4.0 · Retro controllers

The Retro tab adds Atari 2600, NES, Game Boy, Game Boy Advance, SNES, Genesis three and six button, Saturn, Dreamcast, Nintendo 64, GameCube and PlayStation layouts. Use Steam Input or the emulator's mapping menu to assign the generic gamepad controls. Six-button layouts map A/B/C to A/B/LB and X/Y/Z to X/Y/RB. The Nintendo 64 C cluster uses the right stick. GameCube uses the right stick for C and RB for Z. Simplified profiles intentionally omit unused controls.

## 0.5.0 · Arcade and specialty layouts

Nine new profiles bring the total to 30. Arcade curve and Arcade straight use a stick and six action buttons. Fightpad uses a D-pad. Leverless supports diagonal combinations and cancels opposing directions. Pong and Racing steer with the left horizontal axis. Drag along the top half of the wheel. Racing pedals and Flight thrust vary with vertical position. Rhythm offers six lanes. Trackball translates swipe movement to the left stick.

These use standard gamepad inputs. Bind axes and buttons in your game or emulator as needed. The wheel uses touch, and Trackball does not send mouse events.

Controller previews and play surfaces now use profile-specific colors. Pressed controls have a bright outline. Layout spacing is checked for collisions.
