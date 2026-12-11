# AGENTS.md

> 本文件面向在本仓库工作的 AI 编码代理。开始修改前请完整阅读。
>
> 四条核心约束：**三语镜像、静态无构建、导航与页脚全站硬编码、内容按模块文档写作。**

---

## 0. 30 秒速览

- **项目**：AXLTeco Limited 官网，面向西非（重点尼日利亚）市场的建筑智能化、弱电系统工程、软件、硬件与解决方案营销站。
- **技术**：纯 HTML + CSS + 原生 JavaScript。无框架、无打包器、无依赖安装、无测试套件。
- **语言**：`zh`（源语言）、`en`、`fr`。每个语言 50 个页面，共 150 个页面，目录与文件名完全镜像。
- **入口**：根 `index.html` 根据浏览器语言跳转到 `zh/index.html`、`fr/index.html` 或 `en/index.html`；无匹配时默认 `en`。
- **部署**：GitHub Pages，仓库根即站点根，`master` 为发布分支，公开地址 `http://www.axlteco.com/`。
- **本地预览**：`npx serve .`，打开 `http://localhost:3000/zh/index.html`。
- **改内容**：zh / en / fr 三处同改，同一提交完成。
- **改菜单**：全站 150 个页面一起改（导航没有模板/include）。
- **内容大纲**：以 `模块` 目录下的 7 份 md 为准；页面与文件命名以现网代码为准。

---

## 1. 目录结构

```text
/
├─ index.html                 根跳转页 → zh/index.html
├─ 404.html                   404 页 + 旧 URL 重定向表
├─ style.css                  全站唯一样式表（压缩式长行）
├─ main.js                    全站脚本（导航、回顶、入场动画、页签、表单）
├─ sitemap.xml                站点地图（三语 URL + hreflang alternate）
├─ favicon.ico
├─ assets/
│  └─ lucide/lucide.min.js    本地 Lucide 图标运行时
├─ images/                    所有页面图片（扁平化，不再有子目录）
├─ zh/                        简体中文（源语言）
├─ en/                        English
└─ fr/                        Français

zh|en|fr/
├─ index.html
├─ about.html
├─ contact.html
├─ service/                   3 个服务页
├─ software/                  12 个软件系统页
├─ hardware/                  16 个硬件设备页
└─ solution/                  16 个解决方案页
```

- `style.css`、`main.js`、`assets/` 是三语共用资源；`images/` 也基本共用，只有**架构图**按语言区分。
- `assets/lucide/lucide.min.js` 是第三方运行时，不要修改；页面图标统一写成 `<i data-lucide="icon-name"></i>`，由脚本渲染。
- 页面之间没有服务端 include 或前端模板，头部、导航、页脚均为复制粘贴。

---

## 2. 本地运行与发布

```bash
# 仓库根目录启动静态服务器
npx serve .
# 或任意静态服务器，如 npx http-server -p 8080
```

- 从**仓库根目录**启动，才能正确访问 `/zh/...`、`/en/...`、`/fr/...`。
- 发布：提交并推送到 `master`，GitHub Pages 自动发布。没有构建步骤，没有 `dist/` 产物。
- 不要引入 npm 依赖、构建脚本或 CI；`package-lock.json` 只是历史占位，已被 `.gitignore` 忽略。
- `.vs/`、`node_modules/`、`*.local` 为本地文件，不要提交。

---

## 3. 三语镜像（硬规则）

### 3.1 文件集必须一致

三个语言目录下的 HTML 文件集合必须完全相同：

```bash
diff <(cd zh && find . -name '*.html' | sort) <(cd en && find . -name '*.html' | sort)
diff <(cd zh && find . -name '*.html' | sort) <(cd fr && find . -name '*.html' | sort)
```

任何新增、重命名、删除页面，都必须同时处理三个语言目录。

### 3.2 相对路径前缀

| 页面位置 | 引用站内页面 | 引用图片/样式/脚本 | 语言切换 |
| --- | --- | --- | --- |
| `zh/index.html` | `service/xxx.html`、`about.html` | `../style.css`、`../images/…`、`../main.js` | `index.html`、`../en/index.html`、`../fr/index.html` |
| `zh/about.html`、`zh/contact.html` | `software/xxx.html`、`service/xxx.html` | `../style.css`、`../images/…`、`../main.js` | `about.html`、`../en/about.html`、`../fr/about.html` |
| `zh/hardware/xxx.html` 等子目录页 | `../software/xxx.html`、`../index.html` | `../../style.css`、`../../images/…`、`../../main.js` | `xxx.html`、`../../en/hardware/xxx.html`、`../../fr/hardware/xxx.html` |

`en`、`fr` 使用与 `zh` 相同的相对层级，只把语言段替换掉。

### 3.3 翻译规则

- `zh` 是文案源；`en`、`fr` 是**本地化翻译**，不是逐字直译。保持既有术语、语气和句式风格。
- 修改一处可见文案（标题、正文、卡片、标签、alt、meta description、页签按钮）必须同步三语。
- 不允许在 `en`/`fr` 正文中残留中文。以下情况除外：
  - 语言切换器中的「简体中文」；
  - `meta keywords` 中保留的中文搜索词（现有页面的 SEO 策略）；
  - HTML 注释（允许中文，但对生产页面无意义，新增页面尽量用英文或中文简短注释）。
- 架构图内含文字，必须使用 `*.zh.webp` / `*.en.webp` / `*.fr.webp` 三份；其余图片共用。
- 页面 `<title>`、`<meta name="description">`、OG/Twitter 文案、图片 `alt` 都要按语言本地化。
- 文档中的「支持全球所有官方语言及豪萨语、约鲁巴语」是**软件产品文案**，不意味着官网要新增语言版本。

