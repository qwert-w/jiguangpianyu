# 元素模型与协议 v1

> 阶段：第一阶段「协议与规范定稿」
> 范围：只定义数据结构、映射、迁移与接口；**本阶段不写功能代码，不改 `index.html`，不提交 git**。
> 基线：`index.html`（10221 行，核对日期 2026-12-15）。本文所有行号均指该文件当前版本。
> 目标：为元素库、人物参数化模板、艺术字、场景包、特效/光效、走廊新模块和线稿规范提供一份可执行的最小协议；旧存档打开时**不得出现视觉跳变**。

---

## 0. 结论摘要

1. **元素 schema v1** 固定六个分区：`identity` / `draw` / `light` / `composite` / `xform` / `legacy`。旧版块迁移后，除 `xform` 精确继承旧 `layout` 外，其余分区一律使用「继承/关闭」默认值，渲染结果与今天一致。
2. **景深分三层**：`bg` / `mid` / `fg`。像素、纸绘、矢量只是 `draw.material`，可以进入任意一层；版块默认 `mid`，贴纸默认 `fg`。
3. **迁移采用「新键 + 旧键影子」双写**：新键 `yxq_collage_v3_<id>` 为权威数据，`yxq_collage_v2_<id>` 继续写一份等价投影供回滚；更老的 `yxq_collage_<id>` 只读保留，不覆盖、不删除。读取顺序为 v3 → v2 → 旧键 → 页面默认值。
4. **`sealed` 是数据层一等类型，但当前不可新增**：`renderBlock`、`PEEK_COMP_TYPES`、`spanFor`、`textLen` 都支持，`LIBRARY` 没有条目，`addBlock` 在 `LIBRARY.find` 处直接返回。建议用「隐藏可新增注册表」而不是往工具箱加第 13 个按钮。
5. **走廊槽位改为注册表驱动**：按 `x = prevRight + gap + width / 2` 递推，现有常量恰好复现：工作台与书架净空 3.65（中心距 4.9）、模块净空 2.1、待开发净空 1.1；最右两个槽位永远是 `todo.1` / `todo.2`。
6. **线稿 token 只做映射位**：当前文件里没有任何 `--lj-*` / `--rim-*` / `--shade-*` 定义。schema 只承接字段名与优先级，具体美术值由视觉设计师定稿。
7. **本阶段实际改动只有一个文件**：`docs/protocol/element-model.md`。对运行时零影响。

---

## 1. 元素 schema v1

### 1.1 设计约束

| 约束 | 具体要求 |
| --- | --- |
| 默认等观感 | 老存档迁移后不应用任何新阴影、描边、滤镜、透明度；所有新增字段默认「继承/关闭」。 |
| 单位沿用现状 | 版块 `l/w` 存拼贴区宽度百分比，`y/h` 存 px，`rot` 存角度，`z` 存 zIndex；贴纸 `x/y/w/h` 存 px。见 `saveState`（4876-4889）与 `mountStickers`（6130-6138）。 |
| 不新建时间系统 | 元素层不存时间轴关键帧；光效方向从现有 `PAPER_KEYS` 推导，复用 `applyBookLight` 的分钟驱动（6984-7001、10207）。 |
| 3D 不扩散 | `vendor/three.module.js` 只服务走廊；元素层保持 DOM/CSS/SVG，不引入 WebGL。 |
| 未知不报错 | 未知字段、未知元素类型、未知 `src` 协议静默降级；旧字段原样透传。 |
| 最小差异 | 不整篇重排、不格式化 `index.html`；新增逻辑以独立函数/注册表插入相邻位置。 |

### 1.2 页面信封 PageDoc v1

```json
{
  "schema": "yxq.page",
  "schemaVersion": 1,
  "id": "5",
  "mode": "manual",
  "baseWidth": 0,
  "profile": null,
  "elements": [],
  "weather": {
    "snow": false,
    "outdoor": null,
    "lantern": false,
    "glass": false,
    "level": "heavy",
    "petal": false,
    "firefly": false,
    "pxsnow": false,
    "pxstar": false,
    "sky": false,
    "meteor": false
  },
  "legacy": {
    "sourceKey": "yxq_collage_v2_5",
    "sourceVersion": 2
  }
}
```

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `schema` | string | 是 | `"yxq.page"` | 固定值；缺失则按 v2 形状探测。 |
| `schemaVersion` | number | 是 | `1` | 整数；大于当前支持版本时只读降级，不写回。 |
| `id` | string | 是 | 页面 id | 与 `COLUMNS` 键一致：`5/10/15/18/19/20/21/22/23/24/25/30/35/y19/y21/y23`（2439-2794）。 |
| `mode` | enum | 是 | `"manual"` | `manual` / `auto`；与 `getState`（4846）一致。 |
| `baseWidth` | number | 是 | `0` | px；`0` 表示「未记录基准宽」，`scaleManual` 会回落到当前宽度（5271-5273）。不要写成 1044 作为迁移默认，否则会改变旧页缩放基准。 |
| `profile` | string \| null | 否 | `null` | `sparse/balanced/dense/letterFirst/future`；当前从未写入，`applyAuto` 用 `profileOf(id)` 兜底（5071）。 |
| `elements` | Element[] | 是 | `[]` | 统一元素数组；旧版块与贴纸都映射进来。 |
| `weather` | object | 否 | 全关 | 页面级全屏天气；字段与 `defaultWeather`（6826-6830）一致。旧存档缺失时按全关处理，不补写。 |
| `legacy` | object | 否 | 无 | 页面级回指：来源键、来源版本；用于回滚与审计。 |

**渲染顺序契约**：`elements` 的数组顺序不是 DOM 顺序的唯一依据。渲染时必须保持「版块按原 `blocks` 顺序进入 `.collage`，贴纸进入 `.sticker-layer`」的现状；跨层顺序由 `identity.layer` 与 `xform.z` 决定。这样旧存档的 DOM 结构不变（贴纸仍是独立图层，不进版块排版）。

### 1.3 Element 总览

```json
{
  "identity": {
    "id": "legacy:5:0",
    "kind": "block",
    "type": "photo",
    "layer": "mid",
    "content": { "src": "https://example.invalid/photo.jpg", "caption": "一张照片", "portrait": true },
    "template": null,
    "scene": null,
    "effect": null
  },
  "draw": {
    "material": "inherit",
    "line": { "mainWidth": null, "innerWidth": null, "gap": null, "jitter": null, "hatchGap": null },
    "fill": { "color": null, "opacity": 1 },
    "shade": { "enabled": false, "color": null, "opacity": null, "blur": null, "dx": null, "dy": null },
    "rim": { "enabled": false, "color": null, "width": null, "strength": 0 },
    "emissive": { "enabled": false, "color": null, "intensity": 0, "radius": null },
    "textart": null
  },
  "light": { "source": "inherit", "lockPeriod": null, "receiveShade": true, "exposure": 1, "tint": null, "timeRef": null },
  "composite": {
    "opacity": 1, "blend": "normal", "clip": "none", "visible": true, "locked": false,
    "effects": [],
    "anim": { "ref": null, "timeline": null, "trigger": "none", "delay": 0, "duration": null, "loop": 0, "easing": null, "audioRef": null }
  },
  "xform": {
    "x": 4, "y": 40, "w": 23.4, "h": 0, "rot": 0, "z": 100,
    "unit": { "x": "pct", "y": "px", "w": "pct", "h": "px" },
    "origin": "50% 50%", "flipX": false, "flipY": false
  },
  "legacy": { "source": "v2", "index": 0, "key": "yxq_collage_v2_5", "raw": {} }
}
```

### 1.4 identity

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `id` | string | 是 | 迁移时生成 | 页面内唯一。旧数据用 `legacy:<pageId>:<index>`；新数据用 `el_<base36>`。不把 DOM 选择器或数组下标当长期 id。 |
| `kind` | enum | 是 | `"block"` | `block` / `sticker` / `character` / `textart` / `scene` / `effect`。 |
| `type` | string | 是 | 无 | 注册表键：13 种版块、39 种内置贴纸、`custom:<id>`，以及未来的 `character/textart/scene/effect` 预设 id。未知类型保留但不渲染。 |
| `layer` | enum | 否 | 按 kind/type 推导 | `bg` / `mid` / `fg`。版块默认 `mid`，贴纸默认 `fg`，场景默认 `bg`，人物默认 `mid`，艺术字默认 `mid`，特效默认 `fg`。 |
| `content` | object | 是 | `{}` | 类型专属内容；见 1.10。旧版块除 `type` 外的字段原样放入，但 `span` / `rotate` 这类不参与渲染的旧字段放 `legacy.raw`。 |
| `template` | object \| null | 否 | `null` | 人物参数化模板；见 1.11.1。 |
| `scene` | object \| null | 否 | `null` | 场景包引用；见 1.11.3。 |
| `effect` | object \| null | 否 | `null` | 特效/光效引用；见 1.11.4。 |

**layer 判定顺序**：显式 `identity.layer` > 类型注册表默认 > `kind` 默认。不能按 `px-` / `pp-` / `cs-` 前缀判断景深；前缀只决定 `draw.material`。

### 1.5 draw

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `material` | enum | 否 | `"inherit"` | `inherit` / `paper` / `pixel` / `vector` / `photo` / `mix`。`inherit` 表示沿用现有渲染器，不改变观感。 |
| `line` | object | 否 | 全 `null` | 线稿参数；见 1.5.1。 |
| `fill` | object | 否 | `{color:null,opacity:1}` | 贴纸 `color` 映射到 `fill.color`；`opacity` 0–1。 |
| `shade` | object | 否 | `enabled:false` | 新增投影/暗部；默认关闭，避免与现有 CSS 阴影叠加。 |
| `rim` | object | 否 | `enabled:false` | 轮廓光；默认关闭。 |
| `emissive` | object | 否 | `enabled:false` | 自发光/光效；默认关闭。 |
| `textart` | object \| null | 否 | `null` | 艺术字样式；见 1.5.5。 |

#### 1.5.1 draw.line

| 字段 | 类型 | 默认 | 范围 | 对应 token |
| --- | --- | --- | --- | --- |
| `mainWidth` | number \| null | `null` | 0.5–6 px | `--lj-w-main` |
| `innerWidth` | number \| null | `null` | 0.3–4 px | `--lj-w-inner` |
| `gap` | number \| null | `null` | 0–12 px | `--lj-gap` |
| `jitter` | number \| null | `null` | 0–4 px | `--lj-jitter` |
| `hatchGap` | number \| null | `null` | 0–16 px | `--lj-hatch-gap` |
| `color` | string \| null | `null` | CSS 颜色 | 无；`null` 表示 `currentColor` / 现有墨色 |
| `cap` | enum \| null | `null` | `round/butt/square` | 无 |

`null` 的语义是「不覆盖」。老元素全部为 `null`，因此现有 SVG 的显式 `stroke-width` 不被改写。

#### 1.5.2 draw.shade

| 字段 | 类型 | 默认 | 范围 / 说明 |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | 关闭时渲染器必须完全忽略该组。 |
| `color` | string \| null | `null` | `null` 时用页面纸色的暗部推导。 |
| `opacity` | number \| null | `null` | 0–1；`null` 用 token 默认。 |
| `blur` | number \| null | `null` | px，0–40。 |
| `dx` | number \| null | `null` | px，-40–40；`null` 表示从 `PAPER_KEYS` 方向推导。 |
| `dy` | number \| null | `null` | px，-40–40；同上。 |

