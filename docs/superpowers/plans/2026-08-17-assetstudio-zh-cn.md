# AssetStudio 简体中文版 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 基于 AssetStudio v0.16.47 源码生成可运行、可继续开发的纯简体中文 .NET 6 发布包。

**Architecture:** 保留原项目结构和业务逻辑，只修改 `AssetStudioGUI` 中的用户可见文字。主窗体、导出设置和运行时消息分别处理；构建后复用官方发布包中的原生 DLL，并用静态扫描和启动检查验证。

**Tech Stack:** C#、WinForms、.NET 6、PowerShell 7、Git

---

### Task 1: 导入源码并建立构建基线

**Files:**
- Copy: 官方 v0.16.47 源码到 `C:\NewData\AssetStudio-zh-CN`
- Preserve: `docs/superpowers/**`

- [ ] **Step 1: 将源码复制进现有 Git 工作目录**

使用 PowerShell 复制缓存源码，排除 `.git`，保留已提交的文档。

- [ ] **Step 2: 还原并构建未修改的 GUI**

```powershell
dotnet restore .\AssetStudioGUI\AssetStudioGUI.csproj
dotnet build .\AssetStudioGUI\AssetStudioGUI.csproj -c Release -f net6.0-windows
```

预期：`0 Error(s)`，输出位于 `AssetStudioGUI\bin\Release\net6.0-windows`。

- [ ] **Step 3: 提交源码基线**

```powershell
git add .
git commit -m "chore: import AssetStudio v0.16.47 source"
```

### Task 2: 汉化主窗口静态界面

**Files:**
- Modify: `AssetStudioGUI/AssetStudioGUIForm.Designer.cs`

- [ ] **Step 1: 汉化主菜单、标签页、列表列名、预览控制和右键菜单**

翻译 `Control.Text`、`ToolStripItem.Text`、窗口标题和文件对话框过滤器。Unity 类型名和文件格式保留英文，例如：

```csharp
this.fileToolStripMenuItem.Text = "文件";
this.loadFileToolStripMenuItem.Text = "加载文件";
this.tabPage2.Text = "资源列表";
this.columnHeaderType.Text = "类型（Type）";
this.Text = "AssetStudio 简体中文版";
this.openFileDialog1.Filter = "所有文件|*.*";
```

- [ ] **Step 2: 扫描主窗口残留的用户可见英文**

```powershell
rg -n '\.Text = "[A-Za-z]' .\AssetStudioGUI\AssetStudioGUIForm.Designer.cs
```

预期：只剩产品名、格式名、技术缩写、FMOD 版权和无需显示的内部控件名。

- [ ] **Step 3: 构建并提交**

```powershell
dotnet build .\AssetStudioGUI\AssetStudioGUI.csproj -c Release -f net6.0-windows --no-restore
git add .\AssetStudioGUI\AssetStudioGUIForm.Designer.cs
git commit -m "feat: localize main window to Simplified Chinese"
```

### Task 3: 汉化导出设置

**Files:**
- Modify: `AssetStudioGUI/ExportOptions.Designer.cs`
- Modify: `AssetStudioGUI/ExportOptions.cs` only if translated selection text affects matching logic

- [ ] **Step 1: 汉化按钮、分组和选项**

```csharp
this.OKbutton.Text = "确定";
this.Cancel.Text = "取消";
this.groupBox1.Text = "导出";
this.converttexture.Text = "转换纹理（Texture2D）";
this.groupBox2.Text = "FBX";
this.Text = "导出设置";
```

参数名 `ScaleFactor`、`FBXFormat`、`FBXVersion`、`BoneSize` 和 `FilterPrecision` 保留英文或增加简短中文，不改变绑定值。

- [ ] **Step 2: 构建并提交**

```powershell
dotnet build .\AssetStudioGUI\AssetStudioGUI.csproj -c Release -f net6.0-windows --no-restore
git add .\AssetStudioGUI\ExportOptions.Designer.cs .\AssetStudioGUI\ExportOptions.cs
git commit -m "feat: localize export options"
```

### Task 4: 汉化运行时提示与状态

**Files:**
- Modify: `AssetStudioGUI/AssetStudioGUIForm.cs`
- Modify: `AssetStudioGUI/Studio.cs`

- [ ] **Step 1: 汉化搜索占位符、音频状态和文件夹标题**

```csharp
treeSearch.Text = " 搜索 ";
listSearch.Text = " 筛选 ";
saveFolderDialog.Title = "选择保存文件夹";
FMODstatusLabel.Text = "已停止";
FMODpauseButton.Text = "暂停";
```

同步修改依赖占位符文字进行判断的条件，避免搜索框行为变化。

- [ ] **Step 2: 汉化预览、导出和 FMOD 错误信息**

```csharp
MessageBox.Show($"预览 {assetItem.Type}:{assetItem.Text} 时出错\r\n{e.Message}\r\n{e.StackTrace}");
MessageBox.Show($"导出 {asset.Type}:{asset.Text} 时出错\r\n{ex.Message}\r\n{ex.StackTrace}");
```

保留异常原文、类型名和堆栈，不翻译数据内容。

- [ ] **Step 3: 构建并提交**

```powershell
dotnet build .\AssetStudioGUI\AssetStudioGUI.csproj -c Release -f net6.0-windows --no-restore
git add .\AssetStudioGUI\AssetStudioGUIForm.cs .\AssetStudioGUI\Studio.cs
git commit -m "feat: localize runtime messages and status text"
```

### Task 5: 发布并验证

**Files:**
- Create: `Release/**` from publish output and official runtime dependencies

- [ ] **Step 1: 发布 .NET 6 Windows 版本**

```powershell
dotnet publish .\AssetStudioGUI\AssetStudioGUI.csproj -c Release -f net6.0-windows -o .\Release
```

- [ ] **Step 2: 补齐原生依赖**

从 `D:\其他应用\浏览器下载\AssetStudio.net6.v0.16.47` 复制 `x86`、`x64`、`runtimes` 以及发布目录缺少的包装 DLL；不覆盖新编译的托管程序集。

- [ ] **Step 3: 启动冒烟测试**

运行 `Release\AssetStudioGUI.exe`，检查主窗口标题、菜单、标签、右键菜单和导出设置无截断、无重叠，窗口可正常关闭。

- [ ] **Step 4: 最终静态检查**

```powershell
rg -n 'Load file|Load folder|Export options|Scene Hierarchy|Asset List|Ready to go|Select the save folder|Preview .* error|Export .* error' .\AssetStudioGUI -g '*.cs'
```

预期：无匹配。

- [ ] **Step 5: 提交发布说明**

发布目录保持未跟踪或按 `.gitignore` 排除；提交必要的构建说明和最终源码状态。
