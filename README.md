# MBTI 行为细节融合测评 · 16 型人格深度图谱

> 不只问“你觉得自己像谁”，更看“你平时会干什么”。

**在线体验：** <https://next-step-lab.github.io/mbti-personality/>

<!-- repo-metrics:start -->
<p align="center">
  <a href="https://github.com/next-step-lab/mbti-personality/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="metrics/downloads-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="metrics/downloads-light.svg">
      <img alt="Release 附件下载量：共 0 次；尚未发布 Release" src="metrics/downloads-light.svg" height="32">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/next-step-lab/mbti-personality/stargazers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="metrics/star-history-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="metrics/star-history-light.svg">
      <img alt="next-step-lab/mbti-personality 的 Star 增长曲线：当前 1 个 Star，更新于 2027-01-02" src="metrics/star-history-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center"><sub>Release 附件下载量与 Star 增长曲线由 GitHub Actions 自动拉取更新 · 更新于 2027-01-02 · <a href="https://github.com/next-step-lab/mbti-personality/releases">Releases</a> · <a href="https://github.com/next-step-lab/mbti-personality/stargazers">Stargazers</a></sub></p>
<!-- repo-metrics:end -->

## 功能

- **100 题完整全库版（推荐）**：60 题经典五维 7 级量表 + 40 题真实行为细节
- **60 题经典量表版**：对标 16Personalities 完整 60 题规格，每维 12 题平衡正反向测评
- **40 题双轨快速版**：20 题经典量表 + 20 题生活细节，快速查看“自评 vs 行为反差”
- **25 题纯行为细节版**：跳过抽象自评，用 25 个日常微习惯反推人格
- 交卷后生成五维人格光谱、综合判定置信度、自评与行为一致度分析
- 荣格八维认知功能倾向、核心优势与成长盲区、5 件日常行为细节
- 16 型人格行为图鉴：支持四大阵营筛选与单型详情弹窗
- 明 / 暗主题切换；响应式布局适配桌面与手机
- 纯前端、零构建、无后端；除 Google Fonts 外无外部依赖（字体加载失败时使用系统字体回退）

## 本地运行

下载 [`index.html`](index.html) 后直接用浏览器打开即可，无需安装依赖或启动服务器。

## 部署

仓库通过 GitHub Pages 发布：`main` 分支根目录下的 `index.html` 即为站点首页。

## 风格

在保留 MBTI 四阵营配色与原有交互的前提下，沿用 Next-Step 测评页的 Material 3 Expressive 视觉语言：蓝色主色、同套中性色与圆角尺度、同一套字体与间距，以及「16」品牌标记和玫红辅助徽章。

## 说明

测评在浏览器本地完成，页面不会上传作答数据；仅主题偏好会写入 `localStorage`。页面中的类型频率与分类描述为前端内置资料，仅供自我观察与娱乐参考，不构成心理诊断。
