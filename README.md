<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/brand-light.svg" />
  <img src="docs/assets/brand-light.svg" width="384" alt="AuroraPON — Illuminating The Network" />
</picture>

<p>关于理想家庭光接入体验的一份愿景 &nbsp;·&nbsp; OpenWrt 26.11 &nbsp;·&nbsp; Linux 6.18 &nbsp;·&nbsp; Aurora 管理界面</p>

<p>
  <a href="#愿景概览">愿景概览</a> &nbsp;·&nbsp;
  <a href="#aurora">Aurora 管理界面</a> &nbsp;·&nbsp;
  <a href="#期待的体验">期待的体验</a> &nbsp;·&nbsp;
  <a href="#与整网的默契">与整网的默契</a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/overview-light.png" />
  <img src="docs/assets/overview-light.png" width="960" alt="AuroraPON Aurora 管理主界面愿景概览" />
</picture>

</div>

---

**AuroraPON** 是关于理想家庭光网络终端（ONT）体验的一份纯粹愿望与愿景——寄托着对光猫原本可以更清爽、更透明、更安静的一些美好想象。

<a id="愿景概览"></a>

## 愿景概览

| 维度 | 希望呈现的样子 |
|---|---|
| **现代清爽的系统底座** | 基于 OpenWrt `26.11` 与 **Linux 6.18**，具备 `fw4`（`nftables`）、**APK** 包管理与 DSA 独立以太网口体验，界面处处自然称呼本机为 **光猫 / ONT** 而不再误作路由器。 |
| **清晰流畅的光接入** | 具备直观可见的光链路与通道状态观测能力，同时安静承担硬件转发负载，不折腾、少打扰。 |
| **Aurora 管理界面** | 搭载 **Aurora 极光管理界面**，融汇光模块温控遥测与单口 SC 光口图标语义；所有静态资源留在本地、无外部 CDN、离线依然流畅。 |
| **直观省心的配置引导** | 面向多网口光猫的拓扑向导在原生 LuCI 下亦可独立使用，轻松覆盖桥接分口、单线复用与光猫拨号场景，改前清晰预览、随时可单步复原。 |

---

<a id="aurora"></a>

## Aurora 管理界面

希望光猫本地后台也能拥有 **Aurora** 明净一致的网页体验，配套 **Aurora 矢量徽标**（[`docs/assets/aurora.svg`](docs/assets/aurora.svg)）：

- **三态外观与强调色** — 跟随系统、浅色与深色模式无缝切换，首屏无闪烁；内置极光靛蓝、冰川青、翠玉绿、星云紫、极简石墨 5 套强调色与自定义 HEX 拾色器。
- **光猫专属概览与温控遥测** — 四宫格关键指标、「系统 → PON 光路 → 端口状态 → 网络 → 内存 + 存储」顺次卡片布局，桥接模式下同样直观呈现 LAN 管理接口与宽带/IPTV 二层桥接状态，并在系统信息与侧栏胶囊中清晰显示 **PON 光前端温度** 分级变色徽章。
- **双维语义网口与光口标识** — 概览「端口状态」按业务清晰区分颜色（WAN 蓝、LAN 翠绿、IPTV 青碧、光口 SC 青紫、管理通道琥珀），支持真实宽度双行自适应排布、`Ctrl+K` 快捷跳转与顶栏向导入口。
- **简洁轻量、离线可用** — 所有样式与脚本均驻留本地，不请求外部资源，在断网直连光猫时依然稳定顺滑。

---

<a id="期待的体验"></a>

## 期待的日常体验

| 场景 | 希望获得的体验 |
|---|---|
| **一目了然的光路状态** | 光接收/发射功率、光模块温度、激活状态以及通道计数直接在网页端安静呈现，无需翻找黑盒页面或命令行就能掌握光纤健康状况。 |
| **直观安心的配置向导** | 在 **网络** 首位与顶栏一键进入向导，自由选择手动配置、**桥接 + IPTV 分口**、**单线复用** 或光猫拨号路由；先看清 2×2 结构化预览再确认生效，单个选项也能独立还原。 |
| **安静省心的线速转发** | 无论纯二层桥接还是单线多业务 VLAN 转发，都能安静顺畅地借助硬件转发保持满速通透，不成为家里千兆网络的瓶颈。 |

---

<a id="与整网的默契"></a>

## 与主路由和主题的默契

希望光猫不再是一台孤立晦涩的运营商小黑盒，而是自然融入整张家庭网络：

- **统一的极光视觉语言** — 从光纤入户终端到后端主路由 `AuroraWrt`，共享同一套由 **Aurora** 带来的极简、现代视觉与操作秩序。
- **顺手的桥接衔接** — 在光猫仅作纯二层桥接时，依然能安全隔离外网的同时与下游主路由保持友好的本地后台访问与本地对端时间同步，各司其职、互不越界。

---

<p align="center">
  <img src="docs/assets/aurora.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp;&nbsp;<strong>AuroraPON · Illuminating The Network</strong><br />
  <sub>Just a Wish · A Quiet Vision for Home Optical Networking</sub>
</p>
