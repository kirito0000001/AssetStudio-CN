# AssetStudio-CN

**AssetStudio-CN 是一个给需要从 Unity 游戏里提取资源的开发者与美术的 Windows 桌面工具，它把 AssetStudio 的界面完整汉化成简体中文，提取与导出行为与原版完全一致。**

上游项目是 [Perfare/AssetStudio](https://github.com/Perfare/AssetStudio)，本仓库基于其 v0.16.47 源码汉化。


## 目录

- [快速开始](#快速开始)
- [这个工具能做什么](#这个工具能做什么)
- [安装](#安装)
- [使用](#使用)
- [会失败的地方](#会失败的地方)
- [汉化说明](#汉化说明)
- [维护者](#维护者)
- [致谢](#致谢)
- [如何贡献](#如何贡献)
- [许可证](#许可证)

## 快速开始

> **前提**：需要先装 .NET 6 桌面运行时（见 [安装](#安装)），否则程序打不开。

到 [Releases](https://github.com/kirito0000001/AssetStudio-CN/releases/latest) 下载 `AssetStudio-CN-v0.16.47.zip`，解压后双击 `AssetStudioGUI.exe`。


## 这个工具能做什么

它能打开 Unity 的资产文件与 AssetBundle，把里面的东西导出成常见格式：

| 资源类型 | 导出成 | 说明 |
| --- | --- | --- |
| Texture2D（贴图） | `.png` `.jpeg` `.bmp` `.tga` | 四种可选，默认 png |
| Sprite（精灵图） | 同上 | 从图集或自身纹理裁出来 |
| AudioClip（音频） | 12 种扩展名 | 见下方「音频不只好五种」 |
| Mesh（网格） | `.obj` | |
| 模型 + 骨骼动画 | `.fbx` | 走「模型」菜单，与上面两行不是同一条路 |
| TextAsset（文本） | `.txt` | 原始字节直写，不转码 |
| Shader | `.shader` | DXBC 类型的无法反汇编 |
| MonoBehaviour | `.json` | 无程序集时字段不全 |
| Font（字体） | `.ttf` / `.otf` | 按文件头魔数区分 |
| VideoClip / MovieTexture | 原扩展名 / `.ogv` | |
| 其它未识别类型 | `.dat` | 兜底行为 |


支持 Unity 版本 **3.4 到 2022.1**。这个范围来自上游 README，代码里没有强制校验，遇到版本识别不出的包可以手动指定。

### 音频不只好五种

上游 README 写着「mp3, ogg, wav, m4a, fsb」五种，实际代码能落盘的扩展名有 **12 种**：`.m4a` `.aif` `.it` `.mod` `.mp3` `.ogg` `.s3m` `.wav` `.xm` `.vag` `.fsb`，另有兜底的非法扩展名 `.AudioClip`。

「转为 WAV」有前提：只有 PCM、Vorbis、ADPCM、MP3、XMA 这五种压缩格式能转；AAC 能导出成 `.m4a` 但转不了 WAV。

### 模型导出是另一条路

上面的 `.obj` 和模型导出的 `.fbx` 不是同一个功能。要导带骨骼、蒙皮、动画的模型，用 **模型** 菜单，它提供五种方式：

| 菜单项 | 行为 |
| --- | --- |
| 导出全部对象（拆分） | 遍历场景树全部一级子节点，每个对象一个 fbx |
| 导出选中对象（拆分） | 只导勾选项，一个对象一个 fbx |
| 导出选中对象（拆分）+ 选中的 AnimationClip | 同上，并绑定你选的动画 |
| 导出选中对象（合并） | 所有选中对象合成一个 RootFrame |
| 导出选中对象（合并）+ 选中的 AnimationClip | 同上，并绑定动画 |

拆分与合并的分界在 `ModelConverter` 的构造重载：拆分走单对象构造，合并走多对象构造并先建一个 `RootFrame`。

**没传动画不等于没有动画** —— 不指定 AnimationClip 时，工具会自动去抓 AnimatorController 和对象自带的动画。

## 安装

这个工具需要 **.NET 6 桌面运行时**，不装打不开。

1. 去 https://dotnet.microsoft.com/download/dotnet/6.0 下载 **.NET Desktop Runtime 6.0**（Windows x64）并安装
2. 到 [Releases](https://github.com/kirito0000001/AssetStudio-CN/releases/latest) 下载 `AssetStudio-CN-v0.16.47.zip`
3. 解压到任意目录，双击 `AssetStudioGUI.exe`

程序是绿色的，没有安装器，卸载就是删掉那个目录。


> **前提**：以上第 1 步先装运行时，否则第 3 步双击无反应或直接报错退出。


## 使用

下面按“先把东西读进来 → 再决定导出什么”的顺序走。

### 把资源加载进来

三种方式，效果一样：

- **文件 → 加载文件**：可多选，整批一起读
- **文件 → 加载文件夹**：递归扫描整个目录
- **直接拖进窗口**：拖一个文件夹会按文件夹处理，拖文件按文件处理

AssetBundle（`.ab` 之类）没有单独的菜单项，加载时会自动识别。

加载在后台线程跑，不会卡住界面。

### 先解包再读（大包推荐）

AssetBundle 是压着读进内存的，包一大就吃内存。可以先解出来：

**文件 → 提取文件** 或 **文件 → 提取文件夹**，输出目录会带上 `_unpacked` 后缀。

已经存在的文件会跳过，不覆盖。

### 导出

**导出** 菜单里有三档范围：全部资源、选中资源、筛选后的资源，每档下面又有三种产物：

- **转换**：转成上表里的常见格式
- **原始数据**：未转换的原始字节，一律 `.dat`
- **转储**：资源的字段结构，一律 `.txt`

另外可以 **导出 → 资源列表导出为 XML** 得到一份清单（只支持 XML 这一种格式）。

### 配置导出选项

**选项 → 导出设置**，共 18 项，点「确定」才保存，点取消什么都不改。

| 选项 | 默认值 |
| --- | --- |
| 导出资源分组方式 | 按类型名称 |
| 恢复 TextAsset 扩展名 | 开 |
| 转换纹理 | 开 |
| 图片格式 | Png |
| 将 AudioClip 转为 WAV | 开 |
| 导出后打开文件夹 | 开 |
| 欧拉角滤波 | 开 |
| 滤波精度 | 0.25 |
| 导出所有节点 / 蒙皮 / 动画 / BlendShape | 全开 |
| 所有节点转换为骨骼 | 关 |
| 所有 UV 导出为漫反射贴图 | 关 |
| 骨骼大小 / 缩放系数 | 10 / 1 |
| FBX 格式 | Binary |
| FBX 版本 | 7.3 |

三个数值项（滤波精度、骨骼大小、缩放系数）**没有设上下限**，填多少就是多少。

## 会失败的地方

这部分值得先看一遍，能省掉不少「是不是我操作错了」的困惑。

### 加载阶段

- 文件里 Unity 版本信息被剥离时，会弹异常要你手动指定版本，在 **选项 → 指定 Unity 版本** 里填。
- 加载出来的资产文件数为 0 时不弹窗，只在状态栏写一行「没有可加载的 Unity 文件。」
- 重复的文件按文件名跳过。

### 静默失败（不给任何提示）

这几处失败时没有任何反馈，容易以为是操作错了：

- 图片格式分派的 switch **没有 default 分支**，未命中直接返回失败。
- DXT3 格式的纹理是个空 case，不产出文件。
- Sprite 的 Tight 抠图出错被空 catch 吞掉，静默退回矩形结果。
- 音频预览遇到空数据直接返回，不提示。
- 选中 0 个 AnimationClip 时静默传空。
- 导出时若文件名和「名 #ID」都已存在，直接放弃。
- 程序集加载失败被吞掉，MonoBehaviour 仍出 json 但缺脚本字段。

### 音频转 WAV 会失败的情况

音频转 WAV 依赖 FMOD 原生库，任何一步失败都直接返回失败，**不会退回原始字节**。

多子音轨时只取第 0 条，其余丢弃。

### 其它限制

- 图片编码质量不可配置，保存时不传参数。
- Sprite 导出不读「转换纹理」开关，恒转图片。
- AnimationClip 本身不能单独导出，只能随 Animator 或对象一起走。
- 界面线程区域被强制设为 en-US，与系统区域无关。
- 错误默认弹 MessageBox 打断操作，可在 **调试 → 显示错误信息** 关掉。

## 汉化说明

汉化只改字符串，**没有改任何解析或导出逻辑**。

改动的文件共 6 个：`AssetsManager.cs`、`TypeTreeHelper.cs`、`AssetStudioGUIForm.Designer.cs`、`AssetStudioGUIForm.cs`、`ExportOptions.Designer.cs`、`Studio.cs`。其中前两个在核心库里，改的是日志文案。

### 刻意保留英文的地方

**导出设置里的图片格式选项是英文**（`Jpeg`、`Png`、`Bmp`、`Tga`），这是有意的：代码靠控件文本反查枚举值，改了会直接破坏图片导出。

### 还没汉化的残留

- 批量导出结束提示里的 `assets skipped (not extractable or files already exist)`
- 「选项」菜单三项的 ToolTip

### 已修复的问题

上一版（v0.16.47-cn）有个筛选框缺陷：汉化时把占位提示改成了「 筛选 」，但判断「用户是否真的输入了内容」的那处比较还在用英文原值，四处改了三处。结果占位符会被当成真实搜索词参与匹配。

本版已统一为「 筛选 」，与界面初始值、获得焦点、失去焦点三处保持一致。


## 维护者

本汉化版由 [@kirito0000001](https://github.com/kirito0000001) 维护，问题请开 [Issue](https://github.com/kirito0000001/AssetStudio-CN/issues)。

上游原项目为 [Perfare/AssetStudio](https://github.com/Perfare/AssetStudio)，本仓库不接受改回英文的上游同步请求。

## 致谢

- [Perfare/AssetStudio](https://github.com/Perfare/AssetStudio) —— 本项目的基础，MIT 许可
- 上游使用的开源库与作者见原项目 README

## 如何贡献

欢迎提交翻译遗漏的修正、以及针对汉化文案的改进。**涉及解析逻辑、导出行为的改动请先开 Issue 讨论** —— 本仓库的定位是汉化，不打算偏离上游的功能实现。

## 许可证

MIT。原始版权归属：

```
Copyright (c) 2016 Radu
Copyright (c) 2016-2020 Perfare
```

完整文本见 [LICENSE](https://github.com/kirito0000001/AssetStudio-CN/blob/main/LICENSE)。

**免责声明**：本工具仅用于学习研究与个人备份，请勿用于侵犯他人著作权。原项目作者与本汉化版作者均与 Unity Technologies 无关。