---

## 4. 页面清单（slug → 菜单名称）

> 文件名固定为 ASCII kebab-case，三语一致。页面 H1 与菜单名的关系见第 6 节。

### 服务（`service/`）

| 文件 | 菜单名 |
| --- | --- |
| `service/software-dev.html` | 软件定制研发 |
| `service/ai-agent.html` | AI 智能体研发 |
| `service/city-modeling.html` | 城市建模服务 |

### 软件（`software/`）

| 文件 | 菜单名 |
| --- | --- |
| `software/hrms.html` | 人事管理系统 |
| `software/blacklist.html` | 黑名单系统 |
| `software/warehouse.html` | 物资管理系统 |
| `software/procurement.html` | 采购管理系统 |
| `software/safety.html` | 安全管理系统 |
| `software/quality.html` | 质量管理系统 |
| `software/ibms.html` | IBMS |
| `software/bim.html` | BIM 轻量化系统 |
| `software/mixing-station.html` | 搅拌站管理系统 |
| `software/budget.html` | 工程预算管理系统 |
| `software/dashboard.html` | 看板系统 |
| `software/info-display.html` | 信息公示系统 |

### 硬件（`hardware/`）

| 文件 | 菜单名 |
| --- | --- |
| `hardware/camera.html` | 视频监控设备 |
| `hardware/attendance.html` | 门禁与考勤设备 |
| `hardware/gate.html` | 车辆道闸 |
| `hardware/passage.html` | 人行通道闸机 |
| `hardware/splicing.html` | 拼接屏 |
| `hardware/adscreen.html` | 广告屏 |
| `hardware/led.html` | 户外 LED 屏 |
| `hardware/gps.html` | 车辆定位终端 |
| `hardware/oil.html` | 车辆油耗传感器 |
| `hardware/weight-sensor.html` | 车载载重传感器 |
| `hardware/dashcam.html` | 车载行车记录仪 |
| `hardware/industrial-storage.html` | 工商储 |
| `hardware/home-storage.html` | 户储 |
| `hardware/solar-storage.html` | 光伏 |
| `hardware/ai-server.html` | AI 服务器 |
| `hardware/drone.html` | 重载无人机 |

### 解决方案（`solution/`）

| 文件 | 菜单名 |
| --- | --- |
| `solution/smart-construction.html` | 智慧建造系统 |
| `solution/smart-building.html` | 智慧楼宇 |
| `solution/smart-community.html` | 智慧社区 |
| `solution/smart-campus.html` | 智慧校园 |
| `solution/smart-traffic.html` | 智慧交通 |
| `solution/smart-parking.html` | 智慧停车场 |
| `solution/smart-airport.html` | 智慧机场 |
| `solution/smart-city.html` | 智慧城市 |
| `solution/city-eagle.html` | 城市鹰眼 |
| `solution/patrol.html` | 电子巡更 |
| `solution/data-center.html` | 机房与网络 |
| `solution/fire-alarm.html` | 火灾自动报警 |
| `solution/solar-energy.html` | 光伏储能 |
| `solution/av-conference.html` | 音视频会议 |
| `solution/broadcast.html` | 广播及背景音乐 |
| `solution/iptv.html` | 酒店/社区 IPTV |

导航按 5 组归类：智慧建筑、交通与出行、城市治理、基础设施、音视频与广播。

### 命名规则

- **菜单名称**是面包屑、导航、关联产品链接中的唯一标准名。
- **页面 H1** 默认等于菜单名；解决方案页 H1 = 菜单名 + 「解决方案」。
- 现有两处展开写法（`IBMS 智能建筑综合管理系统`、`光伏组件`）是历史例外，新增页面不要再制造同类偏差。
- 不要擅自把「智慧建造系统」改回文档旧称「智慧工地」，也不要改 slug；改名会同时影响 SEO、导航、sitemap、404 重定向和所有内链。

---

## 5. 页面骨架与组件

### 5.1 `<head>` 标准组合

以子目录页面为例（`zh/hardware/camera.html` 可直接作为模板）：

```html
<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="utf-8">
  <link rel="alternate" hreflang="zh" href="/zh/hardware/camera.html">
  <link rel="alternate" hreflang="en" href="/en/hardware/camera.html">
  <link rel="alternate" hreflang="fr" href="/fr/hardware/camera.html">
  <link rel="alternate" hreflang="x-default" href="/en/hardware/camera.html">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>视频监控设备 | AXLTeco Limited</title>
  <meta name="description" content="……50–80 字，本地化……">
  <meta name="keywords" content="……沿用同页既有搜索词……">
  <link rel="stylesheet" href="../../style.css">
  <script src="../../assets/lucide/lucide.min.js" defer></script>
  <link rel="canonical" href="http://www.axlteco.com/zh/hardware/camera.html">
  <!-- OG：title / description / image / url / locale / type / site_name -->
  <!-- Twitter：card / title / description / image -->
  <!-- JSON-LD Organization（复制现有块，不要改字段） -->
  <link rel="icon" href="../../favicon.ico">
</head>
```

规则：

