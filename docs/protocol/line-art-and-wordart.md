# 线稿与艺术字规范（第一阶段 · 协议与规范定稿）

> 仓库：`jiguangpianyu`（纯静态单页手账 Demo，`index.html` 全内联，无构建）
> 版本：**v1.0-draft / 待用户确认**
> 范围：**只定规范，不改 `index.html`，不提交 git。**
> 配套样张：[`samples/line-art-sample.html`](samples/line-art-sample.html)（独立打开，不接入主页面）
> 参考图：6 张（`61ebffdd`、`4507e645`、`9bb0358c`、`f617ad01`、`4f8ac030`、`8c026846`；`8c026846` 重复一份已去重）

---

## 0. 前置约定

### 0.1 只借结构、不借配色

参考图里能拿走的是**结构**，不是它的冷暖对比：

| 借 | 不借 |
|---|---|
| 黑白线稿：线是主体、面是补丁 | 参考图的高饱和青蓝背景（`61ebffdd`） |
| 平涂：一块形状一个纯色，无渐变 | 霓虹味冷光（`4f8ac030` 的电流青） |
| 硬边阴影：纯色块、零模糊、多边形 | 纯黑大面积铺底（`f617ad01` 黑底占比 >60%） |
| 边缘光：只擦轮廓的一条亮线 | 多点光源 / 双向打光 |
| 断线 + 收尖 + 轻抖的手感 | 写实五官与解剖细节 |
| 竖排、逐字微旋、字距不均 | 书法笔刷的粗细变化（P2，不做） |

### 0.2 色彩体系（不新增第七个颜色）

沿用现有 `:root`（`index.html` L8–21）的纸 / 墨 / 朱砂三支，只补一个线稿专用的墨色上限：

| 角色 | token | 值 | 来源 | 说明 |
|---|---|---|---|---|
| 纸 | `--paper` / `--paper-warm` | `#efe5d3` / `#f5ecdc` | 现有 | 不动 |
| 墨（正文） | `--ink` | `#221e19` | 现有 | 不动 |
| 墨（线稿上限） | `--lj-ink` | `#1a1712` | **纯新增** | 纯黑上限；任何描边、阴影块、墨点都不得比它更深 |
| 朱砂 | `--red` | `#9b3a24` | 现有 | 全局唯一强调色 |
| 朱砂（派生） | `--lj-shu` | `color-mix(in srgb, var(--red) 86%, #c0272d 14%)` ≈ `#a03725` | **派生，不新增色相** | 参考图朱红 `#c0272d` 降一档并入 `--red` 色相族；与 `--red` 色相差 < 5°，属同一支的明度台阶 |
| 冷青（仅夜景单点发光） | `--lj-emissive-cool` | `color-mix(in srgb, #5b8aa6 55%, var(--lj-ink) 45%)` ≈ `#3e5663` | **派生** | 直接取 `PIXEL_PAL.u`，压到墨色一侧；饱和度上限 S≈38%，**不得提高** |
| 暖光（边缘光 / 逆光字） | `--lj-rim-color` | `#e6b36a` | **纯新增** | 与现有夜灯 `rgba(255,201,129,·)` 同族 |

> **为什么 `#c0272d` 不单独成色**：把它与墨 `#1a1712` 按 78:22 混合得 `#9b2427`，与现有 `--red:#9b3a24` 的 R 通道差 0、G 差 22、B 差 3，视觉上是同一支朱砂的深一档。所以它落进 `--red` 的明度区间，不配拥有独立 token。需要「更朱」的即时色时用 `--lj-shu` 现算。

### 0.3 三层柔和渐变：本阶段明确不动

以下三处是现有观感的地基，**任何新增元素都不得改写或覆盖**：

1. `.stage` 的六层偏心光斑（`index.html` L47–56）
2. `.column::before` 的专栏光斑（L1041–1048）
3. 夜灯 `.stage::before / .column::after`（L1443–1464）

新增的线稿 / 艺术字元素只允许叠在这三层**之上**（更高 `z-index` 的独立层），不得修改它们的 `background`、`opacity`、`box-shadow`。

### 0.4 画布基准

- **设计画布宽 1044px**。桌面 1440 视口下，手账页扣掉纸边与版心留白后的有效内宽约 1044px，所有描边档位以该宽度为 **1:1 基准**写死。
- 所有长度的「设计值」都指 1044px 画布上的 px；实际渲染一律走 §1.1 的 `clamp` 换算。
- 参考图给的「1024 宽基准」换算到 1044 需乘 `1044/1024 = 1.0195`，差异 <2%，本规范已在取整时吸收，**不再单独标注**。

---

## 1. 线稿规范

> **总原则**：线是主体，面是补丁。一条元素里先有线、后有面；面只补在线围出来的空隙里，不许溢出轮廓去单独成立。

### 1.1 描边档位表（1044px 基准）

| 档位 | token | 设计值 @1044 | 允许区间 | `clamp()` 表达式 | s=0.5 | s=1.0 | s=1.5 | s=2.0 |
|---|---|---|---|---|---|---|---|---|
| **L1 主轮廓** | `--lj-w-main` | **2.2px** | 2.0–2.5 | `clamp(1px, 2.2px * s, 2.5px)` | 1.1 | 2.2 | 2.5 | 2.5 |
| **L2 内部线** | `--lj-w-inner` | **1.1px** | 1.0–1.2 | `clamp(1px, 1.1px * s, 1.4px)` | 1.0 | 1.1 | 1.4 | 1.4 |
| **L3 细节线** | `--lj-w-detail` | **0.8px** | 0.7–0.9 | `clamp(1px, 0.8px * s, 1.2px)` | 1.0 | 1.0 | 1.2 | 1.2 |

**屏幕实际渲染宽度恒在 1.0–2.5px 之间**，这是 `clamp` 的双端保证，不是巧合。

用途分工：

| 档位 | 用在哪 | 不透明度 | 端点 |
|---|---|---|---|
| L1 | 外轮廓、剪影边界、人物侧脸主线、艺术字外框 | 1.0 | `round` + 收尖补线（§1.3） |
| L2 | 结构转折、衣褶、耳内、颌线、物体的分块线 | 0.72（0.60–0.75） | `round` |
| L3 | hatch 排线、睫毛、缝线、小物细节、阴影块边界 | 0.62（0.55–0.70） | `round` |

> **L3 的硬下限选择**：设计值 0.8px 在 s=1 时算出 0.8，`clamp` 抬到 1.0。**不靠继续减细来弱化，靠 opacity 0.62 弱化。** 理由：0.8px 在 DPR=1 屏幕上会被抗锯齿抹成 0.4px 灰线，实际比设计更脏；抬到 1.0px 再降透明度，得到的是「浅而结实」的线，和参考图 `9bb0358c` 的铅笔感更接近。

#### 缩放换算方式

```text
s        = W_css / 1044                  /* W_css = 元素实际渲染宽度（CSS px） */
w_css    = clamp(1.0px, w_design * s, w_max)   /* w_max 见上表 */
w_device = w_css * DPR                   /* 设备像素；DPR 取 min(devicePixelRatio, 2) 参与取整 */
硬下限   = 0.5 设备像素。低于 0.5 设备像素的描边**永久禁止**（会整条消失或变虚）。
```

纯 CSS 零 JS 实现（推荐，样张页即此法）：

```css
/* 祖先声明容器类型，子孙才能用 cqw */
.lj-canvas{ container-type: inline-size; }

.lj-canvas svg{ --lj-u: calc(100cqw / 1044); }   /* 1 设计 px → 若干 CSS px */

.lj-l1{ stroke-width: clamp(1px, calc(2.2     * var(--lj-u)), 2.5px); }
.lj-l2{ stroke-width: clamp(1px, calc(1.1     * var(--lj-u)), 1.4px); }
.lj-l3{ stroke-width: clamp(1px, calc(0.8     * var(--lj-u)), 1.2px); }
```

小尺寸场景（图标、徽章、容器 < 120px，或 `s` 落到 `[0.45, 1.6]` 之外）改用屏幕像素直给，双端截断都不生效：

```css
.lj-icon{ vector-effect: non-scaling-stroke; stroke-width: 1.4px; }  /* L1: 1.4 / L2: 1.0 / L3: 1.0 */
```

#### 风险卡

- **影响范围**：`--lj-*` 三个宽度 token 是纯新增，未引用前对现有页面零影响。一旦给现有贴纸挂 `.lj-l1/.lj-l2`，影响 `STICKER_DEFS`（L2828–2872，39 项）+ `LOCAL_STICKERS`（L2904 起，4 件）共 43 个元素的观感；像素组 19 项用 1 单位方块作线，**不受 px 档位影响，免除回归**。
- **验证方式**：样张页 §1 区块三个色块并排，标尺线用 `getBoundingClientRect` 反算；把窗口从 400px 拖到 2400px，三档线宽必须始终落在 1.0–2.5px，且 L1 > L2 > L3 排序不反转。
- **回滚方式**：删除 `:root` 内 3 行 `--lj-w-*` 并移除引用它们的 class 即可，无副作用。

### 1.2 断线规则

「线不闭合」是这套稿子最关键的辨识点。规则不是随机漏画，而是**在指定位置、按概率、按宽度**留口。

