# 凡日历 v2.0.0

一款轻量的 Windows 桌面日历小工具：接管任务栏时钟，点击右下角时间即可弹出月历、农历节气、法定节假日、黄历、实时天气；并集成**记事**（待办 / 提醒 / 纪念日 / 备忘）、整点报时与多套皮肤。

**Windows 10 / 11 x64 · Rust · 无广告 · 无账号 · 无统计 · MIT 开源**

> 本项目 fork 自 [Mad-hu/zhishi-calendar](https://github.com/Mad-hu/zhishi-calendar)（知时日历，MIT 协议），由 [mithmiig](https://github.com/mithmiig) 改造为「凡日历」。v2.0.0 起以原作者 v1.2.0 为新底座，保留并延续凡日历的天气与任务栏时钟定制。感谢原作者的开源贡献。

## 凡日历相对上游 v1.2.0 的定制

- **品牌**：改名「凡日历」，使用凡字图标与关于页；启动时不再自动检查更新（避免被上游版本覆盖），更新源指向本 fork。
- **和风天气接入**：设置页可选 Open-Meteo / 和风天气双源；支持账号专属 API Host + Key（`X-QW-Api-Key` 鉴权、gzip 自动解压）。
- **主面板常驻指标**：天气就绪时黄历区首行常驻「湿度 + 花粉过敏指数」（和风生活指数 type=7，等级 1–5 中文文案）。过敏指数独立于天气源：即使天气选 Open-Meteo，只要配置了和风凭据即可显示。
- **节假日数据源与自动重试**：节假日优先从本 fork 仓库 `data/holidays.json`（多镜像）拉取，原作者源与 holiday-cn 兜底；每年 10~12 月若本地数据尚未覆盖下一年，每天自动重试一次拉取，成功即停。
- **任务栏时钟两行显示**（仅 Windows 10 深色任务栏）：
  - 第一行：时间（精确到秒）+ 周几 + 节日（含圣诞节等公历/农历节日与节气）；
  - 第二行：阳历年月日 + 农历月日；
  - 时钟 DLL 内置 tyme4rs 农历计算，不依赖主程序运行。
- **设置页输入法**：城市搜索与和风 Host / Key 输入框弹出系统编辑框承载输入，中文输入法候选窗跟随输入位置。

## 继承自上游 v1.2.0 的功能

- **月历**：公历 / 农历对照、二十四节气、法定节假日「休 / 班」角标、年月快速选择。
- **黄历**：宜忌、值神、冲煞、纳音、胎神、星宿、彭祖百忌等。
- **天气**：实况 + 逐时 / 7 天预报；自动定位或指定城市搜索；本地缓存离线可看。
- **记事插件**（默认关闭，设置 → 功能 开启）：待办 / 提醒 / 纪念日 / 备忘，支持农历与周期重复；独立窗口、到点弹窗提醒、月历格徽标；数据保存在数据目录 `notes.json`。
- **整点报时**：可设时段、内置 3 种音色与自定义音频。
- **皮肤**：经典 / 朱砂红 / 青瓷 / 墨蓝 / 春紫 5 套预设，支持上传自定义图片作背景并调节浓度。
- **深色模式与布局**：自动 / 浅色 / 深色；自动 / 竖版 / 左右三档。
- **设置与自启**：开机自动启动（默认开启，可关闭）；单实例常驻。

## 使用说明

| 操作 | 说明 |
| --- | --- |
| 左键任务栏时间（或托盘图标） | 弹出或收起日历面板 |
| 右键任务栏时间（或托盘图标） | 显示日历 / 设置… / 退出 |
| 标题栏记事图标 / 双击日期 / 右键日期 | 打开记事窗口（需先在 设置 → 功能 开启记事插件） |
| 鼠标悬停天气区域 | 展开天气卡片；点击打开天气详情 |
| 设置 → 常规设置 | 天气位置、天气数据源（Open-Meteo / 和风）、外观、布局、开机自启、托盘图标 |
| 设置 → 皮肤 | 预设皮肤 / 上传自定义背景图片 |
| 设置 → 功能 | 记事插件开关、整点报时、重载配置与数据、数据目录 |
| 设置 → 关于 | 版本、手动检查更新、项目主页 |
| `←` / `→` / `↑` / `↓` | 切换月份 / 按周切换选中日期 |
| `T` | 回到今天 |
| `Esc` | 关闭弹窗 / 设置 / 选择器 |

## 数据来源与隐私

| 数据 | 来源 | 说明 |
| --- | --- | --- |
| 天气（可选源一） | [Open-Meteo](https://open-meteo.com/)（主）/ [wttr.in](https://wttr.in/)（备） | 免注册，无 API Key |
| 天气（可选源二） | [和风天气](https://dev.qweather.com/) | 需自备账号专属 Host 与 Key；**凭据仅保存在本机配置，不提交到仓库** |
| 花粉过敏指数 | 和风天气生活指数 `/v7/indices/1d?type=7` | 独立于天气源；未配置和风时显示「—」 |
| 城市搜索 | Open-Meteo Geocoding API | 仅发送输入的关键字 |
| 自动定位 | [ipwho.is](https://ipwho.is/)（备用 [myip.ipip.net](https://myip.ipip.net/)） | IP 归属地估算，不读取系统定位权限 |
| 农历 / 节气 / 黄历 | [tyme4rs](https://crates.io/crates/tyme4rs) 1.5 | 本地计算 |
| 法定节假日 | 本 fork `data/holidays.json` 优先，原作者源与 holiday-cn 兜底 | 内置数据 + 本地缓存 + 在线更新三层，离线可用 |
| 软件更新 | 本 fork 的 GitHub Releases | **启动自动检查已关闭**，仅保留设置 → 关于的手动入口 |

- 数据目录：程序目录下的 `data\`（`config.json` 系统配置、`notes.json` 记事数据、`skins\` 自定义皮肤）；程序目录不可写时回退 `%APPDATA%\ZhishiCalendar\`。
- 从凡日历 1.x 升级：旧配置 `%APPDATA%\ZhishiCalendar\config.json` 首次启动自动迁移到 `data\config.json`（旧文件保留作备份）；旧版待办 `todos.json` 不再使用。
- 缓存位于 `%LOCALAPPDATA%\ZhishiCalendar\`。
- 不含广告、统计 SDK、埋点或账号系统。

## 从源码构建

环境要求：Rust 1.100+（MSVC 工具链，edition 2024）与 Visual Studio Build Tools（C++ 生成工具）。项目已通过 `.cargo/config.toml` 启用静态 CRT，产物不依赖 VC++ 运行库。

```powershell
# 1. 构建任务栏时钟模块（生成 zhishi_clock.dll）
cd zhishi-clock
cargo build --release

# 2. 构建记事插件（生成 zhishi_events.dll）
cd ..\zhishi-events
cargo build --release

# 3. 构建主程序（生成 zhishi-calendar.exe）
cd ..\zhishi-calendar
cargo build --release

# 4. 把 exe、zhishi_clock.dll、plugins\zhishi-events.dll 放到同一目录后运行
```

### 测试与打包

```powershell
# 单元测试（日历 / 天气解析 / 节假日转换 / 记事编辑 / 皮肤存储等）
cd zhishi-calendar
cargo test

# 离屏渲染冒烟测试（不启动时钟、不联网）
cd ..
python tools\smoke.py

# 打包：zip + SHA256SUMS.txt + update.json + Inno Setup 安装包
python tools\package.py            # 无 Inno Setup 时加 --no-installer 只打 zip
```

### 调试环境变量

| 变量 | 作用 |
| --- | --- |
| `ZHISHI_SHOW=1` | 启动后立即显示面板（默认静默） |
| `ZHISHI_MOCK=1` | 使用固定天气数据，便于离线调试 |
| `ZHISHI_DATA=<dir>` | 改用指定目录保存配置与缓存（测试隔离） |
| `ZHISHI_OPEN_EVENTS=1` | 启动后直接打开记事窗口 |
| `ZHISHI_STATE=ok\|hover\|settings\|settings_city\|skin_tab\|features\|about\|...` | 离屏截图状态 |
| `ZHISHI_QW=1` | 截图时模拟已配置和风数据源 |
| `ZHISHI_CAPTURE=out.bmp` | 离屏渲染单帧到 BMP 后退出 |
| `ZHISHI_NO_UPDATE=1` / `ZHISHI_NO_HOLIDAY=1` | 跳过更新检查 / 节假日拉取（测试用） |

## 已知限制

- **任务栏两行时钟仅在 Windows 10 + 深色任务栏生效**（Win11 为 XAML 任务栏，保留系统原生外观；Win10 浅色任务栏同样交回系统绘制）。
- 时钟加宽属于系统级窗口调整，任务栏重建 / 分辨率变化后程序会自动纠偏；若程序被任务管理器强行结束，explorer 可能因残留子类化而重启一次，重新打开程序即可恢复。
- 花粉过敏指数需要和风账号具备天气指数权限（按量计费档每月含 5 万次免费额度）。
- 暂未做代码签名，首次运行可能触发 SmartScreen，选择「更多信息 → 仍要运行」即可。

## 致谢与许可

- 基座项目：[知时日历 Mad-hu/zhishi-calendar](https://github.com/Mad-hu/zhishi-calendar)，[MIT License](LICENSE) © 2026 Mad-hu。
- 节假日兜底数据：[NateScarlet/holiday-cn](https://github.com/NateScarlet/holiday-cn)（MIT）。
- 农历计算：[tyme4rs](https://crates.io/crates/tyme4rs)；天气：[Open-Meteo](https://open-meteo.com/)、[和风天气](https://dev.qweather.com/)。
- 第三方依赖许可证清单见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

本 fork 为个人使用改造的项目，不承接商业定制；使用中遇到问题欢迎在本仓库提 Issue。