- `hreflang` 用根相对路径 `/zh/...`、`/en/...`、`/fr/...`；`canonical`、OG/Twitter URL 用完整官方域名 `http://www.axlteco.com/...`；样式、脚本、图片、favicon 用相对路径。
- `x-default` 统一指向 `en` 对应页。
- `og:locale`：`zh_CN` / `en_US` / `fr_FR`。
- 标题格式：`<页面名> | AXLTeco Limited`。
- 描述：中文 50–80 字；英文/法文等义长度。用于首屏导语、列表页简介和 SEO。
- 默认 OG 图：`http://www.axlteco.com/images/home-extra-strength.jpg`；有页面主视觉时可换用该页概览图。
- 真实内容页不要加 `noindex`；只有根跳转页和 404 页有 `noindex, follow`。
- 部分硬件页、全部解决方案页在 `<head>` 末尾有页面级 `<style>`（如页签按钮、痛点卡片居中）。复制页面时连同该 `<style>` 一起复制，不要随意删。

### 5.2 页头、导航、页脚

导航结构固定为：

1. 首页
2. 服务（mega menu：软件定制研发 / AI 智能体研发 / 城市建模服务）
3. 软件（用工管理、物资管理、安全与质量管理、建筑智能化软件、其他）
4. 硬件（安防与通行、商用显示、车载智能设备、新能源设备、其他设备）
5. 解决方案（智慧建筑、交通与出行、城市治理、基础设施、音视频与广播）
6. 企业介绍
7. 联系我们

实现要点：

- 容器：`.header > .header-inner > .logo + .menu-toggle + .nav + .languagebox`。
- 下拉：`.nav-dropdown.has-mega-menu > a + .mega-menu.mega-menu-<type> > .mega-menu-inner > .menu-col`。
- 当前页高亮由 `main.js` 按**文件名**自动添加 `.active`，不要在导航链接上手工写死 `active`。
- 语言切换：`.languagebox > ul.languagelist`，当前语言加 `.active`，另两项指向对应语言的同级页面（相对前缀见 3.2 节）。
- 页脚固定三列：品牌与口号 / 快速链接（服务、软件、硬件、解决方案）/ 联系方式（WhatsApp、邮箱、微信、城市行）。
- 联系信息只使用：`service@axlteco.com`、微信 `21259601`、WhatsApp `+234 911 021 5649`。页脚城市行保持「尼日利亚，拉各斯 / 中国，成都 / 中国，深圳」，**不要添加街道地址**。

> 改导航或页脚 = 改 150 个文件。使用脚本批量替换，并按语言抽查 diff，避免 `../` 层级或译文标签不一致。

### 5.3 组件字典

| 用途 | 结构与 class |
| --- | --- |
| 页面标题区 | `.page-hero > h1 + p` |
| 页面主视觉 | `.page-image.axlt-container-pad > img.axlt-card-accent`（`width/height/alt/decoding`） |
| 内容段 | `section.section-container`（max 1140，上下 80px） |
| 图标卡网格 | `section.capability-section.section-container > h2.section-title + p + .grid-3 > .capability-card > .capability-icon + h3.capability-title + p.capability-desc` |
| 型号卡 | `.capability-card > .capability-card-img > img + .card-body > h3 + ul.capability-card-specs > li` |
| 图文左右（可交替） | `section.scenario-section`（加 `.reverse` 反向）`> .scenario-image + .scenario-text > h3 + p + .scenario-tags > .scenario-tag` |
| 三栏优势/交付/保障 | `.triple-grid > .triple-col-left / .triple-col-center / .triple-col-right > .triple-col-title > .col-icon + .triple-card > h4 + p` |
| 流程时间轴 | `ol.process-timeline > li.process-step > span.step-number + .step-card > .step-content > h3 + p + .step-meta > .step-meta-item` |
| 页签 | `.tabs.axlt-flex-center-gap > button.tab-btn` + `.tab-content`，配合 `switchTab()` |
| 两栏卡片 | `.grid-2.axlt-grid-cards > .card.capability-card` |
| 列表 | `.axlt-list-muted`（常规）、`.axlt-list-muted-sm`（卡片内）、`.axlt-list-clean` |
| 图片修饰 | `.axlt-img-bordered`、`.axlt-img-rounded`、`.axlt-img-cover`、`.axlt-card-accent`、`.axlt-card-wide` |
| 文案修饰 | `.axlt-lead-text`、`.axlt-lead-text-left`、`.axlt-lead-text-lg`、`.axlt-text-block-center`、`.axlt-text-muted-md`、`.axlt-text-secondary-sm` |
| 间距 | `.axlt-mt-12`、`.axlt-mt-16`、`.axlt-mt-32`、`.axlt-mb-12` 等 |

优先复用以上组件，不要为单个页面另造一套卡片结构。

### 5.4 页签约定

- 硬件页签：`switchTab('software', '<slug>')` / `switchTab('solutions', '<slug>')`
  - 按钮 id：`tab-software-<slug>`、`tab-solutions-<slug>`
  - 内容 id：`content-software-<slug>`、`content-solutions-<slug>`
- 解决方案页「关联产品」页签：`switchTab('software')` / `switchTab('hardware')`
  - 按钮 id：`tab-software`、`tab-hardware`
  - 内容 id：`content-software`、`content-hardware`
- 未激活内容加 `.axlt-display-none`；激活时由 JS 设置 `display:block`。

---

## 6. 页面模板

### 6.1 首页（`zh/index.html`）

按顺序：

1. `.hero.axlt-section-pad`：tagline、H1、导语、两个 CTA（了解我们 / 联系我们）。
2. 核心实力 `.section.strength-section`：标题、副标题、宽图 `images/home-extra-strength.jpg`、4 张卡（中国技术 / 本地服务 / 一站式工程服务 / CCECC 战略合作伙伴）。
3. 业务领域 `.section.axlt-section-elevated`：标题、副标题、宽图 `images/home-extra-business.jpg`、3 张卡（专业服务 / 产品体系 / 解决方案）。
   - 卡内数字必须与真实产品数量一致：**软件 12 项、硬件 16 项、解决方案 16 项**。