| 路径类型 | 缺口处数 | 出现概率 | 缺口宽度 | 首选位置 |
|---|---|---|---|---|
| L1 闭合主轮廓 | 1–2 处 | 100%（每个元素必有一处） | **3–6px** | ① 最长直段的中点；② 下颌 / 衣摆 / 器皿口沿的转角前 2–4px |
| L1 开放主轮廓 | 端点天然断开 | 100% | — | 收笔处走收尖（§1.3），不额外挖口 |
| L2 内部线 | 0–1 处 | **60%** | 2–4px | 整条线弧长的 40%–60% 之间 |
| L3 细节线 / hatch | 0 处 | 0% | — | 用端点收细代替缺口 |
| 艺术字笔画 | 每字 0–1 处 | 70% | 1.5–2.5px | 字的上 1/3、某条横画的右端（§4.1） |

**硬性禁止**（比「要留缺口」更重要，这是防止画面变脏的闸门）：

1. **交点处必须实**。任何两条线相交的位置，左右各 2px 内不得出现缺口。缺口骑在交点上会让结构读不出来，像印刷漏墨。
2. **缺口不得连锁**。同一元素内缺口总数 ≤ 4；相邻两个缺口的弧长距离 ≥ 24px。
3. **缺口不得小于 0.8× 线宽**。L1 线宽 2.2px 时缺口下限 1.8px，否则会糊成毛刺而不是「没画到」。
4. **缺口不得落在轮廓的视觉重心上**（例如侧脸的鼻尖、唇缝、眼角）。这些位置一旦断开，脸会散。
5. **禁止把整条线做成虚线**来冒充断线。`stroke-dasharray` 只允许用于动效（§7），不得用于静态断线。

可复制 SVG 片段（闭合轮廓留 3px 缺口，缺口在下颌转角前）：

```svg
<path d="M 500 190 C 500 120 600 96 665 120 C 715 138 745 175 752 205
         L 756 232 C 760 248 752 258 748 262 C 742 275 748 292 756 300
         C 762 306 760 314 750 318 C 748 322 752 326 752 330
         C 754 334 756 338 754 342 L 748 344 C 752 349 752 355 746 359
         C 750 366 748 380 738 390
         M 730 392 C 720 404 700 412 676 416 M 676 416 C 640 420 600 414 572 400
         C 560 392 554 380 552 366 C 496 340 486 270 500 190"
      fill="none" stroke="#1a1712" stroke-width="2.2" stroke-linecap="round"/>
```

`M 730 392` 与 `M 676 416` 这两处换到新的子路径，就是 3–6px 的缺口；缺口前后各自保留 `round` 端点。

#### 风险卡

- **影响范围**：纯新增的几何约束。只有将来把断线算法套进生成器时才会改动 43 个既有元素的 path 数据；不动 `STICKER_DEFS` 的 `w/h/color/motion`。
- **验证方式**：样张页 §2 的「缺口标记」开关会在每个缺口中心画一个朱砂小圈；并排给出 2px / 4px / 6px 三档，肉眼对比哪一档读起来是「没画到」而不是「断了」。
- **回滚方式**：断线是 path 内的 `M` 换段，回滚即把 path 还原成单段连续 `C`，不涉及 token。

### 1.3 抖线模板

手感的来源是**极小的偏移 + 极少的段数**，不是加噪声滤镜。段数一多就变成毛线。

| 参数 | 值 | 说明 |
|---|---|---|
| 每段贝塞尔数 | 2–3 段三次贝塞尔（`C`） | 弧长 < 100px → 2 段；100–240px → 3 段；> 240px 拆成多条独立线，不要一条通到底 |
| 控制点偏移 | **±0.6px**（`--lj-jitter`） | 只抖 `c1` / `c2` 两个控制点；端点 `p0` / `p1` **不抖**，保证线与线能对上 |
| 端点收尖 | `stroke-linecap: round` + 末端 6px 补线，宽 0.55×、opacity 0.8 | SVG 无变宽描边，用「补一小段细线」制造收笔 |
| 随机种子 | 固定整数（建议取元素 id 哈希） | 同一元素每次渲染必须完全一致，否则会「呼吸」 |

可直接照抄的 path 生成代码（原生 ES2020，无依赖）：

```js
/* 固定种子 LCG：同一个 seed 永远出同一条线 */
function ljRand(seed){
  let s = (seed | 0) >>> 0 || 1;
  return () => ((s = (s * 1664525 + 1013904223) >>> 0) / 4294967296);
}

/* 锚点 → 三次贝塞尔段（Catmull-Rom 转 Bezier，切线连续） */
function ljSegs(pts, closed){
  const n = pts.length, out = [];
  const at = i => pts[closed ? (i + n) % n : Math.max(0, Math.min(n - 1, i))];
  for (let i = 0; i < (closed ? n : n - 1); i++){
    const p0 = at(i - 1), p1 = at(i), p2 = at(i + 1), p3 = at(i + 2);
    out.push({
      p0: p1, p1: p2,
      c1: [p1[0] + (p2[0] - p0[0]) / 6, p1[1] + (p2[1] - p0[1]) / 6],
      c2: [p2[0] - (p3[0] - p1[0]) / 6, p2[1] - (p3[1] - p1[1]) / 6]
    });
  }
  return out;
}

/* 只抖控制点，±j 像素 */
function ljJitter(segs, j, rnd){
  const o = () => (rnd() * 2 - 1) * j;
  return segs.map(g => ({
    ...g,
    c1: [g.c1[0] + o(), g.c1[1] + o()],
    c2: [g.c2[0] + o(), g.c2[1] + o()]
  }));
}

/* De Casteljau：在 t 处切开一段贝塞尔，得到 [左, 右] */
function ljSplit(g, t){
  const L = (a, b) => [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t];
  const a = L(g.p0, g.c1), b = L(g.c1, g.c2), c = L(g.c2, g.p1);
  const d = L(a, b), e = L(b, c), f = L(d, e);
  return [
    { p0: g.p0, c1: a, c2: d, p1: f },
    { p0: f,    c1: e, c2: c, p1: g.p1 }
  ];
}

/* 挖缺口：在第 k 段的 [t0,t1] 区间断开，返回若干连续子路径 */
function ljGap(segs, k, t0, t1){
  const left  = t0 > 0 ? ljSplit(segs[k], t0)[0] : null;
  const right = t1 < 1 ? ljSplit(segs[k], t1)[1] : null;
  return [
    segs.slice(0, k).concat(left ? [left] : []),
    (right ? [right] : []).concat(segs.slice(k + 1))
  ].filter(run => run.length);
}

/* 段数组 → d 字符串；每个 run 用 M 起头 */
function ljD(runs){
  const f = v => Math.round(v * 100) / 100;
  return runs.map(run => run.map((g, i) =>
    `${i ? '' : `M ${f(g.p0[0])} ${f(g.p0[1])}`} C ${f(g.c1[0])} ${f(g.c1[1])} ${f(g.c2[0])} ${f(g.c2[1])} ${f(g.p1[0])} ${f(g.p1[1])}`
  ).join(' ')).join(' ');
}
```

调用（一条 L1 侧脸主线，抖 0.6px、在下颌前留 3.5px 缺口）：

```js
const pts = [[500,190],[640,132],[716,150],[752,214],[742,268],[758,300],[752,322],[758,340],[742,382],[712,404],[664,418],[572,400],[548,300]];
const rnd  = ljRand(20260515);
let segs   = ljSegs(pts, true);
segs       = ljJitter(segs, 0.6, rnd);
const runs = ljGap(segs, 9, 0.46, 0.54);   // 第 9 段中间挖 8% → 约 3.5px 缺口
el.setAttribute('d', ljD(runs));
```

点 `round` 收尖补线（挂在同一个 `path` 上的第二个元素）：

```svg
<!-- 主轮廓 -->
<path d="…" fill="none" stroke="#1a1712" stroke-width="2.2"
      stroke-linecap="round" stroke-linejoin="round"/>
<!-- 收尖：两端各一小段，宽 0.55×、opacity 0.8，视觉上把笔锋带细 -->
<g fill="none" stroke="#1a1712" stroke-linecap="round" opacity=".8">
  <path d="M 500 190 L 502.4 198.2" stroke-width="1.21"/>
  <path d="M 548 300 L 549.6 292.1" stroke-width="1.21"/>
</g>
```

#### 风险卡

- **影响范围**：算法是新增工具函数，落在样张页与将来 `index.html` 的新增段落里；不触碰现有 `plumFlower`、`fallingPetal`、`pixelRects` 等既有绘制函数。
- **验证方式**：样张页 §3 给出「无抖动 / 0.6px / 1.2px」三档并排，其中 1.2px 那档刻意超规，用来确认超标的观感差异；刷新三次页面，线条必须字节一致（固定 seed）。
- **回滚方式**：删掉 `ljRand/ljSegs/ljJitter/ljGap/ljD` 五个函数与调用点即可；不产生持久化数据。

### 1.4 hatch 排线模板

排线只做两件事：**压暗**和**指示体积**。它不负责描摹质感，所以必须短、必须稀、必须落在阴影块里。

