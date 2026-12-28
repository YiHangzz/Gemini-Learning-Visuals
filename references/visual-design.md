# 手机端科学绘图规范

- SVG 自包含：xmlns、viewBox、width="100%"、title/desc；使用基本 path、line、rect、circle、polyline、text 和 defs/marker。无需 JavaScript。避免 foreignObject、外部 href 和宿主私有 CSS 类。
- 优先使用明确的浅色底 #FFFFFF、文字 #17212B、辅助线 #64748B；蓝 #185FA5、红 #B42318、绿 #08765B 按物理含义选用。背景和文字配对保证深色模式仍可读。实线、虚线、箭头与文字共同编码。
- 360 宽画布左右留 16–20 单位；中文标签按每字约一个字号估算宽度，英文约 0.6 倍；不要指望 SVG text 自动换行。必要时用 tspan 或图外短说明。线宽约 1.5–2；箭头不得穿过标签或节点。边界检查包括 marker、文字和描边。
- 函数图先确定坐标变换：x_screen = left + (x-xmin)*width/(xmax-xmin)，y_screen = top + (ymax-y)*height/(ymax-ymin)。按定义域采样，分段处理奇点；不要为了美观篡改曲线。斜率/面积解释须与尺度一致。
- 定量图保留单位、符号和有效数字；柱形图通常从零开始。定性图明确标注非比例。图形与公式相邻，避免重复大段正文。
- 不使用 visualise 的专用 visualizer 围栏、sendPrompt 桥接、宿主注入 CSS、Chart.js 或 D3；这些不是 Gemini App 已证实支持的接口。