#### 1.5.3 draw.rim / draw.emissive

| 字段 | 类型 | 默认 | 范围 / 说明 |
| --- | --- | --- | --- |
| `rim.enabled` | boolean | `false` | 关闭时忽略。 |
| `rim.color` | string \| null | `null` | 承接 `--rim-*` 的颜色部分。 |
| `rim.width` | number \| null | `null` | px，0–8。 |
| `rim.strength` | number | `0` | 0–1。 |
| `emissive.enabled` | boolean | `false` | 关闭时忽略。 |
| `emissive.color` | string \| null | `null` | 承接光色；`null` 时从当前纸面光推导。 |
| `emissive.intensity` | number | `0` | 0–1。 |
| `emissive.radius` | number \| null | `null` | px，0–80。 |

#### 1.5.4 draw.fill

| 字段 | 类型 | 默认 | 范围 / 说明 |
| --- | --- | --- | --- |
| `color` | string \| null | `null` | 贴纸换色写这里；自定义贴纸忽略此字段。 |
| `opacity` | number | `1` | 0–1。 |

#### 1.5.5 draw.textart

| 字段 | 类型 | 默认 | 范围 / 说明 |
| --- | --- | --- | --- |
| `preset` | string \| null | `null` | 艺术字预设 id；由视觉设计师定稿。 |
| `font` | string \| null | `null` | CSS 字体族 token；不写死具体字体。 |
| `weight` | number \| null | `null` | 100–900。 |
| `tracking` | number \| null | `null` | px，-2–20。 |
| `lineHeight` | number \| null | `null` | 0.8–3。 |
| `vertical` | boolean | `false` | 竖排；现有 `vtext` / `scroll` 不受影响。 |
| `strokeWidth` | number \| null | `null` | px；可复用 `--lj-w-main`。 |

### 1.6 light

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `source` | enum | 否 | `"inherit"` | `inherit` / `book` / `fixed`。`inherit` = 跟随 `body[data-light]` 与 `applyBookLight`；不新建光源。 |
| `lockPeriod` | enum \| null | 否 | `null` | `dawn/day/dusk/night`；仅当 `source="fixed"` 有意义。 |
| `receiveShade` | boolean | 否 | `true` | 是否允许未来 shade 影响此元素；shade 关闭时无观感变化。 |
| `exposure` | number | 否 | `1` | 0–2；默认 1。 |
| `tint` | string \| null | 否 | `null` | CSS 颜色；默认不染色。 |
| `timeRef` | string \| null | 否 | `null` | **预留**：未来时间轴/音乐编排的引用位；本阶段不实现。 |

**明确不存**：`shadowDir`、`shadowLength`、`lightX`、`lightY` 不作为元素持久字段。它们是从 `PAPER_KEYS` 当前插值结果推导的运行时值，避免出现第二套时间系统。详见 5.3。

### 1.7 composite

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `opacity` | number | 否 | `1` | 0–1。 |
| `blend` | string | 否 | `"normal"` | CSS `mix-blend-mode` 合法值。 |
| `clip` | enum | 否 | `"none"` | `none` / `box` / `bleed`；默认不裁切，保持现状。 |
| `visible` | boolean | 否 | `true` | 编辑器可见性。 |
| `locked` | boolean | 否 | `false` | 仅编辑器语义，不影响渲染。 |
| `effects` | array | 否 | `[]` | 每项 `{ref, params, enabled}`；本阶段不执行。 |
| `anim` | object | 否 | 全关 | 见 1.7.1。 |

#### 1.7.1 composite.anim（预留，不实现）

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `ref` | string \| null | `null` | 动画片段注册表 id。 |
| `timeline` | string \| null | `null` | 时间轴 id；**只存引用，不存关键帧**。 |
| `trigger` | enum | `"none"` | `none/enter/scroll/audio/manual`；未知值按 `none`。 |
| `delay` | number | `0` | 秒，≥0。 |
| `duration` | number \| null | `null` | 秒；`null` 用片段默认。 |
| `loop` | number | `0` | 0 = 不循环，>0 = 次数，-1 预留无限。 |
| `easing` | string \| null | `null` | CSS 缓动名。 |
| `audioRef` | string \| null | `null` | 音乐/音轨引用；不存音频数据。 |

本阶段渲染器必须完全忽略 `anim`。这样 AI 按提示词/音乐编排时可以后填引用，而不会改变今天的静态观感。

### 1.8 xform

| 字段 | 类型 | 必填 | 默认值 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `x` | number | 是 | `4` | 单位由 `unit.x` 决定。旧版块为宽度百分比；贴纸为 px。 |
| `y` | number | 是 | `40` | 旧版块 px；拖拽下限 `-10`（5922），无上限，页面会向下生长（5787-5795）。 |
| `w` | number | 是 | `23.4` | 单位由 `unit.w` 决定；必须 >0。旧版块百分比，贴纸 px。 |
| `h` | number | 是 | `0` | px；`0` = 自动高度，旧 `layout.h` 为 0 时即此语义。 |
| `rot` | number | 是 | `0` | 角度；旧值原样保留，不强制归一化，避免视觉跳变。 |
| `z` | number | 是 | `1` | 1–9999。旧版块直接用 `layout.z`；贴纸是 `.sticker-layer` 内的局部 z（现状 `10+i`，6133）。 |
| `unit` | object | 否 | 按 kind | `{x:'pct'\|'px', y:'px', w:'pct'\|'px', h:'px'}`。版块默认 `pct/px/pct/px`，贴纸默认全 `px`。 |
| `origin` | string | 否 | `"50% 50%"` | 旋转原点；与当前 CSS `transform-origin` 默认一致。 |
| `flipX` / `flipY` | boolean | 否 | `false` | 预留；本阶段不实现。 |

**贴纸 z 例外**：贴纸不在 `.collage` 的版块 z 序列里，而在 `.sticker-layer`（z-index 2000，1229）内部。因此贴纸的 `xform.z` 只在该图层内比较；不要把它和版块 z 直接混排。语义分层的 `fg` 与容器 z 2000 共同保证「贴纸盖在版块上」。

**默认值的适用范围**：`xform` 表里的 `4 / 40 / 23.4 / 0 / 0 / 100` 是「新建元素且上游没有给出布局」时的回退值。旧存档迁移**永远**使用旧 `layout` 的原值，不套用这些默认值；这是「默认值等观感」的前提。

### 1.9 legacy 回指

| 字段 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `source` | enum | 是 | 无 | `v2` / `old` / `sticker` / `custom` / `seed`。 |
| `index` | number | 是 | 无 | 在来源数组中的下标；用于撤销快照与旧布局对齐。 |
| `key` | string | 否 | `null` | 来源 localStorage 键，例如 `yxq_collage_v2_5`。 |
| `raw` | object | 否 | `{}` | 旧对象浅拷贝；未知字段、`span`、`rotate`、`tape` 等不参与新渲染的字段原样放这里。 |
| `note` | string | 否 | `""` | 迁移备注，例如 `missing-src`、`unknown-type`。 |

规则：
- `legacy.raw` 是**只读证据**，不参与新渲染；写回 v2 投影时以它为基础，保证旧字段不丢。
- 未知字段不进入新 schema 的正式字段，但保留在 `raw`；不得因为未知字段抛错。
- 旧字段「原样透传」指写回 `yxq_collage_v2_<id>` 时保持旧对象形状，而不是强行塞进新字段。

### 1.10 13 种版块 content 默认值

`LIBRARY` 现有 12 种（2797-2825）；`sealed` 是第 13 种，当前只存在于页面默认数据和渲染分支中。

| `type` | `content` 字段 | 新增时的默认值（来自 `LIBRARY.make`） | 渲染分支 |
| --- | --- | --- | --- |
| `photo` | `src`, `caption`, `portrait?`, `tape?` | `src: P.lamp`, `caption: '一张照片'`, `portrait: true` | 4598-4604 |
| `wall` | `photos:[{src,caption,wide?}]`, `cap?` | 三张示例图 + `cap:'新加的一页。'` | 4606-4617 |
| `text` | `title?`, `paras[]`, `sign?` | `paras:['在这里写下一点什么。']` | 4585-4590 |
| `letter` | `salute`, `paras[]`, `sign`, `date` | `salute:'写给：'`, `paras:['在这里写一封信。']`, `sign:'我'`, `date:'日期'` | 4619-4625 |
| `quote` | `text`, `cite?` | `text:'写下一句想记住的话。'`, `cite:'日期'` | 4592-4596 |
| `list` | `title`, `items:[[string,string]]` | `title:'清单'`, 两条空备注 | 4627-4633 |
| `timeline` | `title?`, `items:[[string,string]]` | `title:'那一年'`, 两条 | 4635-4642 |
| `note` | `title`, `moments:[[string,string]]` | `title:'此刻手记'`, `moments:[]` | 4644-4656 |
| `plan` | `title`, `items:[[string,string]]` | `title:'想做的事'`, 两条 | 4658-4664 |
| `blank` | `text?`, `ghost?` | `text:'留白'`, `ghost:''` | 4674-4678 |
| `vtext` | `text` | `text:'一纸旧事'` | 4680-4687 |
| `scroll` | `text` | 一段竖排示例 | 4690-4698 |
| `sealed` | `title`, `to`, `note?` | 无 `LIBRARY.make`；建议 `{title:'封存的话', to:'某年生日', note:'到那天再拆。'}` | 4666-4672 |

**字符串与数组的软上限**（只用于新输入校验，不截断旧数据）：单字符串建议 ≤2000 字符；`paras/items/moments` 建议 ≤20 条；`wall.photos` 建议 ≤9 张。现有 `note` 输入框有 `maxlength="80"`（4653），这是 UI 约束，不是 schema 硬限制。

### 1.11 承载能力

#### 1.11.1 人物参数化模板（可换部位）

```json
{
  "kind": "character",
  "type": "character.fox",
  "layer": "mid",
  "content": { "caption": "小狐狸" },
  "template": {
    "ref": "character.fox",
    "version": "1",
    "parts": {
      "head":  { "variant": "round", "visible": true },
      "body":  { "variant": "coat",  "params": { "length": 0.8 } },
      "tail":  { "variant": "bushy", "visible": true }
    },
    "params": { "palette": "warm", "pose": "stand" },
    "bind": { "pose": "stand", "expression": "calm", "palette": "warm" }
  }
}
```

| 字段 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `ref` | string | 是 | 无 | 模板注册表 id。 |
| `version` | string | 否 | `"1"` | 模板版本；不匹配时按已知部位降级。 |
| `parts` | object | 否 | `{}` | 键是模板声明的部位 id，值是 `{variant, params?, visible?}`；换部位只改 `variant`。 |
| `params` | object | 否 | `{}` | 全局参数（配色、姿态、比例）。 |
| `bind` | object | 否 | `{}` | 与动画/音乐绑定的预留入口；本阶段不执行。 |

部位 id 由模板 manifest 定义，schema 不写死「头/身/尾」。未知部位静默忽略，不报错。

`parts` 的每一项：

| 字段 | 类型 | 必填 | 默认 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `variant` | string | 是 | 无 | 模板 manifest 中的部位变体 id。 |
| `params` | object | 否 | `{}` | 该部位的局部参数。 |
| `visible` | boolean | 否 | `true` | 是否显示该部位。 |

#### 1.11.2 艺术字