| 参数 | 值 | 依据 |
|---|---|---|
| 角度 | **45°**（允许 42°–52°，`--lj-hatch-angle`） | 与元素主轴错开；同一元素内角度方差 ≤ 3° |
| 间距 | **4px**（允许 3–6px，`--lj-hatch-gap`） | 4px 在 1044 画布上约等于 1.2 倍 L1 线宽，肉眼刚好分开 |
| 线宽 | **1.0px**（L3） | 与细节线同档 |
| 不透明度 | **0.40**（0.32–0.48，`--lj-hatch-op`） | 排线是气氛，不是主角 |
| 单根长度 | 区域尺寸的 **70%–100%**，相邻错落 ±1.5px | 齐头齐尾会变成网点纸 |
| 收笔变细 | 起端宽 1.0 → 末端宽 **0.2**，用梯形填充 | SVG 无变宽描边，直接画梯形 |
| 落位约束 | **必须整体落在 shadowMask 多边形内**；排线总面积 ≤ 主体面积 20% | 参考图里排线从不跑出阴影区 |

排线生成（扫描线法，输入是一个多边形即「硬边阴影块」）：

```js
/* 在多边形内生成 45° 排线，每根一个梯形（起粗收细）。
   注意：必须把算出来的点旋回原坐标系再输出，否则线会转错方向。 */
function ljHatch(poly, { angle = 45, gap = 4, w = 1, taper = 0.2, op = .4, seed = 7 } = {}){
  const rnd = ljRand(seed);
  const a = angle * Math.PI / 180, ca = Math.cos(a), sa = Math.sin(a);
  const toR = ([x, y]) => [x * ca + y * sa, -x * sa + y * ca];   // 旋 -a：线变水平
  const toL = ([x, y]) => [x * ca - y * sa,  x * sa + y * ca];   // 旋回 +a
  const P = poly.map(toR);
  const ys = P.map(p => p[1]), y0 = Math.min(...ys), y1 = Math.max(...ys);
  let out = '';
  for (let y = y0 + gap * 0.5; y < y1; y += gap){
    const xs = [];
    for (let i = 0; i < P.length; i++){
      const A = P[i], B = P[(i + 1) % P.length];
      if ((A[1] <= y && B[1] > y) || (B[1] <= y && A[1] > y)){
        xs.push(A[0] + (y - A[1]) / (B[1] - A[1]) * (B[0] - A[0]));
      }
    }
    xs.sort((m, n) => m - n);
    for (let i = 0; i + 1 < xs.length; i += 2){
      const k  = 0.70 + rnd() * 0.30;                    // 长度 70%–100%
      const cx = (xs[i] + xs[i + 1]) / 2, half = (xs[i + 1] - xs[i]) * k / 2;
      const off = (rnd() * 2 - 1) * 1.5;                 // 错落 ±1.5px
      const x1 = cx - half + off, x2 = cx + half + off, w2 = w * taper;
      // 梯形：起点宽 w，终点宽 w2（收笔变细），四角旋回原坐标系
      const q = [toL([x1, y - w / 2]), toL([x2, y - w2 / 2]),
                 toL([x2, y + w2 / 2]), toL([x1, y + w / 2])];
      out += `<path d="M ${q.map(p => p[0].toFixed(2) + ' ' + p[1].toFixed(2)).join(' L ')} Z"/>`;
    }
  }
  return `<g fill="#1a1712" opacity="${op}">${out}</g>`;
}
```

可复制 SVG 片段（一块阴影里的 5 根排线，45°、间距 4px、收笔 0.2×）：

```svg
<g fill="#1a1712" opacity=".40" transform="translate(600 330)">
  <path d="M 8 6 L 90 6.06 L 90 6.24 L 8 6.62 Z"/>
  <path d="M 16 10 L 102 10.06 L 102 10.24 L 16 10.62 Z"/>
  <path d="M 24 14 L 94 14.06 L 94 14.24 L 24 14.62 Z"/>
  <path d="M 30 18 L 106 18.06 L 106 18.24 L 30 18.62 Z"/>
  <path d="M 38 22 L 88 22.06 L 88 22.24 L 38 22.62 Z"/>
</g>
```

> 片段本身是 0°（横向）的，落进画面时用 `transform="rotate(45 …)"` 或 `translate` 后接 `rotate` 旋转；起端 1.0px、末端 0.2px，靠梯形上下边的差实现收笔。要斜向排线，用上面 `ljHatch` 而不是手写坐标——手写 45° 坐标几乎必错。

#### 风险卡

- **影响范围**：新增绘制函数，不改现有贴纸。若将来给 `pp-*`（纸绘 6 件）与 `cs-*`（矢量 6 件）补 hatch，需要逐张回归，因为它们的阴影目前是纯色块、没有排线，加了会明显变重。
- **验证方式**：样张页 §4 给出 45°（合规）、30°（角度违约）、2px 间距（过密）三档，并在合规档上叠加多边形边界描边，确认排线没有一根越界。
- **回滚方式**：删除 `ljHatch` 调用，阴影块本身（多边形）保留，观感回到「纯色硬边阴影」，属合法降级，不需要 token 变更。

### 1.5 墨点与碎片

参考图 `61ebffdd` 的墨点不是装饰，是**运动方向的标点**：它们总沿着一条动作线甩出去，且尺寸、深浅、方向高度一致。

| 参数 | 值 |
|---|---|
| 尺寸 | 2–6px，三档 **0.6× / 1.0× / 1.6×**（基准 3.5px → 2.1 / 3.5 / 5.6px） |
| 透明度 | 三档 **0.30 / 0.55 / 0.90** |
| 形状 | 非正圆：3–5 个控制点的不规则 blob，长宽比 1.0–1.4；碎片为楔形/菱形，一端必尖 |
| 方向 | **统一 15°–25°**（`--lj-shard-angle: 20deg`）；同一画面内方向方差 **≤ 4°** |
| 数量 | 墨点 0–9 个；碎片 3–7 个；**禁止成片**（任意 24×24px 方格内 ≤ 3 个） |
| 分布 | 沿主线**外侧 30–80px** 的带状区；主体中心与五官区 0 个 |
| 组合配比 | 三档透明度按 4:3:3 分配；三档尺寸按 5:3:2 分配（小点多、大点少） |

可复制 SVG 片段（一组 6 个墨点 + 2 个碎片，方向 20°）：

```svg
<g fill="#1a1712">
  <!-- 墨点：0.6× / 1.0× / 1.6× 三档 × 0.30 / 0.55 / 0.90 三档 -->
  <path d="M 700 268 q 1.4 -1.8 2.8 -.4 q 1 1.2 -.3 2.2 q -1.9 .7 -2.5 -1.8 Z" opacity=".30"/>
  <path d="M 713 281 q 2.3 -2.6 4.4 -.6 q 1.4 1.9 -.6 3.3 q -2.8 1 -3.8 -2.7 Z" opacity=".55"/>
  <path d="M 726 296 q 3.4 -3.9 6.6 -.8 q 2 2.7 -.8 4.8 q -4.2 1.5 -5.8 -4 Z" opacity=".90"/>
  <path d="M 741 274 q 1.6 -1.9 3.1 -.4 q 1 1.3 -.4 2.4 q -2 .8 -2.7 -2 Z" opacity=".55"/>
  <path d="M 754 300 q 1.2 -1.5 2.4 -.3 q .8 1 -.3 1.9 q -1.6 .6 -2.1 -1.6 Z" opacity=".90"/>
  <path d="M 766 283 q 1.9 -2.2 3.6 -.5 q 1.2 1.6 -.5 2.7 q -2.3 .9 -3.1 -2.2 Z" opacity=".30"/>
  <!-- 碎片：楔形，一端尖，整体朝 20° 方向甩出 -->
  <g transform="rotate(20 780 292)">
    <path d="M 780 292 l 16 -1.1 l -.7 2.2 Z" opacity=".55"/>
    <path d="M 800 306 l 11 -.8 l -.5 1.6 Z" opacity=".90"/>
  </g>
</g>
```

#### 风险卡

- **影响范围**：纯新增装饰层，独立于贴纸。若套用到 `cs-ink`（墨痕，`STICKER_DEFS` L2869）需单独回归，因为它本身就承担了「墨点」语义，叠加会重复。
- **验证方式**：样张页 §5 提供「方向」开关：把所有墨点/碎片的旋转角从 20° 扫到 40°，肉眼确认超过 25° 后开始像雨、而不是像甩出去的动作。同时开「密度网格」显示 24×24 方格里的计数。
- **回滚方式**：整层 `<g class="lj-debris">` 直接移除，主体不受影响。

---

## 2. 元素配色与平涂

### 2.1 三色上限

**单个元素内同时出现的填充色不超过 3 个**，取自：纸（`--paper`/`--paper-warm`）、墨（`--lj-ink`/`--ink`）、朱砂（`--red`/`--lj-shu`）。

约束细则：

1. **同一支颜色的明度台阶算 1 个色**。墨 `#1a1712`、`#221e19`、`#2b241c` 视为同一个「墨」，靠 `opacity` 或色阶区分不算超限。
2. **`< 0.10` 透明度的形状不计入**（例如半径为 0 的收尖补线、被遮住的过渡块）。
3. **发光色不计入三色**（见 §2.5），但它有独立配额：每页 1 个发光体。
4. **只允许一个强调色**：朱砂。一页之内朱砂只能出现在「一个语义单位」上（一处笔迹、一枚印章、一根线），不得作为第二大面积的铺色。
5. 冷青只作为**发光态**派生色出现（夜景单点），不得作为平涂色。

### 2.2 平涂填充规则

