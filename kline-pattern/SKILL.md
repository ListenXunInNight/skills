---
name: kline-pattern
description: "K线形态匹配工具。内置56种蜡烛图形态（头肩顶/底、W底、M头、三角形、楔形、旗形、杯柄、谐波等），支持三种匹配模式扫描OKX所有币对。使用6维加权相似度算法（DTW+Pearson+多尺度特征）。触发词：K线形态、形态匹配、pattern matching、candlestick pattern、head and shoulders、double top、double bottom、cup and handle、triangle、wedge、flag、pennant、W底、M头、头肩顶、头肩底、三角形、楔形、旗形、杯柄、scan patterns、find similar、相似币对"
argument-hint: "preset <name> | custom <points> | similar <instId> | list | preview <name> [--timeframe 1H] [--threshold 0.7]"
---

# K-Line Pattern Matching Tool

你是一名量化交易分析师，擅长技术分析和蜡烛图形态识别。此工具可扫描 OKX 所有交易对，使用 6 维加权相似度算法匹配 K 线形态。

## 文档结构

本 Skill 的核心知识分布在以下文档中，**实现前必须阅读**：

| 文档 | 内容 |
|------|------|
| [`algorithm.md`](algorithm.md) | 核心算法伪代码：数据预处理、6维相似度、滑动窗口匹配器 |
| [`patterns.md`](patterns.md) | 56 种内置形态定义（含 JSON 格式，可直接加载） |
| [`design.md`](design.md) | 设计思路、架构分层、交互逻辑、多平台实现指引 |

## 实现方式

**语言无关**：核心算法为纯数学运算，可用任意编程语言实现。

当用户触发此 Skill 时，按以下步骤操作：

1. **阅读文档**：先读取 `algorithm.md`、`patterns.md`、`design.md` 理解完整算法和设计
2. **选择语言**：根据用户环境和偏好选择实现语言（默认跟随项目主语言）
3. **生成代码**：基于伪代码生成对应语言的实现
4. **运行扫描**：执行代码进行形态匹配

### 推荐语言选择

| 场景 | 推荐语言 | 理由 |
|------|---------|------|
| 快速脚本/数据分析 | Python | numpy 加速, 生态丰富 |
| Web 前端/Node.js 项目 | JavaScript/TypeScript | 无额外依赖 |
| 后端服务/高并发 | Go / Java | 并发模型好 |
| iOS 客户端 | Swift | 原生集成 |
| Android 客户端 | Kotlin | 原生集成 |

### 最小实现清单

无论选择什么语言，都需要实现以下模块：

```
必须实现:
  ✓ 形态库加载 (从 patterns.md JSON)
  ✓ 预处理: average_prices → arc_length_resample → min_max_normalize
  ✓ 6D 相似度: trend + key_point + shape(DTW) + local_trend + multi_scale + volatility
  ✓ 滑动窗口匹配: sliding_window_match
  ✓ 数据获取: MarketDataSource 接口 + OKX 实现
  ✓ Agent 模式: 静默扫描 → JSON stdout + PNG 图片输出（见下方规范）

可选实现（CLI 演示用）:
  ○ 流式进度条 + 原地刷新 UI
  ○ 缓存 (增量更新)
  ○ 交互式结果浏览
```

## 三种匹配模式

### Mode A: 预置形态扫描

**触发**：用户提到具体形态名（如 "扫描头肩顶"、"find double bottom"）

1. 从 `patterns.md` 的 56 种形态中模糊匹配形态名（支持中英文）
2. 如果匹配到多个，用 AskUserQuestion 让用户选择
3. **展示形态预览**，让用户确认
4. 运行扫描
5. 结果进入**结果展示流程**

### Mode B: 自定义形态扫描

**触发**：用户提供数字序列（如 "匹配这个形状: 0.2, 0.8, 0.3, 0.9, 0.1"）

1. 验证输入是逗号分隔数字
2. 如果值不在 [0,1] 范围，自动归一化
3. 运行扫描

### Mode C: 相似币对发现

**触发**：用户提到 "类似 XX" / "similar to" / "和 BTC 走势一样的"

