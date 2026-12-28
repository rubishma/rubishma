<h2>刘霏 · 个人作品集</h2>

<p><a href="https://rubishma.github.io/haishu/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/hs-mobile.png">
  <img src="assets/hs.png" width="100%" alt="海枢 · 运费核查与抵扣跟进。模拟账单多收 6 美元，已抵 4 美元，待抵 2 美元。点击打开互动演示。">
</picture></a></p>

<p><strong><a href="https://rubishma.github.io/haishu/">海枢演示</a></strong> · <a href="https://rubishma.github.io/haishu/history.html">版本历程</a> · <a href="https://github.com/rubishma/haishu/tree/main/evidence">实测记录</a> · <a href="https://github.com/rubishma/haishu">源码</a></p>

<p>我在海枢里核对了一张 20 美元的模拟账单。仓库只发了两个包裹，账单上却有三笔基础运费。查过出库记录，确认没有补发，我把重复的那笔列入工单，保留了有凭证的偏远地区附加费。</p>

<p>这张工单一度结清。后来财务撤销了第二笔抵扣，<strong>还有 2 美元要跟进</strong>。我把 PostgreSQL 备份还原到新库，核对了 13 张表和 8 份原件。最后一笔撤销记录和这 2 美元都在。</p>

<h3>更多项目</h3>

<p><a href="https://rubishma.github.io/packbrief-ai-ops/showcase/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/ops-mobile.png">
  <img src="assets/ops.png" width="100%" alt="PackBrief · 电商运营。净销售额增长 19.7%，贡献利润只增长 0.8%。">
</picture></a></p>

<p>用 Excel 对比前后各 14 天的经营数据，发现广告费和履约成本也在上涨。其中一个搜索词花了 210.28 美元，没有带来归因订单。<br>
<a href="https://rubishma.github.io/packbrief-ai-ops/showcase/">案例</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/desk.html">值班</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/brief.pdf">简报</a> · <a href="https://rubishma.github.io/packbrief-ai-ops/portfolio/PackBrief.xlsx">Excel 报表</a></p>

<p><a href="https://rubishma.github.io/dispatch-check/"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/auto-mobile.png">
  <img src="assets/auto.png" width="100%" alt="发货异常核对助手 · 30 笔订单中，4 笔待催仓，2 笔缺运单号。">
</picture></a></p>

<p>用影刀下载报表，按订单号核对出库记录。同一份报表再跑一次，飞书没有新增记录。补单后只更新了对应订单，“已联系仓库”的备注还在。<br>
<a href="https://rubishma.github.io/dispatch-check/">核对演示</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/evidence/daily.md">异常日报</a> · <a href="https://github.com/rubishma/dispatch-check/blob/main/docs/实测记录.md">飞书实测</a></p>

<p><a href="https://github.com/rubishma/rubishma/blob/main/recovery.md"><picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/rubishma/rubishma/main/assets/it-mobile.png">
  <img src="assets/it.png" width="100%" alt="巡小站 · 重建容器后，51 条检查记录和 3 次故障事件都在。">
</picture></a></p>

<p>我关掉本机测试网站，等巡检连续报错后再重启。巡小站把这几次失败记为同一次故障，网站恢复后自动更新状态。<br>
<a href="https://github.com/rubishma/rubishma/blob/main/recovery.md">故障演练</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/architecture.md">系统架构</a> · <a href="https://github.com/rubishma/xunxiaozhan/blob/main/docs/stage-13-container-backup.md">备份恢复</a></p>

<hr>
<p>四个项目均为个人练习，开发中使用了 AI 辅助。店铺与单据为模拟数据，飞书同步和本机故障恢复经过实际测试。</p>
