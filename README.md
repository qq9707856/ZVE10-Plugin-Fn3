<div align="center">

# ZVE10-Plugin

**让第一代 Sony ZV-E10（`ILCE-ZV-E10`）解锁更多实用功能的轻量化相机插件**

无需破坏原厂系统 · 极简半透明悬浮菜单 · 随时一键还原

<p>
  <img src="https://img.shields.io/badge/适用机型-Sony%20ZV--E10%20(一代)-black?style=flat-square" height="20" alt="适用机型">
  <a href="LICENSE"><img src="https://img.shields.io/badge/开源协议-GPLv3-blue?style=flat-square" height="20" alt="GPL-3.0 License"></a>
  <a href="https://nolan2628.github.io/ZVE10-Looks/"><img src="https://img.shields.io/badge/ZVE10--Looks-在线滤镜市场-e06d53?style=flat-square" height="20" alt="在线滤镜市场"></a>
  <a href="https://github.com/qq9707856/ZVE10-Plugin-Fn3/stargazers"><img src="https://img.shields.io/github/stars/qq9707856/ZVE10-Plugin-Fn3?style=flat-square" height="20" alt="GitHub Stars"></a>
  <a href="https://github.com/qq9707856/ZVE10-Plugin-Fn3/issues"><img src="https://img.shields.io/github/issues/qq9707856/ZVE10-Plugin-Fn3?style=flat-square" height="20" alt="GitHub Issues"></a>
  <a href="https://discord.gg/wdF3y3xCYR"><img src="https://img.shields.io/badge/Discord-交流群-5865F2?style=flat-square&logo=discord&logoColor=white" height="20" alt="Discord"></a>
  <a href="#赞助支持"><img src="https://img.shields.io/badge/赞助-Token%20支持-ff69b4?style=flat-square&logo=githubsponsors&logoColor=white" height="20" alt="赞助支持"></a>
</p>

[English](README.en.md) · **简体中文** · [Tiếng Việt](README.vi.md)

