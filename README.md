# LLM 公司的发展：营收与模型能力

用一张图对比主要大模型公司的年化收入和模型能力，看它们从 2023 年到 2026 年底是怎么走过来的。

在线查看：[网页](https://juntangdari.github.io/compare/)

## 页面内容

- 主图：横轴是模型能力，纵轴是年化收入，每条线是一家公司随时间走过的轨迹。可以切换线性刻度和对数刻度。
- 放大图：单独看 DeepSeek、Z.ai 和 Moonshot。
- 时间图：收入和能力分别随时间的变化。
- 数据表：各公司最新的收入和最强模型。

收录的公司：OpenAI、Anthropic、Google、DeepSeek、Z.ai（智谱）、Moonshot（月之暗面）。Google 没有可比的大模型单独收入，只出现在能力图中。

## 怎么看图

- 实心点是有报道的年化收入，配上当时该公司已发布的最强模型。
- 虚线是推测，不是实际数据：相隔超过半年的两次报道用直线相连；首次报道之前假设从 0 起步，如果更早已有收入数据则按前后两点推算；最近一次报道之后假设收入不变。

## 数据说明

- 能力用 Epoch Capabilities Index（ECI）衡量，它把 50 多个基准测试合成一个分数。几分以内的差距不宜当作胜负。
- 年化收入是把近期收入折算成一年的速度，不是全年实际收入。多数来自媒体报道，未经审计。
- OpenAI 对合作伙伴渠道的销售按净额计，Anthropic 按总额计，两家不能直接比较。
- 数据取自 2026 年 12 月 26 至 27 日，是固定快照，不会自动更新。

## 本地运行

下载 `index.html`，用浏览器打开即可。不需要安装任何东西，也不需要联网。

## 数据来源

- [Epoch AI, Data on AI Companies](https://epoch.ai/data/ai-companies)
- [Epoch Capabilities Index](https://epoch.ai/eci)
- [How do Chinese AI companies make money?](https://epoch.ai/publications/how-do-chinese-ai-companies-make-money)

Epoch AI 的数据以 CC BY 许可发布。本项目对数据做了筛选，并按媒体报道补充了 Moonshot 的一个收入点。图表使用 [D3.js](https://d3js.org) 绘制，页面由 Claude 协助制作。