新增 `kind:"textart"`，内容放 `identity.content.text`，样式放 `draw.textart`（1.5.5）。现有 `vtext` / `scroll` 继续按版块渲染，不迁移、不改名；艺术字是增量能力。

#### 1.11.3 场景包

```json
{
  "kind": "scene",
  "type": "scene.rainy-yard",
  "layer": "bg",
  "scene": {
    "ref": "scene.rainy-yard",
    "version": "1",
    "seed": 20261215,
    "params": { "density": "mid" },
    "layers": [
      { "id": "sky", "depth": 0.1 },
      { "id": "wall", "depth": 0.4 },
      { "id": "grass", "depth": 0.8 }
    ]
  }
}
```

场景包整体算 1 个元素；内部 `layers` 不单独计入单页上限，但其资源总量必须受 2.7 的 `bg` 上限约束。`depth` 只描述包内前后关系，不是新的全局景深层。

| 字段 | 类型 | 必填 | 默认 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `ref` | string | 是 | 无 | 场景包注册表 id。 |
| `version` | string | 否 | `"1"` | 版本不匹配时按已知层降级。 |
| `seed` | number | 否 | `0` | 整数，0–2147483647；用于程序化场景的稳定随机。 |
| `params` | object | 否 | `{}` | 场景参数。 |
| `layers` | array | 否 | `[]` | 每项 `{id:string, depth:number}`；`depth` 0–1，建议 ≤12 层。 |

#### 1.11.4 特效与光效

```json
{
  "kind": "effect",
  "type": "effect.firefly",
  "layer": "fg",
  "effect": { "ref": "effect.firefly", "version": "1", "params": { "count": 12 }, "audioRef": null },
  "composite": { "anim": { "ref": "anim.drift", "timeline": null, "trigger": "none" } }
}
```

现有 8 种全屏天气（`snow/lantern/petal/firefly/pxsnow/pxstar/sky/meteor`，7533-7541）仍走页面级 `state.weather`（7110-7121），**本阶段不迁移成元素**，避免观感与存档结构同时变化。未来若要统一，可把每个开启项投影成一个 `kind:"effect"` 元素，但必须保留 `weather` 读取兼容。

| 字段 | 类型 | 必填 | 默认 | 取值范围 / 说明 |
| --- | --- | --- | --- | --- |
| `ref` | string | 是 | 无 | 特效/光效注册表 id。 |
| `version` | string | 否 | `"1"` | 版本不匹配时按已知参数降级。 |
| `params` | object | 否 | `{}` | 特效参数；不存帧数据。 |
| `audioRef` | string \| null | 否 | `null` | 音乐/音轨引用；本阶段不执行。 |

### 1.12 默认值等观感的证明表

| 旧数据 | v3 迁移值 | 渲染结果 |
| --- | --- | --- |
| `layout[i].l/y/w/h/rot/z` | `xform.x/y/w/h/rot/z` 原值 | 位置、尺寸、旋转、层级完全一致；不改小数。 |
| `blocks[i].type` | `identity.type` 原值 | 命中同一个 `renderBlock` 分支。 |
| `blocks[i]` 其他字段 | `identity.content` 原值 | 文案、图片、条目不变。 |
| 旧贴纸 `x/y/w/h/rot/color/type` | `xform` + `draw.fill.color` + `identity.type` | 仍挂在 `.sticker-layer`，座标与颜色不变。 |
| 旧贴纸缺 `layer` | `identity.layer="fg"` | `mountStickers` 本来就会补 `page`（6125）；视觉上仍在贴纸层。 |
| `mode` / `baseWidth` | 原值 | 手动缩放与自动排版行为不变。 |
| `weather` | 原值 | 天气渲染不变。 |
| `draw.shade/rim/emissive` | `enabled:false` | 不新增任何阴影/描边/发光。 |
| `draw.line.*` | `null` | 不改写现有 SVG `stroke-width`。 |
| `draw.material` | `"inherit"` | 走现有渲染器，不切换材质实现。 |
| `light.source` | `"inherit"` | 继续跟 `body[data-light]` / `applyBookLight`。 |
| `composite.opacity/blend/clip` | `1/normal/none` | 不新增透明、混合、裁切。 |
| `composite.anim` | 全关 | 不新增动画。 |

**验收口径**：同一旧存档在迁移前后各截一张同视口、同滚动位置的图，`piece` 的 `getBoundingClientRect()`、`transform`、`z-index`、贴纸 `left/top/width/height` 必须在 1px / 0.1° 内一致；新增字段不得出现在计算样式里。

---

## 2. 景深分类

### 2.1 三层定义

| 层 | 语义 | z 语义带 | 可进入的材质 | 尺寸档位 | 出血 / 裁切 | 单页上限（建议） |
| --- | --- | --- | --- | --- | --- | --- |
| `bg` 背景 | 纸面、天空、场景包、底纹 | 1–99（页面内） | 像素、纸绘、矢量、照片 | XL / 全出血 | 允许左右 -8%–108%、上 -10px；由 `.column` 横向裁切；`clip:"bleed"` | 2 |
| `mid` 中景 | 版块、正文、照片、信件、清单 | 100–999（现状 `100+i`，5170） | 像素、纸绘、矢量、照片 | S–XL | 默认不裁切；拖拽硬边界见 2.4；`clip:"box"` 仅媒体自选 | 12 |
| `fg` 前景 | 贴纸、胶带、题跋、前景人物、特效 | 1000–1999（贴纸容器固定 2000） | 像素、纸绘、矢量、照片 | S–L | 允许 -12%–112%；贴纸可任意拖出画布，由 `.column` 裁切 | 20 |

**硬上限**：单页 `elements` 总数 ≤32（建议值）。这是组合上限，不是每层上限的简单相加；超过时新元素拒绝创建并提示，旧存档超限**不裁剪**，只在加载时提示。

**跨容器层级说明**：`.weather-layer` 是 `.column` 之外的固定层，`z-index:150`（1254），而 `.column` 是 `z-index:100`（1017）；所以全屏天气当前覆盖页面内所有元素，包括贴纸容器 2000（局部 z 不能跨 stacking context）。这是现状，不要用 `fg` 去改写它。`.dock` 为 220（1146），`.shelf` 为 250（329），`.brand-home` 为 280（502），框选 `.rubber` 为 3000（322-324）；这些是 UI 层，不属于元素景深。

**当前实际值对照**：16 页中单页版块最多 6（`15` 页，2480-2502），贴纸最多 4（`y23`），单页元素最多 8。上述上限远高于现状，不会影响已有页面。

### 2.2 判定规则

1. 先看 `identity.layer` 是否显式给出。
2. 否则看类型注册表：`LIBRARY` / `STICKER_DEFS` / `LOCAL_STICKERS` / `CUSTOM_STICKERS` 的 `defaultLayer`。
3. 否则按 `kind`：`scene → bg`，`sticker/effect → fg`，其余 `mid`。
4. `draw.material` 独立判定，不由 layer 反推；像素贴纸可以放 `bg`，纸绘版块也可以放 `fg`。

### 2.3 尺寸档位

以 12 栏拼贴网格为基准（`unitPct = 100/12`，5100；`gut = 1.6`，5101）。基准宽 `1044px` 时：

| 档位 | 栏数 span | 宽度百分比 | 约合 px（1044 基准） | 典型用途 |
| --- | --- | --- | --- | --- |
| S | 3 | 23.4% | ≈244 | 小留白、竖排字、单张贴纸 |
| M | 4–5 | 31.7%–40.1% | ≈331–418 | 照片、清单、规划 |
| L | 6–7 | 48.4%–56.7% | ≈505–592 | 文字、信、时间线 |
| XL | 8–12 | 65.1%–98.4% | ≈679–1027 | 照片墙、整页留白、场景包 |

注意两个现状差异：
- `addBlock` 的宽度由 `LIBRARY.w` 折算并 `Math.min(8, …)`（5356），实际只能新增 3–5 栏；`spanFor`（5004-5024）可到 8 栏；页面种子数据最高到 12 栏（`30` 页的 `blank`，2778 附近）。
- 因此「尺寸档位」在 schema 里允许 3–12 栏，但新增入口在 phase 2 需要补一个直接选 span 的能力，否则 XL 只能来自默认页面或手工代码。这是已知能力缺口，不在本阶段实现。

### 2.4 出血与可裁切规则

| 规则 | 现状依据 | v1 约定 |
| --- | --- | --- |
| 横向裁切 | `.column { overflow-x:hidden }`（1017） | 超出视口左右的内容被裁切；不新增 `overflow`。 |
| 版块拖拽边界 | `minLeft = -max(0, w-80)`，`maxLeft = max(0, cw-80)`（5919-5921） | 保留；schema 的 `x` 可以存负值，但新编辑建议限制在「至少 80px 留在画布内」。 |
| 贴纸拖拽边界 | 贴纸 `pointermove` 无夹取（6186-6195） | 保留；`fg` 允许完全出画布，符合现有行为。 |
| 纵向生长 | `grow()` 按最大底边 +90 扩高（5787-5795） | 保留；底部出血表现为页面变长，不是裁切。 |
| 顶部上限 | 版块 `top >= -10`（5922），贴纸无限制 | `bg` 顶部可到 -10px；`fg` 可更负，但需 `clip:"bleed"`。 |
| 媒体裁切 | `.piece > .blk.sized` 多为 `overflow:auto`（1593-1598） | 默认 `clip:"none"`；只有显式 `clip:"box"` 才 `overflow:hidden` + `object-fit:cover`。 |
| 场景包 | 无现有实现 | `clip:"bleed"`，允许铺满 0–100%，横向可越界 8%。 |

### 2.5 单页数量上限的落地方式

- 计数单位：一个 `Element` 算 1；场景包内部层、人物部位、特效粒子都不单独计数。
- 校验时机：新建元素、粘贴、AI 生成、导入旧存档。旧存档只提示不裁剪。
- 计数口径：`bg` / `mid` / `fg` 各自 ≤2 / 12 / 20，且总数 ≤32。
- 贴纸实例与自定义贴纸实例都计入 `fg`；`CUSTOM_STICKERS` 库本身不限数量，但单页实例受限。
- 超限行为：新增入口 `toast` 提示，不抛异常；旧存档超限时保留全部元素，控制台 `warn`。

### 2.6 LIBRARY 12 种版块映射

`LIBRARY` 行 2797-2825；`sealed` 为缺失的第 13 项。

| `type` | 名称 | `w` | `addBlock` 折算 span | 默认层 | 默认材质 | 角色 |
| --- | --- | --- | --- | --- | --- | --- |
| `photo` | 照片 | 28 | 3 | mid | photo | 单张图像 |
| `wall` | 照片墙 | 38 | 5 | mid | photo | 多图组合 |
| `text` | 文字 | 34 | 4 | mid | paper | 正文 |
| `letter` | 信 | 38 | 5 | mid | paper | 书信 |
| `quote` | 引言 | 30 | 4 | mid | paper | 摘录 |
| `list` | 清单 | 28 | 3 | mid | paper | 列表 |
| `timeline` | 时间线 | 34 | 4 | mid | paper | 时间序列 |
| `note` | 此刻手记 | 34 | 4 | mid | paper | 手记 |
| `plan` | 规划 | 28 | 3 | mid | paper | 计划 |
| `blank` | 留白 | 22 | 3 | mid | paper | 空白/题字 |
| `vtext` | 竖排字 | 14 | 3（下限夹取） | mid | paper | 竖排短句 |
| `scroll` | 牛皮卷 | 30 | 4 | mid | paper | 竖排长文 |
| `sealed` | 封存（未注册） | — | 不可新增 | mid | paper | 封存信件；见 2.9 |

