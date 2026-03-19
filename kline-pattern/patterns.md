# K-Line Pattern Definitions — 56 种内置形态

> 所有 key_points 均已归一化到 [0, 1]，描述形态的关键拐点。
> 实现时按此数据初始化形态库即可，无需依赖任何特定语言。

---

## 数据格式

```
{
  name:         "英文名",
  name_zh:      "中文名",
  key_points:   [float, ...],     // 归一化到 [0,1] 的形态模板
  pattern_type: "Reversal" | "Continuation" | "Harmonic",
  trend_before: "Bullish" | "Bearish" | "Any",
  description:  "简述"
}
```

---

## 一、反转形态 (Reversal) — 24 种

### 1. Head and Shoulders Top / 头肩顶
- **key_points**: `[0.3, 0.7, 0.45, 1.0, 0.45, 0.7, 0.2]`
- **trend_before**: Bullish
- **description**: 三个峰，中间最高。看跌反转。

### 2. Head and Shoulders Bottom / 头肩底
- **key_points**: `[0.7, 0.3, 0.55, 0.0, 0.55, 0.3, 0.8]`
- **trend_before**: Bearish
- **description**: 三个谷，中间最低。看涨反转。

### 3. Complex Head and Shoulders Top / 复合头肩顶
- **key_points**: `[0.3, 0.65, 0.45, 0.72, 0.4, 1.0, 0.4, 0.72, 0.45, 0.65, 0.2]`
- **trend_before**: Bullish
- **description**: 多个肩部配一个头部。看跌。

### 4. Complex Head and Shoulders Bottom / 复合头肩底
- **key_points**: `[0.7, 0.35, 0.55, 0.28, 0.6, 0.0, 0.6, 0.28, 0.55, 0.35, 0.8]`
- **trend_before**: Bearish
- **description**: 多个肩部配一个谷底。看涨。

### 5. Double Top (M Top) / 双顶/M头
- **key_points**: `[0.2, 1.0, 0.5, 0.95, 0.15]`
- **trend_before**: Bullish
- **description**: 两个大致等高的峰。看跌反转。

### 6. Double Bottom (W Bottom) / 双底/W底
- **key_points**: `[0.8, 0.0, 0.5, 0.05, 0.85]`
- **trend_before**: Bearish
- **description**: 两个大致等低的谷。看涨反转。

### 7. Adam & Adam Double Top / 尖尖双顶
- **key_points**: `[0.2, 1.0, 0.45, 1.0, 0.1]`
- **trend_before**: Bullish
- **description**: 两个尖锐的 V 形顶。

### 8. Adam & Eve Double Bottom / 尖圆双底
- **key_points**: `[0.8, 0.0, 0.5, 0.1, 0.05, 0.1, 0.85]`
- **trend_before**: Bearish
- **description**: 第一个谷尖锐，第二个圆润。

### 9. Triple Top / 三重顶
- **key_points**: `[0.2, 1.0, 0.5, 0.95, 0.5, 0.98, 0.15]`
- **trend_before**: Bullish
- **description**: 三个大致等高的峰。

### 10. Triple Bottom / 三重底
- **key_points**: `[0.8, 0.0, 0.5, 0.05, 0.5, 0.02, 0.85]`
- **trend_before**: Bearish
- **description**: 三个大致等低的谷。

### 11. Rounding Top / 圆弧顶
- **key_points**: `[0.2, 0.5, 0.75, 0.9, 1.0, 0.95, 0.8, 0.55, 0.25]`
- **trend_before**: Bullish
- **description**: 平滑的穹顶形。

### 12. Rounding Bottom (Saucer) / 圆弧底/碟形底
- **key_points**: `[0.8, 0.5, 0.25, 0.1, 0.0, 0.05, 0.2, 0.45, 0.75]`
- **trend_before**: Bearish
- **description**: 平滑的碗形底部。

### 13. V Top / V形顶
- **key_points**: `[0.1, 0.5, 1.0, 0.5, 0.1]`
- **trend_before**: Bullish
- **description**: 尖锐尖顶，立即反转。

### 14. V Bottom / V形底
- **key_points**: `[0.9, 0.5, 0.0, 0.5, 0.9]`
- **trend_before**: Bearish
- **description**: 尖锐尖底，立即反转。