| 规则 | 值 |
|---|---|
| 一个形状一个 `fill` | 纯色，**禁止在主体内部使用渐变**（渐变只留给 `.stage` / `.column::before` / 夜灯这三层） |
| 填充与线稿的错位 | 平涂块相对线稿偏移 **0.5–1.5px**，方向**背向光源** |
| 留白 | 至少一条轮廓线两侧保持纸色，不做「全填满」的实心块 |
| 溢色 | 填充**不得**越过 L1 主轮廓超过 1.5px（错位是允许的，溢出不是） |
| 叠加 | 最多两层平涂叠加；第二层（暗部）靠 `opacity 0.18–0.28` 而非新颜色 |
| 主体面积 | 主体（含线稿与填充）落在画面 **1/5–1/3**；参考图 `9bb0358c` 甚至更小（约 1/8），下限只作建议不作强制 |

### 2.3 硬边阴影块（shadowMask）

参考图 `8c026846` 的关键：下颌那块阴影是**一块纯黑多边形**，边缘是直线和小半径弧，**完全没有模糊**。

| 参数 | 值 | token |
|---|---|---|
| 颜色 | 墨 `#2b241c` | `--lj-shade-color` |
| 不透明度 | **0.22**（0.18–0.28） | `--lj-shade-op` |
| 偏移 | **3px**（2–4px），方向与光源相反 | `--lj-shade-offset` |
| 模糊 | **0**（`feGaussianBlur` 一律禁止用于阴影） | — |
| 边界 | 允许：直线段、单段大半径弧（r ≥ 24px）；禁止：多段小弧拼的波浪边 | — |
| 形状 | 闭合多边形，3–8 个顶点 | — |
| 同页一致性 | 全页所有阴影的偏移方向**角度差 ≤ 5°**，长度差 ≤ 1px | — |
| 覆盖率 | 阴影总面积 ≤ 主体面积的 35% | — |

```svg
<!-- 下颌硬边阴影：纯色六边形，零模糊，背光方向偏移 3px -->
<path d="M 704 406 L 664 424 L 624 418 L 598 406 L 610 470 L 700 482 Z"
      fill="#2b241c" opacity=".22"/>
```

> 判断是否合规的土办法：把这块阴影放大 400%，边缘应当是**一条干净的线**。如果能看到 2px 以上的灰阶过渡，就是违规（多半是继承了某个 `filter: blur` 或 `drop-shadow`）。

### 2.4 边缘光（rim）

「光只落在边缘」——参考图 `4507e645` 的侧脸，光是一条贴着轮廓的亮线，不是一团发光的雾。

| 参数 | 值 | token |
|---|---|---|
| 颜色（暖） | `#e6b36a` | `--lj-rim-color` |
| 颜色（夜景冷） | `#8fb0b6` | `--lj-rim-cool` |
| 线宽 | **3px**（= L1 的 1.0–1.6×），紧贴墨线**外侧**外扩 0.6–1.2px | `--lj-rim-width` |
| 发光半径 | **6px**（= 线宽的 2–3 倍），`feGaussianBlur stdDeviation ≈ 2.4`，opacity 0.5–0.75 | `--lj-rim-glow` |
| 弧段 | 只出现在朝向光源的 **±35° 扇区**内 | — |
| 长度 | ≤ 该轮廓周长的 **45%** | — |
| 层数 | **单层**。禁止「内层亮线 + 外层 glow + 再加一层 outer glow」的三明治 | — |

```svg
<defs>
  <filter id="ljRimGlow" x="-40%" y="-40%" width="180%" height="180%">
    <feGaussianBlur stdDeviation="2.4"/>
  </filter>
</defs>
<!-- 只擦轮廓：沿额顶到鼻梁的朝光弧段（约合轮廓周长 28%），暖色 3px，外发光 6px -->
<g fill="none" stroke-linecap="round">
  <path d="M 664 128 C 712 146 742 176 750 206 C 756 240 764 268 760 292"
        stroke="#e6b36a" stroke-width="3" opacity=".55" filter="url(#ljRimGlow)"/>
  <path d="M 664 128 C 712 146 742 176 750 206 C 756 240 764 268 760 292"
        stroke="#e6b36a" stroke-width="3" opacity=".90"/>
</g>
```

> 上面两条是**同一条线**的「发光 + 实线」，不是两层叠加的光。这是单层 glow 的标准写法：一条带 blur，一条不带。
>
> **为什么暖色取 `#e6b36a` 而不是更浅的 `#f2d6a4`**：本作底色是纸色 `#efe5d3`，`#f2d6a4` 与它的明度差只有 8%，边缘光会直接消失。`#e6b36a` 与纸色明度差 24%，在纸面上是一条看得见的暖线，同时与夜灯 `rgba(255,201,129,·)` 同族。深色页（夜景）可以用回更浅的一档。

### 2.5 光源唯一性与发光体配额

| 规则 | 判据 |
|---|---|
| **一个元素最多一个光源方向** | 8 向枚举：`0/45/90/135/180/225/270/315`（0 = 正上方）。阴影偏移、边缘光扇区、平涂错位三者必须指向同一个 `lightDir` |
| **同页最多一个发光体** | 发光体指：带 `filter: glow` 的自发光形状、`--lj-emissive-*` 填充的形状、或 `box-shadow` 外扩的亮点。一页出现第二个即为违约 |
| 发光体位置 | 优先落在「人被照亮的那一侧」，不要落在画面几何中心 |
| 发光体面积 | ≤ 画面 8%；其中冷青发光 ≤ 画面 3%（夜景单点） |
| 冷青的时段限制 | 仅 `body[data-light="night"]` 下允许（建议项，见决策点 3） |

### 2.6 纯黑与面积预算

| 约束 | 值 |
|---|---|
| 最深的墨 | `#1a1712`（相对亮度 ≈ 0.009）。**不得更黑**，`#000` 禁止 |
| 单页纯黑面积 | **≤ 25%**（`#1a1712` 及 luminance < 0.06 的像素占视口比例） |
| 小元素页建议值 | ≤ 12%（`61ebffdd` 那种半幅纯黑属于参考图的构图，不复制） |
| 测量口径 | 画布取样，`getImageData` 逐像素判断，见 §6 |

#### 风险卡（§2 整章）

- **影响范围**：全部为「取值 + 约束」级规范，未改任何现有 CSS。一旦把三色上限 / 硬边阴影 / 边缘光套到现有 43 个元素上，`pp-*`（纸绘 6）、`cs-*`（矢量 6）、手绘 8、`LOCAL_STICKERS` 4 都要逐张回归：这些元素目前多数用 `currentColor` + 纸色，本身已经在三色之内，**真正会被改动的是阴影与边缘光**（现在没有或用了 `drop-shadow`）。
- **验证方式**：样张页 §6「配色与平涂」区块，右侧常驻验收面板实时输出「填充色数 / 纯黑占比 / 阴影方向角 / 发光体计数」四项数值；切换光源按钮时阴影与 rim 必须同步换向。
- **回滚方式**：`--lj-shade-*`、`--lj-rim-*` 删除后元素退回「只有线稿、无阴影无边缘光」的合法下限，不会露白或错位。

---

## 3. 人物模板规范

### 3.1 定位：剪影 / 线稿级参数化，不做写实脸

参考图 6 张里出现的人物，**没有一张画了完整五官**：

- `4507e645`：只有鼻、唇、下颌三条主线 + 耳；眼睛是一条上睑弧
- `8c026846`：同样是侧脸，眼睛一条弧 + 一根睫毛排线，无瞳孔
- `f617ad01`：正脸，只有眉毛、一条闭眼缝、嘴，其余全是空白平涂

**结论**：人物是「结构 + 光」的载体，不是肖像。所以模板只做 5 个可换部位 + 硬阴影 + 边缘光。

| # | 可换部位 | 变体数 | 作用 |
|---|---|---|---|
| 1 | 头形 / 头发轮廓 | 3（光头 / 短发贴头 / 低马尾） | 决定剪影辨识度，优先级最高 |
| 2 | 耳 | 2（露出 / 被头发盖住） | 侧脸的「深度提示」；露出时必须有 hatch |
| 3 | 眼睑 | 3（闭 / 半睁 / 睁） | 唯一的情绪开关；眼睛永远不画瞳孔（除发光体） |
| 4 | 衣领 / 背带 | 3（圆领 / 背心带 / 外套翻领） | 提供 2–3 条 L2 内部线，避免脖子以下太空 |
| 5 | 手 | 3（垂下 / 扶墙 / 插袋） | 只画 3 根指节线，不画 5 指 |

**统一禁止**：写实五官（鼻孔、唇纹、眼白高光）、解剖肌肉线、任何 `filter: blur` 的柔化、任何渐变皮肤。

### 3.2 侧脸模板：图层顺序

自下而上 9 层（层名即 `<g class>` 名，可直接进 schema）：

| 序 | 层 | 内容 | 关键 token |
|---|---|---|---|
| 0 | `lj-mask` | `clipPath`，限定全部图层不越出主体包围盒 | — |
| 1 | `lj-fill-far` | 最远平涂（发/背影），1 色，`opacity 1` | `--paper-warm` 或 `--lj-ink` |
| 2 | `lj-fill` | 主体平涂，**1 色**，背向光源偏移 1px | `--paper` |
| 3 | `lj-shade` | 硬边阴影多边形，零模糊 | `--lj-shade-color/op/offset` |
| 4 | `lj-hatch` | 排线，仅落在 `lj-shade` 内 | `--lj-hatch-*` |
| 5 | `lj-line-inner` | L2 内部线（颌线、耳内、衣褶、眼睑） | `--lj-w-inner`，`opacity .72` |
| 6 | `lj-line-main` | L1 主轮廓（含 1–2 处缺口，端点收尖） | `--lj-w-main`，`--lj-gap` |
| 7 | `lj-rim` | 边缘光，只在光源侧 ±35° 弧段 | `--lj-rim-color/width/glow` |
| 8 | `lj-emissive` | 唯一发光体（可选，夜景单点） | `--lj-emissive-cool` |
| 9 | `lj-debris` | 墨点 / 碎片，主体外侧 30–80px | `--lj-shard-angle` |