### 2.7 STICKER_DEFS 39 种贴纸映射

所有内置贴纸默认 `fg`，但 `draw.material` 不同；尺寸单位是贴纸自身的 CSS px（`STICKER_DEFS` 2828-2872）。

| `type` | 名称 | 尺寸 w×h | 动/静 | 默认层 | 材质 |
| --- | --- | --- | --- | --- | --- |
| `plum` | 梅花 | 236×176 | 动态 | fg | paper |
| `bamboo` | 竹 | 152×246 | 动态 | fg | paper |
| `snow` | 雪 | 204×204 | 动态 | fg | paper |
| `lantern` | 灯笼 | 220×340 | 静态 | fg | paper |
| `bottle` | 水瓶 | 96×235 | 静态 | fg | paper |
| `drink` | 饮料 | 136×188 | 静态 | fg | paper |
| `dish` | 一盘菜 | 200×124 | 静态 | fg | paper |
| `keyboard` | 键盘 | 250×98 | 静态 | fg | paper |
| `px-cam` | 像素相机 | 150×134 | 静态 | fg | pixel |
| `px-tea` | 像素茶 | 126×162 | 动态 | fg | pixel |
| `px-cat` | 像素猫 | 160×142 | 动态 | fg | pixel |
| `px-fire` | 像素篝火 | 126×144 | 动态 | fg | pixel |
| `px-willow` | 像素柳枝 | 150×202 | 静态 | fg | pixel |
| `px-plum` | 像素梅枝 | 190×158 | 动态 | fg | pixel |
| `px-lantern` | 像素夜灯 | 132×157 | 动态 | fg | pixel |
| `px-gate` | 像素月洞门 | 196×163 | 静态 | fg | pixel |
| `px-silh` | 像素剪影 | 190×190 | 动态 | fg | pixel |
| `px-person` | 像素小人 | 96×120 | 动态 | fg | pixel |
| `px-bird` | 像素小鸟 | 126×81 | 动态 | fg | pixel |
| `px-fish` | 像素鱼 | 144×81 | 动态 | fg | pixel |
| `px-mount` | 像素山 | 198×117 | 静态 | fg | pixel |
| `px-river` | 像素河 | 216×90 | 动态 | fg | pixel |
| `px-sea` | 像素海 | 234×99 | 动态 | fg | pixel |
| `px-dog` | 像素小狗 | 160×110 | 动态 | fg | pixel |
| `px-fly` | 像素蝴蝶 | 160×120 | 动态 | fg | pixel |
| `px-rabbit` | 像素兔子 | 140×140 | 静态 | fg | pixel |
| `px-isle` | 像素小岛 | 240×120 | 静态 | fg | pixel |
| `pp-tape` | 和纸胶带 | 230×62 | 静态 | fg | paper |
| `pp-crane` | 纸鹤 | 190×142 | 静态 | fg | paper |
| `pp-stamp` | 邮票 | 138×166 | 静态 | fg | paper |
| `pp-flower` | 压花 | 124×180 | 静态 | fg | paper |
| `pp-chime` | 风铃 | 112×206 | 动态 | fg | paper |
| `pp-boat` | 纸船 | 190×114 | 动态 | fg | paper |
| `cs-moon` | 弯月 | 170×170 | 静态 | fg | vector |
| `cs-kite` | 纸鸢 | 150×230 | 静态 | fg | vector |
| `cs-ginkgo` | 银杏叶 | 150×160 | 静态 | fg | vector |
| `cs-ink` | 墨痕 | 190×150 | 静态 | fg | vector |
| `cs-star` | 星芒 | 160×160 | 静态 | fg | vector |
| `cs-wave` | 水纹 | 236×110 | 静态 | fg | vector |

**计数核对**：8 种经典（`plum/bamboo/snow/lantern/bottle/drink/dish/keyboard`）+ 19 种 `px-*` + 6 种 `pp-*` + 6 种 `cs-*` = 39。

### 2.8 LOCAL_STICKERS 4 件映射

`LOCAL_STICKERS` 行 2904；实际只有 4 个条目（`bottle/drink/dish/keyboard`），但上一行注释写「九件」，注释已过时，建议 phase 2 顺手改成「四件」——这是纯注释修正，不影响逻辑。

| `type` | viewBox | 默认层 | 材质 | 说明 |
| --- | --- | --- | --- | --- |
| `bottle` | `0 0 90 220` | fg | paper | 局部静态 SVG，纸色/墨线固定，朱砂用 `currentColor` |
| `drink` | `0 0 130 180` | fg | paper | 同上 |
| `dish` | `0 0 210 130` | fg | paper | 同上 |
| `keyboard` | `0 0 280 110` | fg | paper | 同上 |

它们不是独立贴纸类型，而是 `STICKER_DEFS` 中同名类型的具体 SVG body。schema 里仍用 `identity.type = 'bottle'` 等，`draw.material='paper'`，`xform` 用贴纸 px。

### 2.9 CUSTOM_STICKERS（IndexedDB，运行时不限数量）

| 项 | 现状 |
| --- | --- |
| 数据库 | `yxq_custom_stickers`，版本 1（6362-6363） |
| Object store | `stickers`，`keyPath: 'id'`（6397-6401） |
| 记录 | `{id, name, w, h, blob, created}`（6540-6544） |
| 实例引用 | `identity.type = 'custom:<id>'`（6364、6374-6376） |
| 运行时解析 | `stickerDef(type)` 从 `CUSTOM_STICKERS` Map 取 `{name,w,h,url,custom:true}`（6378-6384） |
| 图像规格 | 长边归一到 256px（`CUSTOM_LONG_EDGE`），显示长边 200px（`CUSTOM_DISPLAY_EDGE`），输入 ≤4MB（6365-6367） |
| 数量 | 库本身不限；受 IndexedDB 配额与单页 `fg` 上限约束 |
| 缺失处理 | `mountStickers` 的 `keepType` 在自定义库读完且找不到记录时移除实例（6116-6123）；`refreshCustomStickers` 会提示（6434-6445） |

schema 映射：`kind:"sticker"`，`type:"custom:<id>"`，`layer:"fg"`，`draw.material:"photo"`（自定义贴纸是位图原图），`draw.fill.color` 被忽略（自定义贴纸不参与换色，6357）。`legacy.raw` 保存旧 `{type,x,y,w,h,rot,color,layer}`。

### 2.10 `sealed` 在数据层怎么处理

**现状证据**：

| 位置 | 事实 |
| --- | --- |
| `renderBlock`（4666-4672） | 有 `case 'sealed'`，能渲染 `.t-sealed`。 |
| `PEEK_COMP_TYPES`（4006） | 已收录 `sealed`，轮播/预览可用。 |
| `textLen`（4998） / `spanFor`（5014） | 有 `sealed` 分支。 |
| 页面默认数据 | `y19`（2664 附近）、`30`、`35` 共 3 页在用。 |
| `LIBRARY`（2797-2825） | **没有 `sealed` 条目**。 |
| `addBlock`（5348-5350） | `LIBRARY.find(x => x.type === type)` 找不到就 `return`，因此永远加不出来。 |

**结论**：`sealed` 是「可读、可渲染、可排版、可预览，但不可新增」的半注册类型。数据层必须继续把它当一等版块，不能因为工具箱没有按钮就丢弃。

**三种处理方案**：

| 方案 | 做法 | 影响 | 建议 |
| --- | --- | --- | --- |
| A. 加进 `LIBRARY` | 追加第 13 个 `{type:'sealed', name:'封存', desc:'写给以后', w:30, make:…}` | 工具箱自动多一个按钮（7529 的 `LIBRARY.map`），是可见 UI 变化 | 若产品确实要暴露，选它 |
| B. 隐藏注册表 | 新增 `EXTRA_BLOCKS = [...]`，`addBlock` 用 `LIBRARY.find(...) \|\| EXTRA_BLOCKS.find(...)`；`dockBodyHTML` 仍只遍历 `LIBRARY` | 不改变工具箱外观；`addBlock` 可新增；改动最小 | **推荐** |
| C. 明确只读 | schema 标记 `addable:false`，`addBlock` 继续拒绝，文档说明只能由默认页/导入产生 | 零改动，但「加不出来」成为正式规则 | 若产品不打算让用户新建封存信，选它 |

**schema 字段**：`identity.type="sealed"`，`content:{title,to,note}`，`layer:"mid"`，`draw.material:"paper"`。默认值用方案 A/B 的 `make`；不建议把 `sealed` 改成 `effect` 或 `scene`。

**不变式**：`renderBlock` 的每个 `case`、`PEEK_COMP_TYPES` 的每个类型、`spanFor`/`textLen` 的每个分支，都必须能在「`LIBRARY` ∪ `EXTRA_BLOCKS`」里找到注册项；否则就是下一个 `sealed`。phase 2 可加一条开发期断言（只在 `location.hostname` 为本地时执行），不进入生产路径。

---

## 3. 旧存档迁移方案

### 3.1 存储键总表

`index.html` 当前使用的 localStorage 键（含间接常量）：

| 键 | 结构 | 写入方 | 读取方 | 迁移动作 |
| --- | --- | --- | --- | --- |
| `yxq_collage_v2_<id>` | `{blocks:Block[], layout:Layout[], mode, baseWidth, stickers:Sticker[], weather?}` | `setState`（4849-4856）、`saveState`（4876-4889） | `getState`（4816-4847） | 继续作为回滚影子写；读取时升级为 v3。 |
| `yxq_collage_<id>` | `Layout[]`（更老，只有布局数组） | 已不再写 | `getState`（4827-4835） | 只读保留；无 v2 时用它 + 页面默认 blocks 构造。 |
| `yxq_undo_v4_<id>` | `string[]`，每项是 `JSON.stringify(state)` | `pushUndo`（4910-4917）、`historySave`（4902-4904） | `undoLayout`（4936-4949） | 新写 v5；v4 保留为 v2 影子快照。 |
| `yxq_redo_v4_<id>` | 同上 | `redoLayout`（4951-4964） | `redoLayout` | 同上。 |
| `yxq_light_v1` | `"auto"\|"day"\|"night"\|"custom"` | `saveLight`（6863-6870） | `loadLight`（6850-6861） | 结构不变；v3 不接管。 |
| `yxq_light_sched_v1` | `{sched:{dawn,day,dusk,night}, manual}` | `saveLight` | `loadLight` | 结构不变。 |
| `yxq_nightlamp_v1` | `"1"\|"0"` | `toggleNightlamp`（7134-7140） | `loadNightlamp`（7124-7128） | 结构不变；整站偏好，不属于页面元素。 |
| `yxq_photo_migrated` | `"1"` | `migratePhotos`（5519-5568） | 同左 | 一次性标记；phase 2 需要扩展覆盖页与 v3。 |
| `yxq_shelf_cfg_v1` | `{rows, units}` | `saveShelfCfg`（2229-2231） | `loadShelfCfg`（2219-2228） | 结构不变；走廊槽位重算读它。 |
| `jg_books_v1` | `Book[]`：`{id,name,title,slot:{u,r,c}}` | `saveLibrary`（2356-2360） | `loadLibrary`（2347-2355） | 结构不变；不是元素模型。 |
| `jg_pages_v1` | `Page[]`：`{id,book,label,year,now?,future?}` | `saveLibrary` | `loadLibrary` | 结构不变。 |
| `yxq_pages_yuanxing_v1` | `"1"` | `migratePages`（2320-2345） | 同左 | 一次性页面迁移标记。 |
| `yxq_peek_v2` | `{count,w,h,speed,dx,dy,pos,picks,kinds}` | `savePeekCfg`（4028-4030） | 初始化 IIFE（4007-4026） | 结构不变；轮播是只读消费者。 |
| `yxq_peek_v1` | 旧轮播配置 | 已不写 | 迁移兜底（4019-4023） | 只读保留。 |
| `yxq_schema_v1` | `"1"\|"legacy"` | 本文新增（phase 2） | 迁移适配器 | 回滚开关；见 3.7。 |

