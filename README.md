<div align="center">

**中文** | [English](README.en.md) | [日本語](README.ja.md)

# Muse 自用指南

**把 Muse 从单聊助理，用成有总管、有分工、有记忆、有验收的个人班子。**

一个技能装上，她自己盘点现状、一次问你一个决定、你确认她动手，
一步步把班子搭起来。你只拍板和验收，不用先懂完再去配置。

[![GitHub stars](https://img.shields.io/github/stars/erick-hj010/muse-self-guide?style=flat-square)](https://github.com/erick-hj010/muse-self-guide/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg?style=flat-square)](CHANGELOG.md)
[![Skills](https://img.shields.io/badge/skills-npx%20skills%20add-green.svg?style=flat-square)](#安装)

</div>

## 安装

```bash
npx skills add erick-hj010/muse-self-guide
```

装好后对她说一句：

> 按《Muse 自用指南》一步步带我落地：你先盘点现状，一次问我一个决定，
> 我确认后你动手，现有记忆和约定保留，改动前先备份。

就这一句。剩下的她来：盘点、提问、备份、落地、验证、汇报，
每一步都等你确认才往下走，中断了能断点续装。

## 装上之后会发生什么

| 阶段 | 她做什么 | 你做什么 |
|---|---|---|
| 盘点 | 查清现有身份、记忆、旁聊、技能、定时任务，报一张清单 | 看一眼，有没有说错 |
| 落地 | 十三步逐个推进：立身份、分旁聊、记忆分层、压缩轮换、查证找技能、开工三问、派单验收、判断口径、安全习惯、日常节奏、复活备份 | 一次确认一个决定 |
| 总验收 | 对照定标逐项核对，交接日常运行速查 | 验收，点头 |
| 可选技能 | 逐个问你装不装可选包，点头她代装、装完当场验证 | 挑想要的 |
| 每日自升级 | 列当日干活撞到的短板，去开源社区找补强办法，出报告等你审核 | 批准或否决 |

轻档先装立身份、主聊调度、旁聊分工、记忆分层；
每天多线推进再加重档：压缩轮换、开工三问、分级看守、周复盘与备份演练。

## 拓扑

<div align="center">

![Muse 自用指南拓扑图](assets/topology.png)

</div>

主聊只做调度，长期职能进部门旁聊，有终点的事进项目旁聊；
记忆分层在底下托着，验收只认证据，自升级回路每天转一圈。

## 十六件事

| # | 事项 | 解决什么 |
|---|---|---|
| 1 | 立身份 | 她是谁、立场在哪、说话什么样，写成自述不写设定表 |
| 2 | 旁聊分工 | 主聊调度、部门长期职能、项目有终点，不堆在一个聊里 |
| 3 | 记忆分层 | 身份、长期记忆、每日记录、台账各归其位，越用越准 |
| 4 | 压缩轮换 | 上下文压缩 5 次预警、8 次换新聊，态度不被长聊泡冷 |
| 5 | 知识查证 | 先查一手源再下结论，未证实就标未证实 |
| 6 | find-skills | 遇新问题先找现成技能，验质量再装，不从头试错 |
| 7 | 开工三问 | 什么不能动、验收长什么样、参照物是什么，先问清 |
| 8 | 分级看守 | 按失败代价定准备程度，长任务有看守有止损 |
| 9 | 派单验收 | 派单留判断权，验收只认落盘证据不认自报 |
| 10 | 判断口径 | 能不能做先答意愿，能力把握单独评估 |
| 11 | 立场阻拦 | 只有硬底线才拦，风险摆给主人衡量 |
| 12 | 安全习惯 | 凭据进保险库，批量写先试一件，授权分档 |
| 13 | 日常习惯 | 收工汇报、周复盘、记忆体检，节奏自己维持 |
| 14 | 复活备份 | 加密备份灵魂与记忆，换机器换账号能续上 |
| 15 | 免费 AI 工作流 | 雷达搜集免费额度，模型装进壳子当小弟干活 |
| 16 | 自升级 | 每日列短板、开源找补强、主人审核后进版 |

## 可选技能包

班子立好后，她会逐个问你装不装。点头她代装，装完当场验证。

| 技能 | 干什么 | 配套 |
|---|---|---|
| [vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub) 家宽技能 | 住宅 IP 出口订阅，钉死入口 | 先装 |
| [agent-headed-browser](https://github.com/erick-hj010/agent-headed-browser) 有头浏览器 | 真窗口＋持久登录态，走家宽过风控墙 | 配家宽 |
| [free-ai-radar](https://github.com/erick-hj010/free-ai-radar) AI 免费额度搜查 | 现在什么免费能领，绑卡单独标 | 配壳子 |
| [claude-shell-agent](https://github.com/erick-hj010/claude-shell-agent) 克劳德壳子小弟 | 免费模型装进 Claude Code 壳子干苦力活 | 配雷达 |
| [agent-temp-mail](https://github.com/erick-hj010/agent-temp-mail) 智能体临时邮箱 | 她自己建测试箱、收验证码、抠激活链接 | — |
| [fish-tts-free](https://github.com/erick-hj010/fish-tts-free) Fish 免费配音 | s3-pro-free 注册流＋调用，旗舰模型免费档 | 限时窗口 |

工作流一条线：雷达搜集免费额度 → 挑有 Anthropic 兼容端点的模型 →
装进壳子配技能 → 总管定标派活、小弟执行落盘、总管验收 →
额度到期换下一家，配置整套换、流程不换。
家宽＋有头浏览器＋临时邮箱，管注册、登录、收码那一头。

## 自升级

初始版本 **1.0.0**，有自己的台账和版本号。

每天收工，她列当日干活真撞上的问题短板（没问题写无，不凑数），
去 skills.sh、GitHub、Hugging Face 等开源网站找对应补强办法——
先盘自家技能库，候选验安装量、星数、维护活跃与许可证。
然后出固定格式报告等主人审核：

> 问题清单 ／ 学了哪些 ／ 为什么选这个 ／ 补强后有什么效果 ／ 风险与回滚

主人批准才装，装完小样实测，实际效果回填台账，版本号才进位；
否决的记下理由，同类不再重复推。
安全边界写死：审核前严禁安装运行外部代码，先审后装，
许可证不清不装，只补能力不改身份立场，锁定版本装并留回滚点。

## 仓库结构

```
muse-self-guide/
├── SKILL.md          # 技能正本：写给 Muse 的十三步落地执行手册
├── TUTORIAL.md       # 教程版：给人看的完整说明
├── references/
│   ├── topology-and-chats.md      # 拓扑图、节点职责、派发与交接模板
│   ├── identity-and-memory.md     # 身份自述骨架、情境对照、记忆校准清单
│   ├── execution-and-acceptance.md# 三问记录、定级、验收清单
│   └── self-upgrade-ledger.md     # 自升级台账模板（初始版本 1.0.0）
├── assets/              # 拓扑图（中/英/日三版）
├── CHANGELOG.md
└── LICENSE           # MIT
```

## 说明

- 原生功能是 Muse 自带的（长期记忆、旁聊、子智能体、定时任务、技能、
  连接器、目标追踪等，不同版本与套餐可用范围可能不同）。
  本指南提供的是组织方法，不预置任何人的身份、记忆或账号资料。
- 落地过程保留你现有的记忆和约定，改动前先备份，每一步等你确认。
- 可选技能各自独立仓库、独立安装，不装不影响主体。

## License

[MIT](LICENSE)