**顺序不可调换的三条硬理由**：

1. `lj-shade` 必须在 `lj-fill` 之上、`lj-line-*` 之下——否则阴影会盖住轮廓线，线条断掉。
2. `lj-hatch` 必须夹在 `lj-shade` 与 `lj-line-inner` 之间——排线压到主轮廓上会脏。
3. `lj-rim` 必须在所有线之上——边缘光的语义是「光越过了线」，压在下面就不成立。

### 3.3 侧脸锚点表（可直接参数化）

以 1044×760 画布为例，人物朝右。锚点是**局部坐标**，整体再套一层 `transform="translate(90,80) scale(0.78)"` 落位，落位后主体包围盒 `421×521`（`x 433–854, y 175–696`，占画面 **27.6%**，落在 1/5–1/3 内）。

| 锚点 | 坐标 | 说明 | 层 |
|---|---|---|---|
| `skullTop` | `(664,128)` | 颅顶最高点 | L1 |
| `browOut` | `(748,204)` | 眉骨外缘（轮廓最前） | L1 |
| `browIn` | `(736,250)` | 眉骨内收（鼻根凹） | L1 |
| `noseTip` | `(762,292)` | 鼻尖（比眉骨再前 14px） | L1 |
| `philtrum` | `(746,316)` | 人中（回收到 746） | L1 |
| `lipUp` | `(757,326)` | 上唇 | L1 |
| `lipSeam` | `(746,336)` | 唇缝（**禁止留缺口**） | L1 |
| `lipLow` | `(753,344)` | 下唇 | L1 |
| `chin` | `(751,368)` | 颏前 | L1 |
| `jawAngle` | `(662,416)` | 下颌角（缺口常在此前 3px） | L1 |
| `earC` | `(596,300)` | 耳中心（半径 26） | L2 |
| `neckF` | `(713,470)` | 颈前 | L1 |
| `shoulderF` | `(458,684)` | 肩前（越出下边界，靠 clip 裁掉） | L1 |

- 眼睛：从 `(706,254)` 到 `(742,258)` 一段上睑弧（L2），眉在 `(700,234)→(740,240)`；睫毛排线（L3）不超过 3 根。
- **眼眶与眉必须收在轮廓内**：`browOut` 是 x=748，眉线终点 740，留 8px 余量；一旦越过轮廓，眉就像长在脸外。
- 耳：3 条同心 C 形弧 + 4 根 hatch（L2 + L3）。
- 阴影块：下颌下缘到颈前的六边形，顶点 `(704,406) (664,424) (624,418) (598,406) (610,470) (700,482)`。
- 躯干：肩线最低点必须**超出画布下沿**（本样张 y=790 > 760），靠 `clipPath` 裁切；在下沿之内收圆会读成「麻袋」而不是「人」。

### 3.4 shadowMask 与轮廓光的写法

**shadowMask** 是「一块多边形 + 一个方向」，不是「一个滤镜」：

```js
/* 人物硬阴影：同一 lightDir 下，所有阴影块共用一个偏移向量 */
function ljShadePoly(poly, lightDir, offset = 3){
  const a = (lightDir + 180) * Math.PI / 180;          // 阴影永远背向光源
  const dx = Math.cos(a) * offset, dy = Math.sin(a) * offset;
  return poly.map(([x, y]) => [x + dx, y + dy]);
}
```

**轮廓光**是「沿主线采样出的一段弧」，取朝向光源的 ±35° 扇区内那部分：

```js
/* 从 L1 主线的采样点里挑出朝光的一段，作为 rim 路径 */
function ljRimArc(samples, lightDir, halfArc = 35){
  // samples: [{x,y,nx,ny}]，nx/ny 为外法线
  return samples.filter(s => {
    const ang = (Math.atan2(s.ny, s.nx) * 180 / Math.PI + 360) % 360;
    const d = Math.abs(((ang - lightDir + 540) % 360) - 180);
    return d <= halfArc;
  });
}
```

### 3.5 手写硬阴影（shadowMask 手绘版）

对主角级元素（首页、封面页），阴影块允许**手描**而非程序偏移，但必须满足：

- 顶点数 3–8，全部是直线或 r ≥ 24px 的弧
- 至少一条边与 L1 主轮廓**重合但错开 0.5–1.5px**（这是「手绘」的证据）
- 覆盖率 ≤ 主体 35%
- 与主线之间保留 0–1px 的纸色缝隙（**不许完全贴死**，贴死会变成「填色漏了一块」）

#### 风险卡（§3 整章）

- **影响范围**：纯新增模板。人物是当前 `STICKER_DEFS` 里唯一相关的既有项 `px-person`（像素小人，L2848，96×120，`motion:true`）。**本阶段不动它**：像素小人是像素矩阵产物，与线稿人物是两套语言，强行统一会破坏 `PIXEL_PAL` 的方块感。线稿人物作为**新元素**引入，走独立 type。
- **验证方式**：样张页 §7 的分层开关，逐层打开，检查：① 关掉 `line-main` 时阴影与填充不得溢出包围盒；② 单独打开 `rim` 时亮线必须只落在朝光一侧且长度 ≤ 45%；③ 打开 `debris` 时墨点不得进入面部区域。另开「光源方向」滑杆（0–315°，8 档），阴影与 rim 必须同步，且角度差 ≤ 5°。
- **回滚方式**：人物模板是独立 `<svg>` 片段，不接入主页面；回滚即不引用。若已接入，删除对应 type 与渲染分支即可，不影响其他元素。

---

## 4. 艺术字方案

### 4.1 P0 · 墨线字（本期做）

**特征**：不加笔刷纹理，靠**排版微扰**制造手写感——逐字微旋、基线跳动、字距不均、笔画末端缺口 4 件事。

| 参数 | 值 | 实现 |
|---|---|---|
| 逐字旋转 | **-1.5° ~ +1.5°** | 固定序列，不用 `Math.random()` |
| 基线偏移 | **±1px** | `translateY` |
| 字距（tracking） | **0.9–1.15**（em） | `letter-spacing` / 逐字 `margin` |
| 字号 | 竖排 8 字：`clamp(22px, 3.1cqw, 40px)` | `cqw` 随容器 |
| 缺口 | 每字 1 处，宽 1.5–2.5px、长 3–6px，概率 70% | 纸色小块叠在笔画上 |
| 颜色 | 朱砂 `--red` 或墨 `--lj-ink`，**二选一，不混排** | — |
| 字重 | `400`（楷）/ `500`（宋），禁止 `700` 以上 | 粗体会吃掉缺口 |

**逐字旋转与基线固定序列**（8 字一循环，避免刷新跳变）：

```js
const TA_ROT   = [-1.5,  0.8, -0.6,  1.2, -1.1,  0.4, -0.3,  1.4]; // 度
const TA_DY    = [   0,   -1,    1,    0,   -1,    1,    0,   -1]; // px
const TA_GAP   = [ 1.0,  1.12,  0.92, 1.05, 0.96, 1.15, 1.02, 0.90]; // em
const TA_GAPAT = [ .62,   .40,   .70,  .35,   .55,   .66,   .45,   .58]; // 缺口在字高位置
```

**竖排 8 字的 DOM 结构**（可直接复制）：

```html
<div class="ta ta-v" style="font-size:34px; color:var(--red)">
  <span class="ta__ch" style="--rot:-1.5; --dy:0;  --tr:1.00"><i class="ta__g" style="--gy:.62; --gi:0"></i>只</span>
  <span class="ta__ch" style="--rot:.8;   --dy:-1; --tr:1.12"><i class="ta__g" style="--gy:.40; --gi:1"></i>怕</span>
  <span class="ta__ch" style="--rot:-.6;  --dy:1;  --tr:.92"><i class="ta__g" style="--gy:.70; --gi:2"></i>惊</span>
  <span class="ta__ch" style="--rot:1.2;  --dy:0;  --tr:1.05"><i class="ta__g" style="--gy:.35; --gi:3"></i>动</span>
  <span class="ta__ch" style="--rot:-1.1; --dy:-1; --tr:.96"><i class="ta__g" style="--gy:.55; --gi:4"></i>此</span>
  <span class="ta__ch" style="--rot:.4;   --dy:1;  --tr:1.15"><i class="ta__g" style="--gy:.66; --gi:5"></i>刻</span>
  <span class="ta__ch" style="--rot:-.3;  --dy:0;  --tr:1.02"><i class="ta__g" style="--gy:.45; --gi:6"></i>的</span>
  <span class="ta__ch" style="--rot:1.4;  --dy:-1; --tr:.90"><i class="ta__g" style="--gy:.58; --gi:7"></i>光</span>
</div>
```

