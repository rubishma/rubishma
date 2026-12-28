<h2>刘霏 · 个人作品集</h2>

<p><a href="https://rubishma.github.io/haishu/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/hs-mobile.png">
  <img src="assets/hs.png" width="100%" alt="海枢 · 运费核查与抵扣跟进。模拟账单多收 6 美元，已抵 4 美元，待抵 2 美元。点击打开互动演示。">
</picture></a></p>

<p><strong><a href="https://rubishma.github.io/haishu/">海枢互动演示 ↗</a></strong> · <a href="https://github.com/rubishma/haishu/tree/main/evidence">实测记录</a> · <a href="https://github.com/rubishma/haishu">项目源码</a></p>

<p><strong>多收的运费怎么查？</strong> 我把物流账单与出库记录逐行核对，发现同一个包裹收了两次基础费。另有一笔偏远附加费，凭证齐全，正常计费。第二笔抵扣撤销后，工单重新提醒跟进剩余的 2 美元。</p>

<p><strong>系统恢复后，账还对吗？</strong> 我将 PostgreSQL 备份还原到空库，用 Python 核对 13 张表和 8 份原件。校验结果一致，撤销记录和待抵金额都保留了。</p>

<h3>更多项目</h3>

<p><a href="https://rubishma.github.io/packbrief-ai-ops/showcase/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/ops-mobile.png">
  <img src="assets/ops.png" width="100%" alt="PackBrief · 电商运营。净销售额增长 19.7%，贡献利润只增长 0.8%。">
</picture></a></p>

<p>用 Excel 对比两个 14 天周期的广告费与履约成本，排查零成交搜索词，测算补货量。<br>
<a href="https://rubishma.github.io/packbrief-ai-ops/showcase/">案例</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/desk.html">值班</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/brief.pdf">简报</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/PackBrief.xlsx">Excel 报表</a></p>

<p><a href="https://rubishma.github.io/dispatch-check/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/auto-mobile.png">
  <img src="assets/auto.png" width="100%" alt="发货异常核对助手 · 30 笔订单中，4 笔待催仓，2 笔缺运单号。">
</picture></a></p>

<p>用影刀下载报表，Python 核对出库记录。飞书台账重跑零新增，补单后只更新 1 条，保留人工备注。<br>
<a href="https://rubishma.github.io/dispatch-check/">核对演示</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/evidence/daily.md">异常日报</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/实测记录.md">飞书实测</a></p>

<p><a href="https://github.com/rubishma/rubishma/blob/main/recovery.md"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/it-mobile.png">
  <img src="assets/it.png" width="100%" alt="巡小站 · 重建容器后，51 条检查记录和 3 次故障事件都在。">
</picture></a></p>

<p>用 Docker 部署巡检服务，模拟网站中断和恢复，再把 SQLite 快照还原到新文件，逐表核对。<br>
<a href="https://github.com/rubishma/rubishma/blob/main/recovery.md">故障演练</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/architecture.md">系统架构</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-13-container-backup.md">备份恢复</a></p>

<hr>
<p>以上是我借助 AI 完成的个人项目。店铺、订单和运费案例采用模拟数据，飞书联调与本机恢复演练附有实测记录。</p>
