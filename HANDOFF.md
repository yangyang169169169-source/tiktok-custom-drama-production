# 短剧与改编 Skill 更新

短剧和改编 Skill 同步到 **v2026.12.09.1**。短剧用于客户成稿校对和资产制作，改编用于母版改编及后续资产制作。

- [短剧 Skill v2026.12.09.1](https://github.com/yangyang169169169-source/tiktok-custom-drama-production/releases/tag/v2026.12.09.1)
- [改编 Skill v2026.12.09.1](https://github.com/yangyang169169169-source/short-drama-adaptation-pipeline/releases/tag/v2026.12.09.1)

- 每套人物造型都复核清晰正脸的双侧下颊。按角色原有骨相写明两侧收束，局部修整后再次检查。
- 换装、改发型和局部返修从合格定妆板开始，明确保护两张面部近景。肤质保持真实、细滑水润、匀净通透。
- 最终稿在同一视角和尺度对照底图。任一近景的五官或肤质退化时保留待修，合格后再锁脸、入库或交接。

- 正式场景图前，以同一代表空间生成 A／B／C 三张风格参考，选定方向后再制作正式场景图。已有认可方向可复用。
- 每剧维护 `视频影调总纲.md`，明确电影参考、摄影机、镜头、光色与质感。每段独立视频提示词逐字写入一次确认版正文，画布保存后逐节点回读。

## 可直接发给 Codex

```text
请把短剧与改编 Skill 更新到 2026.12.09.1。
短剧下载页 https://github.com/yangyang169169169-source/tiktok-custom-drama-production/releases/tag/v2026.12.09.1
改编下载页 https://github.com/yangyang169169169-source/short-drama-adaptation-pipeline/releases/tag/v2026.12.09.1

从各 Release 的 Assets 下载版本 ZIP 及同名 .zip.sha256。先确认本机实际加载的 Skill 目录、符号链接和本机定制，备份现用版及参考库配置。在下载目录用 shasum -a 256 -c <ZIP 文件名>.sha256 校验 ZIP，再解压进入含 SKILL.md 的目录，用 shasum -a 256 -c FILES.sha256 校验包内文件。Windows 可用系统等效 SHA-256 命令。按现有入口更新，保留本机人脸和服装库路径及适用的定制。回报实际入口、SKILL.md 版本、校验结果及备份位置。

新版先核对正脸双侧下颊，编辑时保护两角五官和肤质，最终图与合格底图同尺度对照后再锁脸或交付。正式场景图仍按既有流程做同一空间三选一。每剧维护视频影调总纲，每段独立视频提示词逐字写入一次确认正文，画布保存后核对执行输入。如单独调用导演或画布流程，交接时一并给出总纲路径及确认版，按 Skill 内的影调参考执行。本次安装只更新规则，制作与历史资产修订按当次授权执行。
```

改编步骤1的剧本检索仍使用已有的 `script-library-reviewer`，已知底本可按原流程从步骤2开始。参考库路径配置位于 `references/共享主演参考库配置.json`。