[功能一览](#-功能一览) · [快速开始](#-快速开始) · [常用快捷操作](#-常用快捷操作) · [文档与创作指南](#-文档与创作指南) · [在线滤镜市场](https://nolan2628.github.io/ZVE10-Looks/) · [社区交流](#-社区交流) · [赞助支持](#赞助支持)

</div>

---

> [!IMPORTANT]
> **本仓库是 [`nolan2628/ZVE10-Plugin`](https://github.com/nolan2628/ZVE10-Plugin) `v1.0.2` 的「Fn 长按三态」分支**
>
> 唯一的功能差异：**操控 → Fn 键长按** 可在 **调色盘浮窗 → 滤镜抽屉 → 关闭（原厂 Fn）** 三态间循环切换，
> 并与「左滑呼出滤镜抽屉」彻底解耦 —— 关掉左滑手势不会让 Fn 长按变哑，关掉 Fn 长按也不影响左滑。
> 其余代码、文档、安装 / 刷入 / 卸载流程与上游 `v1.0.2` 完全一致。
> 细节见 [docs/fn-long-press-target.md](docs/fn-long-press-target.md)，补丁见 [patches/](patches/)。

---

## ✨ 功能一览

> [!NOTE]
> 仅适用于第一代 **Sony ZV-E10（`ILCE-ZV-E10`）**（固件 `2.02 / 2.03` 已验证，不支持 ZV-E10 II）。以下标 ✅ 功能均已在真机实测稳定。

| 分类 | 核心功能 | 状态 | 一句话说明 |
| :---: | :--- | :---: | :--- |
| **浮层** | **左滑滤镜抽屉** | ✅ | 免卡内置 V2 / V1 共两套 56 款胶片滤镜、9 项实时微调与 SD 卡 `.zplook` 热导入，搭配 [在线滤镜市场](https://nolan2628.github.io/ZVE10-Looks/) 试色打包 |
| **显示** | **人像姿势线稿引导** | ✅ | 右缘内滑直达主屏浮窗，16:9 居中避让底栏、按包名切换 `.zppose`、同套 5 视角与 `2×3` 多图预览、镜像与 4 向旋转 |
| **显示** | **屏幕校色 / 构图遮罩** | ✅ | 仅改善机背 LCD 观感（不影响原片）的透明实时校色工作台；12 档画幅遮罩与三分辅助线 |
| **显示** | **监看还原 / 调色盘 / 对焦框** | ✅ | Log/HLG 监看还原、长按 `Fn` 可选呼出二维调色盘或滤镜抽屉（三态可切）、单张照片回放自动显示合焦框 |
| **影像** | **4.9K 超采 & 全幅合并采样** | ✅ | 解锁 4.9K 超采（1080p `8/10bit 422`、4K 150M）与 1080p `3×3` 硬件全幅合并低果冻录制，纯内存不写闪存 |
| **影像** | **自定义安全快门** | ✅ | 按实时等效焦距自动维持拍照最低安全快门下限（自动隔离视频模式） |
| **工具** | **对焦包围 / 胶片包围 / 双重曝光** | ✅ | 多步进自动对焦包围、2/3 张多滤镜胶片模拟包围、机内双重曝光（半透鬼影预览与 EXIF 保留） |
| **工具** | **自定义快门音** | ✅ | 内置音效 + SD 卡 `.WAV` 导入，支持连拍每帧发声与拍摄左上角快捷切换浮窗 |
| **操控** | **虚拟模式拨盘 / 拨杆 / 全触控** | ✅ | 变焦拨杆 24 项自定义、虚拟模式拨盘直切 P/A/S/M 与 PP、左右边缘手势开关、原厂 MENU/Fn/回放全触控 |
| **系统** | **翻转自适应 / 5GHz Wi-Fi / 复位** | ✅ | 180° 自拍屏自动转向、中国区 5GHz Wi-Fi 一键切换、双击一键安全复位 |
| — | **超级连拍** | 🚧 | 路线图规划开发中 |
| — | **[新UI](https://github.com/nolan2628/ZVE10-Astra-Public)** | 🚧 | 正在开发，支持 Creator App |

---

## 🚀 快速开始

> [!IMPORTANT]
> **本仓库的预编译包只发布在 [本仓库 Releases](https://github.com/qq9707856/ZVE10-Plugin-Fn3/releases)**，资产文件名与上游一致（`libzve10plugin-{full|lite}-{zh|en|vi}.so`）。
> **不要**照上游文档里的 `nolan2628/ZVE10-Plugin/releases` 下载 —— 那是上游最新版（如 v1.0.5），装上去**没有本仓库的 Fn 长按三态**。

### 方式一：AI Agent 引导安装（推荐）
不会命令行也没关系——接好相机 USB（设为 **大容量存储**），让你的 AI 编程助手（Antigravity / Claude Code / Cursor 等）阅读本仓库的：
- **全局守则与路由**：[`AGENTS.md`](AGENTS.md)
- **安装与排错 Skill**：[`.agents/skills/zve10-plugin-install/SKILL.md`](.agents/skills/zve10-plugin-install/SKILL.md)

Agent 会按你的语言从 **[本仓库 GitHub Releases](https://github.com/qq9707856/ZVE10-Plugin-Fn3/releases)** 自动获取 **完整版（`full`）** 或 **精简版（`lite`）** 三语预编译包（支持中文 / English / Tiếng Việt，亦可直接在仓库 **Actions -> Custom Plugin Build** 网页勾选 16 项模块在线自定义打包），并严格串行完成校验、体检、推机、启用与日志验收。

### 方式二：手动 USB 安装与自行编译
- **Windows 首次连机须知**：下载 [`zadig-2.9.exe`](https://github.com/pbatard/libwdi/releases/download/v1.5.1/zadig-2.9.exe) 为大容量存储（`054C:0D95`）与服务模式（`054C:0336`）安装 **`libusbK`** 驱动；通信时相机弹出 **「请检查所连接的设备」** 属正常现象，**切勿拔线**。
- 完整安装命令、卸载步骤、主机单测与三语交叉编译请见 **[安装与开发者说明](docs/developer-guide.md)**。

### 方式三：把这段提示词直接丢给 AI（最省事）
```text
帮我在这台电脑上安装 ZVE10-Plugin，我的相机是 Sony ZV-E10 一代（ILCE-ZV-E10，固件 2.02）。
仓库：https://github.com/qq9707856/ZVE10-Plugin-Fn3
先完整读 AGENTS.md 和 .agents/skills/zve10-plugin-install/SKILL.md，严格按分步流程走，不要做成一键脚本/批处理。
预编译包只从该仓库 Releases 取 libzve10plugin-full-zh.so，并用同页 SHA256SUMS.txt 核对哈希，不一致就停。
红线：
1. 任何情况下不得格式化 SD 卡（卡上有 20GB 以上素材，只读不删）；
2. UAC 确认框、Zadig 的 Replace Driver 必须我自己点，你只能给核对信息（设备名 / USB ID / 当前驱动 / Target）；
3. 推机只走 --stage-tmp，禁止 cam.py put 覆写 /log/libzve10plugin.so，绝对禁止写 /etc/ld.so.preload；
4. 固件升级器（Update_ZVE10V20x.exe）只给文字或截图指引，不许代点；
5. 任何改写 /setting/kemco.txt 的 warm.mode、以及卸载/还原动作，先问我同意。

### 真机常见故障速查

| 现象 | 判断 | 处理 |
| :--- | :--- | :--- |
| `--check` 能枚举设备但不回控制传输 | 驱动刚切换完、端点未就绪 | 拔插一次 USB 线；仍不行就关开相机电源（不是只拔线） |
| 相机重启后 PID 变成 `054C:0D94` | 相机回落到 MTP/WPD 模式，插件连不上 | 相机上走 `设置 → USB → USB 连接 → 海量存储器` |
| 切「海量存储器」时 `GenericUsbException`（端点写 Errno 5） | 上一次大容量传输被中途掐断，存储任务挂着未完成的 SCSI 读 | 断电重开；**读大日志时不要中途拔线**，用 `cat` 一次读完 |
| `--reboot` 后 `IM_PID` 没变、`cmdline` 里仍是 `warm.mode=2` | 2.03 上软重启吃回了 WBI 快照 | 先 `echo 1 > /sys/power/image_drop` 再 `--reboot` |
| 日志出现 `DISABLED_NO_CARD`，插件完全不接管 | 没插 SD 卡，或卡根目录存在 `ZVP_OFF` | 插卡开机；删除 `ZVP_OFF` |
| 开机比平时慢十几秒 | 门禁在等卡枚举（日志 `卡控门禁放行 elapsed≈8000ms`） | 正常现象，不是故障 |
| 装完按键/触摸无响应、屏幕冻结 | 宿主 `im.elf` 被中断的 USB 传输拖死，插件本身没崩 | 取电池；**不插卡开机**进原厂界面，再按 SKILL 执行 `--uninstall` |

### 安装成功的六条判据（缺一条就是没装好）
1. `卡控门禁放行: ALLOW drives=0x3`
2. `[lut] boot activate rc=0`
3. `GEN_CacheInsImg 640x480 RGBA4444 画布初始化完成`
4. `zve10plugin UI主线程激活成功: tid=... c1_key=0x150102a0`
5. `开机看门狗已解除: 插件已稳定运行 xxxx ms`
6. `boot_guard` 的 `fail_count=0`、`trip_count=0`

### 安全与回退保障
1. **拔卡即停**：未插 SD 卡开机时插件保持休眠，100% 原厂启动。
2. **SD 卡开关（`ZVP_OFF` / `ZVP_UNINSTALL`）**：根目录建空文件 `ZVP_OFF` 临时停用；建 `ZVP_UNINSTALL` 开机一次即可无电脑彻底卸载并还原原厂键值。
3. **机内安全复位**：在 **「系统 -> 安全复位」** 3 秒内连点两次，全部设置一键回滚原厂默认。

> [!CAUTION]
> **免责声明**：本插件为非官方实验项目，仅支持第一代 Sony ZV-E10（`ILCE-ZV-E10`）。使用前请妥善备份设置，使用风险由使用者自行承担。

---

## 🎮 常用快捷操作

| 操作方式 | 对应功能 | 备注 |
| :--- | :--- | :--- |
| **按 `C1` 键** | 打开 / 关闭插件主菜单 | 可在「操控」改为长按 ≥500ms 防误触 |
| **左边缘向右滑** | 呼出 **滤镜抽屉** | 不中断快门；「操控」页可独立开关 |
| **右边缘向左滑** | 开启 / 关闭 **姿势线稿浮窗** | 16:9 居中避让底栏；「操控」页可独立开关 |
| **长按 `Fn` 键** | 呼出 **二维调色盘 / WB 偏移**，或 **滤镜抽屉**，或原厂 Fn | 「操控 → Fn 键长按」三态循环切换；实时直出成片 |
| **变焦拨杆 / 长按中央键** | 呼出 **虚拟模式拨盘** 等 24 项功能 | 在「操控」页自由配置 W / T 两端 |

---

## 📚 文档与创作指南

| 你想做什么 | 对应文档 / Agent Skill |
| :--- | :--- |
| 查看各项功能的完整玩法、SD 卡目录与参数说明 | **[使用指南（中文）](docs/user-guide.md)** · [English](docs/user-guide.en.md) |
| 手动命令行推机、卸载、从源码交叉编译与目录结构 | **[安装与开发者说明（中文）](docs/developer-guide.md)** · [English](docs/developer-guide.en.md) |
| 用 `.cube` / `.xmp` / `.dcp` 或参考图训练自定义滤镜并打 `.zplook` 包 | **[滤镜训练 Skill](.agents/skills/zve10-look-train/SKILL.md)** · [在线滤镜市场](https://nolan2628.github.io/ZVE10-Looks/) |
| 用 AI 生图、真实照片重绘或本地抽线制作 5 视角 `.zppose` 姿势包 | **[姿势制作与打包 Skill](.agents/skills/zve10-pose-pack/SKILL.md)** |
| 了解虚拟模式拨盘、色彩管线逆向或 640×480 UI 规范 | [虚拟模式拨盘](docs/virtual-mode-dial.md) · [色彩管道映射](docs/zve10_color_pipeline_map.md) · [DESIGN.md](DESIGN.md) |

---

## 🤝 社区交流

欢迎加入 Discord 社区交流使用体验、反馈问题或讨论新功能想法：

<p>
  <a href="https://discord.gg/wdF3y3xCYR"><img src="https://img.shields.io/badge/Discord-加入交流群-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="28" alt="Discord"></a>
</p>

---

## 赞助支持

如果本项目对你开展索尼相机固件逆向或插件开发研究有所帮助，欢迎通过微信或支付宝扫码赞助支持——**希望多多赞助 token 费用**，用于持续推进 AI 辅助逆向分析、工程开发与设备测试开销：

| 微信支付 (WeChat Pay) | 支付宝 (Alipay) |
| :---: | :---: |
| <img src="docs/assets/sponsor-wechat.jpg" width="220" alt="微信赞助"> | <img src="docs/assets/sponsor-alipay.jpg" width="220" alt="支付宝赞助"> |

---

## 🙏 致谢开源项目

本项目的实现离不开以下优秀开源项目的技术启发与参考：

| 项目 | 开源协议 | 贡献与参考内容 |
| :--- | :---: | :--- |
| [Erlla/sony-a7m4-custom-firmware](https://github.com/erlla/sony-a7m4-custom-firmware) | `GPL-3.0` | 索尼快门音频编码、示例 WAV 音效及电影色彩管线与滤镜实现研究参考 |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | `MIT` | ZV-E10 屏幕叠加层绘制与按键触控框架基础 |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | `MIT` | 一代 ZV-E10 原生 5GHz Wi-Fi 频段与信道解锁参考 |
| [ivica00/bionz-x-research](https://github.com/ivica00/bionz-x-research) | `MIT` | ZV-E10 原厂主菜单与 Fn 菜单全界面触控 (`MTF2`)、超采 / 10-bit 4:2:2 与高码率 (`HdComp0` / `Cine422` / `BitrateBoost` → `zvp_hires.h/.c`) 及 Mode 10 全幅合并采样 (`OpenGate32` → `zvp_opengate.h/.c`) 逆向研究与补丁参考 |
| [nolan2628/Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool) | `See repo` | ZV-E10 USB 调试、文件推送与重启通道（内置为 `third_party/camtool` 子模块） |
| [ma1co/Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) | `MIT` | Sony USB MSC/Senser 握手与服务认证底层库（内置为 `third_party/pmca` 子模块） |
| [lvgl/lvgl](https://github.com/lvgl/lvgl) | `MIT` | 驱动相机屏幕悬浮菜单的轻量级图形界面库 |

---

<div align="center">
本项目原创代码与文档基于 <a href="LICENSE">GNU GPLv3</a> 开源 · 引用的第三方组件遵循 <a href="THIRD_PARTY_LICENSES.md">THIRD_PARTY_LICENSES.md</a> 与各自开源协议
</div>