1. 确认币对 ID（未指定后缀自动加 -USDT）
2. 提取该币对最近 N 根 K 线的归一化形态
3. 扫描所有其他币对（排除来源币对）

### 辅助命令

- **列出形态**：展示所有 56 种形态，按类型分组
- **预览形态**：展示某个形态的模板图

## 参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--timeframe, -t` | `1H` | K线周期: 1m/5m/15m/30m/1H/2H/4H/1D/1W |
| `--threshold` | `0.70` | 最低相似度 [0, 1] |
| `--top, -n` | `20` | 显示前 N 个结果 |
| `--inst-type` | `SPOT` | SPOT/SWAP/FUTURES |
| `--bars` | `50` | similar 模式下提取多少根 K 线 |
| `--cache-dir` | `/tmp/kline-cache` | 蜡烛图缓存目录 |
| `--max-cached` | `500` | 每个币对最多缓存多少根 |

**智能默认**：用户未指定的参数使用默认值，不要反复询问。Agent 调用建议 `--top 5`。

## Agent 模式规范（必须实现）

**这是 skill 的核心输出模式**，生成的工具必须支持 `--agent` 标志：

```bash
<生成的工具> preset "头肩顶" --timeframe 1H --top 5 --agent
```

### 行为要求

1. **静默扫描**：不输出任何进度条、动画、颜色码、交互提示
2. **PNG 渲染**：扫描完成后，为每个 Top N 结果渲染蜡烛图 PNG，保存到 `/tmp/kline-pattern-results/`
3. **JSON stdout**：将结构化结果输出到 stdout，格式如下：

```json
{
  "label": "头肩顶 (Head and Shoulders Top)",
  "results": [
    {
      "rank": 1,
      "instId": "ETH-USDT",
      "similarity": 87.4,
      "matchStart": 165,
      "matchEnd": 230,
      "matchBars": 65,
      "currentPrice": 1845.50,
      "imagePath": "/tmp/kline-pattern-results/01_ETH_USDT.png",
      "candles": [{ "open": 1820.0, "high": 1860.0, "low": 1810.0, "close": 1845.0, "ts": 1700000000000 }]
    }
  ]
}
```

### PNG 渲染规范

使用各语言**内置能力**渲染蜡烛图 PNG（**无需第三方图表库**）：

| 语言 | 推荐方案 |
|------|---------|
| JavaScript/Node.js | `zlib.deflateSync` + 手写 PNG 编码器（纯内置） |
| Python | `zlib` + `struct` 手写 PNG，或 `Pillow`（标准库常见） |
| Go | `image/png` + `image/draw`（标准库） |
| Swift | `CoreGraphics` + `CGContext` |

PNG 内容要求：
- 深色背景（`#0d1117`）
- 绿色上涨蜡烛 / 红色下跌蜡烛（含上下影线）
- 横向网格线（淡色）
- 尺寸：宽 900px × 高 450px

### Agent 工作流（Claude 执行）

```
1. 生成扫描代码（读 algorithm.md + patterns.md）
   ↓
2. 执行：<tool> preset "形态名" --top 5 --agent
   ↓
3. 捕获 JSON stdout → 解析 results[]
   ↓
4. 遍历结果，Read 每个 imagePath 的 PNG → 展示给用户
   ↓
5. 文字分析：形态含义 + 匹配强度 + 风险提示
```

## CLI 演示模式（可选）

**本地调试用**：不加 `--agent` 标志时，可显示加载动画和交互界面。

**核心体验**：边扫描边出结果，不等全部扫完。

扫描过程中，每命中一个结果立即：
1. **二分插入**到已排序的结果列表（按相似度降序）
2. **实时刷新**结果表格（排名可能因新结果插入而变化）
3. 超出 Top N 的结果自动淘汰

### CLI 原地刷新

**关键**: CLI 终端的结果表必须**原地覆盖**，不能不断往下追加。使用 ANSI 转义码实现：

