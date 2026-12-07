# MotoGuide 全国路网省包数据（v2）

摩托车导航设备使用的全国分省路网数据包。数据源自 OpenStreetMap，
经瓦片化处理为 RV20 格式（GCJ-02 坐标，1km 网格）。

## 使用方法

1. 进入 [Releases 页面](../../releases)，下载需要的省份 `.bin` 文件（不确定要哪个就全下）
2. TF 卡根目录**手动新建文件夹** `chinaroadlines_v2`
3. 把下载的 bin 文件**拷贝**进该文件夹

最终目录结构：

```
TF卡根目录/
└── chinaroadlines_v2/
    ├── anhui_v2.bin
    ├── beijing_v2.bin
    ├── ...
    └── zhejiang_v2.bin
```

> `manifest.json` 是全部省包的清单（版本/大小/sha256），可用于校验下载完整性，**不需要**拷进 TF 卡。

## 文件清单

共 34 个省级包（含港澳台），数据更新于 2026-11-12，合计约 1.79 GB。

| 省份 | 文件 | 大小 | 版本 |
|------|------|------|------|
| 北京 | `beijing_v2.bin` | 26.8 MB | 1.0 |
| 天津 | `tianjin_v2.bin` | 15.4 MB | 1.0 |
| 河北 | `hebei_v2.bin` | 93.1 MB | 1.0 |
| 山西 | `shanxi_v2.bin` | 42.9 MB | 1.0 |
| 内蒙古 | `neimenggu_v2.bin` | 159.7 MB | 1.0 |
| 辽宁 | `liaoning_v2.bin` | 25.2 MB | 1.0 |
| 吉林 | `jilin_v2.bin` | 40.8 MB | 1.0 |
| 黑龙江 | `heilongjiang_v2.bin` | 48.9 MB | 1.0 |
| 上海 | `shanghai_v2.bin` | 16.5 MB | 1.0 |
| 江苏 | `jiangsu_v2.bin` | 81.9 MB | 1.2 |
| 浙江 | `zhejiang_v2.bin` | 71.8 MB | 1.0 |
| 安徽 | `anhui_v2.bin` | 62.5 MB | 1.0 |
| 福建 | `fujian_v2.bin` | 43.7 MB | 1.0 |
| 江西 | `jiangxi_v2.bin` | 51.8 MB | 1.0 |
| 山东 | `shandong_v2.bin` | 57.5 MB | 1.3 |
| 河南 | `henan_v2.bin` | 60.8 MB | 1.0 |
| 湖北 | `hubei_v2.bin` | 59.1 MB | 1.0 |
| 湖南 | `hunan_v2.bin` | 52.4 MB | 1.0 |
| 广东 | `guangdong_v2.bin` | 95.0 MB | 1.0 |
| 广西 | `guangxi_v2.bin` | 56.8 MB | 1.0 |
| 海南 | `hainan_v2.bin` | 6.0 MB | 1.0 |
| 重庆 | `chongqing_v2.bin` | 40.5 MB | 1.0 |
| 四川 | `sichuan_v2.bin` | 137.4 MB | 1.0 |
| 贵州 | `guizhou_v2.bin` | 41.2 MB | 1.0 |
| 云南 | `yunnan_v2.bin` | 99.3 MB | 1.0 |
| 西藏 | `xizang_v2.bin` | 44.5 MB | 1.0 |
| 陕西 | `shaanxi_v2.bin` | 79.4 MB | 1.0 |
| 甘肃 | `gansu_v2.bin` | 82.9 MB | 1.0 |
| 青海 | `qinghai_v2.bin` | 28.7 MB | 1.0 |
| 宁夏 | `ningxia_v2.bin` | 14.6 MB | 1.0 |
| 新疆 | `xinjiang_v2.bin` | 38.5 MB | 1.0 |
| 台湾 | `taiwan_v2.bin` | 0.1 MB | 1.0 |
| 香港 | `hongkong_v2.bin` | 15.5 MB | 1.0 |
| 澳门 | `macau_v2.bin` | 2.1 MB | 1.0 |

## 数据说明

- 来源：OpenStreetMap（2026-08-05 中国区域数据快照）
- 坐标：GCJ-02
- 格式：RV20（1km 网格瓦片，含等级路网 + 水系 + 面要素）
- 全部省包使用全国统一网格 origin(72,17)，跨省路线无缝衔接

## 许可证

本数据库为 OpenStreetMap 衍生数据库，依据
[ODbL 1.0（开放数据库许可）](https://opendatacommons.org/licenses/odbl/1-0/)
以同一许可开放发布（全文见 [LICENSE](LICENSE)）。

- 数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)
- 依 ODbL 1.0 条款：可自由使用、共享、修改本数据库；制作并公开衍生数据库时，须以 ODbL 1.0 同样开放
