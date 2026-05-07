# NetworkTopoGen 桌面版

NetworkTopoGen 桌面版是一款用于快速生成网络拓扑图的 Windows 客户端，适合售前方案、交付文档、网络规划、资产梳理和运维资料整理等场景。

本仓库发布内容仅包含桌面版可执行程序，不发布源码。请通过 GitHub Releases 下载最新的 `exe` / `zip` 发布包。

## 下载

请在 GitHub Releases 中下载最新版本：

- 推荐下载：`NetworkTopoGen_Desktop.zip`
- 可执行程序：`NetworkTopoGen_Desktop.exe`

建议优先下载 zip 包，因为桌面版为目录版程序，exe 需要依赖同目录下的运行资源。

## 安装与启动

1. 下载 `NetworkTopoGen_Desktop.zip`
2. 解压到任意目录
3. 进入 `NetworkTopoGen_Desktop` 文件夹
4. 双击 `NetworkTopoGen_Desktop.exe`

请不要只单独移动 `NetworkTopoGen_Desktop.exe`。如果需要复制到其他电脑，请复制整个 `NetworkTopoGen_Desktop` 文件夹，或直接分发完整 zip 包。

## 功能

- 可视化编辑网络拓扑结构
- 支持层级、旁挂设备、下联设备和安全区域配置
- 支持自动排列拓扑
- 支持内置模板和自定义模板
- 支持多套网络设备图标主题
- 支持拓扑预览
- 支持导出 PNG、SVG 和 Excel
- 支持保存和载入本地配置文件

## 使用流程

1. 选择模板，或从空项目开始
2. 配置网络层级、设备类型、数量和连接方式
3. 根据需要添加旁挂设备、下联设备和区域信息
4. 点击生成拓扑查看预览
5. 导出图片、SVG 或 Excel 清单
6. 保存配置，后续继续编辑或复用

## 发布文件说明

`NetworkTopoGen_Desktop.zip` 解压后通常包含：

```text
NetworkTopoGen_Desktop/
├─ NetworkTopoGen_Desktop.exe
└─ _internal/
```

其中：

- `NetworkTopoGen_Desktop.exe` 是桌面版启动程序
- `_internal` 是运行所需依赖和资源目录

两个部分需要保持在同一个目录中。

## Windows 安全提示

首次运行时，Windows 可能提示“未知发布者”或 SmartScreen 安全提醒。这通常是因为个人发布版本未进行代码签名。

如果你确认下载来源是本项目 GitHub Releases，可选择继续运行。

## 开发者

- Developer: `Lucius|贰拾肆`
- GitHub: <https://github.com/lucius-24>
- Website: <https://www.cyber-sec.run>
- Weibo: <https://weibo.cn/liuhuiwade3>

## 反馈

如果你在使用中遇到问题，建议在 GitHub Issues 中反馈，并尽量附上：

- 系统版本
- 程序版本
- 问题截图
- 操作步骤
- 是否可以稳定复现

## License

当前发布版本暂未声明开源许可证，仅作为桌面客户端发布使用。