IndexedDB：

| 数据库 / store | 结构 | 引用方式 | 迁移动作 |
| --- | --- | --- | --- |
| `yxq-photos` v1 / `photos` | 外部键 → `data:image/...` 字符串（5427-5447） | 块内 `src = "idb:<key>"`（5468-5475） | 不改引用；缺失记录按占位图处理（5505-5510），不删元素。 |
| `yxq_custom_stickers` v1 / `stickers` | `keyPath:"id"`；记录 `{id,name,w,h,blob,created}`（6538-6545） | 实例 `type = "custom:<id>"` | 不改记录；v3 删除/清理时也必须扫 v3 元素。 |

### 3.2 v2 → v3 字段映射

| v2 字段 | v3 字段 | 转换 |
| --- | --- | --- |
| `blocks[i].type` | `identity.type` | 原值。 |
| `blocks[i]` 其余字段 | `identity.content` | 去掉 `type` 后浅拷贝；`span` / `rotate` 放 `legacy.raw`。 |
| `layout[i].l` | `xform.x` | 原值（百分比）。 |
| `layout[i].y` | `xform.y` | 原值（px）。 |
| `layout[i].w` | `xform.w` | 原值（百分比）。 |
| `layout[i].h` | `xform.h` | 原值；0 = 自动。 |
| `layout[i].rot` | `xform.rot` | 原值（度）。 |
| `layout[i].z` | `xform.z` | 原值（zIndex）。 |
| `stickers[i].type` | `identity.type` | 原值；`custom:<id>` 原样。 |
| `stickers[i].layer` | `identity.layer` | 缺省补 `fg`（现状 `page`）。 |
| `stickers[i].x/y/w/h` | `xform.x/y/w/h` | 原值（px）；`unit` 全 px。 |
| `stickers[i].rot` | `xform.rot` | 原值。 |
| `stickers[i].color` | `draw.fill.color` | 原值；`legacy.raw` 也留一份。 |
| `mode` | `mode` | 原值。 |
| `baseWidth` | `baseWidth` | 原值；缺失用 0。 |
| `weather` | `weather` | 原值；缺失用全关默认。 |
| `profile`（未写入） | `profile` | 缺失用 `null`。 |
| 无 | `identity.id` | `legacy:<pageId>:<index>`；首次写 v3 后可生成稳定新 id。 |
| 无 | `legacy.source/index/key/raw` | 由适配器填写。 |

**数组长度不一致**：以 `blocks` 为准；`layout[i]` 缺失时用页面默认布局（`getState` 4830-4835 的规则），并在 `legacy.note` 标记 `missing-layout`。`layout` 比 `blocks` 长时，多余布局项丢弃并记录 `orphan-layout`。

### 3.3 旧键 `yxq_collage_<id>` 映射

`getState` 只在没有有效 v2 时读取它（4827-4835）：

- 旧值是一个 `Layout[]`，按页面默认 `blocks` 的下标对齐。
- 映射规则：`{l:g.l, y:g.y, w: number?g.w:base[2], h:g.h||0, rot:g.rot, z:g.z}`。
- v3 迁移时，`legacy.source='old'`，`legacy.key='yxq_collage_<id>'`，`legacy.index=i`；`identity.content` 来自 `COLUMNS[id].blocks[i]`。
- 该键**只读保留**，不写回、不删除；即使 v3/v2 都已生成，也保留它作为最早来源证据。

### 3.4 撤销与恢复数组

现状：

- `UNDO_KEY = 'yxq_undo_v4_'`、`REDO_KEY = 'yxq_redo_v4_'`（4892-4893），`UNDO_MAX=20`（4894）。
- 每个元素是 `JSON.stringify(liveState(id))` 的字符串（4905-4907、4910-4917），即**双重 JSON 编码**：外层数组，内层字符串。
- `historySave` 只保留最后 20 个（4902-4904）。
- `restoreSnapshot` 直接 `JSON.parse(snap)` 并 `setState(id, activeState)`（4930-4934）。

迁移建议：

| 项 | 方案 |
| --- | --- |
| 新快照键 | `yxq_undo_v5_<id>` / `yxq_redo_v5_<id>`，存 v3 页面信封的 JSON 字符串。 |
| 旧键 | `yxq_undo_v4_` / `yxq_redo_v4_` 继续写 v2 投影快照，保留 20 条，供旧版本回滚。 |
| 读取顺序 | v5 优先；v5 不存在时读 v4，逐条 `JSON.parse` 后升级为 v3 内存态。 |
| 写入顺序 | 先 v5 后 v4；任一失败不回滚另一份（best-effort），并在内存标记 `historyShadowStale`。 |
| 回滚 | 旧版本只读 v4，仍能撤销/恢复；新版本回滚开关打开后也只读写 v4。 |
| 损坏条目 | 单条 `JSON.parse` 失败时跳过该条并继续，不使整个数组失效。 |
| 旧字段 | v4 快照中的 `blocks/layout/stickers/weather` 原样保留；升级只在内存进行，不重写 v4，除非用户执行新的撤销/恢复。 |

### 3.5 光线与夜灯

| 键 | 现状 | 迁移 |
| --- | --- | --- |
| `yxq_light_v1` | 模式字符串；`loadLight` 接受 `auto/day/night/custom`（6850-6861）。 | 不改；元素 `light.source='inherit'` 继续读 `LIGHTS.book`。 |
| `yxq_light_sched_v1` | `{sched:{dawn,day,dusk,night}, manual}`；`normalizeSched` 校验 0–1439 且递增（6805-6813）。 | 不改。 |
| `yxq_nightlamp_v1` | `"1"` / `"0"`；`body[data-nightlamp]` 驱动 CSS（7130-7132）。 | 不改；它是整站偏好，不写入页面元素。 |

**注意**：`LIGHTS.book` 里 `mode` 默认 `auto`，`manual` 默认 `720`，`sched` 默认 `{dawn:360,day:480,dusk:990,night:1110}`（6793-6798）。这些默认值必须保持，否则旧用户一打开就会换天色。

### 3.6 IndexedDB 照片与自定义贴纸

**照片**：

- DB `yxq-photos`，版本 1，store `photos`，无 `keyPath`（5427-5438）。
- 写入 `putPhoto(key, dataUrl)`（5441-5448）；读取 `getPhoto(key)`，内存缓存 `photoCache`（5425、5450-5461）。
- 块内只存 `idb:<key>`（5468-5475）；渲染前 `preloadPhotos` 批量读（5478-5496），`hydratePhotos` 回填（5498-5516）。
- 旧 `data:image` 通过 `migratePhotos` 搬到 IDB（5519-5568），但**只扫 8 个页 id**：`['5','10','15','18','22','25','30','35']`（5525）。`19/20/21/23/24/y19/y21/y23` 不在列表里，这是已存在的迁移缺口。
- 迁移规则：`src` 值允许 `idb:` / `data:image/` / `https:` / `http:`；未知协议静默置空并用 `PX` 占位（5422、5474），不抛错。缺失 IDB 记录保留 `idb:` 引用并显示 `data-missing` 提示（5505-5510），不删除元素。

**自定义贴纸**：

- 记录结构见 2.9；`loadCustomStickers` 全量 `getAll`（6448-6462）。
- 删除 `deleteCustomSticker` 会同时删库记录并清扫所有 `yxq_collage_v2_` 下的实例（6580-6599），但**只扫 v2 前缀**；v3 落地后必须同时扫 v3，否则会留下悬空 `custom:<id>`。
- 缺失记录：`mountStickers` 在 `customReady` 后移除实例（6116-6123），符合「静默丢弃而不是报错」。

### 3.7 读写双向兼容、版本探测与回滚开关

**键策略**：

| 键 | 角色 | 写 | 读 | 删除 |
| --- | --- | --- | --- | --- |
| `yxq_collage_v3_<id>` | 权威新格式 | 每次保存都写 | 优先读 | 不主动删 |
| `yxq_collage_v2_<id>` | 旧格式影子 | 每次保存投影写 | v3 缺失/损坏时读 | 不主动删 |
| `yxq_collage_<id>` | 最早布局 | 不写 | 最后兜底 | 不删 |

**读取算法**（伪代码）：

```text
readPage(id):
  1. rollback = localStorage['yxq_schema_v1'] === 'legacy' || url.searchParams.get('schema') === 'legacy'
  2. if rollback: return upgradeV2(readV2(id)) 或 upgradeOld(id) 或 defaults(id)
  3. raw3 = localStorage['yxq_collage_v3_' + id]
     if raw3 可解析 且 schema === 'yxq.page' 且 schemaVersion 是整数:
        if schemaVersion > 1: return readOnlyProjection(raw3)   // 不写回
        return normalizePage(raw3)
  4. raw2 = localStorage['yxq_collage_v2_' + id]
     if raw2 可解析 且 blocks/layout 都是数组: return upgradeV2(raw2)
  5. return upgradeOld(id) 或 defaults(id)
```

**写入算法**：

```text
writePage(id, doc):
  1. if rollback: writeV2(id, projectV2(doc)); return
  2. ok3 = tryWrite('yxq_collage_v3_' + id, JSON.stringify(doc))
  3. ok2 = tryWrite('yxq_collage_v2_' + id, JSON.stringify(projectV2(doc)))
  4. if !ok3 && !ok2: return false（调用方 toast，内存态保留）
  5. if !ok2: 在 doc 上标记 legacyShadowStale=true（仅内存/诊断，不写未知字段）
```

**版本探测**：

- 权威判据是 `schema === 'yxq.page' && Number.isInteger(schemaVersion)`。
- 只有 `elements` 没有 `schema` 的对象，不自动当 v1；按未知格式只读投影，避免误写。
- v2 判据是 `Array.isArray(blocks) && Array.isArray(layout)`，与 `getState` 4821 一致。
- 旧键判据是 `Array.isArray(parsed)`。
- JSON 解析失败：不删除原键，`console.warn` 一次，继续向下一层探测。

**回滚开关**：

| 方式 | 值 | 行为 |
| --- | --- | --- |
| localStorage | `yxq_schema_v1 = "legacy"` | 读 v2、写 v2；v3 保留但不再更新。 |
| URL | `?schema=legacy` | 仅本次会话回滚；优先级高于 localStorage。 |
| 默认 | 键不存在或 `"1"` | 读 v3 优先，写 v3 + v2 影子。 |

回滚开关**不自动翻转**。v3 写入失败只降级本次写入并提示，不偷偷把用户切到 legacy；是否切换由用户/开发决定。

