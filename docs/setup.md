# Setting up a synchronized Tesla light show

[All shows](../README.md) · [简体中文](setup.zh.md)

## Before you arrive

1. Check the model and year on the show page. Confirm each car has **Toybox → Light Show** and a USB port that supports data.
2. Download and extract the full ZIP. Keep its numbered folders together. Open the parking map and assign each driver a number.
3. Label one USB drive per car. Use a separate drive without a top-level `TeslaCam` folder, vehicle software or map updates. exFAT and FAT32 are common options. **Back up your files before formatting. Formatting erases the drive.**

### Example for car 007

Copy the **LightShow** folder from `007` to the top level of drive 007. Open the drive and check that the two files are exactly here.

```text
USB/
└── LightShow/
    ├── show.fseq
    └── show.mp3
```

Every car uses the same filenames. The sequence depends on the parking position. Keep the supplied audio with its sequence, including any countdown. If two drivers swap positions, swap their USB drives too.

## At the venue

1. Choose a clear, level area. Match the parking numbers and front arrows. Leave room for moving parts, including the liftgate. The map shows relative positions only.
2. With each car in Park, connect its drive to a data-capable USB port. Open **Toybox → Light Show**, choose **Schedule Show** and select the custom show from the USB drive.
3. Agree on a start time far enough ahead for every driver. Set the same time in each car, follow the touchscreen prompts, exit and close all doors. Keep everyone clear of the cars.
4. Rehearse with a few neighboring cars. Check the countdown, sound level and direction of the wave. Once the rehearsal ends, repeat the scheduling steps for the whole fleet.

## If a car misses its cue

| Symptom | Check first |
| --- | --- |
| The custom show is missing | Confirm that the USB port supports data, then check the folder name and location shown above. |
| A car flashes out of order | Match the drive label and folder number to that car’s position on the map. |
| The music starts at a different point | Restore the supplied pair of files. Make sure every driver selected the same show version and start time. |

[TTBox USB guide](https://ttbox.coding1024.com/guides/tesla-light-show-usb?utm_source=github&utm_medium=referral&utm_campaign=multi_car_light_shows&utm_content=setup_en) · [Troubleshooting](https://ttbox.coding1024.com/guides/tesla-light-show-not-working?utm_source=github&utm_medium=referral&utm_campaign=multi_car_light_shows&utm_content=setup_en) · [Tesla’s custom light show guide](https://github.com/teslamotors/light-show)
