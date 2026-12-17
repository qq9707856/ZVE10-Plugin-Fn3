# Fn 长按目标三态（本分支新增）

本仓库 = 上游 `nolan2628/ZVE10-Plugin` **v1.0.2** 全量代码 + 一个「Fn 长按目标可选」补丁。
除补丁涉及的 5 个文件外，其余文件与上游 v1.0.2 逐字节一致；安装 / 刷入 / 卸载流程仍走
[`.agents/skills/zve10-plugin-install/SKILL.md`](../.agents/skills/zve10-plugin-install/SKILL.md)。

## 一句话说明

「操控 → Fn 键长按」从原来的**二态**（开调色盘 / 关闭）升级为**三态循环**：

```
调色盘浮窗  →  滤镜抽屉  →  已关闭（原厂 Fn）  →  调色盘浮窗  …
```

变焦拨杆页**不动**，仍保持上游 v1.0.2 的行为。

## 为什么需要它

v1.0.2 里两个入口互相牵连：

| 入口 | 走哪个开关 | 问题 |
| :--- | :--- | :--- |
| 左滑手势开滤镜抽屉 | `操控 → 左滑呼出滤镜抽屉`（`edge_swipe_enabled`） | 共享门禁 |
| Fn 长按开调色盘 | `操控 → Fn 键长按`（`fn_long_enabled`） | 想开抽屉只能靠左滑 |

而 `zvp_input_can_open_lut_drawer()` 的门禁里**把 `edge_swipe_enabled` 一起查了进去**，
所以「关掉左滑手势」会让 Fn 长按这条路也跟着哑掉；反过来，Fn 长按此前也永远开不出滤镜抽屉。

## 改动清单（5 个文件）

1. `include/zvp_core.h`
   - `zvp_input_state_t` 新增 `uint8_t fn_long_target;`（`0` = 调色盘浮窗，`1` = 滤镜抽屉）
   - 新增 `zvp_input_set_fn_long_target()`、`zvp_input_can_open_lut_drawer_by_key()`
2. `src/zvp_input_hook.c`
   - Fn 按键分支：`want_palette = fn_long_enabled && target == 0`、`want_drawer = fn_long_enabled && target == 1`
   - 新增 `ZVP_ACT_TOGGLE_LUT_DRAWER` 的长按分支与收尾处理（门禁不过时只吞键 `ZVP_ACT_CONSUME_SYS`，不回放原厂，避免在菜单里误触发）
   - `zvp_input_tick()` 的 500 ms 长按判定按 `fn_long_target` 分流
   - **新增按键专用门禁** `zvp_input_can_open_lut_drawer_by_key()`：只查「插件菜单未开 / 抽屉未开 / 非回放 / 非原厂 UI」，**不查 `edge_swipe_enabled`**
3. `src/zvp_entry.c`
   - 持久化字段 `pb_reserved[1]` 由布尔扩成三值：`0` = 调色盘、`1` = 关闭、`2` = 滤镜抽屉
   - 旧配置只可能是 `0/1`，升级后语义与升级前完全一致，不需要清配置
4. `src/ui/page_zoom_lever.c`
   - 「Fn 键长按」这一行改为三态循环，副标题三种文案：`已启用 (长按开调色盘)` / `已启用 (长按开滤镜抽屉)` / `已关闭 (原厂 Fn)`
5. `tests/test_zvp_logic.c`
   - 新增 `test_fn_long_press_filter_drawer_target()`，5 段断言：关掉左滑手势仍能开抽屉、再长按关闭、回放态被门禁拦下、关闭 Fn 长按后 100% 透传、切回调色盘仍是 `TOGGLE_PALETTE`

补丁原文： [`patches/zvp-fn-long-target-v1.0.2.patch`](../patches/zvp-fn-long-target-v1.0.2.patch)（`+194 / -28`，5 文件）。

## 解耦后的行为矩阵

| 「Fn 键长按」设置 | 长按 Fn | 「左滑呼出滤镜抽屉」开关 | 左滑手势 |
| :--- | :--- | :--- | :--- |
| 已启用 (长按开调色盘) | 开/关调色盘浮窗 | 开 | 正常开抽屉 |
| 已启用 (长按开滤镜抽屉) | 开/关滤镜抽屉 | **关** | 关闭（不影响 Fn） |
| 已关闭 (原厂 Fn) | 100% 透传给原厂 Fn | 开 | 正常开抽屉 |

两个开关互相独立：关左滑不影响 Fn 长按，关 Fn 长按也不影响左滑。

## 编译（与上游 CI 完全同款环境）

上游 `.github/workflows/release.yml` 跑在 `ubuntu-24.04`，装的 `gcc-arm-linux-gnueabi` 即 **gcc 13.3**。
本地复现要点：

```bash
# Ubuntu 24.04 上
sudo apt-get install -y gcc-arm-linux-gnueabi g++-arm-linux-gnueabi cmake ninja-build python3-pyelftools
git submodule update --init --depth 1 third_party/lvgl

# 主机端单元测试
cmake -G Ninja -B build-host -DZVP_BUILD_HOST_TESTS=ON -DZVP_PROFILE=FULL
cmake --build build-host -j"$(nproc)" && ctest --test-dir build-host --output-on-failure

# ARM 交叉编译 + ABI 校验
cmake -G Ninja -B build-arm -DCMAKE_TOOLCHAIN_FILE=cmake/zve10_arm_soft.cmake \
      -DZVP_PROFILE=FULL -DZVP_LANG_EN=OFF -DZVP_LANG_VI=OFF
cmake --build build-arm --target zve10plugin -j"$(nproc)"
python3 tools/verify_elf_abi.py build-arm/libzve10plugin.so
```

## 刷入

完全沿用上游流程，**不要**手写 `/etc/ld.so.preload`、**不要**用 `cam.py put` 覆写 `/log/libzve10plugin.so`：

```bash
uv run --with pyusb --with libusb-package --with pycryptodomex \
  python tools/probe_zve10_runtime.py --lang zh --so <libzve10plugin-full-zh.so> --stage-tmp
```

## 回滚

把「操控 → Fn 键长按」切到 **已关闭 (原厂 Fn)** 即 100% 透传；
整插件卸载按 SKILL 的 `--uninstall` 流程走。