4. 代表项目：4 张项目卡（FIRS、Mile 2 综合交通枢纽、拉各斯轻轨蓝线五期、卡诺火车站）。
5. 技术场景：3 张卡（数字孪生平台、智慧建造系统、智慧城市）。
6. `.manifesto-card`：品牌宣言。
7. 页脚。

首页的案例名称、项目事实必须真实；不要为凑版式新增虚构项目。

### 6.2 服务页（`service/`）

按顺序：

1. `.page-hero`：H1 + 50–80 字服务摘要。
2. 服务概述：`section.section-container > p.axlt-lead-text-left` + `.overview-image > img`（`images/service-<slug>.webp`，三语共用）。
3. 服务范围：`capability-section` + `.grid-3` 图标卡。
4. 技术能力：`capability-section` + `.grid-3` 图标卡。
5. 可选专章：
   - `ai-agent.html`：安全评测（数据安全、内容安全、幻觉控制、评测指标、合规）。
   - `city-modeling.html`：成果交付（成果类型、格式、精度/LOD、部署方式、验收标准、更新运维）。
6. 服务流程：`ol.process-timeline`。软件定制 7 步、AI 智能体 9 步、城市建模 11 步；每步写「做什么 / 交付物 / 周期 / 负责人」。
7. 优势保障：`.triple-grid`，三栏为「核心优势 / 交付服务 / 服务保障」。
8. 页脚。

### 6.3 软件系统页（`software/`）

按顺序：

1. `.page-hero`：H1 + 系统摘要（一句话说明为谁提供什么系统、解决什么问题、实现什么价值）。
2. 系统概述：`section.section-container > p.axlt-lead-text-left` + 系统概览图（`images/visual-software-<short>-overview.jpg`，三语共用）。
3. 核心功能：`capability-section` + `.grid-3`，模块数量按系统实际功能组织（现有页面为 3–10 个）。模块来源见 `系统功能结构图.md`，不要凭空发明功能。
4. 系统架构：`section.section-container > h2 + .architecture-container.axlt-card-elevated > img.axlt-img-rounded`。
   - 图片：`images/software-<short>-arch-vNN.<lang>.webp`，三语各一份。
5. 应用场景：3–4 组 `scenario-section`（通常 4 组，交替 `.reverse`），每组一张场景图 + 标题 + 说明 + 标签。
6. 优势与保障 / 优势与案例：`.triple-grid`。
   - 无真实案例：核心优势 / 交付服务 / 服务保障。
   - 有真实案例：第三栏改为客户案例，字段为「背景—挑战—方案—成果数据—客户证言」。
7. 页脚。

### 6.4 硬件设备页（`hardware/`）

按顺序：

1. `.page-hero`：H1（= 菜单名）+ 产品摘要。
2. 主视觉：`.page-image.axlt-container-pad > img`，`images/<slug>-overview.webp`（允许 `.jpg`），三语共用。
3. 产品概述：无 H2，`section.section-container > p.axlt-lead-text-lg` + `.grid-3.axlt-mt-32` 能力卡（现有页面 5–6 张）。
4. 型号选型：`h2.section-title` + 导语 + `.grid-3` 型号卡。
   - 图片：`images/<slug>-NN.webp`；与型号图重名时型号图使用 `images/<slug>-NN-model.webp`。
   - 每卡 2–3 条 `ul.capability-card-specs > li`，写清适用场景与选型依据。
5. 接口与兼容：`h2` + 导语 + `.grid-2.axlt-grid-cards` 四张卡（物理接口 / 网络协议 / 兼容平台 / 第三方兼容），列表用 `.axlt-list-muted`。
6. 应用方案：`.tabs` + 两个页签（软件系统 / 解决方案），卡片字段：
   - 软件系统：名称、一句话简介、适用场景标签、关联硬件（标签/链接）、核心价值（1–3 条）、查看详情。
   - 解决方案：名称、适用行业标签、一句话简介、关联硬件（标签/链接）、核心价值（1–3 条）、查看详情。
   - 现有卡片常省略「关联硬件」；有新数据时按文档补齐，不要为凑字段编造关联。
7. 优势与保障 / 优势与案例：`.triple-grid`。
8. 页脚。

### 6.5 解决方案页（`solution/`）

按顺序：

1. `.page-hero`：H1 = 菜单名 + 「解决方案」；导语写明目标行业、方案类型、核心痛点、核心价值。
2. 主视觉：`.page-image.axlt-container-pad > img`，`images/visual-solution-<slug>.jpg|webp`，三语共用。
3. 方案概述：`section.section-container > p.axlt-lead-text-left`。首句「为谁提供什么方案，解决什么问题，实现什么核心价值」，后接适用对象与方向性收益。
4. 业务痛点 / 业务影响 / 业务需求 / 核心能力：各一个 `capability-section` + `.grid-3` 图标卡。可按页面实际删减，但顺序保持一致。
5. 方案架构：`h2` + 架构图 `images/solution-<slug>-arch-vNN.<lang>.webp`，三语各一份。
6. 优势与交付：`.triple-grid`，三栏为「差异化优势 / 实施流程 / 服务保障」。
7. 客户案例（可选）：只有真实项目才写；每组用 `scenario-section`，至少包含背景、挑战、方案、成果数据、客户证言；没有真实数据就整节省略。
8. 关联产品：`h2 + .tabs`（关联软件 / 关联硬件），用链接列出对应软件页、硬件页。
9. 页脚。

