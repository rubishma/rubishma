<h2>刘霏 · 个人作品集</h2>

<p><a href="https://rubishma.github.io/haishu/"><picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/hs-mobile.png?v=2">
  <img src="assets/hs.png" width="100%" alt="海枢 · 跨境运费对账。本机测试 100 万行模拟账单，账单与应付同为 520 万美元，逐包查出 16,000 笔差异，多收、少收各 8,000 美元。打开演示。">
</picture></a></p>

<p><strong><a href="https://rubishma.github.io/haishu/">海枢演示</a></strong> · <a href="https://rubishma.github.io/haishu/#case">抵扣跟进</a> · <a href="https://rubishma.github.io/haishu/#tech">运维复验</a> · <a href="https://rubishma.github.io/haishu/#screens">实机演示</a></p>

<p>60 万笔模拟订单分成了 80 万个包裹。我按包裹号核对出库记录，按合同价重算基础运费和偏远地区附加费。多收、少收分别开工单，点开就能查到原账单和计价依据。</p>

<p>本机复测时，用原始单据重新计价。系统生成的 <strong>16,000 张工单</strong>与逐行核算结果一致。<br>
<a href="https://github.com/rubishma/haishu/blob/main/outputs/生产化强化_S0/强化报告.md">百万行实测报告</a> · <a href="https://rubishma.github.io/haishu/history.html">版本历程</a> · <a href="https://github.com/rubishma/haishu">项目源码</a></p>

<h3>其他项目</h3>

<p><a href="https://rubishma.github.io/packbrief-ai-ops/showcase/"><picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/ops-mobile.png?v=2">
  <img src="assets/ops.png" width="100%" alt="PackBrief · 店铺经营分析。模拟店铺净销售额增长 19.7%，贡献利润仅增长 0.8%。">
</picture></a></p>

<p>对比模拟店铺前后各 14 天的报表，广告费和履约成本也在涨。我查到一个搜索词花了 210.28 美元，有 320 次点击，却没带来一笔归因订单。<br>
<a href="https://rubishma.github.io/packbrief-ai-ops/showcase/">经营分析</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/desk.html">值班演练</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/brief.pdf">简报</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/PackBrief.xlsx">Excel</a></p>

<p><a href="https://rubishma.github.io/dispatch-check/"><picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/auto-mobile.png?v=2">
  <img src="assets/auto.png" width="100%" alt="发货异常核对助手。30 笔模拟订单中，4 笔待催仓，2 笔缺运单号。">
</picture></a></p>

<p>用影刀下载报表，按订单号核对 30 笔模拟订单和 25 条出库记录。重跑时，飞书没有新增记录。补录一笔出库后，只更新了对应订单，备注“已联系仓库”还在。<br>
<a href="https://rubishma.github.io/dispatch-check/">核对演示</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/evidence/daily.md">异常日报</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/实测记录.md">飞书实测</a></p>

<p><a href="https://github.com/rubishma/rubishma/blob/main/recovery.md"><picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/it-mobile.png?v=2">
  <img src="assets/it.png" width="100%" alt="巡小站 · 网站巡检。重建容器后，51 条检查记录和 3 次故障事件都在。">
</picture></a></p>

<p>停掉本机测试网站后，连续几次连接失败都记在同一次故障里。我重建容器，查到原来的检查记录和故障事件都在，又把 SQLite 备份还原到新文件，逐行核对了 4 张表。<br>
<a href="https://github.com/rubishma/rubishma/blob/main/recovery.md">故障演练</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/architecture.md">系统架构</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-13-container-backup.md">备份恢复</a></p>

<hr>
<p>以上为个人项目，开发中使用了 AI 辅助。店铺和单据为模拟数据，飞书同步与本机故障恢复做过实测。</p>