**v2 影子的表达能力边界**：`projectV2` 只把 `kind:"block"` 投回 `blocks`、`kind:"sticker"` 投回 `stickers`，并保留 `mode/baseWidth/weather`。`character` / `textart` / `scene` / `effect` 这些新类型在旧 v2 结构里没有对应槽位，**不会写进 v2 影子**；因此回滚到旧版本时，这些新元素不可见，但 v3 权威数据仍完整保留。不要为了回滚把新类型硬塞成 `blank`，那会在旧版本里产生错误内容。若产品要求「新类型也能无损回滚」，需要单独的 v2 扩展协议，本阶段不做。

### 3.8 无损降级规则

| 情况 | 行为 |
| --- | --- |
| 未知字段 | 不进入正式 schema，渲染器不读取（等效静默丢弃）；为回滚保留在 `legacy.raw`，写 v2 时原样透传；不报错。 |
| 未知元素类型 | 保留元素与 `xform`，`renderBlock` 返回空（现状 default 4700-4701），不抛错；`legacy.note='unknown-type'`。 |
| 未知 `src` 协议 | 将 `src` 置空，渲染用 `PX` 占位；不发起请求、不抛错。 |
| 缺失 IDB 照片 | 保留 `idb:<key>`，显示占位与 `data-missing`；不删元素。 |
| 缺失自定义贴纸 | `mountStickers` 移除实例；不报错。 |
| `schemaVersion` 更高 | 只读投影已知字段；不写回 v3；提示「数据来自更高版本」。 |
| 旧字段 `span/rotate/tape/portrait` | 原样保留在 `legacy.raw` 与 v2 投影；`span` 不参与渲染，`rotate` 当前也未被 `renderBlock` 使用（4598-4604 只用 `portrait` / `tape`）。 |
| 数组越界/空洞 | 以 blocks 为准补默认布局；孤儿 layout 丢弃并记录。 |
| localStorage 配额满 | `setState` 现状返回 `false`（4853-4855）但调用方多未检查；phase 2 在写入口统一 `toast`，不丢内存态。 |
| 已下线贴纸 | `purgeRetiredStickers` 只清 `glasses`（4859-4874），且只扫 v2；phase 2 需同时扫 v3。 |

### 3.9 迁移相关风险清单

| 风险 | 位置 | 影响 | 建议 |
| --- | --- | --- | --- |
| `sealed` 不可新增 | `LIBRARY` 2797-2825、`addBlock` 5348-5350 | 用户无法新建封存信；数据仍可读 | 按 2.9 选方案 B。 |
| 照片迁移只覆盖 8 页 | `migratePhotos` 5525 | `19/20/21/23/24/y19/y21/y23` 的 `data:image` 可能继续占 localStorage | phase 2 把页面列表改为 `Object.keys(COLUMNS)`，并同时扫 v3。 |
| `LOCAL_STICKERS` 注释写「九件」 | 2903 | 误导维护者 | 改成「四件」，零逻辑改动。 |
| `UNDO_MAX` 与双重编码 | 4894、4905-4907 | 快照体积约为 state 两倍；20 条可能撑爆配额 | v5 可考虑直接存对象数组；本阶段只记录。 |
| `setState` 失败被忽略 | 4849-4856，调用方多处 | 配额满时用户以为保存成功 | 写入口统一返回值检查 + toast。 |
| `purgeRetiredStickers` 只扫 v2 | 4864 | v3 中旧贴纸残留 | 同步扫 v3。 |
| `deleteCustomSticker` 只扫 v2 | 6584 | v3 中悬空 `custom:<id>` | 同步扫 v3。 |
| `getState` 不校验字段 | 4816-4847 | 脏数据可直接进渲染 | v3 `normalizePage` 做白名单 + 默认值；不改旧函数行为。 |
| 拖拽抬升 z 无上限 | `topZ` 从 100 起，`++topZ`（5785、5901） | 多次拖拽后版块 z 可能越过 1000 进入 `fg` 语义带；贴纸容器 2000 仍在其上，但层带语义会被破坏 | phase 2 在保存时按「层带内重新编号」归一化，保持相对顺序。 |
| `PEEK_KEY` 读旧配置 | 3996-4026 | 与元素 schema 无关，但会读 `getState` | 保持只读消费；v3 落地后确认 `peekItems` 仍可用。 |

### 3.10 可执行的迁移验证配方

#### 样本集

| 样本 | 构造方式 | 目的 |
| --- | --- | --- |
| A 干净默认 | 清空站点 localStorage + IndexedDB，打开 16 页 | 默认页面与自动排版无回归。 |
| B 完整 v2 | 在 `5` 页放 6 个版块、4 张贴纸，手动拖动/旋转/缩放后保存；`weather` 开 3 项 | 主迁移路径、z/rot/px/percent 保持。 |
| C 只有旧键 | 删除 `yxq_collage_v2_5`，写入 `yxq_collage_5 = JSON.stringify([{l:-3,y:12,w:44,h:0,rot:2.5,z:100}, …])` | `upgradeOld` 路径与负坐标。 |
| D 照片 data URL | 在 `photo.src` 写一个 `data:image/png;base64,...`，删除 `yxq_photo_migrated` | 照片迁移与占位。 |
| E 未知/未来 | 写一个 v3 文档，含 `schemaVersion:2`、未知 `type`、未知字段 `foo`、`src:"weird://x"` | 只读降级、未知静默、不写回。 |
| F 撤销栈 | 先做 3 次编辑，再手动写入一条损坏的 v4 快照 | 单条损坏跳过，其余可撤销。 |
| G 自定义贴纸 | 上传 2 张 PNG，贴到 2 页；再删除 1 张库记录 | 缺失记录清理、v2/v3 同步。 |
| H CSS 回退 | 阻断 `vendor/three.module.js` 与全部 CDN，打开首页 | CSS 书架仍可用；工作台/待开发板按 4.6 的补丁显示。 |

#### 打开后比对

1. **零异常**：Console 无未捕获错误；允许一次 `console.warn`（未知字段/未来版本）。
2. **几何一致**：对每个 `.piece` 记录 `{left, top, width, height, transform, zIndex}`；迁移前后差异 ≤1px / ≤0.1°。
3. **贴纸一致**：每个 `.sticker` 的 `{left, top, width, height, transform, color}` 完全一致。
4. **数据投影一致**：`projectV2(readV3(sample))` 的 `blocks/layout/stickers/mode/baseWidth/weather` 与原始 v2 深比较相等（忽略新增诊断字段）。
5. **键状态**：写一次后 `yxq_collage_v3_<id>` 存在，`yxq_collage_v2_<id>` 仍存在且内容为旧形状，`yxq_collage_<id>` 未被删除。
6. **回滚**：设置 `localStorage['yxq_schema_v1']='legacy'` 后刷新，页面仍能打开、编辑、保存；`v3` 不再变化。
7. **撤销**：连续撤销/恢复 5 次，DOM 与第 2 步的快照一致；`v5` 与 `v4` 数组长度都 ≤20。
8. **照片**：D 样本中 `data:image` 被搬到 `yxq-photos`，块内变为 `idb:`；删除 IDB 记录后显示占位、不报错。
9. **自定义贴纸**：G 样本删除库记录后，两页的对应实例都被清理，无悬空引用。

#### 控制台小工具（只读，不写数据）

```js
// 在页面控制台执行；用于记录当前页面的几何基线
(() => {
  const pick = el => {
    const cs = getComputedStyle(el);
    return {
      cls: el.className,
      left: el.style.left, top: el.style.top,
      width: el.style.width, height: el.style.height,
      transform: cs.transform, z: cs.zIndex,
      color: cs.color
    };
  };
  return {
    pieces: [...document.querySelectorAll('.collage .piece')].map(pick),
    stickers: [...document.querySelectorAll('.collage .sticker-layer .sticker')].map(pick),
    keys: Object.keys(localStorage).filter(k => k.indexOf('yxq_collage') === 0)
  };
})()
```

迁移前后各存一份 JSON，做字段级 diff。注意：该脚本只读，不会触发保存。

---

## 4. 走廊槽位规则

### 4.1 现状

| 项 | 位置 | 值 / 行为 |
| --- | --- | --- |
| 书架中心 | 7965 | `SHELF_X = -4.2` |
| 工作台中心 | 7965、8359 | 初值 `1.9`；`layoutUnits` 重算为 `lastX + boardW/2 + 4.9` |
| 待开发中心 | 7965、8360 | 初值 `[6.6, 10.4]`；重算为 `[WORKBENCH_X+4.7, WORKBENCH_X+8.5]` |
| 槽位宽 | 7960-7961 | `SLOT_W=0.5`，`ROW_H=1.9`，`BOOK_W=0.38`，`boardW = SHELF_COLS*0.5+0.5 = 6.5` |
| 架间距 | 7962 | `UNIT_GAP=1.3` |
| 右边界 | 7971、8361 | `RIGHT_EDGE = TODO_X[last] + 2.8` |
| 左边界 | 7973、8732 | 初值 `SHELF_X - boardW/2 - 18`；`resize` 重算 `SHELF_X - boardW/2 - 2*hw - 1.2` |
| 狐狸范围 | 8222、8738 | `FOX_MIN = LEFT_EDGE + 1.9`（初值）→ `NEST_X + OUT_X + FOX_HALF`；`FOX_MAX = RIGHT_EDGE - 2.6` |
| 镜头夹取 | 8895-8902 | `minCam = LEFT_EDGE + hw`，`maxCam = RIGHT_EDGE - hw`，狐狸 x 再夹一次 |

`layoutUnits()`（8355-8370）的顺序是：算 `lastX` → 更新 `topY/SIGN_Y` → 更新 `WORKBENCH_X`/`TODO_X`/`RIGHT_EDGE` → 平移 `wbGroup`/`todoGroup`/`libGroup` → `buildShelves()` → `sync()` → `resize()`。

### 4.2 槽位注册表

用统一公式复现现有常量：

```text
right(prev) = prev.center + prev.width / 2
center(next) = right(prev) + next.gapBefore + next.width / 2
```

等价于 `x = prevRight + gapBefore + width / 2`。现有数值恰好满足：

- 工作台：从书架右缘到工作台左缘的净空 `gapBefore = 3.65`，`width = 2.5`（桌面 Box 宽）；中心距为 `3.65 + 2.5/2 = 4.9`。
- 待开发：`gapBefore = 1.1`，`width = 2.7`（外框宽）。
- 工作台到第一块待开发：`2.5/2 + 2.1 + 2.7/2 = 1.25+2.1+1.35 = 4.7`，与 `TODO_X[0]-WORKBENCH_X` 一致。
- 待开发之间：`2.7/2 + 1.1 + 2.7/2 = 3.8`，与 `10.4-6.6` 一致。

| 顺序 | id | 中心 x | 足迹宽 | `gapBefore`（净空） | 构建 / 备注 |
| --- | --- | --- | --- | --- | --- |
| 0 | `shelf` | `SHELF_X + u*(boardW+UNIT_GAP)` | `boardW=6.5` | — | `buildShelves()` 按 `SHELF_UNITS` 循环；书架不是一个可插入模块。 |
| 1 | `workbench` | `lastShelfRight + 3.65 + 1.25`（即 `lastShelfRight + 4.9`） | `2.5` | `3.65` | `wbGroup`，基准 `BASE_WB_X=1.9`；招牌宽 3.5，视觉溢出但碰撞用 2.5。 |
| 2 | `module.element-library` | `prevRight + 2.1 + w/2` | 建议 `2.8` | `2.1` | 后续新模块；插在 `todoGroup` 左侧。 |
| 3 | `module.audio-track` | `prevRight + 2.1 + w/2` | 建议 `3.0` | `2.1` | 音轨显示器；只读可视化，不承载元素层。 |
| … | `module.*` | `prevRight + 2.1 + w/2` | 由注册项声明 | `2.1` | 新模块只能插入 `todo.1` 之前。 |
| 倒数第二 | `todo.1` | `prevRight + 2.1 + 1.35` | `2.7` | `2.1` | `todoGroup` 第一块。 |
| 最后 | `todo.2` | `prevRight + 1.1 + 1.35` | `2.7` | `1.1` | `todoGroup` 第二块；`RIGHT_EDGE = center + 2.8`。 |

