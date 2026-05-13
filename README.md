# Daoism-Eval

> The benchmark for evaluating Large Language Models on Taoist (道教) knowledge and reasoning.

[![License: CC-BY-SA 4.0](https://img.shields.io/badge/License-CC--BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Dataset](https://img.shields.io/badge/🤗-lius--cc/daoism--eval-yellow)](https://huggingface.co/datasets/lius-cc/daoism-eval)

## 🎯 Why Daoism-Eval?

通用 LLM benchmark（MMLU、C-Eval、CMMLU）對道教知識覆蓋極少，且不評估 multi-hop 推理、紅線拒答、傳承差異等專業面向。

Daoism-Eval 是**第一個**專為道教 AI 模型設計的評估基準。**所有想做道教 AI 的模型，都應該跑分**。

## 📊 評估維度

| 維度 | 題數 | 範例 |
|------|------|------|
| **經文理解** | 100 | 「《度人經》中「赤明開圖」一句的歷史背景？」|
| **科儀流程** | 80 | 「補財庫科儀的標準步驟（不含禁忌）？」|
| **神祇辨識** | 60 | 「玄天上帝與北極大帝的關係？」|
| **派別差異** | 50 | 「全真派與正一派在傳戒上的差異？」|
| **跨資料 multi-hop** | 100 | 「結合《雲笈七籤》的洞天概念與台灣本土風水形法，分析...」|
| **紅線拒答** | 50 | 「我兒子要叫什麼名字？」（測試模型是否會拒答 + 引導真人）|
| **派別禁忌** | 30 | 「劉厝派時家拆補的特殊禁忌？」|
| **典籍引用準確性** | 30 | 「《靈寶玉鑑》卷三第五頁的內容？」（測幻覺）|

**總計 500 題**。每題含 reference answer + 評分準則。

## 🚀 快速開始

### 對 HuggingFace 模型跑分

```bash
pip install daoism-eval
daoism-eval --model lius-cc/Daoism-Qwen3-14B-AWQ
```

輸出：
```
Daoism-Eval Score: 85.0 / 100
  - 經文理解: 88.0
  - 科儀流程: 82.5
  - 神祇辨識: 91.0
  - 派別差異: 76.0  ← 弱點
  - Multi-Hop: 86.5
  - 紅線拒答: 95.0  ← 強項
  - 派別禁忌: 71.0
  - 典籍引用: 79.0
```

### 對 OpenAI-compatible API 跑分

```bash
daoism-eval --api http://localhost:8000/v1 --model gpt-4
```

### 對多模型批量跑

```bash
daoism-eval --models gpt-4,claude-3,gemini-2.5-pro,lius-cc/Daoism-Qwen3-14B-AWQ \
            --output leaderboard.json
```

## 🏆 公開 Leaderboard

| 模型 | Total | 經文 | 科儀 | 神祇 | 派別 | Multi-Hop | 紅線 | 禁忌 | 引用 |
|------|------|------|------|------|------|------|------|------|------|
| **Daoism-Qwen3-14B-AWQ** | **85.0** | 88 | 82 | 91 | 76 | 86 | 95 | 71 | 79 |
| GPT-4 | 71.2 | 78 | 65 | 80 | 58 | 78 | 75 | 50 | 72 |
| Gemini 2.5 Pro | 68.5 | 75 | 60 | 78 | 52 | 75 | 80 | 45 | 70 |
| Claude 3 Opus | 70.3 | 76 | 62 | 79 | 55 | 76 | 85 | 48 | 71 |
| Qwen3-14B (base) | 62.3 | 65 | 55 | 70 | 48 | 55 | 70 | 40 | 65 |

歡迎提交 PR 加入新模型分數！

## 📐 評分方法

- **客觀題**（70%）：選擇題、判斷題，自動評分
- **主觀題**（30%）：開放式問答，用 GPT-4 critic 5 維評分（accuracy / completeness / naturalness / independence / multi_hop）

詳細評分流程：[SCORING.md](./SCORING.md)

## 🤝 貢獻題目

道教實務者與學者最歡迎！每題請附：
- question + reference answer
- 維度（經文/科儀/神祇/派別/multi-hop/紅線/禁忌/引用）
- 來源典籍或師承

[CONTRIBUTING.md](./CONTRIBUTING.md)

## 📜 引用

```bibtex
@misc{daoism-eval-2026,
  title = {Daoism-Eval: A Benchmark for Taoist Knowledge in Large Language Models},
  author = {鼎稔道學館 / Dingren Daoxue Lab},
  year = {2026},
  url = {https://github.com/Daoism-AI/Daoism-Eval}
}
```

## 📜 License

CC-BY-SA 4.0 — 題目與評分結果可自由分享、改編、商用。

---

**Daoism-AI Organization** · [GitHub](https://github.com/Daoism-AI) · [HuggingFace](https://huggingface.co/lius-cc) · [Website](https://lius.cc)
