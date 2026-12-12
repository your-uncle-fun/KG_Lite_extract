[README.md](https://github.com/user-attachments/files/36253734/README.md)
# KG_Lite_extract · 酷狗概念版音频提取

[简体中文](README_zh-CN.md) · [繁體中文](README_zh-TW.md) · [English](README_en-US.md)

从**本机**已有的酷狗概念版（KG Lite）锁定音频中取出无损 FLAC，并把歌词、封面写进文件标签。

> ⚠️ **适用客户端：酷狗概念版（KG Lite，`com.kugou.android.lite`）**
> 标准版（酷狗音乐，`com.kugou.android`）是另一个软件，两条产品线的音频算法与签名校验不同，
> 本工具不处理标准版的文件。

> **本工具不能下载新歌**，只能读取你本机已经存在的锁文件。密钥来自本机 App 写下的密钥库，
> 只对本机播放/下载过的内容有效——这是原理决定的，不是功能限制。

> **仅供安全研究及学习使用** 本工具不提供、不下载、不分享任何音频资源或密钥库，也不联网获取未授权密钥。

> **注意：** 仅对简体中文版做技术词汇准确性保证，其他语言有 AI 翻译部分。

---

## 下载

| 语言 | 文件 | 说明 |
|---|---|---|
| 简体中文 | [`KG_Lite_extract_zh-CN.py`][KG_Lite_extract_zh-CN.py](https://github.com/your-uncle-fun/KG_Lite_extract/releases/download/v1.0/KG_Lite_extract_zh-CN.py) | 本页对应此文件 |
| 繁体中文 | [`KG_Lite_extract_zh-TW.py`][KG_Lite_extract_zh-TW.py](https://github.com/your-uncle-fun/KG_Lite_extract/releases/download/v1.0/KG_Lite_extract_zh-TW.py) | [`README_zh-TW.md`](README_zh-TW.md) |
| English | [`KG_Lite_extract_en-US.py`][KG_Lite_extract_en-US.py](https://github.com/your-uncle-fun/KG_Lite_extract/releases/download/v1.0/KG_Lite_extract_en-US.py) | [`README_en-US.md`](README_en-US.md) |

点进文件后按右上角的 **Download raw file** 下载。

## 支持的格式

| 格式 | 需要 root | 说明 |
| --- | :---: | --- |
| `.kgm` / `.kgma` | 否 | 密钥在文件头里 |
| `.vpr` | 否 | 走同一套载荷解析 |
| `.kgg` | 是 | 密钥在本机密钥库中，需要 root 读取 |

## 环境要求

- Python **3.8+**（手机端 Termux）
- **零第三方依赖**
- 处理 `.kgg` 需要 root（KernelSU / Magisk 均可）

## 用法

```bash
python3 KG_Lite_extract_zh-CN.py

# 输出到指定目录（默认 /sdcard/extract-music，不存在会自动新建）
KUGOU_OUT=/sdcard/out python3 KG_Lite_extract_zh-CN.py
```

流程：

1. 选择歌词/封面的写入方式（内嵌 / 外挂 / 两者）
2. 选择是否带上歌词译文
3. 自动检测 root
4. 扫描常见音乐目录（扫描前征求同意，不扫全盘）
5. 列出文件并标色：**绿色 = 可提取，青色 = 可修补，红色 = 不可处理**
6. 选择要处理的文件，支持：

   | 写法 | 含义 |
   | --- | --- |
   | `3` | 单个 |
   | `1-9` | 连续区间 |
   | `11,21,24` | 多个不连续编号 |
   | `1-3,7,9-10` | 区间与单号混写 |
   | `all` | 全选 |

7. 自动补歌词（KRC 缓存）与封面（本机数据库），写入 FLAC 标签

## 输出位置

- **加密文件**解出的结果统一放进 `extract-music`（安卓 `/sdcard/extract-music`，不存在自动新建）
- **扫描到的普通 FLAC** 在**原地修补**，不移动、不重新提取
- 环境变量 `KUGOU_OUT` 可改默认输出目录

## 歌词与标签

提取出的 FLAC 会写入三个歌词标签以兼容不同播放器：

| 标签 | 内容 |
| --- | --- |
| `LYRICS` | 带时间轴（LRC）—— 多数播放器只认这个 |
| `UNSYNCEDLYRICS` | 纯文本 |
| `SYNCEDLYRICS` | 带时间轴（LRC） |

同时内嵌封面（PICTURE 块，720×720 JPEG），并可另存同名 `.lrc` / `.jpg`。

### 关于译文

KRC 缓存里可能自带译文（部分歌还有罗马音），但**默认是「原文」模式，不会写入**。
想带上翻译请在启动时选 `2`（原文 + 译文）或 `3`（+ 罗马音），写入后同一时间戳会占两行，播放器显示成副行。

## 常见问题

**提示密钥库里没有这首歌**
`.kgg` 的密钥只对本机酷狗**播放/下载过**的内容有效——密钥在 App 写进本机密钥库时才会存在。
先在 App 里播放一次，再跑本工具。这不是工具的限制，而是 `.kgg` 本身的设计。

**`.kgg` 显示「无 root 权限，无法提取」**
需要 root。普通模式只能处理 `.kgm` / `.kgma` / `.vpr`。

**封面没写进去**
封面来自本机数据库（`/data/data` 下的 `kugou_music_phone_v7.db`）。如果数据库读不到，封面会跳过，
脚本会在每首歌后面**写明原因**（数据库没复制成功 / 歌名没匹配上 / 没有图片地址 / 下载失败）。
普通模式下没有 root，封面与专辑信息都读不到，但歌词不受影响。

设备离线（飞行模式、DNS 不可用）时脚本只探测一次网络，本次运行整体跳过封面下载，而不是逐首打印网络错误；
联网后重跑同一批文件即可补上。

**终端出现彩色转义符之类的乱码**
终端不支持 ANSI 颜色转义序列。设 `NO_COLOR=1` 或加 `--no-color` 关掉。

**播放器不显示内嵌歌词**

1. 部分播放器不认内置歌词
2. 有些播放器默认优先在线歌词，去设置里关掉「在线歌词 / 优先网络歌词」

## 作者

**your-uncle-fun** —— 项目 `KG_Lite_extract`

- GitHub: [@your-uncle-fun](https://github.com/your-uncle-fun)
- Copyright (C) 2026 your-uncle-fun

本项目以 [GPL-3.0](LICENSE) 发布。二次分发请保留许可与署名。

## 致谢

- 酷安 @SegFault123 —— .kgg / .kgm 逆向公开思路
- [Show-o4210/kugou-unlock](https://github.com/Show-o4210/kugou-unlock) —— KGM 载荷算法参考（**GPL-3.0**）
- 所有在公开社区分享逆向知识的作者

## 许可

[GPL-3.0](LICENSE) 本工具内联的 KGM 载荷字节表源自 GPL-3.0 项目 `Show-o4210/kugou-unlock`，因此整体以 GPL-3.0 发布。

## 免责声明

- 仅供安全研究及学习使用；
- 不提供、不下载、不分享任何音频资源或密钥库；
- 不能下载新歌，只能读取本机已有的锁文件；
- 封面取自本机数据库、歌词取自本机缓存，不联网获取未授权密钥；
- 严禁用于绕过付费 / 下载权限，请尊重歌曲作者与版权方；
- 请在获取后 24 小时内删除本工具及其全部产出；
- 使用本工具的一切后果由使用者自行承担。

## 版本记录

### v1.0

- 首个对外版本
