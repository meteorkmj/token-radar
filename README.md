# Token Radar — Build the best token launch radar

[![make.fun bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/meteorkmj/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/meteorkmj/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

一个 Node.js 代币发行雷达：读取密封快照（DefiLlama 协议数据，2026-11-14），把“记录无代币”的协议按隐含价值排名，并为每个协议生成具体农场计划，最后输出一个零网络依赖的静态仪表盘。

> 本仓库是 [make.fun 赏金单「Build the best token launch radar」](https://make.fun/bounty/token-radar-01)的参赛作品。
> 参赛截止：北京时间 2026-12-14 18:00；奖金总额 $1,325（第 1 名 $1,000）。

## 运行

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json 所在目录>
```

- Node 22.18+（本机实测 v24.22.1），仅标准库，不安装任何东西，不联网。
- 输出：`board.json`、`data.js`、`dashboard/`、`screenshots/`、`dossier.json`。
- 程序两次运行输出字节完全一致（已验证，见下）。

## 交付内容

| 文件 | 说明 |
| --- | --- |
| `main.ts` | 入口：读快照 → 建 board → 写 `data.js` → 复制 `dashboard/` 与 `screenshots/` → 用 `vendor/makefun-board.ts` 的 `buildDossier` 写 `dossier.json` |
| `lib/model.ts` | 价值模型 radar-2、board 构建、农场计划推导、快照解析、board 自检 |
| `vendor/makefun-board.ts` | kit 自带的 dossier 库（原样复制，未改动） |
| `dashboard/` | 静态页：`index.html`、`app.css`（深色主题）、`app.js`（排序/筛选/详情页） |
| `board.json` | 198 行排名（本次运行的产物样本） |
| `data.js` | 仪表盘数据（本次运行的产物样本） |
| `screenshots/` | 3 张 1440×900 PNG：board、详情页、筛选视图（真实渲染截图） |
| `dossier.json` | `buildDossier` 输出，915,067 字节（本次运行的产物样本） |
| `LICENSE` | MIT（starter 自带） |

## 价值模型 radar-2

隐含价值只源自快照自身数据，不 hardcode 任何协议名；同一函数给所有协议打分：

```
implied = round( tvl_usd × 0.22
  × (1 + clamp(change_7d, -50, 100) / 100 × 0.6)          增长倍数
  × (0.65 + min(age_days, 1095) / 1095 × 0.35)             成熟度：上市越久、无代币越久，倍数越高；无上市日期用 365 天
  × (1 + 0.03 × min(chains - 1, 5))                        链广度：多链加分，上限 5 条额外链
  × category )                                             类别倍数
```

类别倍数：Dexs ×1.10、Lending ×1.08、Derivatives ×1.06、RWA ×1.06、Prediction Market ×1.05、Yield / CDP ×1.04、Risk Curators / Onchain Capital Allocator / Yield Aggregator ×1.03、Basis Trading / Leveraged Farming / Uncollateralized Lending / CDP Manager ×1.02、CeDeFi / Collateral Markets / Interest Rate Derivatives / Liquidity Manager ×1.01，其余 ×1.00。仪表盘“模型”面板完整列出该表与公式。

## Board 覆盖

- **198 行**：观察名单 40 个全部覆盖，另加 158 个“早期”协议。
- “早期”的定义沿用观察名单自身的规则、去掉 $50M TVL 下限：记录无代币（`mcap`、`gecko_id`、`symbol` 均为空），且不是已交易代币的包装/质押/桥接产品（排除 Bridge、Canonical Bridge、Liquid Staking、Liquid Restaking、Restaked BTC、CEX 类别，排除名字含 wrapped/staked/staking、交易所名前缀、版本号后缀的协议）。因此 WBTC、Binance staked ETH、USDT0、各桥接协议不在 board 内；已发币的 416 个协议单独放在仪表盘“Live token”视图，按市值展示，不混入排名。
- 隐含价值区间：$583,258,639（第 1 名 Steakhouse Financial）至 $694,054（第 198 名），198 个值全部不同；board 总隐含价值约 $4.09B。
- 每个协议 7 条农场步骤（120–268 字符），按类别、主链、TVL、年龄推导：新钱包、按链区分的 gas 成本（Ethereum 约 $3–8/笔、L2 约 $0.10–0.50、Solana <$0.05）、按 TVL 分档的本金（$50/$100/$150/$250）、类别专属主操作与第二操作、每周一次的重复操作、30/45/60 天持有期、领奖安全提示与农场日志。

## 仪表盘

- 深色专业配色；顶部 KPI（board 总隐含价值、头名、中位 7 日增长、最大类别）、前 3 名 spotlight 卡片。
- 表格可按排名/隐含价值、名称、TVL、7d 增长、年龄、类别排序；可按搜索词、类别、链筛选，另有“仅看观察名单”开关；25 行分页。
- 点任意行打开详情抽屉：模型分项拆解（TVL、基础值、各倍数、隐含价值）、页面现场重算并与 board.json 逐项核对、风险提示（7 日大跌、无上市日期、单链）、7 条农场计划。
- “Live token”页签单独展示已发币协议的市值；“模型”面板公开完整公式与类别倍数表；页脚说明方法论与免责声明（“记录无代币”不等于“没有代币”；隐含价值是模型，不是价格也不是发币预测）。

## 本地验证结果（2026-12-08）

本地 gate 检查（复刻规则 7 项，`../token-radar-gate-check.mjs`）：

| Gate 行 | 结果 |
| --- | --- |
| dashboard_files | 通过：3 个文件，46,256 字节，无任何网络地址 |
| board_file | 通过：198 行，359,080 字节 |
| sorted_by_value | 通过：rank 1–198，隐含价值单调不升 |
| coverage | 通过：40 个观察名单 slug 全部覆盖 |
| farm_steps | 通过：198 行 × 7 步，120–268 字符 |
| screenshots | 通过：3 张 PNG，1440×900，202KB / 236KB / 197KB |
| dossier_matches | 通过：915,067 字节，与 `buildDossier('/output', {text_max_bytes: 65536})` 逐字节一致，≤ 1.5 MiB |

其他验证：

- **确定性**：`main.ts` 两次运行输出逐字节一致。
- **仪表盘源码**：46,256 字节 < 65,536 字节文本上限，评委可读到完整源码。
- **页面与数据一致性**：在无头 Chromium 中抽查 12 个协议详情页（覆盖 Risk Curators、Lending、Dexs、Yield、RWA、Prediction Market、Staking Pool、Derivatives、CDP Manager，含第 1 名与第 198 名、含 `change_7d` / `listed_at` 为空的行），页面重算的隐含价值与 board.json 一致；另抽 5 个协议逐字比对，7 条农场步骤与 board.json 完全一致。
- **截图方式**：本机 Chromium（`/opt/meta-chromium/chrome`，经 `hatch-chromium-sandbox` 以 CDP over pipe 驱动，`HATCH_CHROMIUM_SANDBOX_DEFAULT_READS` 指向输出目录）真实渲染最终 dashboard 后截取，非 starter 自带截图、非手绘。注意：直接用 `--screenshot` 在该沙箱内写不出文件（沙箱内看不到宿主 `/tmp`），且 file URL 需经上述环境变量把输出目录绑定进沙箱才可访问；最终采用 CDP `Page.captureScreenshot` 回传 PNG。

## 已知风险与未验证项

- **未验证**：make.fun 官方评分器与 AI 评委（本地只有规则复刻检查）；真实提交流程、transcript gate、GitHub 公开仓库创建均未做——按任务要求，本次不提交、不建公开仓库，提交前需用户确认并另行处理仓库与 transcripts。
- **模型风险**：隐含价值是 TVL 驱动的估算，高度依赖 TVL 倍数 0.22 与类别倍数这两个主观参数；7 日增长中位数为负（-3.58%）时增长倍数会拉低估值；个别协议（如稳定币类 USDD）按“记录无代币”入选，其“发币”含义与普通协议不同。
- **截图局限**：1440×900 视口下 board 页首屏只显示前 3 行（页面本身很长，需滚动/分页查看全部 198 行）；详情抽屉在 900px 高度下农场计划需滚动才能看完 7 条。
- **深色主题**：在评委端若系统强制浅色，页面仍用自身深色配色渲染（`color-scheme: dark`），观感一致。
- 曾发现并已修复一个页面缺陷：初版缺少 `hashchange` 监听，同页内切换 `#p=` 深链时详情抽屉不更新（点击行本身一直正常）；修复后抽查的 5 个协议农场步骤逐字一致。