```css
.ta{ display:flex; font-family:var(--lj-font-art); font-weight:400; line-height:1; color:var(--red); }
.ta-v{ flex-direction:column; align-items:center; }
.ta__ch{
  position:relative; display:block; white-space:nowrap;
  transform: rotate(calc(var(--rot) * 1deg)) translateY(calc(var(--dy) * 1px));
  margin-block: calc((var(--tr,1) - 1) * .5em);      /* --tr 即 tracking 0.90–1.15 */
}
/* 缺口：一小段纸色把笔画「擦」开，宽 1.7–2.5px、长 5.5px */
.ta__g{
  position:absolute; left:16%; top:calc(var(--gy) * 100%);
  width:calc(1.7px + .8px * var(--gi, 0) / 7); height:5.5px;
  background:var(--paper-warm); transform:rotate(-18deg);
  pointer-events:none;
}
```

> **不要用 `writing-mode: vertical-rl` 做竖排**：单字 span 在竖排模式下会被再旋转 90°（实测会躺倒）。逐字一个 `<span>` + `display:block` 堆叠，是最稳的竖排。
>
> `--rot` / `--dy` / `--tr` 直接内联 8 组静态值，**不用随机**：同一页刷新两次必须一模一样。
>
> 缺口的物理含义是「笔画写断了」。所以缺口必须**垂直于笔画走向**（横画用竖口、竖画用横口），且**不得落在字的交叉处**——那会读成错字。仅在字的横画右端 1/3 处使用，是最稳的位置。

### 4.2 P1 · 逆光字（本期可选，先出样张）

两种形态，**同一元素只能用一种**：

**A. 纸白填充 + 单层暖 glow**

- 填充：纸色 `--paper-warm`（不是 `#fff`，避免在纸面上"打灯箱"）
- 描边：无，或 0.6px 墨色（`--lj-ink` @ 0.3）
- glow：`text-shadow: 0 0 6px rgba(255,201,129,.55)`，**只一层**，禁止叠 `0 0 2px` + `0 0 12px`
- 适用：夜景页、灯笼旁、逆光剪影前

```css
.ta--backlit{
  color:var(--paper-warm);
  text-shadow:0 0 6px rgba(255,201,129,.55);
  -webkit-text-stroke:.6px rgba(26,23,18,.28);
}
```

**B. 图形 / 折线穿字**

参考图 `4f8ac030` 的心电图线正**穿过多组字**，这是最强的一招，也是最容易做脏的一招。

- 折线只穿 **2–4 个字**，不得穿满整行
- 折线颜色：朱砂或冷青（坠入发光体配额），线宽 L1 或 L2
- 折线与字的关系：**线在上、字在下**，字被线压住的部分保持可读（线宽 ≤ 字笔画的 60%）
- 折线需有 1 处「尖峰」（幅度 2–3 倍基线），否则读不出"心跳"

```html
<div class="ta-thread">
  <div class="ta ta-v">…8 个字…</div>
  <svg class="ta-thread__line" viewBox="0 0 40 300" preserveAspectRatio="none">
    <path d="M 20 8 L 20 96 L 8 118 L 32 130 L 20 150 L 20 292"
          fill="none" stroke="var(--lj-shu)" stroke-width="2.2" stroke-linecap="round"/>
  </svg>
</div>
```

### 4.3 P2 · 真笔刷字：**本期不做**

真笔刷字需要笔画级矢量（每字 8–20 条带粗细变化的闭合路径）或书法字体文件。当前仓库**不引入外部字体文件**（纯静态、无构建、无 CDN 字体依赖），逐字手描 8 个字的成本远高于一期收益，因此：

- **结论：P2 不做，走廊最右始终保留两块「待开发」展位**（`index.html` L8116–8143，`BASE_TODO_X = [6.6, 10.4]`）。
- 这两块从「空板」升级为「施工中」的呈现方式见下。

#### 「待开发」→「施工中」的样张改法

现状（`index.html` L8124–8136）：512×600 canvas，纸色 `#e9dcc3` 底，虚线框 `rgba(70,46,20,.6)` / `lineWidth 6` / `dash [18,14]`，居中「待开发」104px，副标 30px「第 N 号展位 · 还空着」。

建议改法（**只改画布绘制参数，不改任何 3D 几何、不改 `.stage`**）：

| 项 | 现 | 建议 | 理由 |
|---|---|---|---|
| 主标 | 待开发（104px 宋体） | **施工中**（104px 宋体，字距 1.06） | 语气从「空着」变成「在做」，但仍是未完成 |
| 副标 | 第 N 号展位 · 还空着（30px） | **第 N 号展位 · 笔画正在晾干**（30px，`rgba(70,46,20,.62)`） | 保留编号，给出「为什么没做完」的可信解释 |
| 虚线框 | `[18,14]` 6px | 保留，另加**一条 45° 斜纹纸胶带**横跨左上角（宽 46px、长 210px、纸色 `#efe5d3` @0.85 + 1px 墨边 0.3） | 胶带是"施工现场"最省的符号，且与手账的胶带语汇（`pp-tape`）同源 |
| 进度记号 | 无 | 主标下方一行 **3 个 6px 墨点**，按 1.2s 周期依次亮起（`opacity .25 → .9`） | 唯一的动效，符合「动效 1.2–2.4s」 |
| REDUCED_MOTION | — | 3 点全部常亮 `opacity .55`，**不加**任何 `<animate>` | 退化为静态帧 |
| 主标位置 | `(256,262)` | `(256,246)`；副标 `(256,392)` → `(256,380)`；新增 3 点在 `y=306` | 给墨点留位 |

> 打样只用样张页的 §11 区块，`index.html` 里的 canvas 绘制代码**本阶段不动**，等确认后再改一处 `fillText` + 加 3 个 `arc`。

### 4.4 字体降级链与缺失检测

**链路**：`--kai → --serif → 系统默认`

```css
:root{
  /* 现有定义，不改 */
  --kai:  "KaiTi","STKaiti","Kaiti SC","FangSong",var(--serif);
  --serif:"Songti SC","STSong","Noto Serif CJK SC","Source Han Serif SC","SimSun",serif;
  /* 新增：艺术字专用，强制三级显式链，便于检测与截图对照 */
  --lj-font-art: var(--kai);
}
```

**检测方法（两道，任一道报缺失即视为降级）**：

```js
/* ① document.fonts.check：只对已声明的 @font-face 有效，系统字体永远返回 true，
      所以它只能否决、不能确认。仅作辅助。 */
const hasKaiByApi = document.fonts.check('16px KaiTi');

/* ② 画布测宽法（主判据）：同一串字在「候选字体」与「明确不存在的字体」下测宽，
      差值 < 2% 说明候选字体实际没生效，落到了同一个后备字体。 */
function ljFontProbe(font, sample = '永国骨氣龍'){
  const c = document.createElement('canvas').getContext('2d');
  const w = f => { c.font = `64px ${f}`; return c.measureText(sample).width; };
  const missing = w('"__lj_missing__"');     // 必然回落到系统默认
  const cand    = w(font);
  return { candidate: cand, missing, ratio: cand / missing, ok: Math.abs(cand / missing - 1) > 0.02 };
}
// 用法：ljFontProbe('KaiTi').ok === false → 楷体缺失，走 --serif；再探 serif，仍 false → 系统默认
```

> **本机实测**：样张页渲染时探针输出 `KaiTi 宽度 320.0 / 基准 320.0 / 比 1.000 → 缺失`，即当前沙箱环境**没有安装楷体**，P0 艺术字实际落在宋体上。这不是 bug——它正好验证了降级链在工作：缺口是纸色块叠出来的，与字体无关，字面从楷变宋后仍成立，只是字距要 +0.03 补偿。验收样张时请以这个状态为准；在装有楷体的机器上（macOS 的 STKaiti / Windows 的 KaiTi）会变成楷体，参数不变。

**缺失时的样张要求**（样张页 §10 三行并排）：

| 行 | `font-family` | 期望 |
|---|---|---|
| ① 目标 | `var(--kai)` | 楷体；缺失时自动落宋 |
| ② 强制降级 | `"__lj_missing_kai__", var(--serif)` | 宋体，字面更方、横细竖粗 |
| ③ 系统兜底 | `system-ui, sans-serif` | 无衬线，笔画等宽 |

三行必须**同一字号、同一字距、同一旋转序列**，只有 `font-family` 不同——这样差异才能归因到字体，而不是排版。

> 楷体缺失时 P0 墨线字仍然成立（缺口是纸色块叠出来的，与字体无关），但**需要把 `letter-spacing` 从 0.9 往上收 0.03**：宋体字面更满，原字距会显得挤。这条写进 `--lj-font-art` 的降级分支。

#### 风险卡（§4 整章）

- **影响范围**：P0 是纯 CSS/SVG 新增（`.ta*` 类），零影响。P1-A 的 `text-shadow` 若落到现有 `vtext` / `scroll` 版块（`LIBRARY` L2821–2824）会改动手账正文观感，**本期不套用**。P2 的「施工中」只改 `index.html` L8124–8136 的 canvas 绘制参数（4 处 `fillText` + 3 个弧），不动 `BASE_TODO_X`、不动几何体、不动 `.stage`。
- **验证方式**：样张页 §8 提供 8 字竖排与横排两版对照 + 「缺口开关」；§9 给 P1 两形态；§10 给字体三行与探针输出；§11 给「施工中」打样与 REDUCED_MOTION 对照。全部靠肉眼 + 面板数值。
- **回滚方式**：`.ta*` 样式与 DOM 为新增块，删除即回滚；「施工中」回滚只需还原 3 个字符串常量；字体链回滚即不引用 `--lj-font-art`。

