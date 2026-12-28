# Gemini Learning Visuals
**Learn with diagrams, not decoration. | 用图形辅助理解，而不是装饰。**

适用于 Gemini Apps 的第三方学习 Skill。根据教学内容主动配图，覆盖数学、物理、水力学、混凝土结构和计算机基础；采用手机友好、标注清晰的静态图，只有宿主确实支持时才使用交互图。遵循讲义符号，先列公式再代入，并检查图与推导一致。

An independent learning-visuals Skill for Gemini Apps. It selects simple, accurate, mobile-friendly diagrams for mathematics, physics, hydraulics, concrete structures, and computer science. It favors static diagrams, uses the learner's course notation, and checks that figures agree with formulas and calculations.

## 安装 / Installation

1. 从 [v1.0.0 Release](https://github.com/YiHangzz/Gemini-Learning-Visuals/releases/tag/v1.0.0) 下载 `Gemini-Learning-Visuals-v1.zip`（不要使用 GitHub 自动生成的 Source code ZIP）。
2. 在电脑浏览器打开 [Gemini Apps](https://gemini.google.com/)，进入 Customize → Skills → Create → Upload，选择 ZIP 文件导入。界面因版本和账号而异。
3. 新建对话，输入 `/learning-visuals` 选择 Skill，再提出课程问题，例如“画等径水平有损管的 THL 和 HGL”。

Download the release asset (not the GitHub-generated source archive). In a desktop browser, open Gemini Apps and navigate to Customize → Skills → Create → Upload. Select the ZIP, then invoke `/learning-visuals` in a new conversation. If the Skills feature is unavailable, the account or client may not yet support it. See Google's [transfer guide](https://support.google.com/gemini/answer/18977944).

## 渲染兼容性 / Rendering compatibility

这是一套提示与参考规范，并非渲染引擎或浏览器插件。实际内嵌 SVG、HTML、文件生成、自动触发能力取决于客户端与账号。本版本尚未进行 Gemini App 实机导入或渲染测试。若本机不支持内嵌图，使用简要文本示意或表格，不强制开启 Canvas、不伪造文件入口、不调用外部服务。手动验收用例见 [references/tests.md](references/tests.md)。Google [Skills 帮助](https://support.google.com/gemini/answer/18560919) 说明当前兼容边界。

This is a prompt and reference package, not a renderer or browser extension. Inline SVG/HTML, file creation, and automatic invocation depend on the host and account. v1.0.0 has not been installed or tested in the Gemini App. When native rendering is unavailable, it falls back to short text or tables instead of forcing Canvas or external services. See the manual [test cases](references/tests.md) and [Google's Skills documentation](https://support.google.com/gemini/answer/18560919).

## 来源与许可 / Attribution and licensing

- [bentossell/visualise](https://github.com/bentossell/visualise) — 参考主动选图、图文交错及宿主渲染约束。核查时仓库未显示明确的开源许可证；本包据原始来源说明独立编写，不分发上游代码或其专用协议实现。 / Inspiration for diagram selection and host-aware presentation; no explicit open-source license was found. Based on the supplied source notes, this package does not redistribute upstream code.
- [google-gemini/demolab — research-visuals](https://github.com/google-gemini/demolab/tree/main/skills/research-visuals) — 参考证据导向的科学绘图思想；上游仓库采用 [Apache-2.0](https://github.com/google-gemini/demolab/blob/main/LICENSE)。本包未包含其脚本、图像生成流程或复制的源码。 / Inspiration for evidence-based scientific figures. The upstream repository uses Apache-2.0; its scripts and source code are not distributed here.

本仓库公开供查看，未另行授予开源许可证；上游许可与各自署名仍归原项目。更多来源见 [references/sources.md](references/sources.md)。本项目与 Google 无官方关联。

This public repository has no separate open-source license grant at this time. Upstream terms and attribution remain with their respective projects. See [sources](references/sources.md). Not affiliated with or endorsed by Google.

## 文件 / Files

- `SKILL.md` — instructions and rendering routes / 教学与渲染规则
- `references/visual-design.md` — visual design / 视觉规范
- `references/subjects.md` — subject-specific checks / 学科规范
- `references/tests.md` — manual test cases / 手动测试
- `references/sources.md` — references and scope / 来源与范围

Release ZIP SHA-256: `f57d849b373ea8720d58baf6b7126767a5c322de472c1274845cc064214df5d3`
