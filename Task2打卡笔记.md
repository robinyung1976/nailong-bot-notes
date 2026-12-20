# Task2 · 点亮奶蛙机器人、完成联网

> Datawhale 组队学习「桌面陪伴机器人开发」第 87 期
> 活动页：https://teamlearning.datawhale.cn/activities/10
> 教程：https://nailong.nekokax.com

---

## 1. 固件信息

- 路线：**官方 Otto 固件（套件预烧）**——从日志里的唤醒词模型 `wn9_nihaoxiaozhi_tts` 判定，唤醒词是「你好小智」，不是「你好奶龙」。
- 固件版本：**1.9.4**（日志 `Ota: Current version: 1.9.4`，且 `Current is the latest version`，已是最新）
- 主控型号：ESP32-S3（实测 16MB Flash + 8MB PSRAM，即 N16R8）
- 烧录方式：套件已预烧，本次无需重烧；用 esptool 读信息验证
- 运行分区：`ota_1`

## 2. 亮屏与联网

- 亮屏照片：见下方（屏幕亮起显示内容）
- Wi-Fi：已连接（日志 `Got IP: 192.168.3.76`），频段 2.4GHz
- 验证码获取方式：屏幕显示 + 语音播报
- 绑定结果：已绑到智能体「nailong」下（状态在日志里体现为 `STATE: activating` → `STATE: idle`）

![亮屏照片](images/task2_亮屏.jpg)

![绑定结果截图](images/task2_绑定_compressed.png)

## 3. 串口日志分析

用 esptool 连上串口 `/dev/cu.usbmodem3101` 抓到的一段开机日志（去噪声后）：

```
I (5464) WifiStation: Got IP: 192.168.3.76
I (5474) Application: STATE: activating
I (5474) Ota: Current version: 1.9.4
I (6224) Ota: Current is the latest version
I (6224) Ota: Running partition: ota_1
I (6824) Application: STATE: idle
I (6904) AFE_CONFIG: Set WakeNet Model: wn9_nihaoxiaozhi_tts
I (6964) AFE: Input PCM Config: total 1 channels, sample rate:16000
I (7004) AudioService: OpusHead: version=1, channels=1, sample_rate=16000
I (7004) OpusResampler: Resampler input 16000 -> output 24000
```

| 日志片段 | 说明 |
|---|---|
| `Got IP: 192.168.3.76` | Wi-Fi 已连上 2.4G，拿到局域网地址 |
| `Ota: Current version: 1.9.4` + `Current is the latest` | 固件 1.9.4，已是最新版 |
| `STATE: activating` → `STATE: idle` | 开机先进入激活态，绑定后转空闲待机 |
| `Set WakeNet Model: wn9_nihaoxiaozhi_tts` | 唤醒词是「你好小智」 |
| `sample_rate:16000` / `OpusHead` | 麦克风 16kHz 采样，Opus 音频编码 |

## 4. 我解决的一个实际问题

**现象**：一开始我按教程里"奶龙"的思路，以为唤醒词是「你好奶龙」，喊了几次机器人没反应，还以为固件没烧好。

**怀疑方向**：会不会固件版本不对、或者唤醒词配置和教程示例不一致？

**排查步骤**：没瞎猜，直接用 esptool 连上串口，抓一段开机日志看。日志里这一行直接给了答案：

```
I (6904) AFE_CONFIG: Set WakeNet Model: wn9_nihaoxiaozhi_tts
```

`nihaoxiaozhi` 就是唤醒词「你好小智」的拼音模型名。同时 `Ota: Current version: 1.9.4` 说明固件是官方 Otto 固件、且已是最新，不是奶龙定制固件。

**验证结果**：改口喊「你好小智」之后，机器人立刻被唤醒并连接后台。结论——不是坏了，是**唤醒词认错了**。走官方套件预烧路线，唤醒词默认是「你好小智」，想要「你好奶龙」得自己编译奶龙定制固件。

这也让我明白一件事：**串口日志是排错最快的入口**，设备"不动"先看日志，比翻来覆去试参数强得多。

## 5. 打卡材料

- 亮屏照片：见第 2 节
- 绑定截图：见第 2 节
- 笔记分享链接：https://github.com/robinyung1976/nailong-bot-notes/blob/main/Task2打卡笔记.md
