<p align="center">
  <img src="https://raw.githubusercontent.com/gunksd/agenticwallet-desk/main/docs/swap-route.png" alt="Agent Desk 兑换界面" width="720" />
</p>

<h1 align="center">Agent Desk</h1>
<p align="center"><b>本地运行的 BNB Chain 交易台</b> · 聚合兑换 · 内盘曲线直调 · Four.meme 抢购监控</p>

<p align="center">
  <img src="https://img.shields.io/badge/chain-BSC%2056-f3ba2f" alt="BSC 56" />
  <img src="https://img.shields.io/badge/keys-never%20stored-2e7d5e" alt="不存私钥" />
  <img src="https://img.shields.io/github/stars/gunksd/agenticwallet-desk?style=flat&color=e0b24a" alt="stars" />
  <img src="https://img.shields.io/github/last-commit/gunksd/agenticwallet-desk?color=8a6a3a" alt="last commit" />
  <img src="https://img.shields.io/github/license/gunksd/agenticwallet-desk?color=6b7280" alt="license" />
</p>

> [!IMPORTANT]
> 面板**不持有私钥**。签名、授权、风控、广播全部交给本机已登录的 Binance Agentic Wallet CLI（`baw`）完成，面板只发起请求。详见 [[安全模型]]。

## 它是怎么工作的

```mermaid
flowchart LR
    U([你]) --> P["面板<br/>panel.html + panel.js"]
    P -->|HTTP 127.0.0.1:8787| S["ptah_panel.py"]
    S -->|报价 / 下单| B["baw<br/>Binance Agentic Wallet"]
    S -->|行情 / 税 / 风险| G["GMGN"]
    S -->|平台识别 / 曲线直调| R["routes.mjs"]
    R -->|preview → execute| B
    B -->|签名并广播| C[("BNB Chain")]
    W["four_watch.mjs<br/>抢购监控"] -->|新币事件| C
    W -->|状态 / 事件| S
```

## 从这里开始

| | 页面 | 内容 |
|---|---|---|
| 🚀 | [[快速开始]] | 装依赖、登录钱包、启动面板，5 分钟跑起来 |
| ✨ | [[功能说明]] | 兑换、代币信息、充值二维码、暗夜模式、毕业进度榜 |
| 🧭 | [[支持的平台]] | 每个内盘平台怎么识别、走什么路由 |
| 🎯 | [[抢购监控]] | Four.meme 新币监控，模拟和实盘怎么切换 |
| 🛡️ | [[安全模型]] | 私钥在哪、每笔交易怎么校验、授权怎么控制 |
| 🔌 | [[接口参考]] | 面板后端的 HTTP 接口 |
| 🧰 | [[常见问题]] | 未登录、余额不足、限流等报错怎么处理 |

> [!TIP]
> 这个仓库是一个**模板**，不合并外部 PR。想加功能，欢迎 fork 后在自己的仓库里改，README 里有 DIY 指南。