### 15. Cup and Handle / 杯柄形态
- **key_points**: `[0.85, 0.5, 0.2, 0.05, 0.0, 0.05, 0.2, 0.5, 0.85, 0.7, 0.9]`
- **trend_before**: Bearish
- **description**: U 形杯后接小回调（柄）。看涨。

### 16. Inverted Cup and Handle / 倒杯柄形态
- **key_points**: `[0.15, 0.5, 0.8, 0.95, 1.0, 0.95, 0.8, 0.5, 0.15, 0.3, 0.1]`
- **trend_before**: Bullish
- **description**: 倒 U 形加柄。看跌。

### 17. Diamond Top / 钻石顶
- **key_points**: `[0.5, 0.3, 0.6, 0.15, 0.8, 0.0, 1.0, 0.15, 0.75, 0.3, 0.55, 0.4]`
- **trend_before**: Bullish
- **description**: 先扩散后收敛。看跌。

### 18. Diamond Bottom / 钻石底
- **key_points**: `[0.5, 0.7, 0.4, 0.85, 0.2, 1.0, 0.0, 0.85, 0.25, 0.7, 0.45, 0.6]`
- **trend_before**: Bearish
- **description**: 底部钻石形。看涨。

### 19. Broadening Top / 扩散顶
- **key_points**: `[0.5, 0.6, 0.45, 0.75, 0.35, 0.9, 0.2, 1.0, 0.1]`
- **trend_before**: Bullish
- **description**: 顶部区间逐渐扩大。

### 20. Broadening Bottom / 扩散底
- **key_points**: `[0.5, 0.4, 0.55, 0.25, 0.65, 0.1, 0.8, 0.0, 0.9]`
- **trend_before**: Bearish
- **description**: 底部区间逐渐扩大。

### 21. Bump and Run Reversal Top / 暴涨回撤顶
- **key_points**: `[0.0, 0.15, 0.3, 0.5, 0.8, 1.0, 0.7, 0.4, 0.2, 0.1]`
- **trend_before**: Bullish
- **description**: 缓慢上涨后急涨再崩溃。

### 22. Bump and Run Reversal Bottom / 暴跌反弹底
- **key_points**: `[1.0, 0.85, 0.7, 0.5, 0.2, 0.0, 0.3, 0.6, 0.8, 0.9]`
- **trend_before**: Bearish
- **description**: 缓慢下跌后急跌再恢复。

### 23. Island Reversal Top / 岛形反转顶
- **key_points**: `[0.3, 0.5, 0.7, 1.0, 0.95, 1.0, 0.6, 0.4, 0.2]`
- **trend_before**: Bullish
- **description**: 跳空上涨、整理、跳空下跌。

### 24. Island Reversal Bottom / 岛形反转底
- **key_points**: `[0.7, 0.5, 0.3, 0.0, 0.05, 0.0, 0.4, 0.6, 0.8]`
- **trend_before**: Bearish
- **description**: 跳空下跌、整理、跳空上涨。

---

## 二、持续形态 (Continuation) — 22 种

### 25. Ascending Triangle / 上升三角形
- **key_points**: `[0.2, 1.0, 0.4, 1.0, 0.55, 1.0, 0.65]`
- **trend_before**: Bullish
- **description**: 水平顶、上升底。向上突破。

### 26. Descending Triangle / 下降三角形
- **key_points**: `[0.8, 0.0, 0.6, 0.0, 0.45, 0.0, 0.35]`
- **trend_before**: Bearish
- **description**: 水平底、下降顶。向下突破。

### 27. Symmetrical Triangle (Bullish) / 对称三角形(多头)
- **key_points**: `[0.2, 1.0, 0.3, 0.85, 0.4, 0.7, 0.55]`
- **trend_before**: Bullish
- **description**: 趋势线收敛，前趋势向上。

### 28. Symmetrical Triangle (Bearish) / 对称三角形(空头)
- **key_points**: `[0.8, 0.0, 0.7, 0.15, 0.6, 0.3, 0.45]`
- **trend_before**: Bearish
- **description**: 趋势线收敛，前趋势向下。

