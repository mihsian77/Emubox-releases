# Emubox-releases

EmuBox App 的独立发布仓（D-32）：只放 `version.json` 与安装包，不放源码。

- `version.json`：App 检查更新的数据源（stable / pre 双通道）
- Release `app-latest`：最新构建的 APK（只发 pre 构建，正式版 release 等明确指令）
- 更新走 MirrorHub 加速节点拉取，App 侧校验 sha256 后安装

主仓：https://github.com/mihsian77/Emubox