### 6.6 企业介绍（`about.html`）

- `.page-hero` 导语；正文用 `.page-content`。
- 主体：4 块业务关键词卡（软件 / 硬件 / 贸易 / 建筑智能化与弱电系统工程），每块 4 条短句。
- 结尾：愿景、使命（保持短句，不写长段落）。
- 侧重**尼日利亚公司**、团队能力、管理能力、工程能力；不要大段罗列中国公司。
- 不在此页放联系方式区块；联系方式只在页脚和独立联系页。

### 6.7 联系我们（`contact.html`）

- `.page-hero` + `.page-image` 主视觉。
- `main.page-content > .contact-grid` 三张卡：邮箱、微信、WhatsApp。
- 每张卡：图标 + 标题 + 账号/链接 + 二维码图片 + 一句说明。
- 二维码：`images/contact-email-qr.webp`、`images/contact-wechat-qr.webp`、`images/contact-whatsapp-qr.webp`。
- **不做在线询盘表单，不写公司详细地址。**

---

## 7. 内容与术语规范

### 7.1 通用写作

- 每节首句总述「是什么、解决什么、适用谁、核心价值」，其后展开 3–5 个亮点。
- 所有文案必须润色，保证逻辑清晰、前后连贯；不要机翻腔、不要关键词堆砌。
- 有数据写数据；无数据写方向性收益，不编造百分比、客户名、资质或证言。
- 一屏内不要堆技术名词；技术细节服务于业务价值。
- 中英文数字、单位、专有名词保持全站一致（如 `7×24`、`IP67`、`ONVIF`、`GB/T 28181`）。

### 7.2 软件系统文案

| 不要写 | 要写 |
| --- | --- |
| 分部 | 项目（「分部分项」专有名词除外） |
| LPO 采购单 / LPO 订单 / 订单 | LPO 单 |
| 盈亏分析 | 节超分析（实际与预算对比） |
| 工程预算管理系统的「成本控制」 | 预算量管理 |
| 系统内支付 / 付款 / 报销状态 | 线下完成；系统只提供单据导出/打印 |

其他固定规则：

- 「考勤」作为统一标题，正文再分述人脸识别、门禁联动、GPS 定位、移动端打卡等方式，避免并列混淆。
- 「搅拌站」归入「生产管理」；「专项材料仓储」按此命名。
- 多语言能力：除全球所有官方语言外，突出支持豪萨语、约鲁巴语等地方民族语言。
- 多币种：项目之间可能多币种；同一项目通常按项目所属币种结算，不要写成同一项目内多币种发薪。
- 功能模块以 `系统功能结构图.md` 为准（项目、劳资、设备、质量、安全、物资、采购、搅拌站、成本、监理协同、消息）。

### 7.3 硬件设备文案

- 产品名称统一用菜单名称；型号选型、接口、应用方案中的名称保持一致。
- 产品摘要：一句话概括基本功能、核心用途、典型应用方案。
- 产品概述：首句总述，后接 3–5 个核心亮点；配产品场景概念图。
- 型号选型：按类别/型号展开分类、对比、选型依据与参数速览。
- 接口与兼容：物理接口、协议、兼容系统/平台、集成方式。
- 应用方案卡片字段按第 6.4 节；内容少时直接分组，不要硬凑卡片。
- 产品资料来源见 `硬件.md`（海康、大华、ZKTeco、EnergyDawnIce、Sophgo、无人机 PDF 等）；不要编造未提供的型号或参数。

### 7.4 解决方案文案

- 面向客户写，不面向工程师写；技术内容不超过一行，重点写硬件、场景、角色和收益。
- 方案架构必须是**系统拓扑**：人在哪个办公室管理、车和大机在哪里、数据如何回传；不是单纯的技术栈罗列。
- 业务挑战可拆为「业务痛点 / 业务影响 / 业务需求」，比大段「挑战」更易读。
- 优势写差异化与客户价值；交付写实施流程、周期、培训、验收；保障写运维、SLA、备件、巡检。
- 客户案例必须真实；没有就省略，用「优势与交付」收尾。

### 7.5 服务文案

- 服务摘要 50–80 字，用于首屏、列表页、SEO。
- 服务范围讲清「做什么、适合谁、交付什么」。
- 服务流程每步写清「做什么、交付物、周期、负责人」。
- 技术能力讲清「凭什么能做」：技术栈、团队、工具、安全合规。
- 无客户案例时统一用「优势保障」，不要写「优势与案例」。

### 7.6 企业介绍文案

- 核心是介绍**尼日利亚公司**，不是成都或深圳公司。
- 用关键词和短句体现团队能力、管理能力、工程能力，避免大段说明文。
- 业务范围固定四块：软件、硬件、贸易、建筑智能化与弱电系统工程。

### 7.7 联系我们文案

- 在线询盘功能不做；直接提供邮箱、微信二维码、WhatsApp。
- 公司详细地址暂不写。
- 邮箱回复说明沿用「工作日 24 小时内回复」。

---

## 8. 架构图规范

架构图是图片资产，不要求在 HTML 里画 Mermaid；生成或替换图片时遵循以下规则。

### 8.1 软件系统架构图

推荐分层（从上到下）：

1. 客户端（Web / 移动端 / 桌面端 / 设备终端或第三方系统）
2. 接入层（负载均衡、微服务网关）
3. 核心业务（按具体系统拆分模块）
4. 平台服务（IAM、通知、文件、事件总线、工作流等）
5. 外部集成（考勤硬件等）
6. 数据与中间件（关系数据库、MongoDB、Redis、消息队列）
7. 基础设施（Kubernetes 等）

