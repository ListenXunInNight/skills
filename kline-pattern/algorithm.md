# K-Line Pattern Matching - Core Algorithm

> 语言无关的算法文档。可用 JavaScript / Python / Java / Go / Swift / Kotlin 等任意语言实现。

---

## 目录

1. [数据结构](#1-数据结构)
2. [数据预处理流水线](#2-数据预处理流水线)
3. [6 维加权相似度算法](#3-六维加权相似度算法)
4. [滑动窗口匹配器](#4-滑动窗口匹配器)
5. [三种匹配模式](#5-三种匹配模式)
6. [缓存策略](#6-缓存策略)
7. [OKX API 接口](#7-okx-api-接口)

---

## 1. 数据结构

```
Candle {
    timestamp: uint64       // Unix 毫秒时间戳
    open:      float64      // 开盘价
    high:      float64      // 最高价
    low:       float64      // 最低价
    close:     float64      // 收盘价
    volume:    float64      // 成交量
}

Pattern {
    name:         string        // 英文名, e.g. "Head and Shoulders Top"
    name_zh:      string        // 中文名, e.g. "头肩顶"
    key_points:   float64[]     // 归一化模板 [0,1], 5~12 个点描述形状
    pattern_type: enum          // Reversal | Continuation | Harmonic
    trend_before: enum          // Bullish | Bearish | Any
    description:  string        // 人类可读描述
}

MatchResult {
    inst_id:       string       // 币对 ID, e.g. "BTC-USDT"
    similarity:    float64      // 最终得分 [0, 1]
    match_start:   int          // 匹配起始 bar 索引
    match_end:     int          // 匹配结束 bar 索引
    match_bars:    int          // 窗口大小
    current_price: float64      // 当前价格
    candles:       Candle[]     // 匹配到的 K 线段
}

ScanConfig {
    timeframe: string           // "1H", "4H", "1D" 等
    threshold: float64          // 最低相似度, 默认 0.70
    top_n:     int              // 返回前 N 个结果, 默认 20
    inst_type: string           // "SPOT" | "SWAP" | "FUTURES"
}
```

---

## 2. 数据预处理流水线

**流程**: 原始 K 线 → 均价 → 弧长重采样(30 点) → Min-Max 归一化

### 2.1 均价提取

```pseudocode
FUNCTION average_prices(candles):
    RETURN [( c.open + c.high + c.low + c.close ) / 4  FOR c IN candles]
```

### 2.2 弧长重采样 (Arc-Length Resampling)

**核心思想**: 不按时间等距采样，而是沿曲线弧长等距采样，保留视觉曲率特征。

```pseudocode
FUNCTION arc_length_resample(values, target_count=30):
    n = LENGTH(values)
    IF n == 0: RETURN []
    IF n == 1: RETURN ARRAY(target_count, values[0])
    IF n == target_count: RETURN COPY(values)

    // Step 1: 构建 (x, y) 折线, x 均匀分布在 [0, 1]
    points = []
    FOR i = 0 TO n-1:
        x = i / (n - 1)
        y = values[i]
        points.APPEND( (x, y) )

    // Step 2: 计算累积弧长
    cum_dist = ARRAY(n, 0.0)
    FOR i = 1 TO n-1:
        dx = points[i].x - points[i-1].x
        dy = points[i].y - points[i-1].y
        cum_dist[i] = cum_dist[i-1] + SQRT(dx*dx + dy*dy)

    total_dist = cum_dist[n-1]
    IF total_dist == 0: RETURN ARRAY(target_count, values[0])

    // Step 3: 沿弧长等距放置 target_count 个点
    step = total_dist / (target_count - 1)
    result = []

    FOR i = 0 TO target_count-1:
        target_d = i * step

        // 二分查找包含 target_d 的线段
        seg = BINARY_SEARCH(cum_dist, target_d)
        seg = CLAMP(seg, 0, n-2)

        // 线段内线性插值
        seg_len = cum_dist[seg+1] - cum_dist[seg]
        t = IF seg_len > 0 THEN (target_d - cum_dist[seg]) / seg_len ELSE 0
        y = points[seg].y + (points[seg+1].y - points[seg].y) * t
        result.APPEND(y)

    RETURN result
```

### 2.3 Min-Max 归一化

```pseudocode
FUNCTION min_max_normalize(values):
    min_val = MIN(values)
    max_val = MAX(values)
    range = max_val - min_val
    IF range == 0: RETURN ARRAY(LENGTH(values), 0.5)
    RETURN [(v - min_val) / range  FOR v IN values]
```

### 2.4 Z-Score 归一化

```pseudocode
FUNCTION z_score_normalize(values):
    n = LENGTH(values)
    mean = SUM(values) / n
    variance = SUM([(v - mean)^2  FOR v IN values]) / n
    std_dev = SQRT(variance)
    IF std_dev == 0: RETURN ARRAY(n, 0.0)
    RETURN [(v - mean) / std_dev  FOR v IN values]
```

### 2.5 预处理入口

```pseudocode
// 处理 K 线数据 → 可比较的归一化序列
FUNCTION prepare_prices(candles, fixed_points=30):
    avg = average_prices(candles)
    resampled = arc_length_resample(avg, fixed_points)
    RETURN min_max_normalize(resampled)

// 处理形态模板 → 可比较的归一化序列
FUNCTION prepare_pattern(key_points, fixed_points=30):
    resampled = arc_length_resample(key_points, fixed_points)
    RETURN min_max_normalize(resampled)
```

---

## 3. 六维加权相似度算法

**灵感来源**: AIGesture 手势识别算法，适配 K 线形态匹配。

### 权重常量

| 维度 | 权重 | 角色 |
|------|------|------|
| D1 趋势相关 | **15%** | 整体方向一致性 |
| D2 关键点匹配 | **10%** | 峰谷位置和值 |
| D3 形状相似 | **35%** | 核心形状（最重要） |
| D4 局部趋势 | **15%** | 逐段方向和幅度 |
| D5 多尺度特征 | **20%** | 不同时间尺度的趋势 |
| D6 波动率匹配 | **5%** | 振幅范围一致性 |

```pseudocode
CONST W_TREND      = 0.15
CONST W_KEY_POINT  = 0.10
CONST W_SHAPE      = 0.35
CONST W_LOCAL_TREND = 0.15
CONST W_MULTI_SCALE = 0.20
CONST W_VOLATILITY  = 0.05
```

### 3.1 D1: 趋势相关 (Pearson Correlation)

```pseudocode
FUNCTION pearson_correlation(x, y):
    n = MIN(LENGTH(x), LENGTH(y))
    IF n < 2: RETURN 0.0

    mean_x = SUM(x[0..n]) / n
    mean_y = SUM(y[0..n]) / n

    cov = 0, var_x = 0, var_y = 0
    FOR i = 0 TO n-1:
        dx = x[i] - mean_x
        dy = y[i] - mean_y
        cov   += dx * dy
        var_x += dx * dx
        var_y += dy * dy

    denom = SQRT(var_x * var_y)
    IF denom == 0: RETURN 0.0
    RETURN cov / denom

FUNCTION trend_similarity(pattern, candidate):
    // 原始 Pearson 相关
    raw_corr = pearson_correlation(pattern, candidate)
    raw_sim  = (raw_corr + 1) / 2    // 映射 [-1,1] → [0,1]

    // Z-score 归一化后的 Pearson 相关
    z_pattern   = z_score_normalize(pattern)
    z_candidate = z_score_normalize(candidate)
    z_corr = pearson_correlation(z_pattern, z_candidate)
    z_sim  = (z_corr + 1) / 2

    // 混合: 60% 原始 + 40% Z-score
    RETURN raw_sim * 0.6 + z_sim * 0.4
```

### 3.2 D2: 关键点匹配 (Key Point Matching)

```pseudocode
CONST KEY_POINT_THRESHOLD = 0.05   // 振幅的 5%

// 提取局部极值点（峰和谷）
FUNCTION extract_key_points(values, threshold):
    n = LENGTH(values)
    IF n < 3: RETURN [0, 1, ..., n-1]

    key_points = [0]    // 始终包含首点
    FOR i = 1 TO n-2:
        is_peak   = values[i] > values[i-1] AND values[i] > values[i+1]
        is_trough = values[i] < values[i-1] AND values[i] < values[i+1]
        IF is_peak OR is_trough:
            diff = ABS(values[i] - MIN(values[i-1], values[i+1]))
            IF diff > threshold:
                key_points.APPEND(i)
    key_points.APPEND(n-1)   // 始终包含末点
    RETURN key_points

FUNCTION key_point_similarity(pattern, candidate):
    pattern_kp   = extract_key_points(pattern, KEY_POINT_THRESHOLD)
    candidate_kp = extract_key_points(candidate, KEY_POINT_THRESHOLD)

    // 数量相似度
    count_sim = 1.0 - ABS(LEN(pattern_kp) - LEN(candidate_kp))
                      / MAX(LEN(pattern_kp), LEN(candidate_kp))

    min_kp = MIN(LEN(pattern_kp), LEN(candidate_kp))
    IF min_kp == 0: RETURN 0.0

    pos_matches = 0, val_matches = 0
    FOR i = 0 TO min_kp-1:
        g_idx = pattern_kp[i]
        p_idx = candidate_kp[i]

        // 位置匹配: 指数衰减
        g_pos = g_idx / MAX(LEN(pattern) - 1, 1)
        p_pos = p_idx / MAX(LEN(candidate) - 1, 1)
        pos_matches += EXP(-ABS(g_pos - p_pos) * 5.0)

        // 值匹配: 指数衰减
        val_matches += EXP(-ABS(pattern[g_idx] - candidate[p_idx]) * 5.0)

    pos_matches /= min_kp
    val_matches /= min_kp

    // 混合: 40% 位置 + 60% 值
    RETURN count_sim * (pos_matches * 0.4 + val_matches * 0.6)
```

### 3.3 D3: 形状相似 (DTW + Point-by-Point) — **最重要，35%**

#### DTW (Dynamic Time Warping)

```pseudocode
FUNCTION dtw_distance(x, y):
    n = LENGTH(x)
    m = LENGTH(y)

    // 滚动数组优化: 只需两行, 空间 O(m)
    prev = ARRAY(m+1, +INFINITY)
    curr = ARRAY(m+1, +INFINITY)
    prev[0] = 0.0

    FOR i = 1 TO n:
        curr[0] = +INFINITY
        FOR j = 1 TO m:
            cost = ABS(x[i-1] - y[j-1])
            curr[j] = cost + MIN(prev[j], curr[j-1], prev[j-1])
        SWAP(prev, curr)
        FILL(curr, +INFINITY)

    RETURN prev[m] / (n + m)   // 归一化

FUNCTION shape_similarity(pattern, candidate):
    // DTW 分量
    dtw_dist = dtw_distance(pattern, candidate)
    dtw_sim  = EXP(-dtw_dist * 2.0)

    // 逐点距离分量
    n = MIN(LENGTH(pattern), LENGTH(candidate))
    IF n == 0: RETURN dtw_sim

    total_dist = 0, max_dist = 0
    FOR i = 0 TO n-1:
        d = ABS(pattern[i] - candidate[i])
        total_dist += d
        max_dist = MAX(max_dist, d)

    avg_dist = total_dist / n
    dist_sim     = EXP(-avg_dist * 4.0)
    max_dist_sim = EXP(-max_dist * 2.0)
    simple_sim   = dist_sim * 0.7 + max_dist_sim * 0.3

    // 混合: 50% DTW + 50% 逐点
    RETURN dtw_sim * 0.5 + simple_sim * 0.5
```

### 3.4 D4: 局部趋势 (Local Trend)

```pseudocode
FUNCTION local_trend_similarity(pattern, candidate):
    n = MIN(LENGTH(pattern), LENGTH(candidate))
    IF n < 2: RETURN 0.0

    trend_matches = 0
    magnitude_sim = 0.0

    FOR i = 1 TO n-1:
        g_delta = pattern[i] - pattern[i-1]
        p_delta = candidate[i] - candidate[i-1]

        same_direction = (g_delta >= 0 AND p_delta >= 0) OR
                         (g_delta < 0  AND p_delta < 0)

        IF same_direction:
            trend_matches += 1
            g_mag = ABS(g_delta)
            p_mag = ABS(p_delta)
            max_mag = MAX(g_mag, p_mag)
            IF max_mag > 0:
                magnitude_sim += 1.0 - ABS(g_mag - p_mag) / max_mag

    steps = n - 1
    direction_sim = trend_matches / steps
    magnitude_sim = magnitude_sim / steps

    // 混合: 60% 方向 + 40% 幅度
    RETURN direction_sim * 0.6 + magnitude_sim * 0.4
```

### 3.5 D5: 多尺度特征 (Multi-Scale Features)

```pseudocode
FUNCTION moving_average(values, window):
    IF LENGTH(values) < window: RETURN []
    result = []
    sum = SUM(values[0..window])
    result.APPEND(sum / window)
    FOR i = window TO LENGTH(values)-1:
        sum += values[i] - values[i - window]
        result.APPEND(sum / window)
    RETURN result

FUNCTION multi_scale_features(values):
    short  = moving_average(values, 3)    // 短期
    medium = moving_average(values, 7)    // 中期
    long   = moving_average(values, 15)   // 长期
    RETURN (short, medium, long)

FUNCTION multi_scale_similarity(pattern, candidate):
    (g_short, g_medium, g_long) = multi_scale_features(pattern)
    (p_short, p_medium, p_long) = multi_scale_features(candidate)

    pairs = [
        (g_short,  p_short,  0.3),   // 短期权重 30%
        (g_medium, p_medium, 0.4),   // 中期权重 40%
        (g_long,   p_long,   0.3),   // 长期权重 30%
    ]

    total = 0, weight_sum = 0
    FOR (g, p, weight) IN pairs:
        IF LENGTH(g) == LENGTH(p) AND LENGTH(g) > 0:
            corr = pearson_correlation(g, p)
            sim = (corr + 1) / 2
            total += sim * weight
            weight_sum += weight

    IF weight_sum > 0: RETURN total / weight_sum
    RETURN 0.5   // fallback
```

### 3.6 D6: 波动率匹配 (Volatility Match)

```pseudocode
FUNCTION volatility(values):
    IF LENGTH(values) == 0: RETURN 0.0
    n = LENGTH(values)
    mean = SUM(values) / n
    variance = SUM([(v - mean)^2 FOR v IN values]) / n
    RETURN SQRT(variance)

FUNCTION volatility_similarity(pattern, candidate):
    g_vol = volatility(pattern)
    p_vol = volatility(candidate)
    max_vol = MAX(g_vol, p_vol)
    IF max_vol > 0:
        RETURN 1.0 - MIN(ABS(g_vol - p_vol) / max_vol, 1.0)
    RETURN 1.0
```

### 3.7 综合得分

```pseudocode
FUNCTION calculate_similarity(pattern, candidate):
    sim = trend_similarity(pattern, candidate)       * W_TREND
        + key_point_similarity(pattern, candidate)   * W_KEY_POINT
        + shape_similarity(pattern, candidate)        * W_SHAPE
        + local_trend_similarity(pattern, candidate)  * W_LOCAL_TREND
        + multi_scale_similarity(pattern, candidate)  * W_MULTI_SCALE
        + volatility_similarity(pattern, candidate)   * W_VOLATILITY

    RETURN CLAMP(sim, 0.0, 1.0)
```

---

## 4. 滑动窗口匹配器

```pseudocode
FUNCTION sliding_window_match(candles, pattern_normalized, min_window, max_window, window_step=5, fixed_points=30):
    """
    在 K 线数据中找到与模板最匹配的窗口。
    返回 (best_similarity, start_index, end_index)
    """
    n = LENGTH(candles)
    IF n < min_window: RETURN (0.0, 0, 0)

    actual_max = MIN(max_window, n)
    actual_min = MIN(min_window, actual_max)

    best_sim = 0, best_start = 0, best_end = 0

    win_size = actual_min
    WHILE win_size <= actual_max:
        start = 0
        WHILE start + win_size <= n:
            segment = candles[start .. start+win_size]
            prepared = prepare_prices(segment, fixed_points)
            sim = calculate_similarity(pattern_normalized, prepared)

            IF sim > best_sim:
                best_sim   = sim
                best_start = start
                best_end   = start + win_size

            start += window_step
        win_size += window_step

    RETURN (best_sim, best_start, best_end)
```

### 匹配入口

```pseudocode
FUNCTION match_custom(inst_id, candles, key_points, fixed_points=30):
    IF LENGTH(candles) < 20: RETURN NULL

    pattern_normalized = prepare_pattern(key_points, fixed_points)

    min_win = MAX(LENGTH(key_points) * 4, 20)
    max_win = MIN(LENGTH(candles), 200)

    (sim, start, end) = sliding_window_match(
        candles, pattern_normalized,
        min_win, max_win, 5, fixed_points
    )

    IF sim > 0:
        RETURN MatchResult {
            inst_id:       inst_id,
            similarity:    sim,
            match_start:   start,
            match_end:     end,
            match_bars:    end - start,
            current_price: candles[LAST].close,
            candles:       candles[start..end],
        }
    RETURN NULL

FUNCTION extract_pattern_from_candles(candles, fixed_points=30):
    """similar 模式: 从 K 线中提取归一化形态"""
    RETURN prepare_prices(candles, fixed_points)
```

---

## 5. 三种匹配模式

### Mode A: 预置形态扫描

```pseudocode
FUNCTION scan_preset(pattern_name, config, on_match):
    pattern = fuzzy_find_pattern(pattern_name)   // 从 56 种中模糊匹配
    pattern_normalized = prepare_pattern(pattern.key_points, 30)

    instruments = fetch_all_instruments(config.inst_type)

    // 流式扫描: 并发执行 (限制 6~10 并发), 命中即回调
    scan_all(instruments, config.timeframe, config.inst_type,
        match_fn = (inst_id, candles):
            match = match_custom(inst_id, candles, pattern.key_points)
            RETURN match IF match.similarity >= config.threshold ELSE NULL,
        on_progress = (done, total, inst_id):
            update_progress_bar(done, total, inst_id),
        on_match = (result):
            on_match(result)    // 命中即通知 UI, 不等扫完
    )
```

### Mode B: 自定义形态扫描

```pseudocode
FUNCTION scan_custom(key_points_str, config, on_match):
    key_points = PARSE_FLOATS(key_points_str)   // "0.2,0.8,0.3" → [0.2, 0.8, 0.3]

    // 如果值超出 [0,1], 自动归一化
    IF MAX(key_points) > 1.0 OR MIN(key_points) < 0.0:
        key_points = min_max_normalize(key_points)

    // 同 Mode A 的流式扫描逻辑
    ...
```

### Mode C: 相似币对发现

```pseudocode
FUNCTION scan_similar(source_inst_id, bars, config, on_match):
    candles = fetch_candles(source_inst_id, config.timeframe, bars)
    pattern = extract_pattern_from_candles(candles, 30)

    // 扫描所有币对 (排除来源币对), 流式输出
    instruments = fetch_all_instruments(config.inst_type)
    instruments.REMOVE(source_inst_id)

    scan_all(instruments, config.timeframe, config.inst_type,
        match_fn = (inst_id, candles):
            match = match_against_normalized(inst_id, candles, pattern)
            RETURN match IF match.similarity >= config.threshold ELSE NULL,
        on_progress = ...,
        on_match = (result): on_match(result)
    )
```

---

## 6. 缓存策略

```pseudocode
// 目录结构: {cache_root}/{inst_type}/{timeframe}/{instId}.json

FUNCTION fetch_candles_with_cache(inst_id, timeframe, inst_type, cache_dir, max_cached=500):
    cache_path = "{cache_dir}/{inst_type}/{timeframe}/{inst_id}.json"

    // 1. 加载现有缓存
    cached = LOAD_JSON(cache_path) OR []

    // 2. 决定拉取范围
    IF LENGTH(cached) == 0:
        // 全量拉取
        new_candles = fetch_candles_from_api(inst_id, timeframe, limit=300)
    ELSE:
        // 增量拉取: 从倒数第二根之后开始 (最后一根可能未完结)
        after_ts = cached[LENGTH(cached) - 2].timestamp
        new_candles = fetch_candles_from_api(inst_id, timeframe, after=after_ts)

    // 3. 合并去重 (以 timestamp 为 key, 新数据覆盖旧数据)
    merged = MAP()   // TreeMap / SortedDict
    FOR c IN cached:  merged[c.timestamp] = c
    FOR c IN new_candles: merged[c.timestamp] = c

    // 4. 排序 + 容量控制
    result = SORT_BY_KEY(merged.values())
    IF LENGTH(result) > max_cached:
        result = result[LENGTH(result) - max_cached ..]   // 保留最新的

    // 5. 写回
    SAVE_JSON(cache_path, result)
    RETURN result
```

---

## 7. OKX API 接口

### 获取所有币对

```
GET https://www.okx.com/api/v5/market/tickers?instType={SPOT|SWAP|FUTURES}

Response: { "data": [{ "instId": "BTC-USDT", ... }, ...] }
提取: data[*].instId
```

### 获取 K 线

```
GET https://www.okx.com/api/v5/market/candles?instId={instId}&bar={timeframe}&limit={limit}

可选参数: &after={timestamp}  (增量拉取)

Response: { "data": [ [ts, o, h, l, c, vol, ...], ... ] }
注意: 返回时间倒序 (最新在前), 使用前需 REVERSE
```

### 并发控制与流式输出

```pseudocode
- 最大并发: 6~10 个请求
- 请求间隔: 100~120ms
- 超时: 15s
- 失败处理: 跳过该币对, 继续扫描
- 流式输出: 每命中一个结果, 立即调用 on_match(result) 回调
  → UI 层收到后做二分插入排序 + 实时刷新
  → 不等 Promise.all / 全部扫完
```

---

## 8. 形态模糊搜索

```pseudocode
FUNCTION fuzzy_find_pattern(query):
    query_lower = LOWERCASE(TRIM(query))
    scored = []

    FOR pattern IN ALL_PATTERNS:
        name_lower = LOWERCASE(pattern.name)

        IF query_lower == name_lower OR query == pattern.name_zh:
            scored.APPEND( (1.0, pattern) )      // 完全匹配
        ELSE IF name_lower.CONTAINS(query_lower) OR pattern.name_zh.CONTAINS(query):
            scored.APPEND( (0.8, pattern) )      // 子串匹配
        ELSE:
            // 单词重叠
            query_words = SPLIT(query_lower)
            name_words  = SPLIT(name_lower)
            overlap = COUNT(w IN query_words WHERE w IN name_words)
            IF overlap > 0:
                score = overlap / MAX(LEN(query_words), LEN(name_words))
                scored.APPEND( (score * 0.7, pattern) )

    SORT scored BY score DESC
    RETURN scored[*].pattern
```
