# ComfyUIBM启动器 v1.3.4

一个 Windows 桌面工具，用来管理本机的 ComfyUI：绑定多个实例、一键启动与停止、模型与插件管理、版本更新与回滚、内核依赖（Torch 等）安装维护、工作流插件识别，以及国内网络下的镜像加速。

> 本仓库仅用于**发布软件与下载**。程序源码为闭源，不在此提供。
> 术语说明：**模组 = 模型**（checkpoints / LoRA / VAE 等），**插件 = 自定义节点**（`custom_nodes` 下的扩展）。

---

## ⬇️ 下载软件（请勿点右上角 Download ZIP）

> 仓库页面的 **Download ZIP** 下载的是说明文档，**不是软件**。
> 软件安装包在下方 **Releases** 页面里：

### 👉 [前往 Releases 下载](https://github.com/PixelForgeLablbm-tech/ComfyUIBM_Launcher/releases)

| 文件 | 说明 | 适用人群 |
| --- | --- | --- |
| `ComfyUIBM_Launcher_Setup.exe` | **安装版**（推荐）：选择安装路径 + 桌面快捷方式，内置卸载器 | 一般用户 |
| `ComfyUIBM_Launcher.exe` | **单文件免安装版**：双击即用，可放在任意位置；也是软件内更新使用的主程序文件 | 便携 / 免安装用户 |

下载后如遇 **"Windows 已保护你的电脑"** 弹窗：点 **更多信息 → 仍要运行** 即可
（程序未做数字签名，属正常提示，非病毒）。

启动器内自带「检查更新」：左下角版本徽章，或「设置 → 应用信息 → 检查更新」。

> ### 🌐 受限网络用户（github.com 直连不通，如部分国内网络）
>
> 软件内「检查更新」会自动走 GitHub 加速镜像。若仍无法下载，可手动：
>
> - Releases 页面：<https://github.com/PixelForgeLablbm-tech/ComfyUIBM_Launcher/releases>
> - 或加速直链（复制到浏览器地址栏，把 `v1.3.4` 换成最新版本号）：
>   `https://gh-proxy.com/https://github.com/PixelForgeLablbm-tech/ComfyUIBM_Launcher/releases/download/v1.3.4/ComfyUIBM_Launcher.exe`

---

## 界面结构

主窗口 = **左侧导航（9 页）+ 顶栏状态条 + 内容区**，底部「运行日志」面板按需唤出。

| # | 页面 | 作用 |
| --- | --- | --- |
| 1 | 启动控制台 | 选实例、配启动参数、启停 ComfyUI、看实时日志 |
| 2 | 实例管理 | 已配置实例的增删改、设为当前、概况信息 |
| 3 | 模型管理 | 按 `models/` 分类浏览、搜索排序分页、导入与删除，支持共享模型目录 |
| 4 | 插件管理 | `custom_nodes` 扫描、克隆安装、GitHub 搜索、检查更新 |
| 5 | 更新维护 | ComfyUI 本体版本列表、更新/回滚到指定 Tag、装依赖 |
| 6 | 内核维护 | 识别环境，事务式安装/卸载 Torch、xformers、Triton 等 |
| 7 | 文件管理 | 一键打开根目录 / 工作流 / 节点 / 输入 / 输出目录 |
| 8 | 工作流识别 | 解析工作流 JSON，对照本地插件，列出需要安装的插件 |
| 9 | 设置 | Python、主题、DPI、镜像、代理、加速、应用信息 |

**顶栏状态条**：端口监听状态、当前实例名、GPU（名称 / 显存 / 利用率 / 温度）、内存占用。

---

## 环境要求

| 项目 | 说明 |
| --- | --- |
| 系统 | Windows 10 / 11（64 位）。GPU 状态依赖 `nvidia-smi` 与 NVIDIA 显卡 |
| 运行 | 无需额外环境，安装包已内置 Python 运行时 |
| 目标 ComfyUI | 每个实例需自备可用的 Python（便携版 `python_embeded` / `venv` / 系统 Python） |
| git | 「更新维护」「插件更新」「版本列表」等功能需要安装 [git](https://git-scm.com/) 并加入 PATH |

## 配置

配置文件：`%APPDATA%\ComfyUILauncher\config.json`（JSON）。

- 卸载 / 更新不会删除该配置，也不会动你的 ComfyUI 模型与插件；
- 换机迁移时复制该文件即可带走实例列表与设置（实例路径需在新机器上存在）。

---

## 版权与许可

Copyright © 2026 PixelForgeLablbm-tech. 保留所有权利。

- 本软件为**专有软件**，未授予任何开源许可。
- 允许个人免费下载与使用；**禁止**反编译、反汇编、修改、二次打包、改名再分发或以任何形式商用。
- 转载 / 推荐请直接链接到本页面或 Releases 页面，请勿自行转存分发安装包。
- 使用本软件产生的任何后果由使用者自行承担；软件按「现状」提供，不附带任何明示或暗示的担保。

问题反馈：QQ 570706080
