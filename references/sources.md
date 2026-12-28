# 来源与范围

2026-12-28。独立编写的适配规则，未复制上游源码。
- https://github.com/bentossell/visualise ：主动触发、按关系选图、图文交错、客户端渲染依赖。已查看主 Skill 与 diagrams/design-system/components/charts/client-implementation 的网页内容，但未完整逐行审计所有文件。
- https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/SKILL.md ：科学图形以证据为基础、减少装饰、精确图用矢量。未采用其图像生成和命令行截图流程；未完整获取其参考文件。
- https://support.google.com/gemini/answer/18560919 ：Skills 与 Canvas 尚不兼容。
- https://support.google.com/gemini/answer/18977944 ：ZIP 根目录与 YAML 元数据要求。

本包未在 Gemini App 实机安装或测试；不能保证自动触发、附件生成或内嵌 SVG。网页导入是优先路径。测试见 tests.md。
