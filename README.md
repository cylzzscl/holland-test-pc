# 🧭 HOLLAND·LAB — 霍兰德职业兴趣测试（PC 端版）

> 一款面向 **PC 端** 的霍兰德（RIASEC）职业兴趣测试，专为职业规划课程设计。

**在线体验：https://cy-holland-test-pc.pages.dev/**

---

## 为什么做这个？

市面上的霍兰德测试工具几乎全部**收费**——无论是专业测评平台、职业规划 App 还是培训机构，完整的 RIASEC 60 题测试 + 六维雷达图分析 + 职业推荐，基本都要付费才能解锁。

为了课程需要，我用 **Claude DESIGN** 从零设计了这款测试页面，完全**免费开源**，任何人都可以直接使用。

---

## ✨ 功能特性

- **📝 60 道 RIASEC 标准题目** — 涵盖现实型(R)、研究型(I)、艺术型(A)、社会型(S)、企业型(E)、常规型(C) 六大维度
- **🎲 题目随机打乱** — Fisher-Yates 算法洗牌，每次测试顺序不同
- **⭐ 5 点 Likert 量表** — 从"非常不符合"到"非常符合"，精准采集偏好
- **📊 雷达图 + 条形图双视图** — 直观展示六维兴趣分布
- **💼 职业推荐引擎** — 根据测试结果 TOP-3 类型智能匹配推荐职业
- **🎨 深色主题 UI** — 青色/紫色渐变配色，科技感十足
- **📱 PC 端优先适配** — 针对桌面端浏览器优化的大屏展示效果
- **🖼️ 截图导出** — 一键生成结果页图片，方便分享

---

## 技术栈

| 技术 | 用途 |
|------|------|
| React 18 | 组件化 UI |
| Babel Standalone | 浏览器端 JSX 实时编译 |
| Tailwind CSS | 原子化样式 |
| Recharts | 雷达图 & 条形图数据可视化 |
| html-to-image | 结果页截图导出 |

> 整个项目为 **单 HTML 文件**，零构建、零依赖安装，打开即用。

---

## 使用方式

### 在线访问

直接打开：**https://cy-holland-test-pc.pages.dev/**

### 本地运行

```bash
# 克隆仓库
git clone https://github.com/2410/cy-holland-test-pc.git

# 用浏览器打开 index.html 即可
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

无需安装任何依赖，无需启动服务器，双击 `index.html` 就能跑。

---

## 关于霍兰德理论

霍兰德职业兴趣理论（Holland Codes / RIASEC）由心理学家 **约翰·霍兰德** 提出，将职业兴趣分为六种类型：

| 类型 | 代号 | 特征 | 典型职业 |
|------|------|------|----------|
| 现实型 | R | 动手操作、使用工具 | 工程师、机械师、厨师 |
| 研究型 | I | 分析思考、探索规律 | 科学家、程序员、分析师 |
| 艺术型 | A | 创造表达、追求美感 | 设计师、作家、音乐家 |
| 社会型 | S | 人际沟通、帮助他人 | 教师、咨询师、社工 |
| 企业型 | E | 影响他人、组织领导 | 销售、管理者、创业者 |
| 常规型 | C | 规范有序、注重细节 | 会计、行政、质检员 |

大多数人并非单一类型，而是 **2-3 种类型的组合**（如 SEC、RIA），本测试会给出你的完整画像。

---

## 部署

本项目已部署至 [Cloudflare Pages](https://pages.dev)，全球 CDN 加速，秒开。

如需自行部署：
- **Vercel / Netlify / GitHub Pages** — 直接拖入 `index.html` 即可
- **Nginx / Apache** — 放入 Web 目录，纯静态文件，无需后端

---

## License

[MIT](LICENSE) — 免费使用、修改和分发。

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/2410">2410</a> · Powered by Claude DESIGN
</p>
