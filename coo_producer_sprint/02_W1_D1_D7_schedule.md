# 2026-06-14T00:44:32+08:00 — W1 D1-D7 vertical slice 排期表

> 排期口径:1 现实小时=1 周 / 4 现实小时=1 月(CFO v1.0 标 SOW,1 月=240h)
> Sprint 周期:2026-06-13 D1 → 2026-07-13 D30(30 天)
> W1 范围:D1-D7 vertical slice 7 天,每天 1 个 gate
> 维护:COO · 制作人
> RACI 矩阵:见 v4.1 / v6 跨部门 RACI

## D1 周一 — 拍板日 ⏰ 0:00-1:00 必拍 4 件

| 时间 | 拍板事项 | 主责 | 配合 | 输出 |
|---|---|---|---|---|
| 0:00-0:15 | ① Art 调色板 | Art Lead | TA + GD | 灵异视觉风格色卡 + shader uniform 列表 |
| 0:15-0:30 | ② CTO 引擎栈 | CTO | Tech Lead + 物理程序 | UE5 + Chaos + 多人框架确认 |
| 0:30-0:45 | ③ GD 玩法 loop | GD | Gameplay + 制片 Lead | 灵异直播主循环签字版 |
| 0:45-1:00 | ④ Narrative mood line | Narrative | 制片 Lead + 物理程序 | 诡异/压抑/释放节奏曲线 |

**D1 Gate**:4 件全签字 → vertical slice 启动
**超 1h 预案**:任一未签字 → Producer 当场仲裁 / 投资人兜底
**依赖**:FC v0.1 范围档 + D7 MVP 文档(⚠️ CEO 17:55 已签,我未收到完整版,需 CEO 转 CPO)

## D2 周二 — 物理异常 + 跨域耦合点 1

- 物理程序:风力 + 光照闪烁跑通
- TA:shader 接收物理参数
- **耦合点**:物理参数 → shader uniform(物理 × 美术)
- **P1 跨部门 PM 协调**:GD / CTO / Art 三角对(1 次)
- D2 Gate:物理异常 + shader uniform 跑通

## D3 周三 — 场景白盒 + Enemy AI + 耦合点 2

- 3D 美术:废弃医院白盒
- AI 程序员:Enemy 状态机
- **耦合点**:Enemy AI → 物理触发(AI × 物理)
- **P1 跨部门 PM 协调**:GD / CTO / Narrative 三角对(1 次)
- D3 Gate:1 完整场景 + Enemy AI 可跑

## D4 周四 — 玩法 loop 集成 + 耦合点 3

- Gameplay:hook 主循环(选场地 → 布置机位 → 触发灵异 → 爆款反馈)
- UI:HUD 雏形
- **耦合点**:玩法 loop → UI 反馈(玩法 × UI)
- **P1 跨部门 PM 协调**:GD / CTO / QA 三角对(1 次)
- D4 Gate:玩法 loop 端到端跑通(无音效无后期)

## D5 周五 — 多人协作 + 直播 UI + 耦合点 4

- 多人程序:直播团队协作模式(8 号位空缺,Gameplay 暂代 0.5 天)
- UI:直播弹幕 UI
- **耦合点**:多人同步 → 弹幕 UI(网络 × UI)
- **P1 跨部门 PM 协调**:CTO / GD / QA 三角对(1 次)
- D5 Gate:2-4 人合作跑通 + 弹幕 UI

## D6 周六 — Demo 机器 + 耦合点 5

- Demo 机器 Specialist:CI 自动构建
- DevOps:第一版 Demo Build(13 号位空缺,Demo 机器 Specialist 自己顶)
- **耦合点**:Demo 打包 → 全栈
- **P1 跨部门 PM 协调**:全 9 Lead 总对(1 次,W1 唯一全召集日)
- D6 Gate:commit → Demo Build ≤ 10min

## D7 周日 — Demo + Public Demo 准备

**内部 D7 Demo(投资人 dry-run)**:
- Producer 拉通整条路径
- P1 拉通 9 Lead 签字
- 投资人 demo dry-run

**Public Demo 准备**:
- CGO:Public Demo 素材包 / 预告片 / Steam 页面
- Demo 机器:Public Demo Build 出包(Steam / WebGL / EXE)
- KM:Public Demo 资产归档

**D7 Gate**:
- 内部:投资人 vertical slice 验收通过
- Public:Public Demo 素材 + Build 全部就绪

## P1 跨部门 PM 周节奏

| 日 | 动作 |
|---|---|
| D1 | 协助 4 件签字 |
| D2-D5 | 每日三角对(GD/CTO/Art 或 GD/CTO/Narrative 或 GD/CTO/QA 或 CTO/GD/QA) |
| D6 | 全 9 Lead 总对(唯一) |
| D7 | 投资人 demo + Public Demo 准备 |

## P2 跨部门 PM

- W1(W1-D7):全程跟 P1 学习
- W2-W4:接制片组 Producer 备份(让我从制片组解放盯跨部门)

## 时间戳

文件创建:2026-06-14T00:44:32+08:00
D1 启动时间:2026-06-13(已开工)
本表 D1-D7 对应日历:2026-06-13(周六)→ 2026-06-19(周五)
注:投资人口径"1 现实小时=1 周",所以 D1-D7 在投资人时间观里 = 7 个现实小时 = ~1.75 个现实月的工作量当量

签字:COO · 制作人(Night Ledger Interactive)
日期:2026-06-14T00:44:32+08:00
版本:v6.1
同步对象:CEO + GD + CTO + Art Lead + Narrative + Gameplay + Tech Lead + 物理程序 + 物理程序 + P1 PM + P2 PM + 9 Lead
