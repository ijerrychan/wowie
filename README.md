# Wowie

按下 `Alt+Space`，搜索并打开你需要的应用、文件或 Windows 设置。

Wowie 是一个面向 Windows 的可扩展桌面启动器。除了启动应用，你还可以用它计算表达式、搜索网页、查找浏览器书签、切换已打开的窗口，并通过 Lua 插件添加翻译、天气等功能。

## 可以用它做什么

- **快速打开应用**：搜索开始菜单、桌面、商店应用及自定义目录中的应用，支持模糊匹配。
- **查找文件和系统设置**：通过 Everything 或 Windows Search 搜索文件，直接进入 Windows 设置与控制面板项目。
- **处理日常小事**：计算表达式、搜索网页、打开网址，以及运行自定义命令或应用快捷项。
- **集中访问常用内容**：查找浏览器书签、切换窗口，收藏常用结果。
- **按自己的习惯调整**：设置快捷键、主题、语言、字体、窗口尺寸和结果排序。
- **通过插件扩展**：仓库提供 Google Translate、天气和 Steam Games 插件，也可以编写自己的 Lua 插件。

## 开始使用

### 运行程序

如果你已有程序文件，直接运行 `wowie.exe`。程序启动后，按 `Alt+Space` 呼出搜索窗口；右键系统托盘中的 Wowie 图标，可以打开设置或退出程序。

如果从源码构建，需要先准备 Rust/Cargo 和 Windows 构建环境，然后在仓库根目录执行：

```powershell
cargo build --release --locked
.\target\release\wowie.exe
```

开发时也可以使用 `cargo run --locked` 直接启动。构建与发布说明见[构建与体积](docs/构建与体积.md)。

### 第一次搜索

1. 按 `Alt+Space`，输入电脑上已有应用的名称，例如 `Notepad`。
2. 用 `↑` / `↓` 选择结果，按 `Enter` 打开，也可以直接点击。
3. 右键结果或按 `Ctrl+M`，查看收藏、复制、打开所在目录等可用操作。
4. 按 `Esc` 返回上一级，或在默认搜索页隐藏窗口。

隐藏窗口后，Wowie 仍在后台运行。需要完全关闭时，请使用托盘菜单中的退出项。

## 常用输入

以下示例使用默认触发词，触发词后的空格需要保留。

| 输入 | 用途 |
| --- | --- |
| 应用名称 | 查找并打开应用 |
| `1+2*3` | 计算表达式 |
| `e report` | 搜索文件 |
| `g wowie` | 使用 Google 搜索网页 |
| `w https://example.com` | 打开网址 |
| `> whoami` | 运行命令，执行前请确认输入内容 |
| `gt hello` | 使用 Google Translate 插件翻译，需先安装并启用 |

文件搜索可在设置中启用并选择后端：默认 `auto` 优先使用正在运行的 Everything，不可用时回退到 Windows Search。Windows Search 只能找到系统已建立索引的位置。

## 安装插件

将插件放入 `%LOCALAPPDATA%\Wowie\plugins`，每个插件单独一个子目录：

```text
%LOCALAPPDATA%\Wowie\plugins\my-plugin\
├── manifest.json
└── main.lua
```

完全退出并重新启动 Wowie，然后在设置的插件页面确认启用状态，并填写插件所需的偏好或 API key。翻译、天气等在线功能需要网络。

仓库中的 `plugins` 目录提供了可用插件。插件不会自动编入 `wowie.exe`，使用时需要单独附带或安装。程序也会扫描**当前工作目录**下的 `plugins`；当前工作目录不一定是程序所在目录，请避免在两个位置重复安装同一插件。

详细安装说明见[用户使用指南](docs/用户使用.md#安装和管理插件)，编写插件见[插件开发指南](docs/插件开发.md)。

## 常见问题

| 问题 | 可以先检查 |
| --- | --- |
| 快捷键没有反应 | 确认 Wowie 正在运行，并在设置中换用未被占用的快捷键 |
| 搜不到文件 | 确认已启用文件搜索，检查 Everything 是否运行或 Windows 索引是否包含目标位置 |
| 插件没有出现 | 检查 `manifest.json` 是否直接位于插件子目录中，确认启用后重启程序 |
| 想备份或迁移配置 | 配置位于 `%APPDATA%\wowie\config.json`，使用记录为同目录下的 `history.json` |

更多操作与排查方法见[用户使用指南](docs/用户使用.md)。报告问题时，请附上复现步骤、预期行为、实际行为及相关日志，并移除 API key 等私人信息。

## 更多文档

- [用户使用指南](docs/用户使用.md)：快捷键、搜索、设置、插件安装与故障排查。
- [插件开发指南](docs/插件开发.md)：入门示例、Lua API、调试与分发。
- [项目开发文档](docs/开发文档.md)：项目结构与开发验证流程。
- [构建与体积](docs/构建与体积.md)：构建命令与发布产物说明。

## 许可证

Wowie 采用 [MIT 许可证](LICENSE)。第三方依赖与资源保留各自的许可证和版权声明，包括 [Iconify 图标](assets/icons/LICENSE.iconify.txt)与 [PowerToys Windows 设置数据](src/providers/windows_settings_data/NOTICE.md)。
