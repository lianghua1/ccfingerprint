# 降智检测 / Downgrade check

> gpt-6.2-sol · https://api.a6api.vip/v1/chat/completions · seed 1564465138 · quick

**结论 / Verdict: 疑似降智 / possible downgrade** · 得分 / score **89**/100

## 发现 / Findings
- 24/25 个请求的输入 token 比文本本身多出约 3468（mul-L2, mul-L3, letters-L3, listops-L3, modpow-L2, crt-L3 …），其余请求没有：请求被分流到不同渠道，其中一部分被注入了隐藏提示词 / 24 of 25 requests were billed ~3468 more prompt tokens than their text (mul-L2, mul-L3, letters-L3, listops-L3, modpow-L2, crt-L3 …) and the rest were not: requests are split between channels, some of which add a hidden prompt

## 推理题 / Reasoning tasks
| 难度 / level | 正确率 / pass rate |
|---|---|
| 简单 / easy (L1) | - |
| 中等 / medium (L2) | 75% |
| 困难 / hard (L3) | 94% |
| 各轮得分 / round scores | 84 / 94 |

| 题目 / task | 期望 / expected | 作答 / answered | |
|---|---|---|---|
| mul-L2 | 133691520 | 133691520 | ✓ |
| mul-L3 | 7112252111007416 | 7,112,252,111,007,416 | ✓ |
| letters-L3 | 17 | 17 | ✓ |
| listops-L3 | [50, 94, 5, 43, 97, 55, 30] | [50, 94, 5, 43, 97, 55, 30] | ✓ |
| modpow-L2 | 92 | 92 | ✓ |
| crt-L3 | 2123 | 2123 | ✓ |
| code-L3 | 219028 | 219028 | ✓ |
| knights-L3 | Ben, Cyd, Eli | Ben,Cyd,Eli | ✓ |
| inclusion-L2 | 978 | 978 | ✓ |
| sorting-L3 | nezevi | nezevi | ✓ |
| base-L3 | 342334332 | 342334332₅ | ✓ |
| dates-L2 | 1277 | 1276天 | ✗ |

## 接口信号 / API signals
| 项目 / item | 值 / value |
|---|---|
| 推理 token（难题中位数）/ reasoning tokens (median, hard) | 323 |
| 输出 token（难题中位数）/ completion tokens (median, hard) | 401 |
| 输出速度 / output speed | 14 token/s |
| 长上下文 / long context (~8076 tokens) | 开头 / start ✓ · 中间 / middle ✓ · 末尾 / end ✓ · 计费输入 / billed prompt 11594 |
| 出错请求 / failed requests | 0/24 |

> 题目每次随机生成（记录了 seed，可复现），无法背题，也无法用缓存答案应付。单次结果有抽样误差；间歇性降智请用 `--rounds` 多轮或 `--history` 定时跟踪。/ Tasks are generated per run (seed recorded for reproducibility), so they cannot be memorised or served from a cache. Single runs carry sampling noise; use `--rounds` or `--history` for intermittent downgrades.
