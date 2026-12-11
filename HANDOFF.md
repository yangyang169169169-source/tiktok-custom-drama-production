# 短剧与改编 Skill 更新

短剧和改编 Skill 同步到 **v2026.12.11.1**。新版统一人物伤态资产和跨场交接规则。

- [短剧 Skill v2026.12.11.1](https://github.com/yangyang169169169-source/tiktok-custom-drama-production/releases/tag/v2026.12.11.1)
- [改编 Skill v2026.12.11.1](https://github.com/yangyang169169169-source/short-drama-adaptation-pipeline/releases/tag/v2026.12.11.1)

- 同一伤态在两个或以上场次可见时，默认派生一张伤态图。单场特写、关键证据或分段制作反复清晰入镜也按需列图。
- 从已确认的定妆图派生，锁定角色自身左右、位置、相对大小、形状、方向和程度。同一阶段共用一张参考。
- 按剧中时间及剧情触发切换。场次表记录首次出现、沿用、遮挡、切换及实际引用版本。

短剧负责客户正式稿的人物状态规划。改编从大纲阶段在全剧连续性台账跟踪伤势，冻结正文前对齐实际场次。两边均在人物 Prompt 规划区交接伤态图及调用范围。

## 可直接发给 Codex

```text
请把短剧与改编 Skill 更新到 2026.12.11.1。
短剧下载页 https://github.com/yangyang169169169-source/tiktok-custom-drama-production/releases/tag/v2026.12.11.1
改编下载页 https://github.com/yangyang169169169-source/short-drama-adaptation-pipeline/releases/tag/v2026.12.11.1

从各 Release 的 Assets 下载版本 ZIP 及同名 .zip.sha256。先确认本机实际加载的 Skill 目录、符号链接和本机定制，备份现用版及参考库配置。在下载目录用 shasum -a 256 -c <ZIP 文件名>.sha256 校验 ZIP，再解压进入含 SKILL.md 的目录，用 shasum -a 256 -c FILES.sha256 校验包内文件。Windows 可用系统等效 SHA-256 命令。按现有入口更新，保留本机人脸和服装库路径及适用的定制。回报实际入口、SKILL.md 版本、校验结果及备份位置。

核对 SKILL.md 已链接人物伤态资产与连续性规则。同一伤态跨两个或以上场次可见时默认配一张派生图；沿用和切换按剧中时间，并在人物 Prompt 的规划区记录集／场及图版本。安装仅更新规则，制作与历史资产修订按当次授权执行。
```

参考库路径配置位于 `references/共享主演参考库配置.json`。
