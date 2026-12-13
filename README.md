# Talent2Business

**把你的天赋，变成一门生意。**　[自己试一遍](https://talent2product.asymmetry1024.chatgpt.site/) · [直接看一笔示例](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-reader/index.html?example=event)

[![Talent2Business 像素小镇，进入天赋解读师、才华报价器或闲虾工坊](docs/t2b-home.jpg)](https://talent2product.asymmetry1024.chatgpt.site/)

## 我当时做了什么

2026 年初，我和团队做了一款 AI 生涯咨询产品。我负责产品设计和 AI 应用开发，参与了从第一版访谈原型到小程序和 App 上线的全过程。

我在设计访谈时，会先请用户回忆一件具体的小事。比如有人说「朋友办活动，总来找我帮忙」，接下来就追问他做了哪些决定、别人给了什么反馈。我希望用户读到报告里的判断时，还能想起自己讲过的那件事。

在那段创业经历里，产品累计服务 **3,000+ 单次付费用户**和 **500+ 订阅用户**。我也参与了合作账号的内容运营，账号粉丝从 **5,000 增至 2 万**。

## 现在开放的 Demo

这次我想把报告之后的两步也做出来。一位擅长组织活动的人，可以替客户筹办一场分享会，按工时收费。也可以把自己反复用到的表格整理出来，卖给想自己办活动的人。

用阿禾的 **30 人分享会** 试一遍。下面的金额来自示例试算。

| 打开工具 | 动手试一下 | 带走的东西 |
| --- | --- | --- |
| [天赋解读师](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-reader/index.html?example=event) | 展开「组织」查看访谈原话。改一条回答，看看人物匹配和属性怎么变。 | 可保存的选秀卡 |
| [才华报价器](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-pricing/index.html?example=event) | 12 小时 × 150 元/小时，建议价 **1,800 元**。输入 1,200 元预算，看看能覆盖多少工时。 | 不含内部成本的客户报价单 |
| [闲虾工坊](https://talent2product.asymmetry1024.chatgpt.site/apps/clawpack/index.html?example=event) | 三份空白模板合计 **39 元**。去掉 8 元的复盘模板，核对文件和价格。 | 含使用说明的 ZIP |

[![阿禾的访谈报告、服务报价和工坊选材界面](docs/tools-real.jpg)](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-reader/index.html?example=event)

示例和个人草稿分开保存。在线版使用本地规则匹配人物、试算报价。在「我的文件」里选中的文件只在当前页面打包，集市试发仅自己可见。

## 代码入口

| 版本 | 适合查看的内容 |
| --- | --- |
| [当前在线版](https://talent2product.asymmetry1024.chatgpt.site/) | 六轮访谈、报价和打包。打开首页即可体验。 |
| [本仓库的 React 原型](./src/App.jsx) | 三步对话、八维雷达图、人物匹配和职业推荐。演示数据见 [src/data](./src/data)。 |
| [LangGraph 后端](https://github.com/ningsiyuan1024/ai-talent-career-copilot) | [访谈暂停与恢复](https://github.com/ningsiyuan1024/ai-talent-career-copilot/blob/deepseek-mainline-handoff-20260419/ai_talent/graphs/profile_interview.py) · [报告工作流](https://github.com/ningsiyuan1024/ai-talent-career-copilot/blob/deepseek-mainline-handoff-20260419/ai_talent/graphs/talent_workflow.py) · [评测方案](https://github.com/ningsiyuan1024/ai-talent-career-copilot/blob/deepseek-mainline-handoff-20260419/docs/ai-talent-evaluation-plan.md) · [验收记录](https://github.com/ningsiyuan1024/ai-talent-career-copilot/blob/deepseek-mainline-handoff-20260419/docs/acceptance.md) |

<details>
<summary>在本地运行早期 React 原型</summary>

```bash
git clone https://github.com/ningsiyuan1024/ai-talent-demo.git
cd ai-talent-demo
npm install
npm run dev
```

前端使用 React 19、Vite 8、Tailwind CSS 4、Framer Motion 和 ECharts 6。运行 `npm run build` 构建，运行 `npm run lint` 检查代码。

从 [访谈界面](./src/components/AIChatOnboarding.jsx) 开始读，沿 [页面状态切换](./src/App.jsx) 查看用户回答如何进入 [报告页](./src/components/ReportDashboard.jsx)。

</details>

## License

MIT