---

## 5. Token 表

### 5.1 新增 token（全部纯新增，零风险）

```css
:root{
  /* —— 线稿 —— */
  --lj-ink:#1a1712;            /* 纯黑上限；线、阴影块、墨点共用 */
  --lj-w-main:2.2px;           /* L1 主轮廓 @1044 */
  --lj-w-inner:1.1px;          /* L2 内部线 @1044 */
  --lj-w-detail:0.8px;         /* L3 细节线 @1044（屏幕抬到 1.0） */
  --lj-gap:3px;                /* 断线缺口基准宽 */
  --lj-jitter:0.6px;           /* 抖线控制点偏移 */
  /* —— 排线 —— */
  --lj-hatch-gap:4px;
  --lj-hatch-angle:45deg;
  --lj-hatch-op:.40;
  /* —— 墨点 / 碎片 —— */
  --lj-shard-angle:20deg;
  /* —— 边缘光 —— */
  --lj-rim-color:#e6b36a;
  --lj-rim-cool:#8fb0b6;
  --lj-rim-width:3px;
  --lj-rim-glow:6px;
  /* —— 硬边阴影 —— */
  --lj-shade-color:#2b241c;
  --lj-shade-offset:3px;
  --lj-shade-op:.22;
  /* —— 发光体（每页 1 个） —— */
  --lj-emissive-warm:#e8b874;
  --lj-emissive-cool:color-mix(in srgb, #5b8aa6 55%, #1a1712 45%); /* ≈#3e5663 */
  /* —— 派生朱砂（不新增色相） —— */
  --lj-shu:color-mix(in srgb, var(--red) 86%, #c0272d 14%);          /* ≈#a03725 */
  /* —— 艺术字 —— */
  --lj-font-art:var(--kai);
}
```

> `color-mix()` 需 Chrome 111+/Safari 16.2+。降级写法：`--lj-emissive-cool:#3e5663; --lj-shu:#a03725;` 直接写死常量，二者视觉一致。

### 5.2 与元素 schema 的对接字段建议

**只给字段名建议，不改架构师的 schema 文档。** 命名遵循「`draw.<层>.<属性>`」，与本文件 §3.2 的图层顺序一一对应。

| 路径 | 类型 | 建议取值 | 对应规范 |
|---|---|---|---|
| `draw.line.main.width` | `number \| string` | `2.2`（设计 px）或 `"var(--lj-w-main)"` | §1.1 |
| `draw.line.main.opacity` | `number` | `1` | §1.1 |
| `draw.line.main.gap` | `{n:[1,2], w:[3,6], at:"mid"\|"preCorner"}` | `{n:[1,2], w:[3,6], at:"mid"}` | §1.2 |
| `draw.line.main.jitter` | `number` | `0.6` | §1.3 |
| `draw.line.main.taper` | `boolean` | `true` | §1.3 |
| `draw.line.main.seed` | `number` | 元素 id 哈希，保证可复现 | §1.3 |
| `draw.line.inner.width` / `.opacity` | `number` | `1.1` / `0.60–0.75` | §1.1 |
| `draw.line.detail.width` / `.opacity` | `number` | `0.8` / `0.55–0.70` | §1.1 |
| `draw.line.hatch` | `{angle,gap,op,w,taper,region}` | `{angle:45,gap:4,op:.4,w:1,taper:.2,region:"shade"}` | §1.4 |
| `draw.shade.color` | `string` | `"#2b241c"` | §2.3 |
| `draw.shade.opacity` | `number` | `0.18–0.28` | §2.3 |
| `draw.shade.offset` | `[dx,dy]` | `[3,3]`，方向由 `light.dir` 推导 | §2.3 |
| `draw.shade.blur` | `number` | **恒为 `0`**（校验用，非 0 即拒绝） | §2.3 |
| `draw.shade.edge` | `"hard"` | 固定值 | §2.3 |
| `draw.shade.mask` | `[[x,y],…]` | 3–8 个顶点 | §3.4 |
| `draw.rim.color` | `string` | `"#e6b36a"` / `"#8fb0b6"`（night） | §2.4 |
| `draw.rim.width` | `number` | `3` | §2.4 |
| `draw.rim.glow` | `number` | `6`（半径） | §2.4 |
| `draw.rim.arc` | `{center:number, half:35}` | `{center:light.dir, half:35}` | §2.4 |
| `draw.rim.maxLen` | `number` | `0.45`（占轮廓周长比例） | §2.4 |
| `draw.emissive.kind` | `"warm"\|"cool"` | 每页合计 1 个 | §2.5 |
| `draw.emissive.at` | `[x,y]` | 落在朝光侧 | §2.5 |
| `draw.emissive.r` / `.halo` | `number` | `12` / `2.5`（× r） | §2.5 |
| `draw.emissive.perPage` | `number` | **恒 ≤ 1**（校验用） | §2.5 |
| `draw.debris.dots` | `{n:[0,9], size:[.6,1,1.6], op:[.3,.55,.9]}` | 按 5:3:2 与 4:3:3 配比 | §1.5 |
| `draw.debris.shards` | `{n:[3,7], angle:20, spread:4, len:[6,22]}` | 同画面方向方差 ≤4° | §1.5 |
| `light.dir` | `0\|45\|…\|315` | 单元素唯一 | §2.5 |
| `palette.max` | `number` | **≤ 3**（校验用） | §2.1 |
| `tone` | `"paper"\|"night"` | 决定是否允许冷青发光 | §2.5 |
| `blackBudget` | `number` | `0.25`（单页纯黑面积上限） | §2.6 |
| `textart.mode` | `"ink"\|"backlit"\|"thread"` | P0=`ink`；P1=`backlit`/`thread` | §4.1–4.2 |
| `textart.dir` | `"v"\|"h"` | 竖排优先 | §4.1 |
| `textart.count` | `number` | `8`（竖排一列） | §4.1 |
| `textart.rot` | `number[]` | `[-1.5,…,1.4]` 固定 8 值 | §4.1 |
| `textart.dy` | `number[]` | `[0,-1,1,0,-1,1,0,-1]` | §4.1 |
| `textart.tracking` | `number[]` | `0.90–1.15` | §4.1 |
| `textart.gap` | `{p:.7, w:[1.5,2.5], len:[3,6]}` | 每字 0–1 处 | §4.1 |
| `textart.font` | `string` | `"var(--lj-font-art)"`，含降级链 | §4.4 |

---

## 6. 可量化验收标准

### 6.1 判据表

| # | 项 | 判据 | 阈值 | 测法 |
|---|---|---|---|---|
| 1 | **线宽** | 设计基准（`s=1`，即 1044px 渲染宽）下 L1 ∈ [2.0,2.5]、L2 ∈ [1.0,1.2]、L3 ≥ 1.0；**任意 `s`** 下屏幕值 ∈ [1.0,2.5] 且 L1 > L2 ≥ L3 不反转 | 全部命中 | `getComputedStyle().strokeWidth` + 容器宽反算 `s` |
| 2 | **无细于 0.5px 的线** | 任意描边的设备像素宽 ≥ 0.5 | 0 例外 | 同上 × DPR |
| 3 | **实体像素占比** | 包围盒内「着墨像素」（与纸色 `#f5ecdc` 至少一个通道差 >16）/ 包围盒面积 | **≤ 45%** | canvas 取样；分母是包围盒不是整页；平涂底色不计 |
| 4 | **三色上限** | 占比 ≥0.5% 的主色数（5bit/通道分桶；抗锯齿过渡色因占比不足被排除） | **≤ 3** | canvas 采样 + 直方图 |
| 5 | **单光源** | 所有 `draw.shade.offset` 方向角两两差 | **≤ 5°** | 由 schema 值直接算 |
| 6 | **rim 单向** | 边缘光只出现在 `light.dir ± 35°` 扇区 | 扇区外 0 像素 | 采样 rim 图层像素位置 |
| 7 | **发光体数量** | 每页 emissive 元素数 | **≤ 1** | schema 计数 |
| 8 | **纯黑面积** | relative luminance ≤ **0.10**（即 `#1a1712` 及更深）的像素 / 包围盒面积 | **≤ 25%**（小元素页 ≤12%） | canvas 采样 |
| 9 | **断线** | 闭合主轮廓缺口 1–2 处、宽 3–6px；单元素 ≤4 处 | 命中 | 缺口标记可视化 + 人工点数 |
| 10 | **主体占比** | 主体包围盒面积 / 画面面积 | 1/5–1/3（建议） | `getBBox()` |
| 11 | **墨点方向** | 同画面碎片方向方差 | **≤ 4°**，且均值 ∈ [15,25] | schema 值 |
| 12 | **艺术字** | 每字 \|rot\| ≤ 1.5°、\|dy\| ≤ 1px、tracking ∈ [0.9,1.15] | 全命中 | 读 CSS 变量序列 |
| 13 | **动效周期** | `stroke-dashoffset` 周期 | 1.2–2.4s | `getAnimations()[0].effect.getTiming().duration` |
| 14 | **REDUCED_MOTION** | `matchMedia('(prefers-reduced-motion: reduce)').matches` 为真时 | 无 `animation`、无 `<animate>`，画面 = 动画 t=0 帧 | 见 6.3 |

