# Talent2Business

**把你的天赋，变成一门生意。**

[在线体验 Demo](https://talent2product.asymmetry1024.chatgpt.site/) · [早期前端原型](https://github.com/ningsiyuan1024/ai-talent-demo) · [LangGraph 访谈与报告生成后端](https://github.com/ningsiyuan1024/ai-talent-career-copilot)

## 从职业规划到 Talent2Business

2026 年初，我和团队做了一款 AI 生涯咨询产品。我负责产品设计和 AI 应用开发，参与了从访谈原型到小程序和 App 上线的全过程。用户讲出几段自己做得好的事，系统从中提取能力线索，匹配有相似经历的人物，生成一份个人报告。

创业期间，产品累计服务 **3,000+ 单次付费用户**和 **500+ 订阅用户**。我也参与了合作账号的内容运营，账号粉丝从 **5,000 增至 2 万**。这些数字来自当时上线的产品和合作账号。

后来，我把报告之后的两步也做成了工具。比如，一个常帮朋友拍照的人，可以先梳理自己擅长的拍摄场景，再按工时和交付要求给出报价，最后把样片、服务说明和报价单打包给客户。现在我把这三个环节整理成了 **Talent2Business**，开放给大家体验。

## 试用三个工具

| 工具 | 体验内容 | 产出 |
| --- | --- | --- |
| [天赋解读师](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-reader/index.html) | 通过引导式访谈梳理经历，匹配 Role Model | 个人选秀报告 |
| [才华报价器](https://talent2product.asymmetry1024.chatgpt.site/apps/talent-pricing/index.html) | 根据工时、时薪和项目条件试算三档价格 | 客户报价单 |
| [闲虾工坊](https://talent2product.asymmetry1024.chatgpt.site/apps/clawpack/index.html) | 整理作品文件和交付说明 | ZIP 工具包与上架文案 |

在线 Demo 使用本地规则进行访谈匹配和报价试算，进度保存在当前浏览器。闲虾工坊的上架流程只在本机演示。

## 本仓库里的早期原型

这里保留了最初的 React 前端，用模拟数据展示从三轮对话到天赋雷达、名人匹配和职业推荐的流程。下面的运行说明对应这个原型。完整的三款工具可在 [在线 Demo](https://talent2product.asymmetry1024.chatgpt.site/) 中体验。

## 产品流程

```
欢迎页 → AI 对话引导(3步) → AI 分析动画 → 天赋报告(4 Tab)
```

| 阶段 | 页面 | 核心体验 |
|------|------|----------|
| Welcome | WelcomeScreen | InsightOrb 呼吸动画 + 品牌入场 |
| Onboard | AIChatOnboarding | 对话式天赋发现，AI 逐条确认 |
| Analysis | AIAnalysisScreen | 4 步管线动画（分析→匹配→推荐→生成） |
| Report | ReportDashboard | 总览/名人/职业/我的 4 Tab |

## 核心功能

- **对话式天赋发现** — AI 引导用户描述 3 个高光时刻，取代传统表单
- **天赋雷达图** — ECharts 8 维度可视化，支持交互缩放
- **名人匹配** — 基于天赋维度匹配历史名人，可展开详情
- **职业推荐** — 含发展路径、技能要求的结构化推荐卡片
- **InsightOrb** — 贯穿全流程的 AI 之眼视觉符号（4 种生命状态）
- **PhaseTransition** — 阶段切换全屏光效过渡动画

## 技术栈

| 技术 | 用途 |
|------|------|
| Vite 8 | 构建工具 |
| React 19 | UI 框架 |
| Tailwind CSS v4 | 样式系统（爱马仕橙主题） |
| Framer Motion | 动画引擎 |
| ECharts 6 | 雷达图可视化 |
| Lucide React | 图标库 |

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/ningsiyuan1024/ai-talent-demo.git
cd ai-talent-demo

# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 项目结构

```
src/
├── App.jsx                    # 状态机驱动（5 阶段 phase）
├── index.css                  # 全局样式 + 3 级阴影体系
├── components/
│   ├── WelcomeScreen.jsx      # 欢迎页
│   ├── AIChatOnboarding.jsx   # AI 对话引导
│   ├── AIAnalysisScreen.jsx   # AI 分析动画
│   ├── ReportDashboard.jsx    # 报告仪表盘（4 Tab）
│   ├── InsightOrb.jsx         # AI 之眼视觉符号
│   ├── PhaseTransition.jsx    # 阶段切换过渡
│   ├── TalentRadarChart.jsx   # 天赋雷达图
│   ├── CelebrityMatchCard.jsx # 名人匹配卡片
│   ├── CareerRecommendationCard.jsx # 职业推荐卡片
│   ├── TalentScoreBar.jsx     # 天赋得分条
│   ├── TalentInterpretationCard.jsx # 天赋解读卡
│   ├── MobileFrame.jsx        # 移动端壳层
│   └── ...
└── data/
    ├── mockUser.js            # 用户模拟数据
    ├── celebrities.js         # 名人库
    └── careers.js             # 职业库
```

## 设计体系

- **色彩**：爱马仕橙（Hermès Orange）为品牌色，奶油白为底色
- **阴影**：3 级柔光阴影（card-shadow / card-elevated / card-floating）
- **圆角**：卡片 24px（rounded-3xl）、按钮/输入 16px（rounded-2xl）
- **过渡**：cubic-bezier(0.4, 0, 0.2, 1) 标准化缓动
- **玻璃拟态**：glass-card 毛玻璃效果 + hover 状态

## License

MIT