### 29. Rising Wedge / 上升楔形
- **key_points**: `[0.0, 0.5, 0.2, 0.7, 0.4, 0.85, 0.55, 1.0]`
- **trend_before**: Bearish
- **description**: 上下沿均上升但收敛。看跌。

### 30. Falling Wedge / 下降楔形
- **key_points**: `[1.0, 0.5, 0.8, 0.3, 0.6, 0.15, 0.45, 0.0]`
- **trend_before**: Bullish
- **description**: 上下沿均下降但收敛。看涨。

### 31. Bull Flag / 多头旗形
- **key_points**: `[0.0, 0.7, 0.6, 0.55, 0.65, 0.5, 0.6, 1.0]`
- **trend_before**: Bullish
- **description**: 急涨后轻微回调整理，然后突破。

### 32. Bear Flag / 空头旗形
- **key_points**: `[1.0, 0.3, 0.4, 0.45, 0.35, 0.5, 0.4, 0.0]`
- **trend_before**: Bearish
- **description**: 急跌后轻微反弹整理，然后下破。

### 33. Bull Pennant / 多头三角旗
- **key_points**: `[0.0, 0.7, 0.55, 0.65, 0.58, 0.62, 1.0]`
- **trend_before**: Bullish
- **description**: 急涨后小对称三角形，向上突破。

### 34. Bear Pennant / 空头三角旗
- **key_points**: `[1.0, 0.3, 0.45, 0.35, 0.42, 0.38, 0.0]`
- **trend_before**: Bearish
- **description**: 急跌后小对称三角形，向下突破。

### 35. Ascending Channel / 上升通道
- **key_points**: `[0.0, 0.35, 0.15, 0.5, 0.3, 0.65, 0.45, 0.8, 0.6, 1.0]`
- **trend_before**: Bullish
- **description**: 平行上升的上下沿。

### 36. Descending Channel / 下降通道
- **key_points**: `[1.0, 0.65, 0.85, 0.5, 0.7, 0.35, 0.55, 0.2, 0.4, 0.0]`
- **trend_before**: Bearish
- **description**: 平行下降的上下沿。

### 37. Horizontal Channel (Rectangle) / 水平通道/矩形整理
- **key_points**: `[0.5, 1.0, 0.5, 0.0, 0.5, 1.0, 0.5, 0.0, 0.5]`
- **trend_before**: Any
- **description**: 价格在水平支撑阻力间震荡。

### 38. Measured Move Up / 等量上升
- **key_points**: `[0.0, 0.45, 0.3, 0.75, 0.55, 1.0]`
- **trend_before**: Bullish
- **description**: 两段等长上涨，中间一次回调。

### 39. Measured Move Down / 等量下降
- **key_points**: `[1.0, 0.55, 0.7, 0.25, 0.45, 0.0]`
- **trend_before**: Bearish
- **description**: 两段等长下跌，中间一次反弹。

### 40. Three Drives Up / 三推上升
- **key_points**: `[0.0, 0.35, 0.15, 0.6, 0.35, 1.0]`
- **trend_before**: Bullish
- **description**: 三次递增高点，中间带回调。

### 41. Three Drives Down / 三推下降
- **key_points**: `[1.0, 0.65, 0.85, 0.4, 0.65, 0.0]`
- **trend_before**: Bearish
- **description**: 三次递减低点，中间带反弹。

### 42. Flat Top Breakout / 平顶突破
- **key_points**: `[0.2, 0.75, 0.4, 0.75, 0.5, 0.75, 1.0]`
- **trend_before**: Bullish
- **description**: 多次触碰阻力后突破。

### 43. Flat Bottom Breakdown / 平底跌破
- **key_points**: `[0.8, 0.25, 0.6, 0.25, 0.5, 0.25, 0.0]`
- **trend_before**: Bearish
- **description**: 多次触碰支撑后跌破。

### 44. Ascending Scallop / 上升扇贝
- **key_points**: `[0.3, 0.0, 0.1, 0.05, 0.2, 0.5, 0.8, 1.0]`
- **trend_before**: Bullish
- **description**: J 形曲线向上。

### 45. Descending Scallop / 下降扇贝
- **key_points**: `[0.7, 1.0, 0.9, 0.95, 0.8, 0.5, 0.2, 0.0]`
- **trend_before**: Bearish
- **description**: 倒 J 形曲线向下。

