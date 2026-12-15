# Last Christmas · 50-Car Tesla Light Show

[All shows](../../../README.md) / [Christmas](../../../README.md#christmas) · [简体中文](README.zh.md)

A female voice counts down from eight. Twenty cars in the outer ring turn on their headlights at eight, then add their rear lights at seven. Each ring stays lit as the next one joins. By one, all 50 cars are glowing.

**[Download by car](#download-by-car)** · [Print the parking map](parking.svg) · [Quick start](START-HERE.txt)

[View the TTBox virtual fleet](../../../assets/last-christmas-countdown.jpg) · Two stills show the countdown at eight (left) and four (right).

| Recording | Fleet | Formation | Duration | Version |
| --- | --- | --- | --- | --- |
| Taylor Swift | 50 × Model 3 Highland (2024+) | Four rings facing outward | 3 min 38 s including the countdown | v1.0 |

## Download by car

Find your number on the map. Numbers run clockwise within each ring. The table starts at the outside and moves inward. Select your car to download its `show.fseq` and `show.mp3`.

| Ring | Front | Rear | Car numbers |
| --- | ---: | ---: | --- |
| Outer | 8 | 7 | [031](031/LightShow/) · [032](032/LightShow/) · [033](033/LightShow/) · [034](034/LightShow/) · [035](035/LightShow/)<br>[036](036/LightShow/) · [037](037/LightShow/) · [038](038/LightShow/) · [039](039/LightShow/) · [040](040/LightShow/)<br>[041](041/LightShow/) · [042](042/LightShow/) · [043](043/LightShow/) · [044](044/LightShow/) · [045](045/LightShow/)<br>[046](046/LightShow/) · [047](047/LightShow/) · [048](048/LightShow/) · [049](049/LightShow/) · [050](050/LightShow/) |
| Third | 6 | 5 | [016](016/LightShow/) · [017](017/LightShow/) · [018](018/LightShow/) · [019](019/LightShow/) · [020](020/LightShow/)<br>[021](021/LightShow/) · [022](022/LightShow/) · [023](023/LightShow/) · [024](024/LightShow/) · [025](025/LightShow/)<br>[026](026/LightShow/) · [027](027/LightShow/) · [028](028/LightShow/) · [029](029/LightShow/) · [030](030/LightShow/) |
| Second | 4 | 3 | [006](006/LightShow/) · [007](007/LightShow/) · [008](008/LightShow/) · [009](009/LightShow/) · [010](010/LightShow/)<br>[011](011/LightShow/) · [012](012/LightShow/) · [013](013/LightShow/) · [014](014/LightShow/) · [015](015/LightShow/) |
| Inner | 2 | 1 | [001](001/LightShow/) · [002](002/LightShow/) · [003](003/LightShow/) · [004](004/LightShow/) · [005](005/LightShow/) |

[Original map (PNG)](layout.png) · [Original map (SVG)](layout.svg) · [Car roster](README.txt) · [File checksums](checksums.sha256)

<details>
<summary>Get all 50 cars with Git</summary>

Run these commands from a folder where you can create a new directory. They download the files for this show into `last-christmas-50/shows/christmas/last-christmas/`.

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/xcoding1024/tesla-multi-car-light-shows.git last-christmas-50
cd last-christmas-50
git sparse-checkout set shows/christmas/last-christmas
```

</details>

## Set up the fleet

For car **031**, copy [its LightShow folder](031/LightShow/) to the root of its USB drive. Each car has its own sequence. The matching MP3 already includes the spoken countdown. Schedule the same start time in Toybox → Light Show on every car.

Cabin lights change color with the music. Leave room for the windows, liftgates and charge port doors to move, and rehearse with a few cars first. [Read the setup guide](../../../docs/setup.md)

We previewed the formation in TTBox, checked the front and rear lights frame by frame during the countdown and verified the audio for all 50 cars. This show has yet to be rehearsed with a physical fleet.

[Get TTBox](https://ttbox.coding1024.com/download) · [Multi-car tutorial](https://ttbox.coding1024.com/guides/tesla-party-light-show-creation) · [TTBox community](https://ttbox.coding1024.com/party)

Choreography, maps and documentation © 2026 TTBox / xcoding1024 · [CC BY 4.0](../../../LICENSE). Credit TTBox, link to the show and license, and note any changes. The Taylor Swift recording and countdown audio are excluded from this license. Audio rights remain with their respective owners.
