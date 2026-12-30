# aeroplan-tools

加拿大积分估值网站：Aeroplan、Amex Membership Rewards、RBC Avion 等主流加拿大积分计划，每一分相当于多少加币（¢ CAD per point）。

**在线访问**：启用 GitHub Pages 后，网址为 `https://<你的GitHub用户名>.github.io/aeroplan-tools/`

## 功能

- **目标价值 vs 保底价值**：每个计划给出「用得好值多少」和「最省事换法至少值多少」两个口径
- **积分组合计算器**：填入各计划余额，实时汇总总价值（目标/保底两种口径），输入保存在浏览器 localStorage
- **每分价值条形图**：15 个计划一图看清差距
- **可搜索 / 筛选 / 排序的明细表**：类别、目标/保底价值、1 万分与 10 万分折合加币、最佳用法与避坑提示
- 覆盖计划：Amex Membership Rewards、Aeroplan、RBC Avion、British Airways Avios、Asia Miles、Porter VIPorter、CIBC Aventura、Scene+、WestJet Rewards、National Bank Rewards、Marriott Bonvoy、BMO Rewards、TD Rewards、Hilton Honors、PC Optimum

## 数据来源

估值综合以下来源，取共识中位，更新于 **2026-12-30**，均为估算值：

- [Prince of Travel — Quarterly Valuation Updates (Q2 2026)](https://princeoftravel.com/guides/quarterly-valuation-updates/)
- [Milesopedia — Points & Miles Value in Canada（更新于 2026-11-03）](https://milesopedia.com/en/points-miles-value-canada/)
- [The Points Standard Index (Dec 2026)](https://thepointsstandard.com/valuations)

## 技术说明

- 单文件静态站：`index.html` 内含全部 CSS/JS，**无外部 CDN、字体或图片依赖**，离线也能打开
- 响应式布局，手机与桌面均可正常浏览
- 计算器输入仅存于访客自己的浏览器（localStorage），不收集任何数据

## 如何发布到 GitHub Pages

1. 把本仓库推送到 GitHub（公开仓库）。
2. 打开仓库页面 → **Settings** → 左侧 **Pages**。
3. 在 **Build and deployment → Source** 选择 **Deploy from a branch**。
4. Branch 选择 `main`，文件夹选择 `/ (root)`，点击 **Save**。
5. 等待约 1 分钟，页面顶部会显示网址：`https://<你的GitHub用户名>.github.io/aeroplan-tools/`，任何人都能访问。
6. 以后更新内容只需修改 `index.html` 并推送，Pages 会自动重新部署。

本地预览：直接用浏览器打开 `index.html`，或运行 `python3 -m http.server` 后访问 `http://localhost:8000`。

## 免责声明

所有估值均为基于公开来源的估算，仅供教育与参考，不构成财务建议。积分实际价值取决于兑换方式、航线、日期与计划规则变化；兑换前请以各计划官网最新条款为准。

<!-- deployed via GitHub Pages -->
