# SOD酵素 DApp

使用支持 BNB Smart Chain（链 ID `56`）的钱包打开 [SOD 酵素 H5](https://sodgpc.github.io/)。本仓库提供主网合约源码、ABI、地址与使用说明。

## 购买与报单

青之梅·SOD 酵素每盒 10 支，单价 **200 USDT**，每盒增加 **400 个人算力**。每单可选 1 至 5 盒。调整盒数后，页面会重新计算应付金额、授权额度和增加的算力。

| 盒数 | 应付 USDT | 增加算力 | 运营 USDT | 直推 USDT | 买入 GPC 的 USDT |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 200 | 400 | 30 | 10 | 160 |
| 2 | 400 | 800 | 60 | 20 | 320 |
| 3 | 600 | 1,200 | 90 | 30 | 480 |
| 4 | 800 | 1,600 | 120 | 40 | 640 |
| 5 | 1,000 | 2,000 | 150 | 50 | 800 |

每单金额的 15% 转入运营钱包，5% 分给直推上级，80% 用于买入 GPC，购得的 GPC 全部进入订单矿池。直推上级每收到 1 USDT 扣除 1 算力。若无上级或上级有效个人算力不足以支付整笔扣减，直推奖励全部转入运营钱包，上级不扣算力。

1. 连接钱包后，首次使用需核对并绑定有效上级。邀请链接中的 `ref` 或 `invite` 只预填地址，绑定须本人签名。
2. 在产品页选择盒数，核对支付金额和算力。在钱包中完成所需的 USDT 授权后，再单独确认支付。
3. 页面调用 `placeOrderBoxes(boxes, deadline, userMinGpcOut)`，以整笔报单获取兑换报价。原 `placeOrder(deadline, userMinGpcOut)` 入口按一盒处理。两次购买至少相隔 1 分钟，成功购买会重置 24 小时的收益结算冷却时间。

## 收益、提现与复投

日收益随订单矿池价值与全网剩余算力变化。个人和社区合计的每日毛收益上限为个人剩余算力的 **1%**。

- 个人日收益等于个人剩余算力乘以系数 `k`。系数取 `0.005` 和 `订单矿池的 USDT 价值 × 1% ÷ 全网剩余算力` 中的较小值。
- 小区算力为团队算力扣除最大直推分支后的余额，有效小区算力最多为个人剩余算力的 10 倍。社区日收益为有效小区算力乘以 `k` 再乘以 10%，不超过个人日收益。
- 预言机提供 GPC 的 USDT 价格。结算按毛收益的 USDT 等值扣除个人算力，并从毛 GPC 中收取 **10%** 手续费。其中 5% 转入运营钱包，另外 5% 买入 XDK 并转入销毁地址。

| 结算方式 | 剩余 90% 的用途 |
| --- | --- |
| 手动提现 `withdraw()` 或自动提现 | 净 GPC 发送到本人钱包 |
| 本人选择「3 倍复投」 `reinvest()` | 净 GPC 留在订单矿池，按其 USDT 价值的 3 倍增加本人算力，直推上级无返佣 |

例如，毛收益等值 10 USDT 时，两种方式都会先扣除 10 算力。按精确兑换且不计舍入，提现可收到等值 9 USDT 的 GPC，复投则增加 27 算力，扣除结算消耗后净增加 17 算力。

两种方式共用 24 小时冷却时间和矿池结算额度。每次结算的毛 GPC 最多为当前矿池的 1%，全网每个 24 小时窗口最多结算窗口起始矿池的 2%。连续 180 天未结算的有效算力会过期。首页「今日已结算」按 UTC+8 统计提现和复投净收益，复投部分不进入钱包。算力明细会分开显示结算扣减和复投增加。

## 自动提现

通过 `buyCredits(credits)` 为本人购买执行次数，单价 **0.0005 BNB**。有余额即进入自动提现队列。次数不可转让、暂停、撤销或退款，耗尽后停止执行。

- 自上次购买或收益结算起满 24 小时，再经过 10 分钟，且满足 `checkAuto` 的条件后，指定执行钱包可调用 `execute(beneficiary)`。
- 自动提现成功并收到正数净 GPC 才扣 1 次，失败不扣。手动提现或复投不扣次数，会顺延下一次自动执行时间。自动服务不能替用户选择复投。
- Mining 通过 `autoWithdrawService()` 绑定唯一自动提现代理。只有该代理可调用 `withdrawFor`。旧接口 `setAutoWithdrawDelegate` 和 `buyFor` 调用时会回退。

## 主网合约与权限

以下代理地址用于 H5 和自动执行服务。Mining 和 History 的升级方案沿用原代理和已有用户状态。AutoWithdraw 继续使用原 V2 实现，其源码中的历史商品参数仅在首次初始化时检查。

| 合约 | 代理地址 | 实现源码 | 升级交易 |
| --- | --- | --- | --- |
| Mining | [`0x8dbd06b54c1b81782fF4A127bD919C6c3F0e5168`](https://bscscan.com/address/0x8dbd06b54c1b81782fF4A127bD919C6c3F0e5168) | [`0x5E78232d8F0BCDE1dd4F3438350eFBF291F345a2`](https://bscscan.com/address/0x5E78232d8F0BCDE1dd4F3438350eFBF291F345a2#code) | [查看交易](https://bscscan.com/tx/0xe8562f651c95b93412accddb2e67cc0551c242d1d9329746c9d7495f62586b07) |
| History | [`0xa67d3d303DB69B102d5660DC76ad834D00735D54`](https://bscscan.com/address/0xa67d3d303DB69B102d5660DC76ad834D00735D54) | [`0xb9e42595fC80b332f56C91BE9d0e1C626647836C`](https://bscscan.com/address/0xb9e42595fC80b332f56C91BE9d0e1C626647836C#code) | [查看交易](https://bscscan.com/tx/0xe8562f651c95b93412accddb2e67cc0551c242d1d9329746c9d7495f62586b07) |
| AutoWithdraw | [`0xbF5c04FA9d6849Cd0f9670d5085411d68d5cDeeA`](https://bscscan.com/address/0xbF5c04FA9d6849Cd0f9670d5085411d68d5cDeeA) | [`0xdF074657E4f479d53a7A099e9b4461f31658269C`](https://bscscan.com/address/0xdF074657E4f479d53a7A099e9b4461f31658269C#code) | 本次未升级 |

价格来自外部维护的 [Oracle](https://bscscan.com/address/0x7c7CdA7C435776815606879390523c6486C0b0fB)。[地址清单](addresses.json) 列出主网代理、实现、ProxyAdmin、交易、资产和钱包，快照日期为 2026-12-18。当前实现和权限以链上状态为准。

- [2/3 Safe](https://bscscan.com/address/0xA5026571A9BCfE4B2839fe274EcAbA7f0fc3e684) 管理 Mining 与 History 的 ProxyAdmin。
- [业务管理钱包](https://bscscan.com/address/0xB7924467cEce8FD55dA013d8cFe2333173c9C236) 为三个合约的业务 owner，并单签管理 AutoWithdraw 的 ProxyAdmin。此权限可替换自动提现实现，影响次数判断和代领逻辑。
- [自动提现执行钱包](https://bscscan.com/address/0xb7941CA8DB894178d415A48F76085822dC489F16) 负责发起符合条件的自动提现。

## 源码与本地编译

[`contracts/`](contracts/) 包含 Solidity 源码及接口，[`abi/`](abi/) 包含对应 ABI。使用 Node.js 22.13 或更新版本，在仓库根目录运行以下命令即可编译。

```sh
npm ci
npm run compile
```

[编译配置](hardhat.config.js) 使用 Solidity 0.8.21、`viaIR: true`、优化器 `runs: 100` 和 `paris` 目标 EVM。依赖版本为 Hardhat 2.28.6、OpenZeppelin Contracts 4.9.6 和 Contracts Upgradeable 4.9.6。编译不发送链上交易。
