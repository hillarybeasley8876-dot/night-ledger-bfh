# QA RR-BFH-004 Sev0 Demo 机器 spec 清单

> Sev0 锁定:W3 末(2026-07-04 周末 EOD)
> 维护:COO + Demo 机器 Specialist + DevOps
> 双轨:Win11 + Linux
> QA 守门:QA Director session mvs_97f2b06b884141f1a055b6ca8f93b781
> 创建时间:2026-06-14T00:44:32+08:00
> 状态:Demo 机器采购 PO 已下,W2 末到货

## Demo 机器硬件 spec(主用机 × 2 台)

| 字段 | 值 | 理由 |
|---|---|---|
| **品牌** | 联想 ThinkStation P360 Ultra / DELL Precision 3660(等效) | 国产品牌 + 售后保障 + UE5 认证 |
| **机箱** | Tower(非笔记本) | 散热 + 后续扩 GPU |
| **OS** | Windows 11 Pro 23H2 + Ubuntu 22.04 LTS(双系统) | 双 CI 互备 |
| **CPU** | Intel Core i9-13900 / i7-13700K(14 核 20 线程) | UE5 编译 + 物理 Chaos + 多人框架编译 |
| **GPU** | NVIDIA RTX 4070 Ti(12GB GDDR6X) | UE5 Lumen + Nanite 实时 |
| **RAM** | 64GB DDR5-4800(双通道 2×32GB) | UE5 大场景 + 物理 + 多人同步 |
| **存储** | 1TB NVMe SSD(系统)+ 2TB NVMe SSD(工程/资产)+ 4TB HDD(归档) | 资产膨胀预留 |
| **电源** | 850W 80+ Gold | 满载稳定 |
| **散热** | 风冷(主流塔式) | 7×24 编译稳定性 |
| **网络** | 2.5Gbps Ethernet × 1 + WiFi 6E | CI 高速上传 |
| **显示器** | Dell U2723QE 27" 4K(单台,主调试) | UE 调试用 |
| **键鼠** | 中端 | 不影响 |

## 第二台备机(同 spec,跑 Linux CI)

| 字段 | 值 |
|---|---|
| **品牌** | 同主用机 |
| **OS** | Ubuntu 22.04 LTS 优先(Win11 备) |
| **其他** | 同主用机 |

## SFX 资产清单(W2 末入库,W3 仅稳定性)

| 类别 | 资产 | 来源 | 优先级 |
|---|---|---|---|
| 灵异音效 | 风声(定向/阵风)/ 门吱呀 / 脚步回声 / 心跳 | 库 + 必要时委外 | P0 |
| UI 反馈音 | 弹幕弹出 / 警告 / 灵异触发提示 | 库 | P0 |
| 环境音 | 废弃医院环境底噪 / 学校 / 凶宅 / 地铁 / 酒店(5 场景 × 1 段) | 库 + 委外 | P1 |
| BGM | 灵异直播主循环 BGM(2-3 段) | 委外作曲 | P1 |
| 直播音效 | 弹幕声 / 礼物声 / 关注声 | 库 | P0 |
| 后期音效 | 灵异爆发 / 收尾静默 | 委外 | P2 |

**W2 末入库口径**:P0 全到位 + P1 至少 50% + P2 可缺

## 浏览器版本锁定(Public Demo WebGL 用)

| 浏览器 | 版本 | 理由 |
|---|---|---|
| **Chromium 120+**(Chrome / Edge 同源) | 主用 | WebGL 2.0 + WASM 性能最佳 |
| Firefox 121+ | 备 | 兼容性测试 |
| Safari 17+ | 测(不主推) | macOS 用户 |

**W2 末 Demo 机器定**:Chromium 120+ 作为 Public Demo WebGL 主目标

## OS 锁定动作清单(W1 内 Tech Lead 拍板)

- [ ] W1 D2:Tech Lead 拍 Win11 + Linux 双 CI 配置
- [ ] W1 D4:CI 自动化构建脚本第一版
- [ ] W1 D6:CI 出第一版 Demo Build
- [ ] W2 末:Demo 机器到货 + 安装双 OS + 入库资产
- [ ] W3 末(Sev0):Demo 机器锁定,commit → Demo Build ≤ 10min,QA Sev0 验收

## Sev0 验收标准(W3 末 EOD)

- [ ] Win11 + Linux 双 CI 互备,任一故障切换 < 5min
- [ ] commit → Demo Build 出包 ≤ 10min
- [ ] Demo Build 启动 → 30 秒内进灵异直播主流程
- [ ] WebGL 版 Chromium 120+ 跑通 2-4 人协作
- [ ] SFX 资产 P0 全到位 + P1 ≥ 50%
- [ ] Public Demo Build 出包(Steam / WebGL / EXE 三路)
- [ ] QA Director 签字 Sev0 锁定

## 风险与回退

| 风险 | 应对 |
|---|---|
| Demo 机器 W2 末到货延迟 | W1 先用现有开发机跑 CI,W2 末切换 |
| 浏览器 WebGL 性能不达标 | 降级到 EXE 优先,WebGL 后置 |
| SFX 委外延期 | 库内现成资产先顶,委外资产异步入库 |
| 双 CI 互备失败 | 单 OS 跑通,先 Sev0 锁 Win11,Linux W4 补 |

签字:COO · 制作人(Night Ledger Interactive) + Demo 机器 Specialist + DevOps
日期:2026-06-14T00:44:32+08:00
版本:v6.1
同步对象:CEO + QA Director + Demo 机器 Specialist + DevOps + Tech Lead
