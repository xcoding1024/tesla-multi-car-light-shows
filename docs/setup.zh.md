# 特斯拉多车联动灯光秀现场指南

[全部节目](../README.zh.md) · [English](setup.md)

## 出发前

1. 对照节目页核对车型和年款。确认每辆车的玩具箱里有灯光秀，并找到支持数据传输的 USB 接口。
2. 下载并解压整包，保留所有编号文件夹。打开车位图，给每位车主分配一个编号。
3. 每车准备一只专用 U 盘，贴上对应编号。可使用 exFAT 或 FAT32 格式，根目录不要放 `TeslaCam` 文件夹、车辆软件或地图更新文件。**格式化会清空 U 盘，请先备份。**

### 以 007 号车为例

打开 `007` 文件夹，只将里面的 **LightShow** 文件夹复制到 007 号 U 盘根目录。打开 U 盘，核对文件位置。

```text
U 盘/
└── LightShow/
    ├── show.fseq
    └── show.mp3
```

每只 U 盘里的文件名都一样，灯光顺序随车位而变。请保留配套的原版音频和倒计时。两辆车互换车位时，也要互换 U 盘。

## 现场排练和正式演出

1. 选择平坦、空旷的场地，按车位图的编号和车头箭头停车。图中只表示相对位置，请给尾门等活动部件留足空间。
2. 挂入驻车挡，将对应的 U 盘插入支持数据传输的接口。进入**玩具箱 → 灯光秀**，选择预约播放，找到 U 盘中的自定义节目。
3. 预留足够的准备时间，所有车辆预约同一时刻。按车机提示操作，人员下车、关好车门后远离车辆。
4. 先用相邻的几辆车排练，核对倒计时、音量和灯光移动方向。排练结束后，全车队重新预约正式演出时间。

## 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 找不到自定义节目 | 确认 USB 接口支持数据传输，核对上图中的文件夹名称和层级。 |
| 某辆车亮灯顺序不对 | 检查 U 盘标签、源文件夹编号与实际车位是否一致。 |
| 音乐起点不一致 | 重新复制对应车号的两个配套文件，确认所有车辆选择同一版本和预约时间。 |

[TTBox U 盘安装指南](https://ttbox.coding1024.com/zh/guides/tesla-light-show-usb?utm_source=github&utm_medium=referral&utm_campaign=multi_car_light_shows&utm_content=setup_zh) · [故障排查](https://ttbox.coding1024.com/zh/guides/tesla-light-show-not-working?utm_source=github&utm_medium=referral&utm_campaign=multi_car_light_shows&utm_content=setup_zh) · [特斯拉官方自定义灯光秀指南](https://github.com/teslamotors/light-show)
