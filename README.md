# nexHEN 简体中文汉化版（PS4）

把 [ItsJokerZz/nexHEN](https://github.com/ItsJokerZz/nexHEN) 的界面文字整体翻成简体中文，并在 GitHub Actions 上自动编译出可直接装机的 `nexHEN.elf`。

适配 PS4 9.00–12.52（本分支已在 12.520.001 上实机验证运行）。

## 汉化范围

本次改动覆盖 19 个源文件、约 400 条界面文字：

| 区域 | 内容 |
|---|---|
| 工具箱主菜单 | 全部 135 个菜单项（标题 + 副标题 + 说明），包括安装包、Payload、插件、金手指、配置、服务、浮层、系统、日期时间、快捷键、调试、关于 |
| 游戏浮层 | 位置、颜色（文字/数值/背景的 RGB 与不透明度）、文字大小、各项统计名称 |
| 服务开关 | BIN / ELF / FTP / 内核日志 / Web / Shell / 调试 / Discord RPC |
| 安装包管理 | 安装中/上传中/排队/已暂停/已安装/安装失败、全部安装、清空队列、确认弹窗 |
| Payload / 插件 | 自动加载说明、当前游戏、仅适用于、未安装、插件自动加载页 |
| 金手指 | 下载金手指、下载全部、无缓存提示 |
| 文件夹功能 | 加入文件夹 / 新建 / 已有 / 重命名 / 编辑 / ★ 选项菜单入口 |
| 底部按键提示 | 确定 / 返回 / 刷新 / 选择 / 上移 / 下移 / 确认 / 上一个文件 / 下一个文件 / 删除 |
| 快捷菜单 | 工具箱 / Payload / 插件 / 金手指 / 安装包安装器 / 配置 |
| 关于页 | 感谢语、捐赠、反馈、Discord、开发者提示弹窗 |
| 弹窗与提示 | 风扇目标重置、无运行应用、金手指无法启动/应用等 |

## 刻意不翻的部分

这些不是遗漏，改了会直接搞砸功能：

- **Mono / ReactNative API 名称**：`AddMenuItem`、`BasicMenuData`、`CurrentScene`、`UIManager`、`Title`、`Value`、`Text` 等，是反射调用的方法名与属性名，改一个字符就整个页面崩。
- **服务标识与端口**：`binldr · port 9090`、`ftpsrv · port 2121` 等，是给人对照配置用的技术参数。
- **确认框按钮字段**：`OK,Cancel` / `OK` 是 `confirm_phrase` 的协议值，不是普通文字，换中文会导致按钮空白。
- **Home 界面的 `★Debug Settings` 入口**：这个字符串是在 ReactNative bundle 里做字节级等长替换的，长度必须完全一致（当前 16 字节），中文会超长而导致注入被放弃。原版会回退为未修改的 Debug Settings。
- **作者与项目名单**：致谢页的人名、仓库名、许可证名保留原文。
- **日志**：`[Toolbox] ...` 这类写进 `klog` 的调试行不翻，方便对官方 issue 报告。

## 安装

1. 下载 Actions 产物 `nexHEN-PS4-cn` 里的 `nexHEN.elf`。
2. 通过 FTP（端口 2121）传到 PS4 的 `/data/payloads/nexHEN.elf`，覆盖旧文件。
3. 在 PS4 上重新加载 payload（BIN Loader 或 ELF Loader）。
4. 设置 → **工具箱** 即可看到中文界面。

## 自行编译

仓库里只存流水线与补丁，源码不镜像。`.github/workflows/build.yml` 会：

1. 拉取上游 nexHEN 固定提交；
2. 应用汉化补丁；
3. 装 LLVM 23 与 `ps-payload-dev/sdk`，现场编 libc++；
4. `./source/build_project.sh ps4 all` 出包；
5. 失败时把完整构建日志提交回 `ci-logs/`，方便定位。

## 声明

汉化部分按上游同许可证（GPLv3）发布，版权归原作者 ItsJokerZz 与各贡献者。本项目只改界面文字，不含任何破解、绕过或安全机制改动。