**注册项签名**：

```ts
type CorridorSlot = {
  id: string;                 // 唯一；todo.1/todo.2 固定
  width: number;              // 足迹宽，用于递推
  gapBefore: number;          // 从上一个槽位右缘到本槽位左缘的净空
  baseX: number;              // 组内网格的基准中心
  build(): THREE.Group;       // 只建一次；组内坐标以 baseX 为原点
  sync?(group: THREE.Group, x: number): void; // 可选：位置/文案更新
};

function slotCenter(prevRight: number, gapBefore: number, width: number): number {
  return prevRight + gapBefore + width / 2;
}

function layoutCorridor(slots: CorridorSlot[]): {
  centers: Record<string, number>;
  rightEdge: number;
};
```

`layoutUnits()` 应改为：先按注册表算出 `centers`，再对每个组执行 `group.position.x = centers[id] - baseX`；最后 `RIGHT_EDGE = centers['todo.2'] + 2.8`。

### 4.3 不变式

| 编号 | 不变式 |
| --- | --- |
| I1 | 注册表顺序固定；最后两个必须是 `todo.1`、`todo.2`。 |
| I2 | 任何新模块必须插在 `todo.1` 之前，不允许插到待开发板右侧。 |
| I3 | `TODO_X` 必须是递推结果，不能继续写死 `[WORKBENCH_X+4.7, WORKBENCH_X+8.5]`。 |
| I4 | `RIGHT_EDGE = TODO_X[last] + 2.8`，不能用模块右边界代替。 |
| I5 | `FOX_MAX = RIGHT_EDGE - 2.6`，且在 `RIGHT_EDGE` 变化后必须重算。 |
| I6 | 镜头 `maxCam = RIGHT_EDGE - hw`，`minCam = LEFT_EDGE + hw`；`minCam > maxCam` 时用 `midX`（现状 8898）。 |
| I7 | `LEFT_EDGE`、`NEST_X`、`FOX_MIN` 由 `resize()` 按 `halfW` 重算；不得持久化。 |
| I8 | 新模块只改走廊 3D 组与注册表；不得把 three.js 引入元素层，不得改 `vendor/three.module.js`。 |

### 4.4 `RIGHT_EDGE`、狐狸活动范围与镜头夹取的联动

现状有一个**必须记录**的联动缺口：

- `FOX_MAX` 只在 8222 初始化一次：`let FOX_MAX = RIGHT_EDGE - 2.6`。
- `layoutUnits()`（8355-8370）更新了 `RIGHT_EDGE`，但**没有更新 `FOX_MAX`**。
- `resize()`（8716-8748）更新了 `LEFT_EDGE`/`NEST_X`/`FOX_MIN`，也没有更新 `FOX_MAX`。
- 镜头每帧读 `RIGHT_EDGE`（8897），所以镜头能往右走，狐狸却在旧位置停住。

用当前常量算出的数值：

| 书架架数 | `lastX` | `WORKBENCH_X` | `TODO_X` | `RIGHT_EDGE` | 应有 `FOX_MAX` | 实际 `FOX_MAX` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | -4.2 | 3.95 | [8.65, 12.45] | 15.25 | 12.65 | 10.60 |
| 2 | 3.6 | 11.75 | [16.45, 20.25] | 23.05 | 20.45 | 10.60 |
| 3 | 11.4 | 19.55 | [24.25, 28.05] | 30.85 | 28.25 | 10.60 |

结论：架数 >0 时狐狸都走不到新的右端；架数越多偏差越大。phase 2 的最小修复是：

1. 在 `layoutUnits()` 末尾、`resize()` 之前或之后加 `FOX_MAX = RIGHT_EDGE - 2.6;`。
2. 在 `resize()` 里也重算一次（因为 `RIGHT_EDGE` 可能在外部变化）。
3. 不改变 `FOX_MIN` 的现有逻辑；它已经依赖 `NEST_X`。
4. 验证：把 `SHELF_UNITS` 设为 1/2/3，分别按右方向键走到最右，狐狸应停在最后一个待开发板右侧 2.6 处，镜头不越界。

### 4.5 新模块插入约束（元素库、音轨显示器）

**元素库（`module.element-library`）**：

- 位置：工作台右侧、`todo.1` 左侧；建议足迹 2.8，`gapBefore 2.1`。
- 视觉：一块立牌/抽屉柜，招牌可写「元素库」；招牌宽可以大于 2.8，但碰撞与递推用 2.8。
- 交互：点击打开现有 dock 面板或新面板；面板 z 参考 `.dock` 220（1146），不放进 3D 场景。
- 数据：元素库只是入口，不改变元素 schema；新增元素仍写 PageDoc。

**音轨显示器（`module.audio-track`）**：

- 位置：元素库右侧、`todo.1` 左侧；建议足迹 3.0，`gapBefore 2.1`。
- 视觉：一条横向音轨/频谱板；只读展示，不成为第二套时间系统。
- 数据：只读 `composite.anim.audioRef` / `identity.effect.audioRef`；不存音频二进制。
- 若未来要驱动动画，必须复用现有 `performance.now()` 帧循环或音频元素，不新增 `setInterval` 时间源。

**通用约束**：

1. 先加注册项，再加 `Group`；组内网格以 `baseX` 为原点，`layoutUnits` 只改 `group.position.x`，不逐帧重建。
2. 所有新模块的 `baseX` 必须与 `BASE_WB_X`/`BASE_TODO_X` 同一种坐标习惯：组内坐标 + 组位移。
3. 不得改变 `SHELF_X`；书架仍是最左锚点。
4. 不得改变 `FOX_Z`、`WALL_L/R`、地板/墙面尺寸；它们与槽位无关。
5. 新增模块后，`TODO_X`、`RIGHT_EDGE`、`FOX_MAX`、镜头 `maxCam` 必须按 I3–I6 重算。
6. 只在 3D 走廊内加；CSS 回退按 4.6 补静态卡片，不复制交互逻辑。

### 4.6 CSS 回退书架缺工作台与待开发板

**现状**：

- HTML 的 `.shelf-scene` 只有 `#shelfProps`（灯笼）与 `#shelfRows`（书）（1870-1876）。
- `renderShelfCSS()` 只生成 `.shelf-row` + `.shelf-board`（7878-7901）。
- 工作台、两块「待开发」只在 `initShelf3D()` 里创建（8083-8143）。因此 three.js 全部 CDN 失败时，CSS 书架只有书，没有工作台和待开发板。

**最小补法（phase 2）**：

1. 在 `#shelfRows` 之后加一个静态容器：

```html
<div class="shelf-extras" id="shelfExtras" aria-hidden="true">
  <div class="shelf-extra workbench"><b>贴纸工作台</b><span>工具箱里取贴纸</span></div>
  <div class="shelf-extra todo"><b>待开发</b><span>第 1 号展位</span></div>
  <div class="shelf-extra todo"><b>待开发</b><span>第 2 号展位</span></div>
</div>
```

2. CSS 只在非 3D 时显示：

```css
.shelf-extras{display:flex;gap:clamp(18px,2.4vw,40px);margin-top:44px;padding:0 8px}
.shelf.gl .shelf-extras{display:none}
.shelf.booting .shelf-extras{visibility:hidden}
```

3. 不复制 3D 的招牌画布；用现有 `.shelf-btn` / `.shelf-board` 的视觉语言即可。
4. 工作台卡片只做视觉占位，真实贴纸入口仍是 dock；待开发卡片只读。
5. 验证：断网/阻断 three 后刷新，首页仍能看到「书架 + 工作台 + 两块待开发」；开启 3D 后 `.shelf-extras` 不显示，避免重影。
6. 回滚：删除新增 HTML/CSS 即可，不影响 3D 路径。

---

## 5. 与线稿规范的接口

### 5.1 现状核对

截至本版本，`index.html` 中**没有任何** `--lj-*`、`--rim-*`、`--shade-*` 定义（全文检索无匹配）。因此：

- 本文只保留映射位，不替视觉设计师决定具体美术参数。
- 在 token 落地前，schema 的这些字段全部为 `null` / 关闭；老元素不受影响。
- token 落地后，优先级固定为：元素显式值 > CSS 自定义属性 > 注册表默认 > 当前硬编码。

### 5.2 token → schema 字段映射

| 设计 token | schema 字段 | 单位 / 语义 | token 缺失时的行为 |
| --- | --- | --- | --- |
| `--lj-w-main: 2.2px` | `draw.line.mainWidth` | px，主线宽 | 保持现有 SVG 的显式 `stroke-width`，不统一改写。 |
| `--lj-w-inner: 1.1px` | `draw.line.innerWidth` | px，内线/细节线 | 同上。 |
| `--lj-gap: 3px` | `draw.line.gap` | px，线与色块的错位间距 | 保持现有错位量。 |
| `--lj-jitter: 0.6px` | `draw.line.jitter` | px，手抖幅度 | 保持现有路径。 |
| `--lj-hatch-gap: 4px` | `draw.line.hatchGap` | px，排线间距 | 保持现有排线。 |
| `--rim-*`（设计师定稿） | `draw.rim.color / width / strength` | 轮廓光颜色、宽度、强度 | `rim.enabled=false`，不绘制。 |
| `--shade-*`（设计师定稿） | `draw.shade.color / opacity / blur / dx / dy` | 暗部颜色、透明度、模糊、偏移 | `shade.enabled=false`，不绘制。 |
| `--emissive-*`（预留） | `draw.emissive.color / intensity / radius` | 自发光颜色、强度、半径 | `emissive.enabled=false`，不绘制。 |
| `--textart-*`（预留） | `draw.textart.font / weight / tracking / lineHeight` | 艺术字排版 | `textart=null`，沿用现有字体。 |

**注意**：`--rim-*` / `--shade-*` 的具体后缀（如 `--rim-color`、`--rim-width`、`--shade-opacity`）以视觉设计师定稿为准；schema 只约定语义槽位。不要把颜色值、模糊半径写死在 JS 里。

### 5.3 阴影方向必须从 `PAPER_KEYS` 推导

**现有数据**：

- `PAPER_KEYS`（6899-6906）是手账页纸面的关键帧，每帧 8 个通道：`[分钟, 顶部RGB, 中部RGB, 底部RGB, 光色RGB, 光强, 光位x%, 光位y%]`。
- `SKY_KEYS`（6880-6895）是走廊天色的关键帧，同样是 8 通道，但帧数不同：**`SKY_KEYS` 13 帧，`PAPER_KEYS` 6 帧**。不要把「13 帧」套到两张表上。
- `paperBackground(min)`（6957-6975）已经插值出 `gx/gy/ga/glow`，但只把它们写进 `radial-gradient`；元素层没有拿到方向信息。
- `applyBookLight()`（6984-7001）只设置 `body[data-light]`、`#stage` 与 `.column` 的背景；没有设置任何方向变量。

