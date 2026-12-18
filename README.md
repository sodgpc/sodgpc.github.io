# SOD 酵素 DApp

使用支持 BNB Smart Chain（链 ID `56`）的钱包打开 [SOD 酵素 H5](https://sodgpc.github.io/)。本仓库提供合约源码、ABI、地址及使用说明。

## 购买与报单

青之梅·SOD 酵素每盒 10 支，单价 **200 USDT**，每盒增加 **400 个人算力**。每单可选 1 至 5 盒，购买 5 盒支付 1,000 USDT，增加 2,000 个人算力。

1. 连接钱包，首次使用时核对并绑定有效上级。邀请链接中的 `ref` 或 `invite` 只预填地址，绑定须本人签名。
2. 选择盒数，核对应付金额和算力，按需授权 USDT，再单独确认支付。
3. 页面调用 `placeOrderBoxes(boxes, deadline, userMinGpcOut)`。原 `placeOrder(deadline, userMinGpcOut)` 按一盒处理。两次报单至少相隔 1 分钟。成功报单会重置 24 小时的收益结算冷却时间。

## 收益、提现与复投

**个人日收益上限为估算本金的 1%**，按扣除手续费前的金额计算。估算本金为当前剩余算力 ÷ 2，仅用于估算收益比例，不代表实际投入金额或可提现余额。

个人日毛收益等于当前剩余算力乘以系数 `k`。系数取 `0.005` 和 `订单矿池的 USDT 价值 × 1% ÷ 全网剩余算力` 中的较小值。

例如，报单 1,000 USDT 获得 2,000 初始算力。若当前仍有 2,000 算力，估算本金为 1,000 USDT。系数达到上限时，个人日毛收益最高为 `2,000 × 0.005 = 10 USDT` 等值的 GPC。实际金额随剩余算力和系数变化。

**社区收益另计。** 团队算力扣除最大直推分支后得到小区算力。有效小区算力最多为个人剩余算力的 **5 倍**。社区日收益为有效小区算力乘以 `k` 再乘以 10%，最多为个人日收益的一半。个人和社区合计最高为个人日收益的 **1.5 倍**。

Personal daily rewards before fees are capped at **1% of estimated principal**. Estimated principal equals half of remaining personal power and is used only to express the rate. For example, 2,000 remaining power corresponds to an estimated principal of 1,000 USDT. At the maximum coefficient of 0.005, personal daily rewards are worth 10 USDT in GPC before fees. Community rewards are calculated separately. Combined rewards can reach at most 1.5 times the personal reward.

按预言机价格将毛收益折为 USDT，结算时扣除等值个人算力。每次收取毛 GPC 的 **10%** 作为手续费，其中 5% 转入运营钱包，另外 5% 买入 XDK 并转入销毁地址。

| 结算方式 | 剩余 90% 的用途 |
| --- | --- |
| 手动提现 `withdraw()` 或自动提现 | 净 GPC 转入本人钱包 |
| 手动 3 倍复投 `reinvest()` 或自动复投 | 净 GPC 留在订单矿池，按其 USDT 价值的 3 倍增加本人算力，上级无返佣 |

例如毛收益等值 10 USDT 时，两种方式都会先扣除 10 算力。忽略舍入，提现可收到等值 9 USDT 的 GPC，复投可增加 27 算力，扣除结算消耗后净增加 17 算力。

两种方式共用 24 小时冷却时间和矿池额度。每次结算的毛 GPC 最多为当前矿池的 1%，全网每个 24 小时窗口最多结算窗口起始矿池的 2%。连续 180 天未结算的有效算力会过期。首页「今日已结算」按 UTC+8 统计提现和复投净收益，复投部分不进入钱包。

## 自动提现与自动复投

在首页「我的账户」分别查看和购买两种次数，单价均为 **0.0005 BNB/次**，网络 Gas 另计。购买后即进入队列，次数不可转让、暂停、撤销或退款。

| 自动服务 | 本人购买 | 剩余次数 |
| --- | --- | --- |
| 提现 | `buyCredits(credits)` | `balanceOf(account)` |
| 3 倍复投 | `buyReinvestCredits(credits)` | `reinvestCredits(account)` |

- 两种次数独立，原有提现次数保留。两种都有余额时优先复投，复投次数用完后下个周期再提现。复投失败不会改成提现。
- 距上次报单或成功结算满 24 小时，再过 10 分钟，且满足 `checkAuto` 的条件后，指定执行钱包可调用 `execute(beneficiary)`。购买次数本身不重置计时。
- 成功才扣对应的 1 次。手动提现或复投不扣次数，会顺延下次自动执行。只有 Mining 绑定的自动服务可调用 `withdrawFor` 和 `reinvestFor`，两者分别核对对应余额。

## 主网合约与权限

V3 沿用原代理和用户状态。表中交易链接指向各合约最近一次升级。[地址清单](addresses.json) 包含代理、实现、ProxyAdmin、交易、资产和钱包。核验日期为 2026-12-18。当前实现和权限以链上状态为准。

| 合约 | 代理地址 | 实现源码 | 升级交易 |
| --- | --- | --- | --- |
| Mining | [`0x8dbd06b54c1b81782fF4A127bD919C6c3F0e5168`](https://bscscan.com/address/0x8dbd06b54c1b81782fF4A127bD919C6c3F0e5168) | [`0x255557318776E524A56460eE0f3dF579054f311e`](https://bscscan.com/address/0x255557318776E524A56460eE0f3dF579054f311e#code) | [查看交易](https://bscscan.com/tx/0xa4021c2c978959b3d04596648f277f4854b5a5b812b966456271257d3fd16f12) |
| History | [`0xa67d3d303DB69B102d5660DC76ad834D00735D54`](https://bscscan.com/address/0xa67d3d303DB69B102d5660DC76ad834D00735D54) | [`0xb9e42595fC80b332f56C91BE9d0e1C626647836C`](https://bscscan.com/address/0xb9e42595fC80b332f56C91BE9d0e1C626647836C#code) | [查看交易](https://bscscan.com/tx/0xe8562f651c95b93412accddb2e67cc0551c242d1d9329746c9d7495f62586b07) |
| AutoWithdraw | [`0xbF5c04FA9d6849Cd0f9670d5085411d68d5cDeeA`](https://bscscan.com/address/0xbF5c04FA9d6849Cd0f9670d5085411d68d5cDeeA) | [`0xf4011012Bda151c85c51A7B65859Edf83E6Bf072`](https://bscscan.com/address/0xf4011012Bda151c85c51A7B65859Edf83E6Bf072#code) | [查看交易](https://bscscan.com/tx/0x5632b2d2c4e7d7709fdd78ab9a4c1e48a66aebe1a2183dfcabaf455d89e99104) |

- [外部 Oracle](https://bscscan.com/address/0x7c7CdA7C435776815606879390523c6486C0b0fB) 提供价格。
- [2/3 Safe](https://bscscan.com/address/0xA5026571A9BCfE4B2839fe274EcAbA7f0fc3e684) 管理 Mining 与 History 的 ProxyAdmin。
- [业务管理钱包](https://bscscan.com/address/0xB7924467cEce8FD55dA013d8cFe2333173c9C236) 为三个合约的业务 owner，并单签管理 AutoWithdraw 的 ProxyAdmin。该权限可替换自动服务实现，影响次数判断和自动结算逻辑。
- [执行钱包](https://bscscan.com/address/0xb7941CA8DB894178d415A48F76085822dC489F16) 负责发起符合条件的自动提现或复投。

## 源码与本地编译

[合约源码](contracts/) 包含 Solidity 源码及接口，[ABI 目录](abi/) 包含对应 ABI。使用 Node.js 22.13 或更新版本，在仓库根目录执行以下命令。

```sh
npm ci
npm run compile
```

[编译配置](hardhat.config.js) 使用 Solidity 0.8.21、`viaIR: true`、优化器 `runs: 100` 和 `paris` 目标 EVM。依赖版本为 Hardhat 2.28.6、OpenZeppelin Contracts 4.9.6 和 Contracts Upgradeable 4.9.6。编译不发送链上交易。
