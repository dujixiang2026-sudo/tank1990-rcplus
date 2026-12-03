# 坦克1990 · Android（大疆 RC Plus 优化版）

经典《坦克大战 / Battle City 1990》的纯代码复刻版，Android 原生实现，专为大疆 RC Plus 遥控器这种“只有按键 + 摇杆、没有触屏”的设备优化。

- 包名 `com.yuntongshuai.tank1990`，minSdk 21 / targetSdk 34，APK 约 65 KB
- 零第三方依赖，无任何图片/音频资源文件：像素图由 Canvas 逐帧绘制，音效由 AudioTrack 实时合成方波与噪声
- 固定 60 Hz 逻辑步进（SurfaceView 独立渲染线程），画面按 272×208 逻辑分辨率等比缩放居中

## 游戏内容

| 内容 | 说明 |
| --- | --- |
| 关卡 | 8 关，地图数据在 `Levels.java`，含砖墙 / 钢墙 / 水 / 树 / 冰 |
| 敌兵 | 每关 20 辆，同屏最多 4 辆；普通、快速、装甲（4 血变色）、运补给四种 |
| 道具 | 五角星（火力升级）、手雷（清屏击杀）、时钟（冻结敌军）、铁锹（基地换钢墙）、护盾 |
| 规则 | 3 条命，护盾 3.0 s，基地鹰隼被打即 Game Over，全部 8 关通关显示 ALL CLEAR |
| HUD | 右侧显示剩余敌兵、IP 命数、STAGE、SCORE、最高分（本地持久化） |

## 操作

### 屏幕虚拟摇杆
没插物理键、没上报摇杆轴的情况下，屏幕左下角是虚拟摇杆、右下角是 FIRE 键，直接手点即可。
一旦检测到物理按键或摇杆轴信号，虚拟摇杆会在 8 秒无触摸后自动隐藏，避免挡住画面。

### 默认键位

| 动作 | 默认键 |
| --- | --- |
| 上 / 下 / 左 / 右 | `DPAD_UP/DOWN/LEFT/RIGHT`、`W/S/A/D` |
| 开火 | `DPAD_CENTER`、`ENTER`、`SPACE`、`BUTTON_A`、`X`、`L1/L2/R1/R2`、`BUTTON_1~4` |
| 暂停 | `BACK`、`MENU`、`BUTTON_START`、`B`、`SELECT` |

同时支持左摇杆模拟量（`AXIS_X/AXIS_Y`，含 `AXIS_HAT_X/AXIS_HAT_Y`），有轴信号时按轴推方向走，带死区。

### 在 RC Plus 上现场绑定（重点）
大疆遥控器的 C1 / C2 / 波轮等按键在各固件下发出的 keycode 不统一，所以游戏内置了“按键设置”页：

1. 标题页点 `按键设置 KEY MAP`
2. 点一行（例如“开火 FIRE”），屏幕提示“请按遥控器上的按键…”
3. 按下你要用的那个物理键，立即生效并落盘到 `SharedPreferences`（`tank1990` / `k0..k5`），重启不丢
4. 页面底部两行诊断很关键：
   - `最后按键: XXX(码值)` —— 能看到遥控器到底发了什么 keycode
   - `摇杆轴信号: 已检测到 / 未检测到` —— 判断 RC Plus 有没有把摇杆当 `AXIS_X/Y` 上报给第三方 App
5. `恢复默认按键` 一键回到默认表

若诊断显示“摇杆轴信号：未检测到”，说明该固件不放行摇杆给第三方应用，此时用屏幕虚拟摇杆玩即可。

## 编译

需要 JDK 17 + Android SDK（platform 34 / build-tools 34.0.0）：

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH=$JAVA_HOME/bin:$PATH
./build.sh          # 或 gradle assembleDebug
```

产物 `app/build/outputs/apk/debug/app-debug.apk`，`build.sh` 会复制成根目录的 `坦克1990-debug.apk`。`local.properties` 的 `sdk.dir` 按自己机器改。

## 安装到 RC Plus

```bash
adb devices
adb install -r 坦克1990-debug.apk
adb shell am start -n com.yuntongshuai.tank1990/.MainActivity
```

RC Plus 需先在系统设置里打开开发者选项与 USB 调试。装好后在桌面找到“坦克1990”图标启动；横屏、全屏、常亮已由 App 自己处理。

## 调试参数

```bash
# 直接开打到第 8 关，且每关只出 3 辆敌车
adb shell am start -n com.yuntongshuai.tank1990/.MainActivity --ei stage 8 --ez short true
```

## 代码结构

```
app/src/main/java/com/yuntongshuai/tank1990/
├── MainActivity.java   横屏全屏、常亮、按键分发
├── GameView.java       SurfaceView + 独立渲染线程，固定步长循环，等比缩放绘制
├── Game.java           状态机（标题/开场/游戏/暂停/结束/通关/设置）、碰撞、AI、道具
├── Input.java          多键位映射、模拟摇杆轴、虚拟摇杆、绑定落盘
├── Sound.java          AudioTrack 实时合成音效
├── Art.java            全部像素图形绘制（坦克四方向、砖钢水树冰、爆炸、道具、鹰隼基地）
└── Levels.java         8 关地图字符串
```

改关卡只动 `Levels.MAPS`：13 行、每行 13 个字符，`T` 砖 / `S` 钢 / `W` 水 / `F` 树 / `I` 冰 / `.` 空，一个字符对应 2×2 个 8px 格子（地图 26×26 格）。

## 已验证

Android 13（arm64 模拟器，1280×800 横屏）安装运行：标题、8 关地图渲染、玩家移动与砖墙阻挡、开炮与砖墙破坏、HUD、暂停、Game Over、按键设置与现场绑定（`FIRE → BUTTON_A(96)` 落盘）。