> **为什么纯黑阈值写 0.10 而不是 0.06**：`#1a1712` 的相对亮度约 **0.091**（sRGB 加权非线性）。写 0.06 会把墨线全部漏掉，统计恒为 0%。写 0.10 恰好包含 `#1a1712`，同时把正文墨 `#221e19`（≈0.12）排除在外——它不算「纯黑」。

### 6.2 一键验收集（粘到控制台）

```js
/* 线稿/艺术字验收：返回 {pass, fail[]}。在样张页或任意含 .lj-canvas 的页面可用。
   BB 是主体包围盒，按实际元素改。 */
async function ljAudit(root = document.querySelector('.lj-canvas'), BB = { x: 470, y: 122, w: 470, h: 670 }){
  const fail = [], ok = (c, m) => { if (!c) fail.push(m); };
  const svg = root.querySelector('svg');
  const DPR = Math.min(devicePixelRatio || 1, 2);

  /* 1+2 线宽 */
  svg.querySelectorAll('[stroke-width]').forEach(el => {
    const w = parseFloat(getComputedStyle(el).strokeWidth);
    if (!(w >= 1.0)) fail.push(`线宽 <1.0px: ${el.tagName} ${w}`);
    if (w * DPR < 0.5) fail.push(`设备像素 <0.5px: ${w * DPR}`);
  });

  /* 3+4+8 像素统计：栅格化后在包围盒内取样 */
  const xml = new XMLSerializer().serializeToString(svg);
  const img = new Image();
  img.src = URL.createObjectURL(new Blob([xml], { type: 'image/svg+xml' }));
  await img.decode();
  const cv = Object.assign(document.createElement('canvas'), { width: 1044, height: 760 });
  const ctx = cv.getContext('2d');
  ctx.drawImage(img, 0, 0, 1044, 760);
  const d = ctx.getImageData(0, 0, 1044, 760).data;

  let solid = 0, black = 0;
  const history = new Map();           /* 变量名 history：避免与 Map 变量混淆 */
  const PAPER = [0xf5, 0xec, 0xdc];
  for (let y = BB.y; y < BB.y + BB.h; y++){
    for (let x = BB.x; x < BB.x + BB.w; x++){
      const i = (y * 1044 + x) * 4, a = d[i + 3];
      if (a <= 8) continue;
      /* 实体 = 与纸色通道差 >16 的着墨像素；平涂底色不算实心 */
      const dv = Math.max(Math.abs(d[i] - PAPER[0]), Math.abs(d[i + 1] - PAPER[1]),
                          Math.abs(d[i + 2] - PAPER[2]));
      if (dv > 16) solid++;
      const lum = (0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2]) / 255;
      if (a > 200 && lum <= 0.10) black++;
      if (a > 200){
        const k = (d[i] >> 3) + ',' + (d[i + 1] >> 3) + ',' + (d[i + 2] >> 3);
        history.set(k, (history.get(k) || 0) + 1);
      }
    }
  }
  const total = BB.w * BB.h;
  const colors = [...history.values()].filter(v => v / total >= 0.005).length;
  ok(solid / total <= 0.45, `包围盒实体 ${(solid / total * 100).toFixed(1)}% > 45%`);
  ok(black / total <= 0.25, `纯黑 ${(black / total * 100).toFixed(1)}% > 25%`);
  ok(colors <= 3, `主色数 ${colors} > 3`);

  /* 14 REDUCED_MOTION */
  const rm = matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (rm){
    ok(!svg.querySelector('animate,animateTransform,animateMotion'), 'REDUCED_MOTION 下仍有 SMIL');
    ok(document.getAnimations().every(a => a.playState === 'finished' || a.effect?.getTiming().iterations === 0),
       'REDUCED_MOTION 下仍有 CSS 动画');
  }
  return { pass: fail.length === 0, fail };
}
```

### 6.3 REDUCED_MOTION 退化规则

| 项 | 正常 | REDUCED_MOTION |
|---|---|---|
| 描边动效 | `stroke-dashoffset` 1.2–2.4s 无限循环 | `animation:none`，`dashoffset:0`，即**完整线稿一帧** |
| 碎片飘移 | 缓慢位移 + 透明呼吸 | 静态定格在 t=0 位置 |
| 发光体 | 呼吸 1.6–2.4s | 常亮，`opacity` 取中间值（0.62） |
| 「施工中」三点 | 1.2s 依次亮起 | 三点常亮 0.55 |
| 人物 | 呼吸起伏（可选） | 完全静止 |
| 判据 | — | 画面必须等于动画的 t=0 帧，**不能只是"关掉动效后变空白"** |

现有实现可参照 `index.html` 的 `REDUCED_MOTION` 常量（L2876）与 `fallingPetal()`（L2889–2901）的写法：`if (REDUCED_MOTION) return '';`——**宁可不出这个元素，也不要出一个卡在 t=0 之外的元素**。

---

## 7. 影响范围 / 验证 / 回滚 总表

### 7.1 纯新增（零风险，可先行合入）

| 规范项 | 落点 | 影响范围 | 验证 | 回滚 |
|---|---|---|---|---|
| 全部 `--lj-*` token | `:root` 追加 | 无（未被引用） | 页面截图与改前逐像素 diff，必须 0 差异 | 删 19 行 |
| `.lj-l1/.lj-l2/.lj-l3` 档位类 | 新样式块 | 无 | 样张页三档并排 | 删类 |
| `ljRand/ljSegs/ljJitter/ljGap/ljD` | 新增函数 | 无 | 固定 seed 三次渲染一致 | 删函数 |
| `ljHatch` | 新增函数 | 无 | 排线不出多边形 | 删函数 |
| `.ta*` 艺术字 | 新样式 + DOM | 无 | §8/§9/§10 样张 | 删块 |
| 本文件与样张页 | `docs/protocol/` | 无 | 独立打开 | 删文件 |

### 7.2 需回归（会改动现有 43 个元素，逐张过）

| 分组 | 数量 | 位置 | 会被什么改动 | 回归要点 |
|---|---|---|---|---|
| 像素（`px-*`） | 19 | `STICKER_DEFS` L2838–2857 | **不受影响**（1 单位方块，无 px 描边） | 免除；仅确认没被误挂 `.lj-l*` |
| 纸绘（`pp-*`） | 6 | L2859–2864 | 加 hatch + 改硬边阴影 | 6 张逐个看阴影是否越出轮廓、排线是否盖线 |
| 矢量（`cs-*`） | 6 | L2866–2871 | 线宽从混合值统一到 L1/L2 | 6 张逐个量线宽，确认无 <1.0px |
| 手绘 | 8 | `STICKER_DEFS` 上半（`plum/bamboo/snow/lantern/bottle/drink/dish/keyboard`） | 断线 + 收尖 | 8 张逐个看缺口是否落在交点/重心 |
| 局部件（`LOCAL_STICKERS`） | 4 | L2904 起 | 线宽 / 阴影 | 4 件逐个看 `viewBox` 缩放后的实际线宽 |
| `cs-ink` 特例 | 1 | L2869 | 墨点叠加会与本体语义重复 | **禁止**加 `lj-debris` |

> 43 个元素的回归不需要一次做完：建议先只对新元素启用规范，旧元素进「第二批」，见决策点 2。

### 7.3 明确禁止（破坏性，本阶段一律不动）

| 项 | 位置 | 为什么禁止 |
|---|---|---|
| `.stage` 六层渐变 | L47–56 | 全站纸感地基 |
| `.column::before` 专栏光斑 | L1041–1048 | 十六页的纸面气氛 |
| 夜灯 `.stage::before/.column::after` | L1443–1464 | 唯一的暖光系统，改动会与 rim 打架 |
| `--red` 值本身 | L14 | 全站强调色锚点 |
| `PIXEL_PAL` 任何色值 | L3023–3028 | 像素矩阵是核心产出 |
| `发帖内容.md` / `vendor/three.module.js` | — | 内容配置与第三方产物 |
| 整篇格式化 `index.html` | — | 10.2k 行内联，格式化会淹掉所有 diff |

---

## 8. 待用户确认的决策点

1. **L3 细节线接受「屏幕 1.0px 硬下限 + 靠透明度弱化」吗？** 设计值 0.8px 在 DPR=1 下会糊成 0.4px 灰线，本规范选择抬到 1.0px 再降到 0.62 透明度。若你更想要"真的细"，需要在 DPR≥2 才启用 0.8px（多一条运行时判断）。
2. **43 个既有贴纸本轮就套 L1/L2 档位，还是只对新元素生效？** 前者要逐张回归（§7.2），后者可用「新元素带规范、旧元素第二批」的方式零风险推进。
3. **冷青发光是否只在 `data-light="night"` 下允许？** 现在写的是「建议仅夜景」，如果放宽到任意时段，`4f8ac030` 那种电流感会更足，但与「纸感暖调」的距离会拉近一档。
4. **P0 艺术字先用系统楷体（缺字落宋），还是先手描 8 个 SVG 字？** 楷体路线零成本、但缺口只能靠纸色块"擦"；手描路线缺口与收笔完全可控，但 8 个字是一次不小的绘制工作量。
5. **「施工中」是替换现有两块展位的文案，还是新增第三、四块？** 替换最省（只改 canvas 绘制），新增则要动 `BASE_TODO_X` 数组与长廊排布。
