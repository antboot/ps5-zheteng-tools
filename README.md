# PS5 折腾工具包与避坑指南（折腾圈整理 · 2026-12-03）

> 本仓库由 B 站 UP 主 **「折腾圈」** 整理维护，仅包含开源自制载荷（`.elf`）与构建工具，**绝不包含任何游戏本体或官方系统固件**，仅用于系统研究与自制生态学习。

---

## 一、本仓库包含文件一览

| 文件名 | 版本 | 用途说明 |
| :--- | :--- | :--- |
| `kstuff-ng-1.03-test-retry.elf` | `1.03-test-retry` | **核心 FPKG 群测版载荷**（13.60 y2jb 实测 FPKG 休眠唤醒与退出全通） |
| `kstuff-ng_v1.02.elf` | `v1.02` | **核心 FPKG 主线稳定版**（支持 FW 1.00–13.60，12.60 Slim 休眠唤醒稳） |
| `lpz_framegen_v1.3.1.elf` | `v1.3.1` | **PS5 帧生成插件**（30→60/120fps，**修复配合 VI-Patch 跳过片头 GPU 卡死**） |
| `LPZ-Lossless-Builder.zip` | `v1.3.1` | 配合正版 Lossless Scaling 生成 `lossless.pack` 着色器包 |
| `ps5-kbm-bridge-rawaim.elf` | `v1.2.1` | **《GTA6》原生键鼠桥接**（支持 F6 切换 DualSense、60fps 配合鼠标瞄准） |
| `ps5-gta6-gyro.elf` | `v1.2.1` | **DualSense 体感陀螺仪瞄准/转向插件** |

---

## 二、核心更新与 Discord 一手实测反馈（2026-12-03）

### 1. `kstuff-ng` 最新进展与 Discord 测试版实测
- **GitHub 主线最新**：`kstuff-ng_v1.02.elf`（支持 `1.00–13.60`）。12.60 Slim 玩家实测跑《GTA6》休眠再唤醒可直接恢复游戏。
- **Discord 一手内测版 `kstuff-ng-1.03-test-retry.elf` 实测反馈**：
  - `13.60` 厚机 + `y2jb` 玩家实测跑《GTA6》待机休眠、唤醒与退出全程正常；
  - `12.00` 厚机 + `WebKit` + `ShadowMountPlus v12` 有用户遇到自启动 KP，已回传 `klog` 给作者 `@Drakmor`；
  - **关键避坑**：Discord 多位测试者反馈包括 `1.03-test-retry` 在内的 NG 测试版，在 **exFAT 解压版游戏休眠唤醒后关闭游戏时容易触发 KP**，建议优先使用标准 FPKG 格式或等待后续修复。

### 2. `LPZ-Framegen v1.3.1` 帧生成教程与修复
- **更新重点**：`v1.3.1` 修复了配合 `VI-Patch` 开启「跳过开场 Logo」时首帧加载纹理导致 **GPU 卡死**的故障（改为等待约 1 秒场景真正绘制后再介入），并移除退出游戏时的重复弹窗。
- **安装步骤**：
  1. 在电脑解压 `LPZ-Lossless-Builder.zip`，按提示导入 Steam 正版 Lossless Scaling 的 `Lossless.dll` 生成 `lossless.pack`；
  2. 已有 `v1.3` 的用户只需直接替换 `lpz_framegen_v1.3.1.elf`（原 `lossless.pack` 通用）；
  3. 先越狱并注入 `kstuff-ng`，再注入 `lpz_framegen_v1.3.1.elf` 后启动游戏。
- **画质提醒**：早期版本在快速转身或复杂水体/夜景下仍有少量伪影与像素化，建议帧率稳在 60fps 优先。

### 3. `ps5-gta6-rawaim v1.2.1` 键鼠与陀螺仪
- 支持基础版 PS5 在 60fps 下使用原生键鼠瞄准；`v1.2.1` 修复了 `F6` 切换手柄/键鼠失效与载具跟随视角问题。

---

## 三、评论区 & Discord 高频报错速查

1. **运行 `kstuff 1.15` 报 `PPR install failed` 卡死**
   - 原因：新机从未安装过任何 PKG，缺少系统路径。
   - 解法：先用旧版插件装一个小体积 PKG，重启后**先开 SMP，再开 kstuff**，等右上角魔法帽挂载弹窗完成即可。
2. **13.60 ShadowMount 装包报错 `0x80B21104`**
   - 原因：PKG 安装包文件损坏。
   - 解法：重新下载完整 PKG，并通过 `Debug Settings` 安装（205G 大包建议用 `PS5upload` 流式安装，省去 2 倍磁盘空间）。
3. **13.60 启动游戏报错 `CE-108255-1`**
   - 解法：优先升级到 `kstuff-ng_v1.02.elf` 或最新测试载荷，并确认降级补丁与 DLC 拷贝完整。
4. **存档备份避坑**
   - 切勿使用 `Garlic SaveMgr`（多账号环境极易串号覆盖），请改用 **`PS5upload`** 备份存档。
5. **14.00 – 14.23 固件提醒**
   - EchoStretch 正在推进 `14.00+` 研究，但目前公开环境仍无完整 `kstuff` 与 FPKG 支持，**务必保持断网、关闭系统自动更新**。
