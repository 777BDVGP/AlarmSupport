# AlarmSupport — firmware updates

This repository only publishes **firmware** for a home support controller
(alarm, gate, buzzer, domestic and borehole control) on a WEMOS LOLIN S2 Mini
(ESP32-S2). The source code is private and is not published here.

The controller's **ABOUT** page uses this site for its firmware update:

- **CHECK FOR UPDATE** reads [`docs/version.json`](docs/version.json)
  (served at https://777bdvgp.github.io/AlarmSupport/version.json).
- **INSTALL FROM GITHUB** downloads `docs/firmware/alarmsupport.bin` over HTTPS,
  checks that it is firmware for this controller, and installs it into the spare
  slot. Settings, logs and saved WiFi networks are kept.
- **GO BACK** returns to the version that was installed before.

The firmware contains no WiFi networks or passwords; the controller keeps its
own saved networks and login password.