绘制规则：

- 父子节点上下排列，兄弟节点左右排列。
- 非官方图标颜色与数据流线条/箭头统一用 `#07C2DF`。
- 数据库、MongoDB、Redis、消息队列、Kubernetes 等优先用官方图标（来源见 `软件.md`）。
- 核心业务、外部集成、平台服务的节点按具体系统实际能力绘制，不照抄示例。

### 8.2 解决方案架构图

主链路五层（从上到下）：

1. 用户层：角色 + 终端入口
2. 应用层：业务功能/业务域
3. 平台层/服务层：IoT、数据、数字孪生、AI 等公共能力
4. 边缘与网络层：边缘计算、协议网关、5G/WiFi/光纤/LoRa
5. 感知层：视频、无人机、人员定位、机械监测、环境/结构/能耗、物料/地磅/GPS

箭头与横切：

- 用户层 → 应用层：实线向下，标注 `HTTPS / REST / SSO`。
- 应用层 → 平台层：实线向下，标注 `服务调用 / 数据服务 API`。
- 平台层 ↔ 网络层：双向实线。
- 网络层 → 感知层：实线向下，标注 `现场接入 / 协议采集`；可补一条细实线向上标注 `原始数据`。
- 感知层不画向下箭头。
- 基础设施层：底部，虚线箭头指向上方各层，标注 `资源支撑`，不插入主链路。
- 安全体系：左侧纵向长条，与五层分段对齐，不画箭头。
- 运维与标准：右侧纵向长条，与五层分段对齐，不画箭头。
- 数据流线条/箭头与非官方图标颜色：`#07C2DF`。

### 8.3 文件与版本

- 软件架构图：`images/software-<short>-arch-vNN.<lang>.webp`，例如 `software-hr-arch-v49.zh.webp`。
- 解决方案架构图：`images/solution-<slug>-arch-vNN.<lang>.webp`，例如 `solution-broadcast-arch-v52.zh.webp`。
- 修改架构图时**不要覆盖旧版本**：新建 `vNN+1`，同步更新三语页面的 `src`。
- 架构图中的文字必须是该语言版本；不要用中文图配英文页。

---

## 9. 图片规范

| 类型 | 路径与命名 |
| --- | --- |
| 首页宽图 | `images/home-extra-strength.jpg`、`images/home-extra-business.jpg` |
| 硬件概览 | `images/<slug>-overview.webp` |
| 硬件场景 | `images/<slug>-scene-N.webp` |
| 硬件型号卡 | `images/<slug>-NN.webp` |
| 硬件型号图 | `images/<name>-NN.webp`；与型号卡重名时使用 `images/<name>-NN-model.webp` |
| 软件概览 | `images/visual-software-<short>-overview.jpg` |
| 软件场景 | `images/visual-software-<short>-sceneN.webp` |
| 软件架构 | `images/software-<short>-arch-vNN.<lang>.webp` |
| 方案主视觉 | `images/visual-solution-<slug>.jpg|webp` |
| 方案场景 | `images/visual-solution-<slug>-scene-N.webp` |
| 方案架构 | `images/solution-<slug>-arch-vNN.<lang>.webp` |
| 服务概览 | `images/service-<slug>.webp` |
| 联系二维码 | `images/contact-email-qr.webp`、`contact-wechat-qr.webp`、`contact-whatsapp-qr.webp` |

规则：

- 新图优先 WebP；照片可用 JPG，但需压缩。仓库图片已超 100MB，不要重复上传同一张大图。
- 所有 `<img>` 必须写 `alt`、`width`、`height`；非首屏图加 `loading="lazy"` 和 `decoding="async"`。
- `alt` 按语言本地化，描述图片内容，不写文件名。
- 不要外链第三方图片；先下载、压缩、放入 `images/`，避免版权与失效风险。
- 替换图片时保留原文件名会导致浏览器缓存不更新；优先按内容语义命名，或在版本号上递增（架构图必须递增）。
- 不要删除仍被页面引用的图片；删除前先全站搜索文件名。

---

## 10. CSS / JS 规范

### 10.1 CSS

- `style.css` 是全站唯一样式表，采用压缩式长行；新增规则保持同样风格，减少无意义空行。
- 颜色、圆角、阴影、间距优先用 `:root` 变量（`--color-brand`、`--radius`、`--space-*`、`--shadow-card` 等）。
- 深色是默认主题，浅色通过 `@media (prefers-color-scheme: light)` 覆盖；改动颜色需同时检查两套主题。
- 现有断点：`900px`（移动导航）、`767px`、`600px`、`991px` 等；重点检查 `390px` 宽度下无横向溢出。
- 优先复用第 5.3 节组件 class；页面级一次性微调可放在该页 `<head>` 的 `<style>` 中，并加注释说明作用范围。
- 不要引入 Tailwind、Sass、CSS Modules 等工具链。

### 10.2 JavaScript

- `main.js` 是全站唯一脚本，原生 ES5 风格（`var`、`function`），所有初始化放在 `DOMContentLoaded` 内。
- 现有职责：Lucide 图标初始化、移动菜单、下拉菜单、当前页高亮、回到顶部、滚动入场动画、页签切换、联系表单（历史代码）。
- `switchTab(tabName, device)` 是全局函数；新增页签必须沿用第 5.4 节的 id 规则。
- 所有 DOM 操作先判空，避免某些页面缺少元素时报错。
- **联系表单是历史遗留代码**：`FORMSPREE_ENDPOINT` 仍是 `YOUR_FORM_ID` 占位，联系页也没有表单。按需求不要启用在线询盘，不要补 Formspree ID。
- 不要引入 jQuery、Vue、React 或任何运行时依赖。