### 46. High Tight Flag / 高位紧旗
- **key_points**: `[0.0, 0.85, 0.75, 0.8, 0.72, 0.78, 1.0]`
- **trend_before**: Bullish
- **description**: 大幅拉升后极窄幅整理。

---

## 三、谐波形态 (Harmonic) — 10 种

> 谐波形态基于 XABCD 5 点结构，关键比例源自斐波那契数列。

### 47. Gartley Bullish / 伽利看多
- **key_points**: `[0.4, 1.0, 0.5, 0.8, 0.0]`
- **trend_before**: Bearish
- **description**: XABCD: B=0.618·XA, D=0.786·XA。

### 48. Gartley Bearish / 伽利看空
- **key_points**: `[0.6, 0.0, 0.5, 0.2, 1.0]`
- **trend_before**: Bullish
- **description**: 反向 Gartley。

### 49. Bat Bullish / 蝙蝠看多
- **key_points**: `[0.35, 1.0, 0.55, 0.75, 0.0]`
- **trend_before**: Bearish
- **description**: XABCD: B=0.382~0.5·XA, D=0.886·XA。

### 50. Bat Bearish / 蝙蝠看空
- **key_points**: `[0.65, 0.0, 0.45, 0.25, 1.0]`
- **trend_before**: Bullish
- **description**: 反向蝙蝠。

### 51. Butterfly Bullish / 蝴蝶看多
- **key_points**: `[0.3, 1.0, 0.5, 0.85, 0.0]`
- **trend_before**: Bearish
- **description**: XABCD: D 超过 X, D=1.27·XA。

### 52. Butterfly Bearish / 蝴蝶看空
- **key_points**: `[0.7, 0.0, 0.5, 0.15, 1.0]`
- **trend_before**: Bullish
- **description**: 反向蝴蝶。

### 53. Crab Bullish / 螃蟹看多
- **key_points**: `[0.38, 1.0, 0.55, 0.8, 0.0]`
- **trend_before**: Bearish
- **description**: XABCD: D=1.618·XA，扩展版。

### 54. Crab Bearish / 螃蟹看空
- **key_points**: `[0.62, 0.0, 0.45, 0.2, 1.0]`
- **trend_before**: Bullish
- **description**: 反向螃蟹。

### 55. Cypher Bullish / 赛福看多
- **key_points**: `[0.3, 0.85, 0.15, 1.0, 0.0]`
- **trend_before**: Bearish
- **description**: XABCD: C 超过 A。

### 56. Cypher Bearish / 赛福看空
- **key_points**: `[0.7, 0.15, 0.85, 0.0, 1.0]`
- **trend_before**: Bullish
- **description**: 反向赛福。

---

## JSON 格式参考

以下 JSON 可直接作为任意语言的形态库数据源：