**推导规则**（phase 3 实现，本阶段只定义）：

```text
paper = interpolate(PAPER_KEYS, skyMinute(min, sched))
// paper = {top, mid, bot, glow, alpha, x, y}
dx = 50 - paper.x
dy = 50 - paper.y
len = hypot(dx, dy) || 1
dirX = dx / len
dirY = dy / len
shadeAngle = atan2(dirY, dirX) * 180 / PI
shadeAlpha = paper.alpha
```

- 光源在 `(paper.x, paper.y)`，阴影方向指向页面中心的反方向；`dx/dy` 的符号由光位决定。
- 只推导**方向、强弱、色相**，不推导具体美术参数；`draw.shade.dx/dy` 仍可被设计师/元素显式覆盖。
- 渲染时把结果写到 `.column` 的 CSS 自定义属性，例如 `--paper-light-x`、`--paper-light-y`、`--shade-angle`、`--shade-alpha`；元素通过 `var()` 消费。具体属性名由视觉设计师定稿。
- 复用 `applyBookLight` 的调用点：初始化 10198、光线模式变化 7013、每分钟 10207。**不新增 timer**，不监听鼠标，不改 `PAPER_KEYS` 帧。
- 走廊 3D 的 `AmbientLight` / `DirectionalLight`（7953-7957）保持固定，不参与页面元素阴影；3D 只服务走廊。

**验收**：在 06:00、12:00、18:30 三个时间点，页面元素的阴影方向应分别呈现「左上/上方/右下」的连续变化；背景 gradient 不变；没有新的 `setInterval`。

### 5.4 边界

- 不替设计师决定 `--lj-*` 的数值、颜色、字体；只保证字段能接住。
- 不把 token 值复制进 `STICKER_DEFS` / `LIBRARY`；token 是 CSS 层单一来源。
- 不在 `vendor/three.module.js` 里加任何线稿逻辑。
- `textart` 是新增能力；现有 `vtext` / `scroll` 不改样式、不改字体栈。
- 像素贴纸的 `image-rendering: pixelated` 属于现有 CSS，不由 `draw.line` 接管。

### 5.5 需要视觉设计师最终拍板的内容

1. `--rim-*` / `--shade-*` / `--emissive-*` / `--textart-*` 的完整后缀与默认值。
2. 线稿 token 的作用域：`:root` 全局，还是 `.column` / 单元素覆盖。
3. 阴影方向变量是「页面级统一」还是「按元素中心分别计算」；本文建议先页面级，保证最小差异。
4. 像素/纸绘/矢量三种材质对 `--lj-*` 的继承规则。
5. 艺术字预设清单与字体回退栈。

---

## 6. 改动点清单（影响范围 / 验证 / 回滚）

> 本阶段只执行 D0。D1–D9 是后续阶段的建议，不在本轮落地。

| ID | 阶段 | 改动 | 位置 | 影响范围 | 验证方式 | 回滚方式 |
| --- | --- | --- | --- | --- | --- | --- |
| D0 | 本阶段 | 新增本文档 | `docs/protocol/element-model.md` | 无运行时影响 | 文件存在、内容与本轮六块要求逐条对应 | 删除文件即可 |
| D1 | phase 2 | 新增 v3 适配器：`readPage/writePage/projectV2/upgradeV2/upgradeOld/normalizePage` | 在 `getState`/`setState` 附近新增函数，不改旧函数签名 | 所有页面读写；旧键保持 | 3.10 样本 A–H；投影深比较；回滚开关 | 删除新函数，`getState/setState` 回到 v2 路径；v2 影子仍在 |
| D2 | phase 2 | v3 + v2 双写、`yxq_schema_v1` 回滚开关 | `setState` 调用点、初始化读取 | 存储体积约 +1 份；配额风险 | 写后检查三键；`?schema=legacy` 刷新可编辑 | 关闭开关即回 v2；删除 v3 键不影响旧数据 |
| D3 | phase 2 | `sealed` 隐藏注册 | `LIBRARY` 后新增 `EXTRA_BLOCKS`；`addBlock` 的 `find` 改为联合查找（5349） | 工具箱外观不变；封存信可新增 | 打开任意页，工具箱无第 13 按钮；能新增 `sealed` | 删除 `EXTRA_BLOCKS` 与联合查找，恢复只读 |
| D4 | phase 2 | 景深层与上限校验 | 新元素入口、`addBlock`、`addSticker`、导入路径 | 新建元素数量/层级；旧存档不裁剪 | 2.5 的 caps；旧页 y23 仍 4 贴纸 | 关闭校验开关（默认只提示） |
| D5 | phase 2 | 走廊槽位注册表 + `FOX_MAX` 重算 | `initShelf3D` 7965-7971、8355-8370、8222、8716-8748 | 走廊布局、狐狸、镜头；元素层不变 | 4.4 的 1/2/3 架数表；新增模块不重叠 | 恢复 `TODO_X` 常量与旧 `layoutUnits`；删除注册表 |
| D6 | phase 2 | CSS 回退补工作台/待开发板 | HTML 1875 后、CSS 328-495 | 仅无 WebGL 时的视觉；3D 路径隐藏 | 阻断 three 后首页可见三块；开启 3D 无重影 | 删除 `.shelf-extras` HTML/CSS |
| D7 | phase 3 | 线稿 token 接入 `draw.line/rim/shade/emissive/textart` | 渲染器与 CSS 变量层 | 新元素样式；旧元素 `null` 不变 | 旧存档截图 diff；token 缺失走旧硬编码 | 移除 token 消费，保留 `null` 默认 |
| D8 | phase 3 | 阴影方向从 `PAPER_KEYS` 推导 | `paperBackground`/`applyBookLight` 6984-7001 | 页面元素阴影；不新增 timer | 06:00/12:00/18:30 方向连续；背景无变化 | 删除 CSS 变量设置，`enabled:false` 保持关闭 |
| D9 | phase 2 | 迁移清理同步 v3 | `purgeRetiredStickers` 4859、`deleteCustomSticker` 6568、`migratePhotos` 5519 | 旧贴纸/自定义贴纸/照片清理 | G 样本；v3 无悬空引用 | 恢复只扫 v2 的旧逻辑 |

**最小差异纪律**：

- 不重排 `index.html`，不跑格式化，不批量改引号/缩进。
- 新函数插在相关函数附近，命名以 `page` / `element` 为前缀，避免污染现有全局。
- 不新增构建步骤、不新增 `package.json`、不改 `vendor/`、不改 `发帖内容.md`；不新建 `screenshots/`、`shots/`、`*.log` 入库文件。
- 每次只落一个 D 项；完成一项先让用户测试确认，再进入下一项。

---

---

## 附录 A：16 页现状盘点

| 页面 id | 版块数 | 贴纸数 | 类型 | 是否含 `sealed` |
| --- | --- | --- | --- | --- |
| `5` | 4 | 0 | photo,text,quote,blank | 否 |
| `10` | 5 | 0 | quote,photo,text,list,blank | 否 |
| `15` | 6 | 0 | letter,wall,text,list,quote,photo | 否 |
| `18` | 4 | 0 | text,photo,quote,list | 否 |
| `19` | 4 | 3 | timeline,photo,text,quote | 否 |
| `20` | 4 | 3 | photo,text,wall,list | 否 |
| `21` | 4 | 3 | letter,note,text,blank | 否 |
| `22` | 4 | 0 | timeline,photo,text,quote | 否 |
| `23` | 4 | 3 | list,photo,text,quote | 否 |
| `24` | 4 | 3 | photo,vtext,timeline,quote | 否 |
| `25` | 5 | 0 | note,text,quote,photo,blank | 否 |
| `30` | 3 | 0 | plan,sealed,blank | 是 |
| `35` | 4 | 0 | sealed,plan,quote,blank | 是 |
| `y19` | 4 | 3 | note,photo,text,sealed | 是 |
| `y21` | 4 | 3 | timeline,plan,quote,blank | 否 |
| `y23` | 4 | 4 | wall,list,letter,quote | 否 |

最大单页版块 6（`15`），最大贴纸 4（`y23`），最大合计 8。`sealed` 共 3 页（`30`、`35`、`y19`）。

## 附录 B：本文引用位置速查

| 主题 | `index.html` 行号 |
| --- | --- |
| `LIBRARY` | 2797-2825 |
| `STICKER_DEFS` | 2828-2872 |
| `LOCAL_STICKERS` | 2904 |
| `COLUMNS` | 2439-2794 |
| `renderBlock` | 4582-4703 |
| `sealed` 渲染 | 4666-4672 |
| `PEEK_COMP_TYPES` | 4006 |
| `getState` | 4816-4847 |
| `setState` | 4849-4856 |
| `saveState` | 4876-4889 |
| `pushUndo` / `undoLayout` / `redoLayout` | 4910-4917 / 4936-4949 / 4951-4964 |
| `UNDO_KEY` / `REDO_KEY` / `UNDO_MAX` | 4892-4894 |
| `addBlock` | 5348-5394 |
| `spanFor` | 5004-5024 |
| `applyAuto` z | 5170 |
| `mountStickers` | 6101-6279 |
| `addSticker` | 6292-6332 |
| `CUSTOM_STICKERS` / DB | 6360-6462 |
| `deleteCustomSticker` | 6568-6607 |
| `LIGHT_KEY` / `LIGHTS` | 6786-6798 |
| `SKY_KEYS` / `PAPER_KEYS` | 6880-6895 / 6899-6906 |
| `applyBookLight` | 6984-7001 |
| `saveWeather` / 天气 | 7110-7121 |
| `NIGHTLAMP_KEY` | 6788、7124-7140 |
| `yxq-photos` / `idb:` | 5427-5475 |
| `migratePhotos` | 5519-5568 |
| `BOOKS_KEY` / `PAGES_KEY` | 2209-2210 |
| `SHELF_X` / `WORKBENCH_X` / `TODO_X` | 7965 |
| `RIGHT_EDGE` | 7971、8361 |
| 工作台 / 待开发构建 | 8083-8143 |
| `FOX_MIN` / `FOX_MAX` | 8222、8738 |
| `layoutUnits` | 8355-8370 |
| `resize`（左边界/窝） | 8716-8748 |
| 镜头夹取 | 8895-8902 |
| CSS 回退书架 HTML | 1863-1890 |
| `renderShelfCSS` | 7878-7901 |
| `.column` / `.sticker-layer` / `.weather-layer` / `.dock` | 1017 / 1229 / 1254 / 1146 |

---

## 7. 待用户确认的决策点

1. **新键策略**：是否接受「`yxq_collage_v3_` 权威 + `yxq_collage_v2_` 影子双写」？还是希望原地升级 v2、不新增键（回滚能力会变弱）？
2. **`sealed` 是否暴露**：选 2.9 的方案 A（工具箱加第 13 个按钮）、B（隐藏可新增，推荐）、还是 C（正式只读）？
3. **单页上限**：是否采用 `bg ≤2 / mid ≤12 / fg ≤20 / 总数 ≤32`？还是先只做软提示、不设硬上限？
4. **阴影方向落地时机**：本轮只留接口，还是 phase 3 就接 `PAPER_KEYS` 推导？如果接，是否接受「页面级统一方向」而不是逐元素方向？
5. **撤销栈**：是否新增 `yxq_undo_v5_` / `yxq_redo_v5_` 并保留 v4 影子？还是继续只用 v4、接受新元素在撤销后降级为 v2 投影？