---

## 11. SEO 与站点文件

- 每个真实页面必须具备：`title`、`description`、`canonical`、4 条 `hreflang`、OG、Twitter、JSON-LD Organization、favicon。
- `hreflang` 的 `zh` / `en` / `fr` / `x-default` 必须齐全且指向同一路径的对应语言页。
- 新增页面后更新 `sitemap.xml`：
  - 每个页面 3 条 `<url>`（zh、en、fr），互相列 `xhtml:link` alternate；
  - `lastmod` 用当天日期（`YYYY-MM-DD`）；
  - `changefreq`、`priority` 沿用相邻页面。
- 重命名或移动页面：
  - 更新所有内链、导航、页脚、语言切换、`hreflang`、`canonical`；
  - 在 `404.html` 的 `redirectMap` 增加「旧文件名 → 新路径」；
  - 更新 `sitemap.xml`。
- 根 `index.html` 根据 `navigator.languages` 选择 `zh` / `fr` / `en`，默认 `en`；没有 meta refresh。调整默认语言时，同步更新内联 JS、canonical 和页面上的语言链接。
- `sitemap.xml` 当前为手工维护，不是构建生成物；不要指望脚本自动同步。

---

## 12. 常见任务 SOP

### 12.1 新增页面

1. 确定所属栏目、slug（ASCII kebab-case）和菜单名称。
2. 在 `zh` 中复制同栏目最接近的页面作为模板，保留 head、导航、页脚、组件结构。
3. 按第 6 节模板重写正文；功能模块、产品型号、案例事实必须来自参考资料，不虚构。
4. 创建 `en`、`fr` 镜像页，翻译全部可见文案和 meta；架构图准备三语版本。
5. 如果是菜单页，更新 **150 个页面**的导航（三语、所有层级）；如果不是菜单页，只加入必要的关联链接。
6. 在 `sitemap.xml` 增加三语条目。
7. 如需替换旧 URL，在 `404.html` 的 `redirectMap` 增加映射。
8. 运行第 13 节验证清单。

### 12.2 重命名 / 移动页面

1. 先在三个语言目录同时 `git mv`。
2. 全站搜索旧文件名：`grep -rn "旧文件名" zh en fr --include='*.html'`。
3. 更新导航、页脚、内链、语言切换、`hreflang`、`canonical`、OG/Twitter URL。
4. 更新 `sitemap.xml` 和 `404.html` 的 `redirectMap`。
5. 保留旧 URL 的跳转能力（GitHub Pages 静态站用 `404.html` 的客户端重定向，不是服务端 301）；不要直接让旧链接 404。

### 12.3 替换图片

1. 确认图片被哪些页面、哪些语言引用：`grep -rn "文件名" zh en fr --include='*.html'`。
2. 新图放入 `images/` 对应子目录，按第 9 节命名。
3. 更新三语 `src`；架构图三语分别更新并递增版本号。
4. 检查 `alt`、`width`、`height`、`loading`、`decoding`。
5. 如果旧图不再被引用，再删除；不确定时保留。

### 12.4 修改导航 / 页脚

1. 以 `zh` 为源，先改一份模板页面，确认结构。
2. 用脚本批量替换 150 个页面；按 `zh`、`en`、`fr` 分别校验相对前缀（`../`、`../../`）。
3. 随机抽查三个语言、三个层级（首页、`about.html`、`hardware/xxx.html`）的导航与页脚。
4. 检查 `main.js` 的当前页高亮是否仍能匹配文件名。
5. 若涉及菜单增删，同步更新 `sitemap.xml` 和 `404.html`。

---

## 13. 验证清单

### 13.1 三语文件集

```bash
diff <(cd zh && find . -name '*.html' | sort) <(cd en && find . -name '*.html' | sort)
diff <(cd zh && find . -name '*.html' | sort) <(cd fr && find . -name '*.html' | sort)
```

### 13.2 本地链接与图片断链

```bash
node -e '
const fs=require("fs"),path=require("path");
const walk=d=>fs.readdirSync(d,{withFileTypes:true}).flatMap(e=>e.isDirectory()?walk(path.join(d,e.name)):(e.name.endsWith(".html")?[path.join(d,e.name)]:[]));
const files=["zh","en","fr"].flatMap(walk);let bad=[];
for(const f of files){const s=fs.readFileSync(f,"utf8");
for(const m of s.matchAll(/(?:src|href)="([^"]+)"/g)){const u=m[1];
if(/^(https?:|mailto:|javascript:|#)/.test(u))continue;
const clean=u.split("?")[0].split("#")[0];
const p=clean.startsWith("/")?clean.slice(1):path.normalize(path.join(path.dirname(f),clean));
if(!fs.existsSync(p))bad.push(f+" -> "+u);}}
console.log(bad.length?bad.join("\n"):"OK: no broken local links");
'
```

### 13.3 人工检查

