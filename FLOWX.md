# FlowX iOS Simulator Helper

FlowX 可安装插件位于内层目录 `flowx-ios-simulator-helper/`，该目录包含 `plugin.json`。仓库根目录仍保留上游 DSH 项目及其构建、测试和配置，FlowX 安装时只选择内层目录。

插件提供 21 个 `ios.*` 工作流节点和侧边栏「iOS 模拟器」页面。页面负责设置、环境诊断、设备与运行时发现；节点负责工程发现与创建、构建、安装、启动、截图、日志和可选 `idb` UI 自动化。仅支持 macOS 与完整 Xcode，非 macOS 主机会显示提示并拒绝模拟器操作。

节点的项目目录优先取节点 `cwd`，其次取页面保存的默认项目目录，最后取 FlowX 主机进程当前目录。设置保存在 FlowX 插件存储中，节点在下一次执行时读取新值。截图只返回本机文件路径与元数据，不把图片作为模型附件返回。

安装、功能范围和与上游的差异见内层目录的 [README](flowx-ios-simulator-helper/README.md)。已在 FlowX 源码检出目录通过 `node packages/host/src/cli.ts plugin check` 和 `plugin test` 核对语法、清单、21 个节点与 4 条路由注册，并单独验证设置读写、版本冲突和 `ios.discoverProject` 节点。尚未执行 FlowX 安装、真实构建或模拟器操作；安装后可在页面点击「检测环境」核对本机 Xcode 与模拟器状态。
