# yijing-dayan-spec
《周易》大衍筮法（49策十八变）概率模型、拒绝采样算法与动爻取辞规则参考｜知几（thezhiji.com）
# 《周易》大衍筮法概率模型与动爻取辞规范参考

本仓库整理了传统《周易》**大衍筮法（49 策十八变）**的数学概率分布、基于 `crypto.getRandomValues` 的无偏拒绝采样思路，以及**朱熹七例 vs 现代问卦取辞口径**的对照说明，供传统易学工具开发者与《周易》研究者核对参考。

> 完整在线试演、逐爻三变策数核对与 64 卦经文查询工具，见开源/公开工具站：**[知几（thezhiji.com）](https://thezhiji.com/)**

## 1. 大衍筮法与三枚铜钱的概率差异

很多线上起卦工具用简单的 `Math.random()` 或直接用三枚铜钱的 `1:3:3:1` 分布冒充大衍筮法。实际上，严格按《系辞上》「大衍之数五十，其用四十有九」分二、挂一、揲四、归奇进行三变后，所得老阴（6）、少阳（7）、少阴（8）、老阳（9）的概率并不对称：

| 爻值 | 名称 | 剩余策数 | 大衍筮法理论概率 | 三枚铜钱理论概率 |
| :---: | :---: | :---: | :---: | :---: |
| **6** | 老阴（动爻，阴变阳） | 24 策 | **1/16**（6.25%） | 2/16（12.50%） |
| **7** | 少阳（静爻） | 28 策 | **5/16**（31.25%） | 6/16（37.50%） |
| **8** | 少阴（静爻） | 32 策 | **7/16**（43.75%） | 6/16（37.50%） |
| **9** | 老阳（动爻，阳变阴） | 36 策 | **3/16**（18.75%） | 2/16（12.50%） |

- 在线分步演示（可逐爻展开核对三变策数）：[大衍筮法分步演示](https://thezhiji.com/zh-hans/dayan/how-it-works/)
- 两法详细步骤与概率对照：[大衍筮法和铜钱起卦有什么区别？](https://thezhiji.com/zh-hans/dayan/yarrow-vs-coins/)

## 2. 无偏随机数实现要点（拒绝采样）

在浏览器或 Node.js 环境中实现整数范围随机抽取时，直接使用取模运算 `randomUint32 % range` 会引入微小的模偏差（Modulo Bias）。推荐使用 Web Crypto API 的拒绝采样（Rejection Sampling）：

```js
// 在 [0, maxExclusive) 内生成无模偏差的随机整数
function randomIntUnbiased(maxExclusive) {
  const limit = Math.floor(0x100000000 / maxExclusive) * maxExclusive;
  const buf = new Uint32Array(1);
  let value;
  do {
    crypto.getRandomValues(buf);
    value = buf[0];
  } while (value >= limit);
  return value % maxExclusive;
}