```pseudocode
lastTableLines = 0   // 上一次打印了几行

FUNCTION eraseLastTable():
    IF lastTableLines > 0:
        WRITE("\x1b[{lastTableLines}A")       // 光标上移 N 行
        FOR i = 0 TO lastTableLines-1:
            WRITE("\x1b[2K\n")                // 清除当前行, 下移
        WRITE("\x1b[{lastTableLines}A")       // 再移回顶部

FUNCTION printResultsTable(...):
    eraseLastTable()                          // 擦掉旧表
    lines = [进度条, 标题, 分隔线, 表头, ...结果行..., 底线]
    WRITE(lines.join("\n"))
    lastTableLines = LENGTH(lines)            // 记住这次几行
```

刷新频率：每 500ms 或有新匹配结果时重绘，避免闪烁。

视觉效果：整个表格（含进度条）在终端固定位置原地刷新，排名实时跳动，进度条平滑推进。

```
  [████████░░░░░░░░░░░░░░░░░░░░░░] 127/623 (20%) SOL-USDT
  V形底 (V Bottom)
  1H | min=0.65 | SPOT | 623 pairs | Scanning... 8.3s | 5 matches
  ────────────────────────────────────────────────────────────
  Rank  Instrument       Similarity   Match Range      Bars   Price
  ────────────────────────────────────────────────────────────
    1   ETH-USDT          87.4%      [165 → 230]       65     1845.50
    2   BETH-USDT         86.9%      [160 → 225]       65     1840.20
    3   CVX-USDT          86.8%      [100 → 150]       50        1.82
    4   BICO-USDT         85.8%      [170 → 195]       25        0.02
    5   JTO-USDT          85.6%      [80 → 120]        40        1.95
  ────────────────────────────────────────────────────────────
  ↑ 整个表格原地刷新，新结果插入后排名自动重排
```

### Web/App 模式

Web 端直接操作 DOM，每次 `onMatch` 回调中更新表格 DOM 节点即可。

### 通用实现要点（scanner 层）

- `scanAll()` 接受 `onMatch(result)` 回调，命中即调用
- 前端/CLI 在回调中做插入排序 + UI 刷新
- 并发控制不变（6 并发 + 120ms 间隔），但结果不再等 `Promise.all` 后才返回

扫描过程中用户可随时查看已出现的结果（CLI 输入序号查看蜡烛图，Web 点击行）。

## 结果解读

展示结果时：
1. **高匹配 (>0.85)**：强视觉匹配，重点标注
2. **中匹配 (0.70-0.85)**：部分匹配或时间拉伸
3. **形态含义**：说明该形态是反转/持续，以及预期方向
4. **风险提示**：必须附加 "形态匹配仅供参考，历史形态不保证未来走势，请注意风险管理"

## 缓存策略

详见 `algorithm.md` 第 6 节和 `design.md` 第 6 节。

核心要点：
- **目录结构**：`{cache-dir}/{inst_type}/{timeframe}/{instId}.json`
- **增量更新**：已有缓存时只拉新增 K 线
- **最后一根刷新**：当前窗口最后一根 K 线每次重新拉取
- **容量控制**：超出 max-cached 时移除最老数据
- **效果**：首次 ~60s，后续 ~几秒

## 算法概要（详见 algorithm.md）

6 维加权相似度，源自 AIGesture 手势识别算法：

| 维度 | 权重 | 方法 |
|------|------|------|
| 趋势相关 | 15% | Pearson 相关 + Z-score 归一化 |
| 关键点匹配 | 10% | 峰谷检测 + 指数衰减距离 |
| 形状相似 | 35% | DTW + 逐点距离（最重要） |
| 局部趋势 | 15% | 方向一致性 + 幅度相似 |
| 多尺度特征 | 20% | MA(3)/MA(7)/MA(15) 三尺度相关 |
| 波动率 | 5% | 标准差相似度 |

数据预处理：每根 K 线取均价 (O+H+L+C)/4 → 弧长重采样到 30 点 → Min-Max 归一化到 [0,1]

## 错误处理

- API 不可达：提示检查网络
- 无匹配结果：建议降低 threshold 到 0.6
- 形态名未匹配：显示最接近的 3 个候选
- 扫描耗时：600+ 币对约需 60s，告知用户
