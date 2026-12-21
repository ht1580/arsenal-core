# Arsenal Core

[Apex Legends Arsenal](https://github.com/ht1580/htl-tacz-car) 的必装前置。提供物品装卸、皮肤与即用配件槽、粒子、动态材质和分层音效支持。**只装 Core 不会增加枪械。**

## NeoForge 1.21.1

**[下载 Arsenal Core 0.1.1](https://github.com/ht1580/arsenal-core/releases/download/v0.1.1-neoforge-1.21.1/arsenalcore-0.1.1-mc1.21.1-neoforge.jar) · [发布说明](https://github.com/ht1580/arsenal-core/releases/tag/v0.1.1-neoforge-1.21.1) · [安装武器本体](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1)**

Core 在客户端和服务端的 `mods/` 各放一份，不解压。运行 Core 只需下表前三行环境，**不依赖 Acoustics 和 Mesh Loader**。**Full r1 已包含此版 Core、武器 0.1.2、所有模组前置、四个 HT 客户端工具及 Axle 适配版。** 使用一体包无需重复安装。以下链接供核对依赖或单独使用 Core。

| 下载（点击组件名） | 安装位置 | 依赖与用途 |
|---|---|---|
| [64 位 Java 21](https://adoptium.net/temurin/releases/?version=21) · [Minecraft Java 1.21.1](https://www.minecraft.net/en-us/download) | 双端运行环境 | 启动器已有对应 Java 无需另装 |
| [NeoForge 21.1.268](https://maven.neoforged.net/releases/net/neoforged/neoforge/21.1.268/neoforge-21.1.268-installer.jar) | 双端，安装到 1.21.1 | 依赖上行环境，安装器不放进 mods |
| [TaCZ 1.2.0-hotfix2](https://modrinth.com/mod/timeless-and-classics-zero/version/ynVt8gti) | 双端 mods | 选择 NeoForge 版；下列组件均使用该版游戏与加载器 |
| [Arsenal Core 0.1.1](https://github.com/ht1580/arsenal-core/releases/download/v0.1.1-neoforge-1.21.1/arsenalcore-0.1.1-mc1.21.1-neoforge.jar) | 双端 mods | 需要 TaCZ，提供公共逻辑。不要替换成 Forge 0.1.0 |
| [Arsenal Acoustics 0.1.0](https://github.com/ht1580/htl-tacz-car/releases/download/v0.1.1-arsenal-acoustics-neo121/Arsenal-Acoustics-0.1.0-mc1.21.1-neoforge.jar) | 客户端 mods | 声音前置，依赖 TaCZ 1.2.x。使用本体时必装；不是 Core 的替代品 |
| [TaCZ Mesh Loader 0.3.0](https://modrinth.com/mod/tacz-mesh-loader/version/br1MuS1v) | 客户端 mods | 依赖 TaCZ，枪模显示必需 |
| **[Apex Legends Arsenal 0.1.2 · Full r1](https://github.com/ht1580/htl-tacz-car/releases/download/v0.1.2-arsenal-neo121-full-r1/Apex-Legends-Arsenal-0.1.2-NeoForge-1.21.1-Full-r1.zip)** | 解压到实例根目录 | 11 个 JAR + 733 份枪包文件；含本表所有模组，不含游戏或加载器 |
| [HT Input 1.2.0](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1) | 客户端 mods | 双键、滚轮、轮盘、FPS、两位小数灵敏度、120 FOV 滑块；叠加 Lurch 需搭配本包 Axle |
| [HT FOV 1.2.0](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1) | 客户端 mods | 投影和 4:3 拉伸，TaCZ 可选；模组 ID 为 apexfovmdh |
| [HT Optics 1.0.0](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1) | 客户端 mods | 依赖 TaCZ 1.2.x，不依赖武器包；设置页用 Cloth Config |
| [HT Speed 1.0.0](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1) | 客户端 mods | 右上角显示水平速度 block/s，无其他模组前置 |
| [Axle 1.2.0-alpha.29-htl.4](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.2-arsenal-neo121-full-r1) | 使用身法时双端 mods | Unikon 的 MIT 项目，HTL 适配版；替换旧版，不与原版并装 |
| [Cloth Config 15.0.166](https://modrinth.com/mod/cloth-config/version/hKRoaPL6) | 客户端 mods，可选 | NeoForge 版。用于 TaCZ 设置界面，包括枪声强度与开镜准心颜色 |
| TaCZ 内置库 | 无需另装 | BCEL 6.6.1、Commons Math 3.6.1、LuaJ Core/JSE 3.0.8-figura、Simple Bedrock Model 2.6.4 |

**SHA-256**

```text
dec2e4f2f5f9c1a42a42b4cf2ec8af33887975e261a6f345a0c03328df948cdf  arsenalcore-0.1.1-mc1.21.1-neoforge.jar
```

---

## Forge 1.20.1

**[下载 Arsenal Core 0.1.0 · JAR](https://github.com/ht1580/arsenal-core/releases/download/v0.1.0/arsenalcore-0.1.0.jar)**　·　[发布说明](https://github.com/ht1580/arsenal-core/releases/tag/v0.1.0)　·　[下载武器本体](https://github.com/ht1580/htl-tacz-car/releases/tag/v0.1.0-arsenal-nemesis-rui)

## 安装

**[完整前置与下载表（含间接依赖、客户端专用项和内置库）](https://github.com/ht1580/htl-tacz-car/blob/main/README.md#forge-1201)**

Core 本身需要 Minecraft Java 1.20.1、Forge 和 TaCZ，不依赖 Mesh Loader。安装武器包时，客户端才需要额外的模型加载器。

1. 使用 Minecraft Java 1.20.1，安装 [Forge](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html) 和 [TaCZ](https://modrinth.com/mod/timeless-and-classics-zero/version/AZ6eoM0j)。本次测试组合为 Forge 47.4.32、TaCZ 1.2.0-hotfix2。
2. 下载 `arsenalcore-0.1.0.jar`，**不用解压**，直接放到所选实例的 `mods/`。多人游戏客户端和服务端都需要。已有同一份 Core 则保留一份，勿重复安装。
3. 使用武器包时另装 [Apex Legends Arsenal 及它的枪包](https://github.com/ht1580/htl-tacz-car#readme)，客户端还需 [TaCZ Mesh Loader 0.3.0](https://modrinth.com/mod/tacz-mesh-loader/version/0.3.0) 显示网格模型。

## 版本与排错

- 模组 ID：`arsenalcore`。本版与旧 Stability 包内的 Core 字节一致，已有该文件可以直接使用。
- 提示缺少 `arsenalcore`，检查是否放进了当前实例的 `mods/`，不要放进 `tacz/`。提示重复模组时按 ID 检查，不要只改文件名。
- 这里是二进制发布页；请下载 Releases 中的 JAR，不要下载 GitHub 自动生成的 Source code 压缩包。
- [与内容模组的接口说明](https://github.com/ht1580/htl-tacz-car/blob/main/ARSENAL-CORE.md)

SHA-256 · `arsenalcore-0.1.0.jar`

`cedd67777f480f65e22ef43c08d4c825afe23585f7df6d1da2afc82c8bd3fff6`
