# Imperial Kitchen

一个专为两人设计的家庭厨房互动系统，通过积分经济和角色切换将日常烹饪行为转化为情侣间的劳动价值博弈。

## Language

**Kitchen**:
两人共享的互动空间，恰好包含一名 Chef 和一名 Diner，且角色可互换。
_Avoid_: household, group, team（暗示人数可变）

**Chef（主厨）**:
当前负责烹饪的一方，通过烹饪行为赚取积分。
_Avoid_: cook, admin, creator

**Diner（食客）**:
当前发起点餐请求的一方，通过完成非厨房家务赚取积分，消费积分购买菜品。
_Avoid_: user, member, customer, consumer

**Role（身份）**:
Chef 或 Diner，同一个 Kitchen 内两人各占一种，且支持一键切换。
_Avoid_: permission, account type

**EI Index（能耗指数）**:
衡量一道 Dish 烹饪成本的综合指标，由烹饪时间和难度（1-5 星）两个维度计算得出，用于自动生成 Dish 的建议积分价格。Chef 可在建议价基础上微调。
_Avoid_: difficulty, cost, score, rating

**Points（积分）**:
两人各自独立的账户余额。Diner 通过 Chore 赚取，Chef 通过 Settlement 收割。
_Avoid_: coins, credits, currency, score

**Chore（家务）**:
Diner 申报的一次非厨房家务记录，携带 Diner 期望的积分报酬，由 Chef 确认后积分到账。
_Avoid_: task, todo, housework

**Order（点单）**:
Diner 发起的一次点餐请求，携带 Diner 出价，经过议价流程后结算积分。
_Avoid_: cart, purchase, transaction

**Negotiation（议价）**:
Order 内嵌的一轮半报价流程：Diner 出价 → Chef 接受/拒绝/反报价 → Diner 接受或放弃。最多一轮半，不循环。
_Avoid_: bidding, bargaining

**Settlement（结算）**:
Diner 确认收餐时触发的积分转账动作——Diner 账户扣除，Chef 账户增加，金额为最终成交价。
_Avoid_: payment, checkout, deduction

**Ticket（小票）**:
Order SETTLED 时自动生成的永久凭证，固化菜品快照、最终成交积分、Diner 的评价与心情（自由文本）、唯一 Hash 编号。不可修改。
_Avoid_: receipt, record, log

**Store（商店）**:
两人共享的积分兑换商店，任意一方均可用积分购买 Privilege，购买者自己持有并使用。
_Avoid_: shop, market, exchange

**StoreItem（商品）**:
Store 中可兑换的条目，分为系统预设（种子数据）和双方自定义两类，包含名称、描述、积分价格、有效期。
_Avoid_: product, listing, catalog item

**Privilege（特权）**:
从 Store 兑换的权益凭证，持有者可在适当时机"使用"以触发某种豁免或权力（如免洗碗、决策霸权）。有有效期，到期作废。
_Avoid_: buff, card, coupon, reward

## Relationships

- 一个 **Kitchen** 恰好有两个 **User**，分别持有不同的 **Role**
- **Role** 可在两人之间切换，任意一方均可单方面发起，立即生效，通过 SSE 通知对方；同一时刻不能两人都是 Chef 或都是 Diner
- **Dish** 由 **Chef** 设定基准价（由 **EI Index** 自动建议），**Diner** 在 Order 时可出不同价格触发 **Negotiation**
- 一个 **Chore** 由 **Diner** 申报，**Chef** 确认后积分直接到账（无议价）
- 一个 **Order** 由 **Diner** 发起，包含一次 **Negotiation**，以 **Settlement** 结束
- **Settlement** 将积分从 **Diner** 账户转入 **Chef** 账户
- 一个 **Ticket** 在 **Order** 进入 SETTLED 状态时自动生成，包含当时的菜品快照与 Diner 的评价及心情
- **Privilege** 从 **Store** 用积分兑换，归购买方所有，自购自用

## Order 状态机

```
PENDING_CHEF     ← Diner 发起，等待 Chef 响应
    ↓ Chef 接受
COOKING          ← Chef 开始烹饪
    ↓ Chef 完成
PENDING_DINER    ← 等待 Diner 确认收餐
    ↓ Diner 确认
SETTLED          ← 积分完成转账，Ticket 生成，终态

PENDING_CHEF → COUNTER_OFFERED  ← Chef 反报价，等待 Diner 响应
    ↓ Diner 接受 → COOKING
    ↓ Diner 放弃 → CANCELLED

PENDING_CHEF / COUNTER_OFFERED → CANCELLED  ← Chef 拒绝 或 Diner 放弃
```

## Example dialogue

> **Dev:** "Diner 申报了洗碗，但 Chef 还没确认，这段时间 Diner 的积分变了吗？"
> **Domain expert:** "没有——Chore 必须等 Chef 确认才触发积分到账，不是申报即到账。"

> **Dev:** "Order 里 Diner 出价比 Dish 基准价高，这算议价吗？"
> **Domain expert:** "算——只要出价和基准价不同，就进入 Negotiation 流程，Chef 需要显式接受。"

## Flagged ambiguities

- 当前 schema 中 `Role` 枚举值为 `ADMIN` / `MEMBER`，与本设计中 Chef / Diner 的语义不同——待重构时需要替换。
- 当前 schema 中 `KitchensOnUsers` 允许一个 Kitchen 有任意多个 User——待重构时需要加 Kitchen 最多两个成员的约束。