- [ ] `en` / `fr` 可见正文无中文残留（语言切换器「简体中文」除外）。
- [ ] 三语页面章节顺序、class 结构、图片位置一致。
- [ ] 导航当前页高亮正常；移动端菜单可展开/收起。
- [ ] 硬件页两个页签、方案页关联产品页签均可切换。
- [ ] 390px 宽度无横向滚动，卡片不溢出。
- [ ] 深色/浅色主题下文字与背景对比正常。
- [ ] `title`、`description`、`canonical`、`hreflang`、OG/Twitter 齐全且指向正确。
- [ ] 图片有 `alt`、`width`、`height`；非首屏图有 `loading="lazy"`。
- [ ] 新增页面已加入 `sitemap.xml`；重命名页面已加入 `404.html` 重定向。
- [ ] 没有 `TODO`、`Lorem ipsum` 等占位内容进入生产页面（`main.js` 中的历史 Formspree 占位除外）。
- [ ] `git diff` 中没有误改的无关语言页、无关图片或格式噪音。

---

## 14. 已知偏差（改动时顺手收敛，不要扩散）

以下是当前仓库中已存在的不一致，属于历史遗留；新改动不要继续复制这些写法：

1. `sitemap.xml` 缺少 `hardware/dashcam.html`、`hardware/weight-sensor.html` 的三语共 6 条记录。新增/修改页面时应补齐。
2. `dashcam.html`、`weight-sensor.html` 的章节写作「接口兼容」「优势保障」，其余硬件页为「接口与兼容」「优势与保障」。统一以多数写法为准。
3. `en` 导航中软件项多数为 `Software`，个别页为 `Software Systems`；`fr` 多数为 `Logiciels`，个别页为 `Logiciel`。批量改导航时统一。
4. `main.js` 中仍保留 Formspree 联系表单逻辑，但联系页没有表单，端点也是占位符。不要启用。
5. `菜单结构.md` 中的「智慧工地」在现网已改为「智慧建造系统」；`硬件.md` 中的「定位终端 / 油耗传感器 / 载重传感器 / 行车记录仪」在现网菜单中为「车辆定位终端 / 车辆油耗传感器 / 车载载重传感器 / 车载行车记录仪」。以现网菜单为准。
6. 部分解决方案页「客户案例」只有背景一句话，没有完整的挑战—方案—成果—证言。修改这些页面时按完整字段补齐，或删除该案例，不要继续复制不完整结构。
7. `IBMS` 页面 H1 为「IBMS 智能建筑综合管理系统」，`光伏` 页面 H1 为「光伏组件」；菜单名仍分别为「IBMS」「光伏」。新增页面保持 H1 = 菜单名。
8. 部分硬件页的应用方案场景图未在三语中对齐：`camera`、`gps` 的法文页缺少中文/英文页已有的场景图；`adscreen`、`ai-server`、`drone`、`home-storage`、`industrial-storage` 的英/法页比中文页多出 `scene-1`；`gate`、`led` 的法文页比中文页多出场景图。修改这些页面时以信息最完整的版本为准补齐三语，不要再扩大差异。

---

## 15. 参考文档

文档位于仓库外，相对本仓库路径为 `../../../文档中心/公司文档/官网参考资料/模块/`。修改对应页面类型前先读对应文档。

| 文档 | 作用 |
| --- | --- |
| `菜单结构.md` | 官网 IA、栏目层级、页面归属；含安全/质量、新能源、解决方案、企业介绍、联系方式的专项要求 |
| `系统功能结构图.md` | 平台及子系统的功能模块清单；软件页「核心功能」的事实来源 |
| `硬件.md` | 硬件设备资料来源、页面大纲（摘要/概述/型号选型/接口兼容/应用方案/优势保障）、应用方案卡片字段 |
| `软件.md` | 软件系统页面大纲、术语规范（分部→项目、LPO 单、节超分析等）、系统架构图模板与技术图标色 |
| `解决方案.md` | 解决方案页面大纲、方案架构分层与箭头/横切规范、客户案例与关联产品要求 |
| `软件定制开发.md` | 软件定制研发服务页大纲（摘要/概述/范围/流程/技术能力/优势保障） |
| `城市建模服务.md` | 城市建模服务页大纲，额外包含「成果交付」章节 |
| `../AI智能体研发.md`（上级目录） | AI 智能体研发服务页大纲，额外包含「安全评测」章节 |

### 冲突处理优先级

1. **现网代码中的菜单名、文件名、slug、页面 URL** 优先于文档中的历史旧称。
2. **文档中的章节大纲、字段要求、术语规范** 优先于现有页面的不规范实现。
3. 涉及页面改名、URL 变更、导航大改时，不要静默执行；先向用户确认 SEO 与旧链接影响。
4. 无法判断时，选择改动面更小、可逆的方案，并在提交说明中注明依据。

---

## 16. 提交规范

仓库历史使用中文提交说明，推荐沿用：

```text
type(scope): 简要说明
```

- `type`：`feat`、`fix`、`content`、`style`、`refactor`、`docs`、`chore`。
- `scope`：`home`、`service`、`software`、`hardware`、`solution`、`about`、`contact`、`nav`、`i18n`、`images` 等。
- 三语文案同改放在同一个提交，说明中标注「三语 N 处」。
- 图片替换单独提交，写清页面、旧文件名 → 新文件名。
- 不要一个提交里混入无关页面的格式化、无关图片替换或全站重排。
- 提交前先跑第 13 节验证；有失败项就在提交说明中写明原因，不要隐瞒。

示例：

```text
fix(hardware): 替换「商铺门头屏」卡图 led-05.webp 为门楣横幅 LED 屏实景图
content(home): 首页「核心实力」两张卡文案丰富与润色（三语 6 处）
fix(fr-home): 法文首页中国技术卡文案复数配合修正
```

---

> 本文件由现有代码与 `模块` 文档整理而成。当项目约定变化时，同步更新本文件；不要让 `AGENTS.md` 与页面实际写法脱节。
