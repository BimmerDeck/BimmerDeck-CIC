# BimmerDeck 0.6.2

**English** | [Русский](README.ru.md)

<img src="logo/BimmerDeck.png" width="160" alt="BimmerDeck">

**[Download the Windows installer (exe)](https://github.com/BimmerDeck/BimmerDeck-CIC/raw/main/BimmerDeck-0.6.2.exe)** | [Archive for the USB stick (zip)](BimmerDeck-0.6.2-USB.zip)

> **Preview.** 0.6.2 has been tested on a PC, in an emulator of the CIC processor and with a copy of the stock installer: all tests pass and everything works there. The previous version 0.5.5 runs in a car; the car test of 0.6.2 is still to come.

![Screens](docs/screens-en.png)

Menu of the USB stick:

![Menu of the USB stick](docs/menu-en.png)

The pictures come from the PC test, the values in them are examples.

Telemetry for the BMW CIC HIGH head unit (hard disk, 1280x480 screen) in the style of the factory menus. It runs as an app of [CIC Plugin Framework](https://github.com/josemalm32/cic-plugin-framework) (CFW) 0.12 and does not change BMW files or CarPlay.

The interface is in Russian and English. It follows the language of the CIC and can be switched in the settings.

## What it shows

- **Sport gauges:** power and torque dials with six more values.
- **Track gauges:** the whole screen with an RPM bar, two large dials and six values; hot oil and coolant turn red.
- **Sensors:** eight values of your choice, such as temperatures, pressures, voltage, fuel level and consumption.
- **Trip:** a car on the road to the pump shows the range, with time, distance, fuel, averages and maximums below. A push switches between "Trip" and "Total"; the screen settings save to USB and reset each separately. The car body can be chosen from 28 models that had a CIC.
- **Particulate filter:** a drawing of the filter whose cells light up as soot builds up (the full scale is 40 g, not a BMW limit); soot, ash, pressure, temperature and regenerations; on petrol cars an "Engine" screen instead.
- **Refuelling log:** refuellings are noticed and recorded by themselves, the price can be added.
- **Fault memory:** reads all control units and clears faults.
- **Performance timer:** 0-100, 80-120, 100-200 km/h, 1/4 mile, braking and others.
- **Top line in the CIC menus:** up to four values, for example consumption, range and temperatures.

Every place on the gauges and the sensor screen can be set to another value, units are metric or imperial, and scales adapt to tuned engines.

## What has been tested

- In a car, an E91 320d of 2012 (N47D20C): version 0.3.0 with its screens, fault memory, fuel level and top line; in 0.5.1 and 0.5.2 the menu of the USB stick opened and the controller worked in it, but installing from it did not. In 0.5.4 the installation worked, the screens open and engine values arrive. In 0.5.5 the screen gives way to CarPlay, which the controller then operates.
- On a PC and an SH4 emulator only: everything new in 0.5.6 to 0.6.2 (smooth needles and numbers, screens prepared in advance, turning through the screens, the compatibility check, the new filter screen, the trip on a USB stick, the own menu, the range from the cluster, the car body, deleting a refuelling), and also other engines and the UDS protocol.
- Codes and scales for other engines come from open projects and have not been checked in cars. Fuel consumption is calculated.

## Installation

### USB stick from Windows

![Windows installer](docs/installer-en.png)

`BimmerDeck-0.6.2.exe` prepares the stick by itself: formats it as FAT32, writes BimmerDeck, checks it by reading it back and ejects the stick. No internet is needed, the archive is inside. Instructions and common problems are built in.

- **Formatting erases everything on the stick.** The program shows what is on it and asks first. If the stick already has BimmerDeck, only its files can be updated. External drives are not listed.
- "Install at once, no menu" is on by default: in the car just insert the stick, the CIC restarts by itself.
- There is no paid digital signature, so Windows says "Unknown publisher": "More info", "Run anyway". Administrator rights are needed for formatting.
- The installer has been tested in Wine and ReactOS with virtual sticks. The test on real Windows is still to come: use a stick without files you need.

### USB stick by hand

1. Unpack the archive to the root of an empty FAT32 stick: `copie_scr.sh`, `CFW`, `BimmerDeck` and `plugins` must be in the root.
2. Switch the ignition on, wait for the CIC to start and insert the stick.
3. If CFW is missing, the CFW installer installs it together with BimmerDeck and restarts the CIC. That is all.
4. If CFW is already there, after a few seconds a menu opens by itself over the CIC screen. Turn and press the iDrive controller to use it. Once it is open, the stick is no longer needed.
5. Choose "Install BimmerDeck" or "Update BimmerDeck". A bar shows the progress. After an update or a removal choose "Restart the CIC". Do this only while parked.

The menu has: install; update and remove (shown only when the program is installed); restart the CIC; compatibility; CIC version; credits and licences; language; close. It opens every time the stick is inserted and is not installed on the CIC. It closes by itself after two minutes without input. The "CICPulse Setup" entry of version 0.4 is removed.

**Use the menu only while parked and close it before driving:** while it is open it can cover the picture of the rear view camera.

The menu reads the controller from the memory of the BMW program, as the install menu of `bmw-cic-mmi` does, and disconnects the BMW screen from it meanwhile. If the menu does not open, or the controller is not found on your CIC version, BimmerDeck installs itself and the screen shows the result. If the controller does not work after the menu, insert the stick again or restart the CIC.

Optional empty files on the stick:

| File | What it does |
| --- | --- |
| `BimmerDeck/check` | only checks compatibility: installs and changes nothing, the result is on the screen and in `BimmerDeck.TXT` |
| `BimmerDeck/force` | first installation even if the check found an obstacle |
| `BimmerDeck/auto` | installs or updates BimmerDeck at once with the CFW installer, without the menu, and restarts the CIC; with the same version already installed the menu opens |
| `BimmerDeck/update_cfw` | runs the CFW installer to replace another CFW version with 0.12.0 |
| `CFW/uninstall` | removes CFW (together with `CFW/uninstall_apps`, also the apps and their data) |
| `cicfw-noautostart` in the root | apps do not start by themselves while the stick is in: for restart loops |

The compatibility check reads the HMI version, the `REMOTE_HMI` coding, whether CFW is there and the free space. It also runs by itself: before the first installation (nothing is written to a CIC that is certainly not compatible) and in the stick menu under Compatibility. It never changes the coding.

Another CFW already in the car is left alone unless `update_cfw` is present. Reports: `BimmerDeck.TXT`, `CFWINSTALL.TXT`.

## Controls

- The CIC list has one entry, BimmerDeck: press "Open BimmerDeck" and its own menu opens on the whole screen. Its ten tiles are sport gauges, track gauges, sensors, trip, particulate filter ("Engine" on petrol cars), last refuelling, refuelling log, fault memory, performance timer and settings. Turn the controller or push it sideways to move over the tiles, press to open.
- Turning the controller goes through the screens in a circle, without the CIC menu: sport dials, track dials, sensors, trip, particulate filter, last refuelling, fault memory, acceleration timer. In the refuelling list, an open fault list, while editing and in the settings it moves the selection as usual; during an acceleration run the screen does not change.
- Controller to the left or BACK: go back, as the tab with the arrow at the left edge reminds; from a screen to the menu, from the menu to the CIC (to the left only from the leftmost tiles). Hold the controller for 2 seconds: settings of the screen, where you choose what each place shows. In the settings every press applies the choice at once. On CIC units that do not report the release of the controller (2009-2010) a press opens the settings of the gauges.
- When CarPlay (`bmw-cic-mmi`) appears, BimmerDeck closes its screen so that the controller goes to CarPlay.
- To delete a refuelling, hold the controller on its row in the log or on the refuelling screen: it is the first item of the menu and needs a second press.
- "Settings": top line and its values, warnings, units, source of the range, car body, language, exchange with the USB stick, default settings, about the developer. The icon of the top line is one of the three that CFW allows; the line cannot be shown without an icon.
- A value that the car does not have is left out of screens and lists, and another takes its place. A sensor counts as missing when the control unit has given an impossible value ten times in a row.
- The top line shows up to four values separated by " | ": temperatures, consumption now and average, range, trip distance, average speed and others. The range comes from the instrument cluster through the CIC when the CIC passes it on; the settings can switch to a calculation from the fuel in the tank and the average consumption. The calculation is also used when the CIC sends nothing, and the trip screen says so. Until the program has driven enough, the usual consumption of such an engine is included, for example 6.5 l/100 km for a four-cylinder diesel; from 100 km on only the measured one counts. If the line is longer than the 63 characters that CFW accepts, spaces and some units are left out.
- "Auto scale" in the settings of the sport gauges and the track gauges, for tuned cars: when power, torque or boost stays above the end of the scale, the scale grows to the next step and stays so. Without the check mark the limit does not change. Power, torque and boost scales can also be set by hand there.
- "Frames per second" in the screen settings is the measured drawing speed while the needles move.

## Acceleration timer

Hold the controller for 2 seconds to choose the runs with check boxes: 0-50, 0-100, 0-200, 60-100, 80-120, 100-200 km/h, 1/8 and 1/4 mile, braking 100-0. With miles selected: 0-30, 0-60, 0-100, 30-50, 50-70, 60-130 mph, braking 60-0.

A run starts by itself while this screen is open: from standstill when the car moves off after a full stop, rolling when it passes the lower speed. Lifting off the throttle discards an unfinished run. Best results are saved.

Times are not measured by GPS but from the speed of the engine unit (most diesels with the KWP protocol), in other cars from the speed that the CIC provides. It does not come continuously, so the bottom of the screen shows an estimate of the error. The constant error of the speedometer is not included. Measure only on a closed course and do not look at the screen while accelerating.

## Engines

168 control unit variants in 77 profiles: diesel M47, M57, N47, N57, petrol N43, N45, N46, N51-N55, N62, N63, N73, N74, S54, S55, S63, S65, S85 and others. The available values differ. If the control unit is not recognised, the top of the screen shows "Unknown unit" with its number: please send it together with `plugin.log`. "Save data to USB" in the settings also writes `diag.txt` to the stick: a log with the polling rate and screen events.

## Fault memory

Reading and clearing over KWP and UDS. Clearing works only with the engine off and needs a second press. There are 384 description tables. In the English interface the names of the faults are shown as in the catalogue, many of them in German.

## Data

Trips and refuellings are saved every 5 seconds while something changes, when a screen is closed and after the engine stops, and survive an update. Nothing is sent to the internet.

The trip can be taken away on any FAT32 stick, with nothing to prepare on it: Trip screen, hold the controller, Save to USB. It writes a text file `CFW_DATA/cic-telemetry/trip-YYYY-MM-DD-HHMM.txt`, a new one each time.

If the voltage or the fuel level is off, put `CFW_DATA/cic-telemetry/telemetry.cfg` on the stick and choose "Load settings from USB":

```
volt_scale=0.000389
tank_scale=0.0078125
```

## Licence

Free for noncommercial use. Changing the program, taking its code apart and publishing copies are not allowed: see `TERMS.txt`. Parts of other authors keep their own licences: see `NOTICE.txt` and `CFW-LICENSE.md`. Not affiliated with BMW AG; BMW and iDrive are its trademarks. No warranty: you install it at your own risk. Do not operate the screen while driving.