```json
[
  {"name":"Head and Shoulders Top","name_zh":"头肩顶","key_points":[0.3,0.7,0.45,1.0,0.45,0.7,0.2],"pattern_type":"Reversal","trend_before":"Bullish","description":"Three peaks, middle highest. Bearish reversal."},
  {"name":"Head and Shoulders Bottom","name_zh":"头肩底","key_points":[0.7,0.3,0.55,0.0,0.55,0.3,0.8],"pattern_type":"Reversal","trend_before":"Bearish","description":"Three troughs, middle lowest. Bullish reversal."},
  {"name":"Complex Head and Shoulders Top","name_zh":"复合头肩顶","key_points":[0.3,0.65,0.45,0.72,0.4,1.0,0.4,0.72,0.45,0.65,0.2],"pattern_type":"Reversal","trend_before":"Bullish","description":"Multiple shoulders with one head. Bearish."},
  {"name":"Complex Head and Shoulders Bottom","name_zh":"复合头肩底","key_points":[0.7,0.35,0.55,0.28,0.6,0.0,0.6,0.28,0.55,0.35,0.8],"pattern_type":"Reversal","trend_before":"Bearish","description":"Multiple shoulders with one trough head. Bullish."},
  {"name":"Double Top (M Top)","name_zh":"双顶/M头","key_points":[0.2,1.0,0.5,0.95,0.15],"pattern_type":"Reversal","trend_before":"Bullish","description":"Two roughly equal peaks. Bearish reversal."},
  {"name":"Double Bottom (W Bottom)","name_zh":"双底/W底","key_points":[0.8,0.0,0.5,0.05,0.85],"pattern_type":"Reversal","trend_before":"Bearish","description":"Two roughly equal troughs. Bullish reversal."},
  {"name":"Adam & Adam Double Top","name_zh":"尖尖双顶","key_points":[0.2,1.0,0.45,1.0,0.1],"pattern_type":"Reversal","trend_before":"Bullish","description":"Two sharp V-shaped peaks."},
  {"name":"Adam & Eve Double Bottom","name_zh":"尖圆双底","key_points":[0.8,0.0,0.5,0.1,0.05,0.1,0.85],"pattern_type":"Reversal","trend_before":"Bearish","description":"First trough sharp, second rounded."},
  {"name":"Triple Top","name_zh":"三重顶","key_points":[0.2,1.0,0.5,0.95,0.5,0.98,0.15],"pattern_type":"Reversal","trend_before":"Bullish","description":"Three roughly equal peaks."},
  {"name":"Triple Bottom","name_zh":"三重底","key_points":[0.8,0.0,0.5,0.05,0.5,0.02,0.85],"pattern_type":"Reversal","trend_before":"Bearish","description":"Three roughly equal troughs."},
  {"name":"Rounding Top","name_zh":"圆弧顶","key_points":[0.2,0.5,0.75,0.9,1.0,0.95,0.8,0.55,0.25],"pattern_type":"Reversal","trend_before":"Bullish","description":"Smooth dome-shaped top."},
  {"name":"Rounding Bottom (Saucer)","name_zh":"圆弧底/碟形底","key_points":[0.8,0.5,0.25,0.1,0.0,0.05,0.2,0.45,0.75],"pattern_type":"Reversal","trend_before":"Bearish","description":"Smooth bowl-shaped bottom."},
  {"name":"V Top","name_zh":"V形顶","key_points":[0.1,0.5,1.0,0.5,0.1],"pattern_type":"Reversal","trend_before":"Bullish","description":"Sharp spike top with immediate reversal."},
  {"name":"V Bottom","name_zh":"V形底","key_points":[0.9,0.5,0.0,0.5,0.9],"pattern_type":"Reversal","trend_before":"Bearish","description":"Sharp spike bottom with immediate reversal."},
  {"name":"Cup and Handle","name_zh":"杯柄形态","key_points":[0.85,0.5,0.2,0.05,0.0,0.05,0.2,0.5,0.85,0.7,0.9],"pattern_type":"Reversal","trend_before":"Bearish","description":"U-shaped cup followed by small dip (handle). Bullish."},
  {"name":"Inverted Cup and Handle","name_zh":"倒杯柄形态","key_points":[0.15,0.5,0.8,0.95,1.0,0.95,0.8,0.5,0.15,0.3,0.1],"pattern_type":"Reversal","trend_before":"Bullish","description":"Inverted U-shape with handle. Bearish."},
  {"name":"Diamond Top","name_zh":"钻石顶","key_points":[0.5,0.3,0.6,0.15,0.8,0.0,1.0,0.15,0.75,0.3,0.55,0.4],"pattern_type":"Reversal","trend_before":"Bullish","description":"Broadening then narrowing at top. Bearish."},
  {"name":"Diamond Bottom","name_zh":"钻石底","key_points":[0.5,0.7,0.4,0.85,0.2,1.0,0.0,0.85,0.25,0.7,0.45,0.6],"pattern_type":"Reversal","trend_before":"Bearish","description":"Diamond shape at bottom. Bullish."},
  {"name":"Broadening Top","name_zh":"扩散顶","key_points":[0.5,0.6,0.45,0.75,0.35,0.9,0.2,1.0,0.1],"pattern_type":"Reversal","trend_before":"Bullish","description":"Expanding range at top."},
  {"name":"Broadening Bottom","name_zh":"扩散底","key_points":[0.5,0.4,0.55,0.25,0.65,0.1,0.8,0.0,0.9],"pattern_type":"Reversal","trend_before":"Bearish","description":"Expanding range at bottom."},
  {"name":"Bump and Run Reversal Top","name_zh":"暴涨回撤顶","key_points":[0.0,0.15,0.3,0.5,0.8,1.0,0.7,0.4,0.2,0.1],"pattern_type":"Reversal","trend_before":"Bullish","description":"Gradual rise then steep bump then crash."},
  {"name":"Bump and Run Reversal Bottom","name_zh":"暴跌反弹底","key_points":[1.0,0.85,0.7,0.5,0.2,0.0,0.3,0.6,0.8,0.9],"pattern_type":"Reversal","trend_before":"Bearish","description":"Gradual decline then steep drop then recovery."},
  {"name":"Island Reversal Top","name_zh":"岛形反转顶","key_points":[0.3,0.5,0.7,1.0,0.95,1.0,0.6,0.4,0.2],"pattern_type":"Reversal","trend_before":"Bullish","description":"Gap up, consolidation, gap down."},
  {"name":"Island Reversal Bottom","name_zh":"岛形反转底","key_points":[0.7,0.5,0.3,0.0,0.05,0.0,0.4,0.6,0.8],"pattern_type":"Reversal","trend_before":"Bearish","description":"Gap down, consolidation, gap up."},
  {"name":"Ascending Triangle","name_zh":"上升三角形","key_points":[0.2,1.0,0.4,1.0,0.55,1.0,0.65],"pattern_type":"Continuation","trend_before":"Bullish","description":"Flat top, rising bottoms. Bullish breakout."},
  {"name":"Descending Triangle","name_zh":"下降三角形","key_points":[0.8,0.0,0.6,0.0,0.45,0.0,0.35],"pattern_type":"Continuation","trend_before":"Bearish","description":"Flat bottom, declining tops. Bearish breakout."},
  {"name":"Symmetrical Triangle (Bullish)","name_zh":"对称三角形(多头)","key_points":[0.2,1.0,0.3,0.85,0.4,0.7,0.55],"pattern_type":"Continuation","trend_before":"Bullish","description":"Converging trendlines, prior uptrend."},
  {"name":"Symmetrical Triangle (Bearish)","name_zh":"对称三角形(空头)","key_points":[0.8,0.0,0.7,0.15,0.6,0.3,0.45],"pattern_type":"Continuation","trend_before":"Bearish","description":"Converging trendlines, prior downtrend."},
  {"name":"Rising Wedge","name_zh":"上升楔形","key_points":[0.0,0.5,0.2,0.7,0.4,0.85,0.55,1.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Both bounds rise, but converge. Bearish."},
  {"name":"Falling Wedge","name_zh":"下降楔形","key_points":[1.0,0.5,0.8,0.3,0.6,0.15,0.45,0.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Both bounds fall, but converge. Bullish."},
  {"name":"Bull Flag","name_zh":"多头旗形","key_points":[0.0,0.7,0.6,0.55,0.65,0.5,0.6,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Sharp rise, slight downward drift, then breakout."},
  {"name":"Bear Flag","name_zh":"空头旗形","key_points":[1.0,0.3,0.4,0.45,0.35,0.5,0.4,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Sharp drop, slight upward drift, then breakdown."},
  {"name":"Bull Pennant","name_zh":"多头三角旗","key_points":[0.0,0.7,0.55,0.65,0.58,0.62,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Sharp rise, small symmetrical triangle, breakout up."},
  {"name":"Bear Pennant","name_zh":"空头三角旗","key_points":[1.0,0.3,0.45,0.35,0.42,0.38,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Sharp drop, small symmetrical triangle, breakout down."},
  {"name":"Ascending Channel","name_zh":"上升通道","key_points":[0.0,0.35,0.15,0.5,0.3,0.65,0.45,0.8,0.6,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Parallel rising upper and lower bounds."},
  {"name":"Descending Channel","name_zh":"下降通道","key_points":[1.0,0.65,0.85,0.5,0.7,0.35,0.55,0.2,0.4,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Parallel falling upper and lower bounds."},
  {"name":"Horizontal Channel (Rectangle)","name_zh":"水平通道/矩形整理","key_points":[0.5,1.0,0.5,0.0,0.5,1.0,0.5,0.0,0.5],"pattern_type":"Continuation","trend_before":"Any","description":"Price oscillates between horizontal support and resistance."},
  {"name":"Measured Move Up","name_zh":"等量上升","key_points":[0.0,0.45,0.3,0.75,0.55,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Two equal-length up legs separated by a pullback."},
  {"name":"Measured Move Down","name_zh":"等量下降","key_points":[1.0,0.55,0.7,0.25,0.45,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Two equal-length down legs separated by a bounce."},
  {"name":"Three Drives Up","name_zh":"三推上升","key_points":[0.0,0.35,0.15,0.6,0.35,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Three successive higher highs with pullbacks."},
  {"name":"Three Drives Down","name_zh":"三推下降","key_points":[1.0,0.65,0.85,0.4,0.65,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Three successive lower lows with bounces."},
  {"name":"Flat Top Breakout","name_zh":"平顶突破","key_points":[0.2,0.75,0.4,0.75,0.5,0.75,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Multiple touches of resistance then breakout."},
  {"name":"Flat Bottom Breakdown","name_zh":"平底跌破","key_points":[0.8,0.25,0.6,0.25,0.5,0.25,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Multiple touches of support then breakdown."},
  {"name":"Ascending Scallop","name_zh":"上升扇贝","key_points":[0.3,0.0,0.1,0.05,0.2,0.5,0.8,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"J-shaped curve moving upward."},
  {"name":"Descending Scallop","name_zh":"下降扇贝","key_points":[0.7,1.0,0.9,0.95,0.8,0.5,0.2,0.0],"pattern_type":"Continuation","trend_before":"Bearish","description":"Inverted J moving downward."},
  {"name":"High Tight Flag","name_zh":"高位紧旗","key_points":[0.0,0.85,0.75,0.8,0.72,0.78,1.0],"pattern_type":"Continuation","trend_before":"Bullish","description":"Massive rally then very tight consolidation."},
  {"name":"Gartley Bullish","name_zh":"伽利看多","key_points":[0.4,1.0,0.5,0.8,0.0],"pattern_type":"Harmonic","trend_before":"Bearish","description":"XABCD: B=0.618 XA, D=0.786 XA."},
  {"name":"Gartley Bearish","name_zh":"伽利看空","key_points":[0.6,0.0,0.5,0.2,1.0],"pattern_type":"Harmonic","trend_before":"Bullish","description":"Inverse Gartley."},
  {"name":"Bat Bullish","name_zh":"蝙蝠看多","key_points":[0.35,1.0,0.55,0.75,0.0],"pattern_type":"Harmonic","trend_before":"Bearish","description":"XABCD: B=0.382-0.5 XA, D=0.886 XA."},
  {"name":"Bat Bearish","name_zh":"蝙蝠看空","key_points":[0.65,0.0,0.45,0.25,1.0],"pattern_type":"Harmonic","trend_before":"Bullish","description":"Inverse bat."},
  {"name":"Butterfly Bullish","name_zh":"蝴蝶看多","key_points":[0.3,1.0,0.5,0.85,0.0],"pattern_type":"Harmonic","trend_before":"Bearish","description":"XABCD: D extends beyond X. D=1.27 XA."},
  {"name":"Butterfly Bearish","name_zh":"蝴蝶看空","key_points":[0.7,0.0,0.5,0.15,1.0],"pattern_type":"Harmonic","trend_before":"Bullish","description":"Inverse butterfly."},
  {"name":"Crab Bullish","name_zh":"螃蟹看多","key_points":[0.38,1.0,0.55,0.8,0.0],"pattern_type":"Harmonic","trend_before":"Bearish","description":"XABCD: D=1.618 XA. Extended."},
  {"name":"Crab Bearish","name_zh":"螃蟹看空","key_points":[0.62,0.0,0.45,0.2,1.0],"pattern_type":"Harmonic","trend_before":"Bullish","description":"Inverse crab."},
  {"name":"Cypher Bullish","name_zh":"赛福看多","key_points":[0.3,0.85,0.15,1.0,0.0],"pattern_type":"Harmonic","trend_before":"Bearish","description":"XABCD: C extends beyond A."},
  {"name":"Cypher Bearish","name_zh":"赛福看空","key_points":[0.7,0.15,0.85,0.0,1.0],"pattern_type":"Harmonic","trend_before":"Bullish","description":"Inverse cypher."}
]
```
