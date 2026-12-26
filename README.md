<h1>刘霏 · 个人作品集</h1>

<p><strong><a href="https://rubishma.github.io/packbrief-ai-ops/showcase/">电商运营</a> · <a href="https://rubishma.github.io/dispatch-check/">流程自动化</a> · <a href="https://github.com/rubishma/rubishma/blob/main/recovery.md">IT 运维</a></strong></p>

<p>三个个人项目均由我借助 AI 完成。店铺和订单使用模拟数据，飞书联调与本机巡检附有实测记录。</p>

<p><a href="https://rubishma.github.io/packbrief-ai-ops/showcase/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/store-mobile.png">
  <img src="assets/store.png" width="100%" alt="电商运营 · PackBrief 跨境店铺经营分析，查看完整运营作品">
</picture></a></p>

<p><strong>销售额涨了，利润为什么没跟上？</strong> 我用 Excel 对比前后各 14 天的数据。净销售额增长 19.7%，广告费和商品履约成本也在上涨，贡献利润只增加了 12.08 美元。迷你款库存只够卖 1.6 天，我会先核实到货日，再排查零成交的广告词。</p>

<p><strong><a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/desk.html">店铺值班</a></strong> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/brief.pdf">简报 PDF</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/PackBrief.xlsx">Excel 报表</a></p>

<p><a href="https://rubishma.github.io/dispatch-check/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/orders-mobile.png">
  <img src="assets/orders.png" width="100%" alt="流程自动化 · 发货异常核对助手，查看三轮核对演示">
</picture></a></p>

<p><strong>重复核对会覆盖跟进备注吗？</strong> 我用影刀下载报表，用 Python 按订单号核对出库记录，再同步到飞书。30 单中有 4 单要催仓、2 单缺运单号。原表重跑没有新增记录，补录出库后只更新 1 条，保留了“已联系仓库”的备注。</p>

<p><strong><a href="https://rubishma.github.io/dispatch-check/">核对演示</a></strong> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/evidence/daily.md">异常日报</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/%E5%AE%9E%E6%B5%8B%E8%AE%B0%E5%BD%95.md">飞书实测</a></p>

<p><a href="https://github.com/rubishma/rubishma/blob/main/recovery.md"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/uptime-mobile.png">
  <img src="assets/uptime.png" width="100%" alt="IT 运维 · 巡小站，查看网站巡检与故障恢复记录">
</picture></a></p>

<p><strong>重建容器后，故障记录还在吗？</strong> 我用 Docker 部署巡检服务，模拟本机网站中断和恢复，核对事件时间。重建容器后，51 条检查记录和 3 次故障事件都在。我又将 SQLite 备份恢复到新文件，逐表比对数据。</p>

<p><strong><a href="https://github.com/rubishma/rubishma/blob/main/recovery.md">故障演练</a></strong> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/architecture.md">系统架构</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-13-container-backup.md">备份恢复</a></p>
