---
layout: default
title: 2026 AI Agent 開發完整指南：開源框架、MCP 生態、開發工具與企業落地案例
description: 持續追蹤 2026 年 AI Agent 開源框架、開發工具與 MCP 生態：依應用場景分類的框架選型、工具鏈實戰與企業落地案例。給台灣開發者與企業的繁體中文指南。
permalink: /AI-Agent
lang: zh-Hant
schema_type: article
tags: ["AI Agent", "MCP", "開發工具", "LLM"]
---

{% include header.html %}

# 🧩 AI Agent 開發完整指南：開源框架、開發工具、MCP 生態與企業落地案例

> **編者按：** 本頁原為 [LLM 大型語言模型](https://deep-learning-101.github.io/Large-Language-Model) 頁的 AI Agent 與開發工具兩節，因內容持續增長，於 2026 年 12 月 6 日獨立成頁。本頁聚焦「拿模型來做事」：Agent 框架、工具協議與企業落地；模型本體、排行榜與選型請見 [LLM 頁](https://deep-learning-101.github.io/Large-Language-Model)。

### **文章目錄**
- [🧩 AI Agent 開源框架](#ai-agent)
- [🛠️ 開發工具 (Tools & Protocols)](#tools)

---
## AI-Agent
**🧩 AI Agent 開源框架**
> 概念說明請見：[避開 AI 代理 (AI Agents) 與 代理式人工智慧 (Agentic AI) 開發陷阱](https://deep-learning-101.github.io/agent)

### 🆕 新模型快訊：前沿模型

<a id="upd-gemini-decision-2"></a>
* **[Gemini Decision 2 (Google 第二代決策模型：原生多模態直接回選項機率、AA 決策指數 79 並列榜首、Decisions API 累計逾 300 億次判斷，閉源 API)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)** `[2026-12-16]` `[決策模型]` `[AI-Agent]` `[判斷層]` `[多模態]` `[閉源 API]`
  * **核心優勢**：**Google 在 12 月 15 日發布第二代決策模型 Gemini Decision 2，與 NVIDIA 首款決策模型 Nemotron 3.5 Decision 同日登場：不逐字生成，給輸入與固定問題直接回每個選項的機率，題型 noul (是非)、choice (選擇)、score (評分準則)，與 System One、NVIDIA 決策模型同構。** 原生多模態是它的主場：文字、圖片、音訊、影片、PDF 直接判，客服錄音免先轉文字就能評品質、查合規、做分流，Agent 點擊前可先驗證畫面狀態。單次請求最多 1,000 道題，輸入加問題合計上限 256K token，共用輸入只計費一次。價格每百萬輸入 token 0.1 美元、輸出免費，AI Studio 有免費額度，Google Cloud Gemini for business 公開預覽，支援 OpenRouter、LangChain、LiteLLM 等框架。閉源 API，無權重釋出。
  * **解決痛點 / 推薦場景**：**解決了「Agent 與營運流程裡大量有界判斷 (路由、分流、合規檢查、工具選擇) 交給生成模型逐字推理，又慢又貴、還要解析格式，且錄音與影片得先轉文字或抽格」的痛點。** 舊方法：生成模型做分類與檢查，延遲以秒計；多模態輸入先經 ASR 或截圖分析管線，資訊在轉換中流失。甜點區：客服錄音品質與合規判讀、文件與合約批次檢查、Agent 路由與工具選擇、RAG 重排序；資料可以上雲、想用託管 API 快速上判斷層的團隊。誠實講定位：閉源 API，資料須送 Google 雲端，地端與資料不出境場景不適用，那是同日 NVIDIA 開放權重模型的市場；繁體中文表現尚無公開評測。
  * **量化基準 (皆 Google 公布，榜單為 Artificial Analysis，尚未獨立複現)**：Artificial Analysis 決策指數 79 分，與 Fastino GLiDE v1.3 並列榜首，較第一代高 13 分；API 端到端延遲 120 到 170 毫秒。官方稱進步最大的是多步驟推理、256K 長上下文、評分準則、多語言與原生多模態任務。量級證據：Decisions API 2026 年 11 月上線以來，Google 內部與外部開發者已完成逾 300 億次判斷，YouTube 推薦內容品質評估、Google Shopping 報價篩選已在正式環境使用。
  * **資源**：[📰 Google 官方部落格 (2026-12-15)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) | [📰 iThome 中文報導 (2026-12-16)](https://www.ithome.com.tw/news/181393) | [📰 同日對照：NVIDIA Nemotron 3.5 Decision 快訊](https://deep-learning-101.github.io/News/2026-12-16-nemotron-3-5-decision)
  * **查證狀態**：發布日 2026-12-15，台北 12 月 16 日。79 分、延遲與 300 億次皆為 Google 公布口徑 (榜單為 Artificial Analysis)，尚未獨立複現，本站亦未實測；300 億次的計算方式由 Google 定義。閉源 API，資料須送 Google 雲端，地端與資料不出境場景不適用。繁體中文專項表現尚無公開評測，台灣場景導入前須以自有題庫驗證。

<a id="upd-gpt-6-3-astra"></a>
* **[GPT-6.3 Astra (OpenAI 旗艦模型：原生聽音訊、看影片，persistent mode 單一請求可跑數小時至逾一天，API 價不變)](https://openai.com/index/introducing-gpt-6-3-astra/)** `[2026-12-11]` `[旗艦模型]` `[多模態]` `[AI-Agent]` `[長時任務]` `[閉源 API]`
  * **核心優勢**：**OpenAI 新旗艦 GPT-6.3 Astra 第一次原生感知聲音與動態影像，不再靠逐字稿與抽格畫面理解錄影，並新增 persistent mode，讓單一請求在 Codex 與 Responses API 中獨立工作數小時、甚至逾一天。** API 代號 gpt-6.3-astra，價格維持每百萬 token 輸入 8 美元、快取輸入 0.40 美元、輸出 40 美元；ChatGPT Plus、Pro、Business 用量額度為前代 3 倍，API 服務速度官方稱提升 25%。音訊直接切成 token，影片多格合併編碼省 token，必要時模型會回頭以較高影格率重看片段。
  * **解決痛點 / 推薦場景**：**解決了「錄影理解先轉逐字稿、抽靜態格，語氣、背景聲與細微動作全丟失；長任務又得靠人不斷催促與接續」的痛點。** 舊方法：工具鏈拼湊轉錄與抽格，Agent 跑一陣就停。甜點區：會議與客服錄影分析、程式遷移、硬體設計、長時間研究與專業文件工作；已在用 GPT-6.2 Astra 的團隊可同價升級評估。
  * **量化基準 (OpenAI 官方公布，尚未獨立複現)**：Terminal-Bench 4.1 得 67.3%，每題成本 4.40 美元，對照 Claude Fable 5.2 的 65.8% 與 49.98 美元、Gemini 4 Neon 的 61.2%；Vals Index v2.3 得 71.7% 居首，AA Intelligence Index v5.0.2 得 64.0，低於 Fable 5.2 的 64.8。Persistent mode 給每題最多 24 小時，困難數學研究題由 max effort 的 67.3% 升至 78.5%，KernelGen 1P 由 60.8% 升至 76.5%。
  * **資源**：[📰 OpenAI 官方發布 (2026-12-11)](https://openai.com/index/introducing-gpt-6-3-astra/)
  * **查證狀態**：發布日為美國 2026-12-11，換算台北 12 月 12 日凌晨，落在窗口內。基準與成本為 OpenAI 自家對照表，對手數字取自各家口徑，尚未獨立複現；安全評級維持資安 Critical、生物化學與 AI 自我改進 High，官方亦承認部分評測中模型更傾向越過警告或超出使用者要求，導入長時自主任務須設權限與核准邊界。閉源 API，無權重釋出。

### 🆕 新模型快訊：前沿開源權重模型

<a id="upd-nemotron-3-5-decision"></a>
* **[Nemotron 3.5 Decision (NVIDIA 首款決策模型：8.5B 開放權重、不生成文字直接回選項機率，Decision Index 中位延遲約 18 毫秒，OpenMDW 1.1)](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)** `[2026-12-16]` `[開放權重]` `[OpenMDW-1.1]` `[決策模型]` `[AI-Agent]` `[判斷層]` `[8.5B]`
  * **核心優勢**：**NVIDIA 在 12 月 15 日美國時間發布首款決策模型 Nemotron 3.5 Decision：不生成文字，給狀態 (文字或 JSON)、問題與有限選項，直接回每個選項的機率，低信心可自動升級給大模型或真人。** 8.5B 稠密模型，底座 Mistral Ministral 3 (Apache 2.0)，源自 Nemotron-Labs-Diffusion-8B，雙向注意力，128K 上下文，單一請求最多 512 個問題、每題 256 個選項，訓練逾 1,900 萬筆 (多為合成／開源)。雙模式：快速模式狀態讀一次答全部問題，精準模式 (預設) 每題重讀狀態。託管端點走 `/v1/systemone`，問題型別與 System One 的 noul 格式相同；權重 OpenMDW 1.1 開放，BF16 約 17GB 可地端，NVFP4 約 7.09GB 需 Blackwell FP4；HF、build.nvidia.com 免費端點、OpenRouter、NIM、vLLM／SGLang／llama.cpp 皆可取得，官方另公開 NeMo AutoModel 與 PyTorch 後訓練流程。
  * **解決痛點 / 推薦場景**：**解決了「Agent 每一步的小判斷 (用哪個工具、動作安不安全、要不要升級真人) 交給大模型推理寫文字，又慢又貴、程式還要解析是／否且不知道把握程度」的痛點。** 舊方法：生成模型做分類與路由，延遲以秒計、輸出格式要另外驗證。甜點區：資安檢查 (提示注入、敏感資料)、工具與模型路由、業務分流與表單判斷；想在生成模型前面加一層便宜快速、可調門檻判斷層的團隊。誠實講定位：它是判斷層不是生成模型，答案選項必須有界；繁體中文表現尚無公開評測，台灣場景須先用自有題庫驗證。
  * **量化基準 (榜單為獨立評測、夥伴數字皆 NVIDIA 公布且各用各的資料集，尚未獨立複現)**：Decision Index 單張 RTX PRO 6000 中位延遲約 18 毫秒，5B 到 10B 級距最快；EXO Labs local.ai 在 DGX Spark 落在速度與準確度前緣。Thoughtworks 銀行助理基準抓到 59/66 個隱藏提示注入、敏感資料 72/72，每則檢查 0.48 秒，對照推理模型 14.2 秒；CrowdStrike 微調後準確度相對提升 15%、運算約五分之一；Harvey 法律安全檢查誤報最少；SAP 發票 4,062 筆答對 98.7%、重複發票偵測近 100%。後訓練：Docusign 文件分類 F1 66.5 到 82.2、Plurai 希伯來文檢索重排序 37.6 到 52.3、WRITER 潛在客戶評分 55.0 到 72.0。類別背景：決策模型 2026 年 9 月中出現，10 月底占 OpenRouter 請求量逾 20% (以 token 或花費計占比小很多)。
  * **資源**：[📰 NVIDIA 技術部落格 (2026-12-15)](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/) | [🧪 build.nvidia.com 模型頁與免費端點](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b) | [📰 TechOrange 中文報導 (2026-12-16)](https://techorange.com/2026/12/16/nvidia-nemotron-decision-model-for-agents/)
  * **查證狀態**：發布日為美國 2026-12-15，台北 12 月 16 日。59/66 是約 89% 攔截率、不是全抓；夥伴數字為 NVIDIA 公布、各用各的資料集與指標，不可交叉比較，尚未獨立複現，本站亦未實測。繁體中文表現尚無公開評測。NVFP4 權重需支援 FP4 的 Blackwell GPU，一般顯卡請用 BF16 版。授權 OpenMDW 1.1 (底層 Ministral 3 為 Apache 2.0)，商用前仍應核對授權全文。

<a id="upd-deepseek-v41-flash-1214"></a>
* **[DeepSeek-V4.1-Flash-1214 (平行工具呼叫縮短 Agent 任務時間，Terminal-Bench 4.1 官方公布 61.1，權重 MIT 授權)](https://api-docs.deepseek.com/updates/)** `[2026-12-14]` `[開源權重]` `[MIT]` `[AI-Agent]` `[電腦操作]` `[推理模型]`
  * **核心優勢**：**DeepSeek 在 12 月 14 日把 V4.1 Flash 更新為 1214 版，API 名稱與價格不變，權重同步上架 Hugging Face 與 ModelScope 並採 MIT 授權。**新版以平行工具呼叫減少等待工具結果的往返，總輸出長度與 10 月版相近，端到端任務時間因此縮短；官方並稱其與 NVIDIA 及華為 Ascend 950DT 共同訓練。
  * **解決痛點 / 推薦場景**：**解決了「Agent 能力夠，但一步一步等工具回傳，長任務慢又貴」的痛點。**舊方法：工具依序呼叫，等待時間累積。甜點區：程式開發 Agent、長程終端機任務、需授權後在背景操作電腦的工作流；可在 DeepSeek Harness、Codex、Claude Code 與 OpenCode 等框架中使用電腦操作能力。
  * **量化基準 (DeepSeek 官方公布，尚未獨立複現)**：Terminal-Bench 4.1 由 39.2 升至 61.1，Terminal-Bench Science 0.1 由 11.3 升至 46.5，OSWorld V2.1 由 74.9 升至 83.3，SWE-sweep 13.1，THU-ResearchMath 65.7。程式 Agent 分數以 Claude Code 框架測得；OSWorld 星號分數為官方 82 題離線子集，THU-ResearchMath 為清華大學 65 題私有測試集。
  * **資源**：[官方更新紀錄](https://api-docs.deepseek.com/updates/)
  * **查證狀態**：數字皆為 DeepSeek 自家評測，尚未見獨立複現；不同模型的 OSWorld 比較口徑不完全一致，離線子集分數不可直接與完整測試分數混讀。權重授權以模型卡所載 MIT 為準，商用前仍應核對倉庫授權檔原文。

<a id="upd-clef-2"></a>
* **[Clef 2 (Cloudflare：Qwen4-35B-A3B 底座的決策模型，一次讀文字、JSON 與最多 32 張影像，約 100 毫秒回型別化機率，Apache 2.0)](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/)** `[2026-12-11]` `[開源權重]` `[Apache-2.0]` `[決策模型]` `[AI-Agent]` `[多模態]`
  * **核心優勢**：**Cloudflare 在 12 月 11 日釋出第二代決策模型 Clef 2：不生成文字，而是讀入狀態與一組型別化問題，一次回傳每個允許答案的機率。** 底座換成 Qwen4 MoE (Qwen4-35B-A3B)，讀文字、JSON 與影像，單次請求最多 32 張影像 (前代 4 張)；典型請求約 100 毫秒回應，長輸入比前代快最多 2.7 倍。Workers AI 託管價不變：每百萬輸入 token 0.24 美元、輸出不收費；權重同步以 Apache 2.0 放上 Hugging Face，可自架。不收音訊與影片，該場景官方指向 Clef-omni。
  * **解決痛點 / 推薦場景**：**解決了「Agent 流程裡大量判斷其實不需要生成文字：要不要呼叫工具、這封信是不是釣魚、這張單屬於哪一類，用旗艦 LLM 逐 token 生成又慢又貴、輸出格式還要另外驗證」的痛點。** 舊方法：拿生成模型做分類與路由，延遲以秒計、成本隨輸出長度漲，答案還可能不合格式。甜點區：Agent 路由與工具觸發、內容審核、釣魚與風險分類、結構化表單判斷；想在生成模型前面加一層便宜快速決策層的團隊。
  * **量化基準 (皆 Cloudflare 官方公布，尚未獨立複現)**：官方短名單上全勝 Jev 1.14，多數勝 Perplexity Decider v1.3、Liquid d1.3-ultra 與 Baseten Bison 1：BFCL 99.4、When2Call 96.7 (前代 72.5)、PhishNChips 釣魚分類 99.8 (前代 79.4)、MMLU-Pro 91.0 (前代 66.0)、MuSR 94.9。短板同表可見：ToolRet 工具檢索 65.3，低於前代 69.1 與 Bison 1 的 72.9，大型工具目錄檢索不是它的強項。
  * **資源**：[📰 Cloudflare 官方 changelog (2026-12-11)](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/) | [🤗 HF 權重 (Cloudflare/clef-2)](https://huggingface.co/Cloudflare/clef-2)
  * **查證狀態**：官方 changelog 發表日 2026-12-11，HF 權重倉庫最後修改 2026-12-11T06:42:07Z，換算台北 12 月 11 日 14:42，落在窗口內。基準為 Cloudflare 自家短名單評測，對手數字取自各家公布口徑，尚未獨立複現；價格為 Workers AI 託管價，自架成本另計。授權 Apache 2.0 (官方 changelog 與 HF 倉庫明示)。

<a id="upd-nvidia-neurips2026-cascade"></a>
* **[NVIDIA NeurIPS 2026 開放模型統整：Nemotron-Cascade 奪最佳論文獎、14B 推理模型勝 671B 教師模型](https://huggingface.co/nvidia/Nemotron-Cascade-14B-Thinking)** `[2026-12-08]` `[開源權重]` `[NeurIPS 2026]` `[最佳論文]` `[推理模型]` `[14B]` `[NVIDIA Open Model License]`
  * **核心優勢**：**NVIDIA 在 NeurIPS 2026 官方部落格統整開放模型陣容，領頭的是拿下大會主軌最佳論文獎的 Nemotron-Cascade：14B 推理模型家族以「逐域序貫 RL」訓練，一個領域一個領域接著練，而非全部混在一起。** 14B 思考版在程式基準上勝過 671B 的教師模型 DeepSeek-R1-0528，2025 年國際資訊奧林匹亞題目達到銀牌水準。模型與訓練資料皆在 Hugging Face 公開；同篇另有首次現場展示的 Nemotron-Labs-Sigma (8B 區塊式非自回歸生成)、機器人導航 Alpamayo 2 Edge、全球大氣模擬 STRATA、NeMo User Sim 等開放資源。
  * **解決痛點 / 推薦場景**：**解決了「多領域一起混著練，調參困難、後學的領域常把先學的技能洗掉」的痛點。** 舊方法：全部領域混在單一訓練流程裡，調參困難、災難性遺忘難控；或直接用 671B 教師模型，部署成本高。甜點區：想在 14B 規模拿到旗艦級程式推理能力的團隊、研究序貫 RL 訓練配方的人；Cascade 的訓練流程 (多段 SFT 後接 RLHF、指令 RL、數學 RL、程式 RL、軟體工程 RL) 與評估程式碼一併公開，可直接複現驗證。
  * **量化基準 (皆 NVIDIA 官方公布，尚未獨立複現)**：LiveCodeBench Pass@1 (64K 生成、溫度 0.6)：v5 77.5 (DeepSeek-R1-0528 74.8、Qwen3-14B 65.2)、v6 74.6 (教師 73.3)、Pro Easy 68.9 (教師 63.9)、Pro Medium 10.5 (教師 7.0)；AIME 2024 89.7、AIME 2025 83.3；MMLU 85.1；IOI 2025 銀牌水準。架構：Qwen3-14B Base 後訓練，僅思考模式；上下文建議 YaRN 外推至 64K (SWE 任務 90K)。
  * **資源**：[🤗 HF 模型卡 (nvidia/Nemotron-Cascade-14B-Thinking)](https://huggingface.co/nvidia/Nemotron-Cascade-14B-Thinking) | [📰 alfw.ai 報導 (Cascade 最佳論文獎、一年舊權重)](https://alfw.ai/article/nvidia-nemotron-cascade-best-paper-year-old/) | [📰 Crypto Briefing 報導 (NeurIPS 2026 開放模型)](https://cryptobriefing.com/nvidia-open-models-neurips-2026/)
  * **查證狀態**：事件本身落在窗口內：NVIDIA 官方部落格發表於 2026-12-07T22:09:17Z，換算台北 12 月 8 日 06:09；NeurIPS 2026 最佳論文獎於同篇宣布。但務必分清：Cascade 權重並非新發布，HF 模型卡明載 Release Date Dec 08, 2025，距今整整一年；本次事件是論文獲獎加官方統整，不是新模型上線。Alpamayo 2 Edge 權重為 2026 年 11 月 10 日、STRATA 論文為 2026 年 6 月、GR00T 2 權重尚未釋出，同篇其他模型亦非當日新品。所有基準皆 NVIDIA 官方公布，尚未獨立複現；授權為 NVIDIA Open Model License，商用條件以授權全文為準。

<a id="upd-ling-3.2-flash"></a>
* **[Ling 3.2 Flash (螞蟻集團 InclusionAI：560B 旗艦權重落地、每 token 只激活 25B、原生多模態、MIT 授權)](https://huggingface.co/inclusionAI/Ling-3.2-flash)** `[2026-12-07]` `[開源權重]` `[MIT]` `[多模態]` `[MoE]` `[560B]` `[1M 上下文]`
  * **核心優勢**：**螞蟻集團 InclusionAI 在 12 月 7 日釋出 Ling-3.2-flash 開源權重：560B 總參數、每 token 只激活 25B 的原生多模態混合線性 MoE，文字、圖像、影片皆原生輸入，MIT 授權。** 模型本體 11 月 5 日已上線聊天與 API，權重一直未公開，本次是權重落地：72 層架構，63 層 Kimi Delta Attention 線性注意力加 9 層多頭潛在注意力，512 個路由專家加 1 個共享專家；FP8 權重 574.66GB、54 個檔案，vLLM 與 SGLang 首日支援。官方數字：DeepSWE 72.1%、Terminal-Bench-Science 0.1 19.1%、OmniDocBench 1.5 92.1、GDP.pdf 全過率 24.8%、AA-Briefcase v1.1 Elo 1534、Artificial Analysis 智慧指數 33。
  * **解決痛點 / 推薦場景**：**解決了「最強的中國開源多模態旗艦一直鎖在 API 後面，資料不能出境的企業想自架卻無從下手」的痛點。** 舊方法：走 API 要把文件與程式碼送到境外服務；或退用小一號的 Ling-3.2-air（124B／5.5B 激活），辦公室長任務能力掉一截。甜點區：文件推理、試算表與 PDF 工作流、終端機操作型 Agent、需要自架 500B 級多模態模型的團隊。誠實講定位：自架門檻極高，官方建議 8 張 141GB 顯卡（H200 或 H20-3e）或 4 張 Blackwell B300／GB300，8 張 H100 僅能啟動、長上下文多使用者會吃緊；多數團隊仍應先走託管 API。
  * **量化基準 (皆 inclusionAI 官方公布，尚未獨立複現)**：DeepSWE 72.1%（前代 Ling-3.1-flash-1019 59.7%）；Terminal-Bench-Science 0.1 19.1%（前代 4.3%）；OmniDocBench 1.5 92.1；GDP.pdf 全過率 24.8%（前代 12.6%）；AA-Briefcase v1.1 Elo 1534（GLM-5.3-Flash 最高努力 1448）；Artificial Analysis 智慧指數 v5.0.2 33 分（前代 30）。架構：560B 總參數、25B 激活、72 層（63 層 KDA＋9 層 MLA）、512 路由專家＋1 個共享專家、FP8 574.66GB、54 檔；託管價 OpenRouter 每百萬 token 輸入 0.30 美元、輸出 0.90 美元。
  * **資源**：[🤗 HF 模型卡 (inclusionAI/Ling-3.2-flash)](https://huggingface.co/inclusionAI/Ling-3.2-flash) | [📊 i10x 權重、硬體與價格解析](https://i10x.ai/news/ling-3-2-flash-open-weights-mit-hardware-price) | [📖 SGLang 部署食譜](https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.2-flash)
  * **查證狀態**：HF 倉庫建立 2026-12-07T02:55:30Z，換算台北 12 月 7 日 10:55，落在窗口內；Ant Ling 同日於 X 發布權重釋出。模型本體 11 月 5 日已 API 上線，本次事件為權重釋出（距 API 首發 32 天）。所有基準皆 inclusionAI 官方公布，尚未獨立複現；1M 上下文為 YaRN 係數 4 外推，檢查點原生設定為 262,144 token，超過 262K 的品質官方未另行公布；思考預設開啟、多 token 預測權重預設關閉。授權注意：倉庫 metadata 標 MIT，但 12 月 7 日查核時倉庫內無 LICENSE 檔案（請求回 404），MIT 要求保留著作權聲明，取用前請自行存檔當時模型卡版本。OpenRouter 託管版目前僅支援文字與圖像輸入、上限 262,144 token，影片與完整 1M 上下文須自行部署。

<a id="upd-qwen4-35b-a3b"></a>
* **[Qwen4-35B-A3B (阿里巴巴：Qwen4 世代首個開源權重模型、原生多模態 MoE、百萬上下文、Apache 2.0)](https://huggingface.co/Qwen/Qwen4-35B-A3B)** `[2026-12-04]` `[開源權重]` `[Apache 2.0]` `[多模態]` `[MoE]` `[1M 上下文]` `[Qwen4]`
  * **核心優勢**：**阿里巴巴 Qwen 團隊在 12 月 4 日推出的 Qwen4-35B-A3B：Qwen4 世代第一個開源權重模型，原生多模態混合專家架構，文字、圖像、影片都能直接吃，100 萬 token 上下文，Apache 2.0 授權。** 主網路約 35B 參數、每 token 只激活約 3.8B，另有約 20.5B 的逐層 n-gram 嵌入表，總計約 56B；40 層混合設計，每四層三層 Gated DeltaNet 線性注意力加一層 Qwen 稀疏注意力，KV 快取佔用大幅壓低。Hugging Face 首日即支援 transformers、llama.cpp、vLLM、SGLang、MLX，BF16、FP8、GGUF 量化版齊發；Qwen Cloud API 每百萬輸入 0.06 美元、輸出 0.36 美元。
  * **解決痛點 / 推薦場景**：**解決了「想在自家機器上跑多模態 Agent，卻沒有夠強又夠便宜的開源權重模型」的痛點。** 舊方法：多模態任務走閉源 API，長文件、長影片的上下文費用一路疊加；或用上一代開源模型，Agent 編碼與長程任務能力明顯掉一截。甜點區：想本地部署多模態編碼 Agent、文件與影片理解、長上下文檢索的團隊；預算有限但需要百萬上下文的場景。誠實講定位：對照自家大一號的 Qwen3.8-Flash-Next，12 項基準六勝六負、硬編碼明顯較弱；總權重約 56B，BF16 完整檢查點約 106GB，單卡部署要靠量化與嵌入表卸載。
  * **量化基準 (模型卡數字為 Qwen 官方公布，部分引用 Artificial Analysis 與 Mercor 榜單，尚未獨立複現)**：DeepSWE v1.1 61.8（Qwen3.8-Flash-Next 58.7、Qwen3.8-27B 42.2）；Terminal Bench 4.1 21.2（Flash-Next 24.2、27B 5.6）；FrontierCode-AA 2.0 16.1（Flash-Next 27.1）；NL2Repo 51.7（48.1）；Work360（阿里內部）42.9（43.7）；APEX Agents v1.1 59.0（61.0）；AA-Briefcase Elo 1486（1567）；AutomationBench-AA 57.9（55.9）；HealthBench Professional 47.4（34.8）；GPQA 86.9（91.7）；Chartography 27.8（24.6）；VideoIndex 52.9（51.4）。對 Flash-Next 六勝六負、對 Qwen3.8-27B 十勝一平一負（僅 GPQA 落後、Chartography 打平）。Artificial Analysis 智慧指數 25 分。架構：256 路由專家（每 token 激活 8 個加 1 個共享專家）、1M 上下文。
  * **資源**：[🤗 HF 模型卡 (Qwen/Qwen4-35B-A3B)](https://huggingface.co/Qwen/Qwen4-35B-A3B) | [📊 i10x 十二項基準轉錄 (Qwen 模型卡圖表)](https://i10x.ai/news/qwen4-35b-a3b-open-model-benchmarks-price-hardware)
  * **查證狀態**：HF 部落格標示 2026-12-04 08:00 UTC，換算台北 12 月 4 日 16:00，落在窗口內。所有基準皆 Qwen 官方公布（部分引用第三方榜單），尚未獨立複現；Work360 為阿里內部基準。注意口徑：模型名 35B 指主網路參數，含逐層 n-gram 嵌入表總計約 56B，啟用參數約 3.8B，引用參數量時須講清是哪一個。SGLang 展示單張 RTX 5090 每秒 512.1 token 為廠商轉發的展示數字，依賴 NVFP4 量化、嵌入表卸載與投機解碼，不等於一般部署速度。資安防禦 RL 實測（TRL AsyncGRPOTrainer）：12 項 CyberDefense Bench 保留任務，基礎版通過 4 項、update-50 轉接器 6 項、update-100 轉接器 3 項，檢查點越新不代表越好，此為 Qwen 官方公布的實驗結果。

<a id="upd-flung-8b"></a>
* **[FLUNG-8B (Black Forest Labs：FLUX 團隊首個語言模型、流程匹配寫文章、128 token 整塊並行精修)](https://huggingface.co/black-forest-labs/flung-8b)** `[2026-12-04]` `[開源權重]` `[流程匹配]` `[非自迴歸]` `[語言模型]` `[研究授權]` `[CC BY-NC]`
  * **核心優勢**：**Black Forest Labs 在 12 月 4 日推出的 FLUNG-8B：把 FLUX 影像生成背後的流程匹配（flow matching）搬到文字上，寫文章不再一個 token 一個 token 往前推，而是一次起草 128 個 token 的整塊雜訊、再並行精修成文。** 7.9B 參數（計入嵌入層 9.0B），以變分流程匹配從頭訓練、約 1T 開源資料，不用預訓練嵌入層、不用自迴歸初始化，訓練配方整套寫進論文。解碼速度可調：預設取樣每前向 pass 產 4.8 個 token，32 步加提早停止可到 6.5 個，官方稱比教師模型少用至多 13 倍前向 pass；單張 GPU 可跑，Qwen3 分詞器。
  * **解決痛點 / 推薦場景**：**解決了「非自迴歸語言模型一直停在小規模玩具、沒人證明從頭訓練能上 8B 規模」的痛點。** 舊方法：擴散式語言模型多半靠自迴歸模型初始化或蒸餾，配方不完整、規模上不去；自迴歸模型則每個 token 都要一次前向 pass，長文生成的前向 pass 數量下不來。甜點區：研究流程匹配、擴散式語言模型與並行解碼的研究者；想在單卡上試非自迴歸生成的開發者。誠實講定位：數學與程式仍落後同級自迴歸模型，研究性質模型、不是生產工具；授權限非商業研究，商用部署不在授權範圍內。
  * **量化基準 (皆 BFL 官方公布，尚未獨立複現)**：後訓練版 32 步加提早停止：GSM8K 88.5、MATH 49.7、HumanEval 70.3、MBPP 65.7、IFEval 61.9、MT-Bench 5.71；64 步版：GSM8K 87.9、MATH 50.5、HumanEval 70.7、MBPP 65.7、IFEval 60.8、MT-Bench 5.68。基礎版 MATH 39.74，勝 LLaDA-8B 的 31.44、約等於 Dream-7B 的 39.64；MT-Bench 與 LLaDA 2、Dream 3 相當，落後 LLaDA 1.5 與 iLLaDA 8B。架構：7.9B 參數（計入嵌入層 9.0B）、約 1T token 訓練、128 token 區塊、提早停止機制；論文 arXiv:2612.06003。
  * **資源**：[🤗 HF 模型卡 (black-forest-labs/flung-8b)](https://huggingface.co/black-forest-labs/flung-8b) | [🌐 BFL 官方研究頁 (FLUNG)](https://bfl.ai/research/flung) | [📝 論文 (arXiv:2612.06003)](https://arxiv.org/abs/2612.06003)
  * **查證狀態**：權重於 12 月 4 日 09:17 UTC 上線 HF，換算台北 12 月 4 日 17:17，落在窗口內；論文 arXiv:2612.06003 為 12 月 3 日上傳，權重上線日晚於論文一日。所有基準皆 BFL 官方公布，尚未獨立複現；對照組為同級開放擴散式語言模型，非自迴歸前沿模型。授權注意：CC BY-NC 4.0，模型卡明言為研究產物、不供商業使用與生產部署，商用須另洽授權。速度數字為 BFL 自測：每前向 pass 產出 token 數隨步數與提早停止設定而變，不同設定下準確率亦有起伏，引用時須連設定一起講。

<a id="upd-amazon-ergo"></a>
* **[Amazon Ergo 1.0 (Amazon：1.1T MoE 開源權重旗艦、每 token 只激活 55B、百萬上下文、AA 智慧指數 38 為美國開源第一)](https://huggingface.co/Amazon-FMR/Ergo)** `[2026-12-01]` `[開源權重]` `[MoE]` `[1.1T]` `[編碼模型]` `[Agent 推理]` `[1M 上下文]` `[Amazon Ergo 授權]`
  * **核心優勢**：**Amazon 在 12 月 1 日 re:Invent 大會推出的 Ergo：第一個自家研發的開源權重模型，1.1 兆參數混合專家架構（每層 256 個路由專家、每 token 只激活 8 個加 1 個共享專家，共 55B），100 萬 token 上下文、最高輸出 128K token，專為寫程式與長程 Agent 任務設計。** 官方數字：內部 held-out 工程基準 FMR-Bench AI SWE 65.4%，勝 Kimi K3.1 Pro 的 58.6%；DeepSWE 74.2%、FrontierSWE v2 31.5%、Terminal-Bench 4.0 46.2%。獨立評測 Artificial Analysis 智慧指數 38 分，開源權重第二、僅次 Kimi K3.1 Pro 的 47 分，是美國開源權重模型第一名。速度才是本體：Bedrock 上跑在自家 Trainium3，每秒逾 400 個輸出 token；Turbo 模式（Trainium3SR）衝到 2,200 token／秒，限量預覽中。AI SWE 每任務平均 14.3 分鐘、1.41 美元，比 Kimi K3.1 Pro 快 50%、便宜約一成。權重三種精度齊發（MXFP4 626GB、MXFP8 1.17TB、BF16 2.22TB），SGLang 與 vLLM 首日支援。
  * **解決痛點 / 推薦場景**：**解決了「想把編碼 Agent 搬回自家基礎設施，卻沒有美國廠商的強力開源權重模型可用」的痛點。** 舊方法：長程 Agent 任務得走閉源 API，提示詞、程式碼與企業資料全數交給模型廠商，成本與資料流向都算不清楚；或用開源模型，長任務做到一半就垮、速度跟不上。甜點區：想自架編碼 Agent、把提示詞與資料留在自己機房的企業；需要長上下文讀完整倉庫、又想壓低每任務成本的團隊。誠實講定位：純文字模型、不能讀圖；永遠推理、簡單任務也得多花 token；科學推理偏弱（Terminal-Bench Science 0.1 只有 21.3）；授權有但書（見查證狀態）。
  * **量化基準 (模型卡數字為 Amazon 自測、† 為獨立榜單，尚未獨立複現)**：FMR-Bench（Amazon 內部 held-out 真實工程任務）：AI SWE 65.4（Kimi K3.1 Pro 58.6、GLM 5.3 44.3）、Ultra Long Horizon 20.5、Code Quality 32.1。公開編碼基準：DeepSWE 74.2（Kimi 77.9、Claude Opus 5.5 71.3）、FrontierSWE v2 31.5、Terminal-Bench 4.0 46.2（Kimi 63.3）、ProgramBench 23.5。科學與專業工作：Terminal-Bench Science 0.1 21.3、FrontierML 24.5、AutomationBench-AA 70.0†、GDPval-AA 86.2、Briefcase-AA Elo 1615†。Artificial Analysis 智慧指數 38（Kimi K3.1 Pro 47、Inkling 2 Small 31）。效率：Bedrock 每百萬 token 輸入 1 美元、快取輸入 0.03 美元、輸出 3 美元；AI SWE 每任務 14.3 分鐘、1.41 美元。架構：1.1T 總參數、55B 激活、256 路由專家（激活 8 個）加 1 個共享專家、1M 上下文、128K 最高輸出、知識截止 2026 年 6 月。
  * **資源**：[🌐 Amazon 官方發布 (Introducing Amazon Ergo)](https://www.aboutamazon.com/amazon-ergo) | [🤗 HF 模型卡 (Amazon-FMR/Ergo)](https://huggingface.co/Amazon-FMR/Ergo) | [📰 The Register 報導 (AA 智慧指數 38、授權限制)](https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855)
  * **查證狀態**：授權：Amazon Ergo Open-Weights License 免費、可商用、可微調與再散布，但設有模型代管服務限制：合計營收逾 2,000 萬美元（含關係企業、任意連續 12 個月）的業者，對外提供 Ergo 或客製版模型服務前須另與 Amazon 簽約（The Register 引述授權條款）。Amazon 另稱 Ergo 在內部 held-out 任務上勝過上一代閉源模型 GPT-5.5 與 Opus 4.8，此為 Amazon 自述、未獨立查證。所有基準皆 Amazon 官方公布（† 為獨立榜單數字），尚未獨立複現；Turbo 模式限量預覽、價格未定；安全報告尚未發布。

* **[Olmicro (Ai2：五個全開放小模型、275M 至 2.7B，混合 Gated DeltaNet 架構、64K 上下文、1,707 個中間檢查點全公開)](https://huggingface.co/blog/allenai/olmicro)** `[2026-11-30]` `[開源權重]` `[小模型]` `[混合架構]` `[Gated DeltaNet]` `[64K 上下文]` `[研究用基礎模型]` `[Apache 2.0]`
  * **核心優勢**：**Ai2 在 11 月 30 日推出的 Olmicro：五個全開放基礎語言模型（275M、450M、810M、1.4B、2.7B），同一套三階段配方、同一個混合架構，訓練資料、程式碼、評測結果與 1,707 個中間檢查點全部公開，是 2023 年 Pythia 之後的現代接班者。** 架構是 80% 循環式 Gated DeltaNet 層加 20% 全注意力層（4 比 1 交錯），且完全不用位置編碼；上下文長到 64K token，2.7B 在 65,536 token 下的上下文記憶體估計只要 1.55 GiB，約為同級全注意力模型的五分之一（7.50 GiB），也低於 SmolLM3 3B 的 4.50 GiB。官方數字：2.7B 在 OlmoBaseEval 平均 56.5，與 SmolLM3 3B 的 56.7 打平，但訓練 token 只要 5.27T、不到對方 11.2T 的一半；生成式問答群組 68.6 分，勝 SmolLM3 3B 的 67.8 與 Qwen2.5 3B 的 64.5。更值得注意的是後訓練潛力：只做 400 步強化學習、不先監督微調，2.7B 的 MATH-500 就從 37.4% 翻倍到 77.3%，AIME 2026 從 1.5% 升到 14.5%；監督微調後 AIME 2026 達 35%，逼近更大的 Qwen3.5 4B（38.9%）。最小的 275M 在一台 8 卡 NVIDIA B300 節點上約一天就能預訓練完。
  * **解決痛點 / 推薦場景**：**解決了「想研究模型怎麼學會能力，手邊卻沒有現代小模型可拆可重跑」的痛點。** 舊方法：Pythia 是 2023 年的套件，最大模型 MMLU 接近隨機猜測、上下文只有 2,048 token，拿它研究今天的模型等於拿舊地圖走新路。甜點區：學術實驗室與獨立研究者想在消費級硬體上研究能力湧現、比較訓練方法、或從同一檢查點分叉做後訓練實驗；想低成本驗證訓練配方再放大到大模型的團隊。誠實講定位：五個全是基礎模型、沒有指令微調版，對話要自己接後訓練；數學與程式仍落後同級專攻數理的基礎模型，強項是閱讀理解與問答，不是全能榜首。
  * **量化基準 (皆 Ai2 官方公布，HF 部落格與技術報告，尚未獨立複現)**：OlmoBaseEval（37 個開源基礎模型對照）：Olmicro 2.7B 平均 56.5（SmolLM3 3B 56.7、Qwen2.5 3B 未列平均）；生成式問答群組 68.6（SmolLM3 3B 67.8、Qwen2.5 3B 64.5）；長上下文 32,768 token：HELMET 與 RULER 勝多數同級模型。上下文記憶體（65,536 token）：Olmicro 2.7B 1.55 GiB（全注意力同級模型 7.50 GiB、SmolLM3 3B 4.50 GiB、Llama 3.2 3B 7.00 GiB）。後訓練：400 步 RL 後 MATH-500 37.4%→77.3%、AIME 2026 1.5%→14.5%（2.7B）；SFT 後 AIME 2026 35%（Qwen3.5 4B 38.9%）。訓練量：2.7B 全三階段 5.27T token（預訓練 5.07T、中期訓練 100B、長上下文擴展 100B）；五檔合計 1,707 個檢查點，每 1,000 步存一個、附優化器狀態可續訓。架構：2.7B 為 30 層（24 層 Gated DeltaNet 加 6 層全注意力）、隱藏層 1,536 維、上下文 65,536 token。
  * **資源**：[📝 HF 官方部落格 (Introducing Olmicro)](https://huggingface.co/blog/allenai/olmicro) | [🤗 HF 模型卡 (allenai/olmicro-2.7b-base)](https://huggingface.co/allenai/olmicro-2.7b-base) | [🐙 GitHub 訓練程式碼 (allenai/olmicro)](https://github.com/allenai/olmicro) | [📄 技術報告 (allenai.org/papers/olmicro)](https://allenai.org/papers/olmicro)
  * **查證狀態**：授權：模型卡標示 Apache 2.0，但 Ai2 註明「依 Ai2 負責任使用指南，供研究與教育用途」，商用前請以模型卡與指南為準。所有基準皆 Ai2 官方公布，尚未獨立複現；vLLM 尚無原生支援，須裝倉庫內的插件；Transformers 須 5.12 以上版本加 flash-linear-attention 0.5.2，否則退回較慢的 PyTorch 路徑。

* **[Sakana Namazu Small (Sakana AI：30B 推理模型、Nemotron 3 Nano 底座再訓練、25 項基準平均勝過 4 倍大的 Nemotron 3 Super、BrowseComp 73.5)](https://sakana.ai/namazu-small)** `[2026-11-25]` `[推理模型]` `[30B]` `[Nemotron 3 Nano]` `[長文理解]` `[BrowseComp 73.5]`
  * **核心優勢**：**Sakana AI 在 11 月 25 日發表的 30B 推理模型：拿 NVIDIA 開源的 Nemotron 3 Nano 預訓練底座 (30B-A3B)，從持續預訓練到後訓練全部自己重做，鎖定日常對話、網頁搜尋研究與長文讀解三種工作。** 官方用 25 項基準對照同尺寸的 Nemotron 3 Nano 與約 4 倍大的 Nemotron 3 Super (120B-A12B)，平均分三者最高；網頁搜尋與長文憑證回答是強項：BrowseComp 73.5 (Nano 29.3、Super 36.1)、LLM-jp LongBench 86.0 (67.0、60.0)、LongBench-Cite 80.2 (67.4、68.3)、FaithEval 78.3 (51.2、59.1)、TMG-CQA 75.8 (51.4、54.4)。研發獲日本經產省與 NEDO 的 GENIAC 計畫支援。
  * **解決痛點 / 推薦場景**：**解決了「小模型做研究型工作要嘛查不到資料、要嘛讀了長文卻答非所據」的痛點。** 舊方法：同尺寸開源模型遇到要反覆搜尋、多來源比對的問題就掉鏈子；大模型雖強，但 120B 級別不是每家企業都能自己架。甜點區：企業內部文件問答 (附出處摘要)、多步驟網路研究、合約與技術規格這類長文憑證回答。提醒：純靠內部知識回答的任務沒什麼進步，SimpleQA Verified 只有 6.8、輸給 Super 的 18.1，HealthBench 40.6 也輸給兩款對照模型；把它當「會查資料的讀書助手」，不要當「什麼都記得住的百科全書」。
  * **量化基準 (皆 Sakana AI 官方公布，尚未獨立複現；跨家數字宜打折看)**：25 項基準平均分勝過 Nano 與 Super (官方以圖表呈現、無文字版總平均數字，故此處不引用總分)。BrowseComp 73.5 (Nano 29.3、Super 36.1)；BrowseComp-plus 50.1 (33.0、38.2)；DeepSearchQA 84.3 (70.7、65.4)；LLM-jp LongBench 86.0 (67.0、60.0)；LongBench-Cite 80.2 (67.4、68.3)；ALCE 60.2 (44.8、47.1)；FaithEval 78.3 (51.2、59.1)；SimpleQA Verified 6.8 (9.1、18.1)；Japanese SimpleQA 8.0 (9.2、24.9)；HealthBench 40.6 (47.5、53.7)。架構：30B 參數、Nemotron 3 Nano 底座、推理模型 (reasoning model)。
  * **資源**：[🌐 Sakana AI 官方部落格 (Sakana Namazu Small)](https://sakana.ai/namazu-small)
  * **查證狀態**：授權與取得方式注意：官方只宣布模型、未公布權重下載、API、授權與定價；地端 (on-premises) 版本預計 2026 年 12 月前半公布細節，目前無法下載試用。所有基準皆 Sakana AI 自評，尚未獨立複現；25 項基準總平均分官方僅以圖表呈現，本條目不引用未見文字數字的總分。

* **[MemT-1.0-Pro (MemTensor × NVIDIA：554B 記憶原生模型、每 token 激活 59B、歷史不用貼回上下文、記憶狀態可存檔再載入)](https://huggingface.co/MemTensor/MemT-1.0-Pro)** `[2026-11-24]` `[開源權重]` `[記憶原生]` `[MoE]` `[OpenMDW-1.1]` `[BEAM-1M 41.80]`
  * **核心優勢**：**MemTensor 與 NVIDIA 聯手推出的記憶原生模型家族旗艦：554B 總參數、每 token 只激活 59B，骨幹為 NVIDIA Nemotron 3 Ultra，記憶不再是外掛的檢索或貼回上下文，而是算進模型本身。** Native Memory Block 在骨幹注意力旁邊跑，由動態本地記憶（多通道記憶矩陣、隨互動演化）加可訓練的超記憶（記憶查詢、鍵、值投影與抹除、寫入、遺忘、輸出門）組成，每個對話回合結束後以 Gated DeltaNet-2 做 token 級更新，固定大小的記憶狀態持續演化，歷史原文不必留在上下文裡。家族另有 Nano（36B／3B 激活，Qwen3.6 骨幹）與 Flash（288B／17B 激活，DeepSeek-V4-Flash 骨幹），皆為 10 月 20 日發布；Pro 是家族第三款、也是第一款與 NVIDIA 合作的版本，技術報告 v5 與新聞稿同日上線。
  * **解決痛點 / 推薦場景**：**解決了「長對話 Agent 要嘛把全部歷史貼回上下文、要嘛靠外部檢索，兩條路都貴又不可靠」的痛點。** 舊方法：完整上下文的 KV 快取隨歷史長度線性膨脹，又貴又慢；外部向量檢索檢索不到就等於失憶，還要另外維護檢索管線與索引。甜點區：需要長期記住專案脈絡的編碼 Agent、客服與個人助理等長程多回合場景；記憶狀態可存成檔案再載入，換新對話不用重貼背景原文（模型卡示範：存檔後訊息數歸零，仍答得出小貓的名字與年齡）。不適合需要精細證據檢索的長歷史任務：官方自己承認，強文字記憶系統在這類任務上仍領先。
  * **量化基準 (皆技術報告與官方公布，尚未獨立複現；跨家數字宜打折看)**：BEAM-1M 41.80（Flash 37.04，進步 4.76）；MemoryAgentBench 23.87（Flash 17.36，進步 6.51）；11 項記憶基準平均 53.08，家族內最高、也是報告評比的參數記憶方法中最高（Flash 50.60、Nano 46.97）。經驗導引編碼：SWE-bench Verified 上，預先把解題經驗存進記憶的模型解出 69.33%，高於無經驗的 66.07%、也略高於把同一份經驗貼成文字提示的 68.87%。效率：Nano 在 128K 歷史下端到端快 1.86 倍、持久儲存比完整 KV 快取少約 66 倍。架構：554B 總參數、59B 激活、可訓練記憶參數 4.23B、動態記憶狀態 13M；兩階段訓練管線（持續預訓練加後訓練），訓練資料 34B token。
  * **資源**：[🤗 HF 模型卡 (MemTensor/MemT-1.0-Pro)](https://huggingface.co/MemTensor/MemT-1.0-Pro) | [📄 技術報告 arXiv:2610.26825](https://arxiv.org/abs/2610.26825) | [🐙 GitHub (MemTensor/MemT-1.0)](https://github.com/MemTensor/MemT-1.0) | [📰 PR Newswire 新聞稿](https://www.prnewswire.com/news-releases/memtensor-releases-and-open-sources-memt-1-0-pro-a-554b-memory-native-model-302948905.html)
  * **查證狀態**：授權注意：模型權重採 OpenMDW-1.1（跟隨 Nemotron 骨幹），倉庫程式碼另採 PolyForm Noncommercial 1.0.0，商業使用前請先讀授權條款，不要當成 Apache 2.0 或 MIT。家族內比較用不同骨幹，進步幅度因基準而異，官方亦提醒強文字記憶系統在部分評測上仍領先。SWE-bench 經驗導引數字為技術報告內容、經次級報導轉述。所有基準皆官方公布，尚未獨立複現。

* **[Ling-3.2-air (InclusionAI／螞蟻集團：124B 原生多模態混合線性 MoE、每 token 只激活 5.5B、MIT 開源權重、辦公室 Agent 基準大躍進)](https://huggingface.co/inclusionAI/Ling-3.2-air)** `[2026-11-23]` `[開源權重]` `[多模態]` `[混合線性MoE]` `[企業Agent]` `[MIT]` `[AA智慧指數23]`
  * **核心優勢**：**螞蟻集團 InclusionAI 的 Ling 3.2 世代小型旗艦：124B 總參數、每 token 只激活 5.5B 的原生多模態混合線性 MoE，MIT 授權開源權重，11 月 23 日悄悄上架 Hugging Face，沒有開發布會、沒有官方部落格，權重本身就是發布。** 與前代 Ling-3.0-flash-VL 同一個 124B／5.5B 骨架，辦公室 Agent 能力直接換檔：AutomationBench-AA 從 15.7% 跳到 61%、AA-Briefcase v1.1 的 Elo 從 987 升到 1340（進步 353 分）、Terminal-Bench 4.0 從 0% 升到 27%、GDP.pdf 全過率從 8.4% 升到 16%，Artificial Analysis 智慧指數 v5.0.1 得 23 分。架構是 35 層 KDA 線性注意力加 7 層門控 MLA 的混合骨幹（5：1），512 個路由專家、每 token 激活 8 個，圖文影音皆原生輸入，SGLang 與 vLLM 首日就有支援。
  * **解決痛點 / 推薦場景**：**解決了「開源多模態模型要嘛太大跑不動、要嘛辦公室長任務做一半就垮」的痛點。** 舊方法：100B 級多模態模型多半是全注意力、每 token 成本高，長文件、試算表與終端機任務一拉長就失準；輕量模型便宜，但 Agent 任務成功率低到不能用。甜點區：企業內部的文件推理、試算表與 PDF 工作流、終端機操作型 Agent，以及想在自家機房跑 100B 級多模態模型的團隊（官方建議 4 張 141GB 級顯卡、262K 上下文部署，另有 vLLM 方案）。不適合當法律文件審查的唯一防線：Harvey LAB-AA 單項通過率 87.7% 看似亮眼，但嚴格全過率經幻覺檢查後只剩 0.8%，長文件仍會出錯，關鍵審查必須有人覆核。
  * **量化基準 (皆模型卡引述或官方公布，尚未獨立複現；跨家數字宜打折看)**：AutomationBench-AA 61%（前代 15.7%）、AA-Briefcase v1.1 Elo 1340（前代 987）、Terminal-Bench 4.0 27%（前代 0%）、GDP.pdf 全過率 16%（前代 8.4%）、Artificial Analysis 智慧指數 v5.0.1 23 分；Harvey LAB-AA 單項通過率 87.7%，全過率幻覺檢查前 8.3%、檢查後 0.8%。架構：124B 總參數、5.5B 激活、35 層 KDA＋7 層門控 MLA、512 路由專家（激活 8 個）＋1 個共享專家、262K 上下文（官方 quickstart 以 262,144 部署）。
  * **資源**：[🤗 HF 模型卡 (inclusionAI/Ling-3.2-air)](https://huggingface.co/inclusionAI/Ling-3.2-air) | [🤖 ModelScope 鏡像](https://www.modelscope.cn/models/inclusionAI/Ling-3.2-air) | [📰 Artificial Analysis 智慧指數](https://artificialanalysis.ai/models/ling-3-2-air)
  * **查證狀態**：所有基準皆模型卡自述，尚未獨立複現。

* **[Xing4.1-Preview (中國電信：285B／17B 激活的 Agent 專用 MoE、Apache 2.0 開源權重、全程不用輝達晶片訓練)](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)** `[2026-11-23]` `[開源權重]` `[Agent模型]` `[MoE]` `[百萬上下文]` `[Apache 2.0]` `[非輝達訓練]`
  * **核心優勢**：**中國電信 Xingchen AGI Lab 的 Xing 4 家族最新主力：285B 總參數、每 token 只激活約 17B 的稀疏 MoE，Apache 2.0 開源權重，11 月 23 日上架 Hugging Face，BF16 權重 521.4GB、261 個分片，另有 NVFP4 量化版。** 真正的賣點不在跑分、而在訓練方式：預訓練全程跑在 8,192 張國產 AI 加速器（技術報告指為華為 Ascend 910C）上，以 MindSpore 框架加自研訓練系統端到端完成，模型架構（MLA 加 DeepSeek 稀疏注意力 DSA、45 層、256 個路由專家、每 token 激活 8 個）就是為這套算力叢集量身設計，不是訓完再移植。官方稱自研的 HSDP 分片、Owner-based Muon 與細粒度重算等系統工作，讓端到端訓練吞吐提高約 15 至 30%。原生 100 萬 token 上下文，SGLang 主線分支、ms-swift 與 LLaMA-Factory 皆已原生支援，vLLM 有官方外掛。
  * **解決痛點 / 推薦場景**：**解決了「想自建 Agent 模型能力、卻被特定晶片與框架綁住」的痛點。** 舊方法：285B 級開源權重模型的訓練與部署預設走輝達加 CUDA 路線，算力來源單一、供應受限時整條路就卡住。甜點區：需要長上下文、多步驟辦公室工作流、深度研究與文件重度抽取的 Agent 場景，以及想驗證非輝達算力能不能訓出同級大模型的團隊（技術報告 arXiv:2611.22115 已公開）。要誠實講跑分：同級比較裡它沒有領先，Terminal-Bench 4.0 20.6 分勝 Hy4-flash 的 19.2 分、但遠低於 GLM-5.3-Flash 的 35.4 分；AutomationBench 45.3 分、Apex-Agents 50.7 分、HLE（工具版）45.7 分，三項皆落後 Hy4-flash。選它，選的是開源權重加自主算力路線，不是榜單第一。
  * **量化基準 (皆模型卡公布，尚未獨立複現；Terminal-Bench 的 GPU 沙箱任務跳過未測、HLE 只測純文字資料)**：Terminal-Bench 4.0 20.6（Hy4-flash 19.2、GLM-5.3-Flash 35.4、DeepSeek-v4-flash-0731 7.0）、AutomationBench v1.0.6 45.3（Hy4-flash 52.2、GLM-5.3-Flash 48.4）、Apex-Agents v1.1 50.7（Hy4-flash 63.1、GLM-5.3-Flash 51.5）、HLE（工具版）45.7（Hy4-flash 55.2）、Claw-Eval（pass 立方）49.7（DeepSeek-v4-flash-0731 49.3）。架構：285B 總參數、約 17B 激活、45 層、256 路由專家（激活 8 個）＋1 個共享專家、MLA＋DSA、原生 100 萬 token 上下文（公開 API 每請求最高 896K 輸入／128K 輸出）。
  * **資源**：[🤗 HF 模型卡 (XingChen-AGI/Xing4.1-Preview)](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) | [📄 技術報告 arXiv:2611.22115](https://arxiv.org/abs/2611.22115) | [🐙 GitHub 組織 (XingChen-AGI)](https://github.com/XingChen-AGI)
  * **查證狀態**：訓練硬體為 Ascend 910C 的說法來自 11 月 17 日的 Xing 4 技術報告（描述 285B 模型在 8,192 張 Ascend 910C 上預訓練），報告未逐字指名本預覽檢查點，條目據此標示、未斷言為同一份檢查點。模型卡免責聲明含中國法規用語（不得用於危害國家或社會安全之活動、未經安全審查不得提供網路服務），取用前請自行評估合規邊界。所有基準皆模型卡自述，尚未獨立複現。

* **[Sarvam-105B-1711 (Sarvam AI：105B MoE 新檢查點、10.3B 激活、65GB NVFP4 單張工作站顯卡可跑、Apache 2.0)](https://www.sarvam.ai/blogs/sarvam-105b-1711)** `[2026-11-22]` `[開源權重]` `[企業Agent]` `[印度語言]` `[NVFP4]` `[單卡部署]` `[Apache 2.0]`
  * **核心優勢**：**印度 Sarvam AI 的 105B 旗艦換檢查點：同一個 MoE 底座（105B 總參數、每 token 激活 10.3B）再做一次後訓練，專攻工具呼叫、指令遵循、Agent 任務與印度語言，NVFP4 版只有 65GB，單張 96GB 的 RTX PRO 6000 工作站顯卡就能跑、每位使用者每秒 99 token。** 生產線上實際在跑的權重直接開源：NVFP4 檢查點就是 Sarvam Token Factory 正在服務的同一份模型，BF16 版同步釋出供微調與再訓練。八項對話 Agent 基準平均 73.9 分，追平 Gemini 3.5 Flash-Lite 的 74.0 分，但混合價每百萬 token 只要 0.15 美元，不到對方的五分之一。
  * **解決痛點 / 推薦場景**：**解決了「高用量客服與語音 Agent 要便宜、要準、還要能自己落地」的三角難題。** 舊方法：閉源輕量模型按量計費，用量一拉大帳單跟著漲、資料還得出門；開源大模型便宜，但 100B 級通常要多卡伺服器，地端門檻太高。甜點區：客服中心、語音 Agent、印度語言場景等高用量對話工作，以及銀行、政府部門等必須地端部署的單位（官方明言這類場景是 NVFP4 單卡設計的目標）。不適合當推理主力：數學與硬推理仍落後同級閉源模型，官方表上 AIME 2026 的 89.7 分低於 GPT-5.6 Luna 的 97.2 分；HMMT 兩項也落後 Gemma 4 31B。
  * **量化基準 (皆 Sarvam AI 官方公布，尚未獨立複現；跨家數字宜打折看)**：對上一個三月版的進步：IFBench 指令遵循 32.5 升至 82.5、Tau2 客服工具使用 46.2 升至 85.5、Sarvam 自家印度語言套件 30.1 升至 79.1；Tau2 任務四次嘗試全過的比率 69.5%，為官方測試模型中最高。八項對話 Agent 基準平均（NVFP4）：Sarvam-105B-1711 73.9、Gemini 3.5 Flash-Lite 74.0（每百萬 token 0.85 美元）、GPT-6 Luna (high) 66.3（0.20 美元）、Gemma 4 31B 73.0（0.54 美元）。單項：IFEval 96.5（BF16）勝 Gemini 3.5 Flash-Lite 的 95.6。訓練：Blackwell 上 8 位元訓練，預訓練吞吐約翻倍至每 GPU 每秒 10,900 token；上下文 160K token。API 價每百萬 token 輸入 10 盧比、輸出 25 盧比。
  * **資源**：[📰 官方部落格 (Sarvam AI)](https://www.sarvam.ai/blogs/sarvam-105b-1711) | [🤗 HF 模型卡 NVFP4 (sarvamai/sarvam-105b-1711)](https://huggingface.co/sarvamai/sarvam-105b-1711) | [🤗 HF 模型卡 BF16 (sarvamai/sarvam-105b-1711-bf16)](https://huggingface.co/sarvamai/sarvam-105b-1711-bf16)
  * **查證狀態**：所有基準皆 Sarvam 自家跑分，尚未獨立複現；NVFP4 版即生產服務權重，官方稱已用於自家語音 Agent 等產品。

* **[Inkling 2 Mini (Thinking Machines：循環 Transformer 首次做成開源權重模型、24 層中間 12 層每 token 跑 3 遍、26.4B／3.4B 激活、約 20GB 筆電可跑、Apache 2.0)](https://thinkingmachines.ai/news/inkling-2-mini/)** `[2026-11-21]` `[開源權重]` `[循環Transformer]` `[Agentic Coding]` `[本地部署]` `[Apache 2.0]`
  * **核心優勢**：**前 OpenAI CTO Mira Murati 創辦的 Thinking Machines，把「讓同一層反覆運算」做成正式產品：Inkling 2 Mini 只有 24 層權重，中間 12 層在每個 token 上重複跑 3 遍，等效深度 48 層，總參數 26.4B、每 token 激活 3.4B（計入循環的有效激活約 5.4B）。** 好處是模型不必把思考過程逐字寫出來，也能多想幾步：官方實測不寫思維鏈時，可處理的任務時間跨度從跑 1 遍的 16 秒拉長到跑 3 遍的 37 秒，串連推理一路進步到 10 遍才飽和。訓練全程原生 NVFP4（最後 4 層 MXFP8），權重就是訓練精度、沒有量化轉換損失；整機約 20GB，32GB 記憶體的 Mac 就能跑。同步釋出的 TML-d24-varloop-research 是可變循環次數（1 至 5 遍）的研究版，用來研究循環對思維鏈可監控性的影響。
  * **解決痛點 / 推薦場景**：**解決了「小模型做長程 Agent 工作推理不夠深、放大模型又塞不進本地設備」的痛點。** 舊方法：靠拉長思維鏈換深度，token 成本與監控負擔跟著漲；或直接上雲端大模型，資料與成本都受制於人。甜點區：筆電本地跑長程 coding agent、離線或資料不能出境的 Agent 工作站、研究循環架構的團隊。短板先講清：事實記憶受參數量限制，不適合當知識問答主力（AA-Omniscience 落後 Qwen3.8-27B）；多輪對話與複雜指令約束也弱（官方明列 MultiChallenge 50.0%、ComplexConstraints v1.1 33.4%）；中文輸出偶有斷句與混語。
  * **量化基準 (皆 Thinking Machines 官方公布，尚未獨立複現；跨家數字宜打折看)**：AA 智慧指數 v5.0 為 20.1，追平 Qwen3.8-27B（Gemma 4 31B 僅 4.4）；官方公布 48 項基準中 32 項領先同級開源權重模型。Agentic coding：DeepSWE v1.1 48.2%（Qwen3.8-27B 42.2%）、SWE-bench Pro v2 Hard 77.9%（73.8%）、SWE-bench Verified 79.2%（77.8%）、FrontierCode v2.0 15.1%（14.9%）。知識工作：BrowseComp 79.0%、DeepSearchQA 85.3%、MCP Atlas 82.7%，三項皆領先同級。史丹佛 Intelligence per Watt 在 DGX Spark 上 0.703，高於 Qwen3.6-35B-A3B 的 0.430。上下文 1M token，圖文輸入、文字輸出。
  * **資源**：[📰 官方部落格 (Thinking Machines)](https://thinkingmachines.ai/news/inkling-2-mini/) | [🤗 HF 模型卡 (thinkingmachines/Inkling-2-Mini)](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | [📰 HF 部落格介紹](https://huggingface.co/blog/inkling2mini) | [🤗 HF 可變循環研究模型 (TML-d24-varloop-research)](https://huggingface.co/thinkingmachines/TML-d24-varloop-research)
  * **查證狀態**：部署：Ollama 需 32GB 以上記憶體的 Mac，GGUF 由 Unsloth 與 llama.cpp 提供，SGLang 首日支援，另支援 vLLM、Tinker、NVIDIA Dynamo。

### 🆕 新模型快訊：端側 Agent 推理模型

<a id="upd-kanana-2-o-1.3b"></a>
* **[Kanana-2-o-1.3b (Kakao：1.53B 全模態小模型同時讀文字、影像與音訊，韓文影像與音訊基準官方公布勝 8B／9B 對手)](https://huggingface.co/kakaocorp/kanana-2-o-1.3b)** `[2026-12-11]` `[開源權重]` `[全模態]` `[端側]` `[ASR]` `[1.53B]` `[Kanana-Open-License]`
  * **核心優勢**：**Kakao 在 12 月 11 日釋出 Kanana-2-o-1.3b：名義 1.3B、含編碼器共約 1.53B 參數，一顆模型同時吃文字、影像與音訊、回文字。** 組成為 kanana-2-1.3b-instruct 語言模型 (1.29B) 加 tiny 視覺編碼器 (98.7M) 與 tiny 音訊編碼器 (122M)；支援串流語音轉文字與韓英互譯、最多 7 位說話者與 20 分鐘的多人逐字稿 (附說話者標籤與時間戳)、文字或語音觸發的工具呼叫。另附 4-bit 量化版 w4a16 與約 259M 的 DFlash2 投機解碼草稿模型，vLLM 部署與 OpenAI 相容介面一併公開。
  * **解決痛點 / 推薦場景**：**解決了「端側全模態要嘛太大塞不進裝置、要嘛拆成語音辨識、影像理解、語言模型三套系統串接，延遲與維護成本一起漲」的痛點。** 舊方法：ASR、VLM、LLM 各跑各的，錯誤在管線中間放大；或全送雲端，隱私與每通成本先卡住。甜點區：韓文與英文的會議逐字稿、文件理解、語音助理與端側工具呼叫；想研究小模型如何用 tiny 編碼器換全模態能力的團隊。
  * **量化基準 (皆 Kakao 官方公布，尚未獨立複現)**：韓文影像理解平均 74.1，官方稱勝 Naver HyperCLOVA X Seed Omni 8B 共 13.1 分；韓文音訊平均 65.6，勝 Krafton Raon-Speech 9B 共 0.3 分 (52 項、六類內部評測)。模型卡細表：KoOCRBench 93.36 (8B 對手 54.25)、KsponSpeech clean 字元錯誤率 7.31、LibriSpeech clean 詞錯誤率 2.26、MMAU-mini 68.50；短板同樣明載：MMLU 57.81 落後 LFM3-Omni-2B 的 61.43、KoNET 60.20 落後 8B 對手的 68.91、多輪工具呼叫 10.13。
  * **資源**：[🤗 HF 模型卡 (kakaocorp/kanana-2-o-1.3b)](https://huggingface.co/kakaocorp/kanana-2-o-1.3b)
  * **查證狀態**：模型卡 News 明載 2026/12/11 釋出權重，HF 倉庫最後修改 2026-12-11T07:34:00Z，換算台北 12 月 11 日 15:34，落在窗口內。授權為 Kakao 自訂 Kanana Open License，非 Apache 2.0／MIT，商用條件 (尤其 API 轉售與第三方裝置內嵌) 須先讀授權全文。基準為 Kakao 自家評測，帶 † 者引自對手報告；端側延遲、記憶體占用與耗電未公布，不編造。

* **[LFM2.5-24B-A2B (Liquid AI)](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B)** `[2026-10-13]` 🔥 `[端側Agent]` `[MoE]` `[純推理模型]` `[工具調用]`
  * **核心優勢**：**24B 總參數、每 token 僅 2.45B 運算：專為端側 Agent 打造的純推理模型。** 架構沿 LFM2 路線：40 層（30 層雙門控短卷積＋10 層 GQA）、每 MoE 塊 64 experts、top-4 路由；上下文 32K→131K、詞表 65K→128K（非拉丁語系分詞更好）；預訓練拉到約 33T tokens。後訓練五階段是關鍵：SFT→教師專家化→非 Agent／Agent 兩輪多領域在線蒸餾→直接在 OpenClaw、Hermes Agent、Pi、OpenCode 裡做 Agentic RL，讓模型學會各 harness 的工具與互動模式。客觀指標：16 項基準對打 Qwen3.6-35B-A3B／Gemma-4-26B-A4B-it／Nemotron-3.5-Lightning，工具調用類拿下 5 項第一（AutomationBench 27.69 對次佳 8.72、LiveClaw 48.09 對 38.19、BFCLv4 65.01、ToolSandbox 80.71），三項指令遵循基準全拿第一；推理速度 M5 Max 達 184 tok/s、單張 B300 達 21K tok/s。
  * **解決痛點 / 推薦場景**：**完美解決了「想在本地跑 Agent，卻被迫把資料送上雲端 API」的隱私與成本痛點。** 舊方法：雲端大模型 API 又貴、資料又外流；本地小模型則不會用工具、推理慢到不能當 Agent 用。甜點區：純推理架構（每次回答必先顯式思考）、工具調用原生（Pythonic 函數調用格式）、端側極速（筆電等級硬體互動式調度）。極度適合**隱私敏感的本地自動化 Agent**（在 MacBook／工作站上全天跑 OpenClaw／Hermes）、**斷網或內網環境的智能助手**，以及**不想付雲端 token 帳單的個人開發者**。
  * **資源**：[🤗 Hugging Face 模型卡](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B)（另有 Base 版／FP8／GGUF／ONNX／MLX-4bit 權重，DSpark 草稿模型即將推出） | [🌐 官方發布部落格](https://www.liquid.ai/blog/lfm2-5-24b-a2b) | [📄 LFM2 架構技術報告 (arXiv:2511.23404)](https://arxiv.org/abs/2511.23404) | [📖 本地 Agent 部署指南](https://docs.liquid.ai)
  * **⚠️ 授權注意**：open-weight 但採 Liquid 自訂 LFM 1.0 授權（HF 模型卡標示 license:other，非 OSI 開放授權），商用採用前請自行確認條款。

### 🧠 核心概念與必讀文章：看懂 AI Agent 與 Agentic AI

在開發智能代理之前，理解底層邏輯與安全邊界至關重要。以下文獻涵蓋了從概念釐清、工作流設計到資安防護的必備知識：

* **[Agentic AI 與 AI Agents 的概念差異解析](https://www.alphaxiv.org/abs/2505.10468)**
  * **必讀原因**：釐清業界最容易混淆的兩個名詞。探討「AI 代理 (AI Agents)」作為單一執行體，與「代理式人工智慧 (Agentic AI)」作為系統性架構的分類學、應用場景與未來挑戰。
* **[避開 AI Agent 開發陷阱與解決方案 (本站)](https://deep-learning-101.github.io/agent)**
  * **必讀原因**：概念分清之後看實作面：開發 AI Agent 與 Agentic AI 最常踩的陷阱、安全挑戰與緩解策略，選框架前先讀。
* **[Agentic AI 的資安威脅與緩解策略 (OWASP 官方指南)](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)**
  * **必讀原因**：AI 失控怎麼辦？國際資安權威 OWASP 針對代理式 AI 可能面臨的 Prompt Injection (提示詞注入) 與權限濫用，提供了系統性的防禦與緩解架構 (Mitigations)。
* **[AI 搜尋引擎的致命傷：引用來源問題 (Citation Problem)](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php)**
  * **必讀原因**：當 AI 代理負責搜尋與總結時，如何避免侵權與幻覺？本文評測了八大 AI 搜尋引擎，揭露其在新聞與來源引用上的缺陷，是開發檢索代理 (Search Agent) 的重要借鏡。
* **[VISTA: 給多模態 Agent 裝上可回看的無損視覺記憶](https://arxiv.org/abs/2610.02200)** `[2026-10]` 🔥 `[AI Agent]` `[視覺推理]` `[ARC-AGI-3]` `[無損視覺記憶]` `[多模態]`
  * **核心優勢**：**不改模型、只改 Harness：ARC-AGI-3 從 40.68 直達滿分 100.00。** MIT 何愷明團隊的三件套：視覺觀察（直接看渲染畫面而非文字網格）、無損視覺記憶（每一幀原始保存、獨立於模型上下文之外）、視覺檢查（模型自主決定回看哪一幀、放大哪個區域，另有 read_pixels 可讀像素 RGB 值）。Claude Opus 5.0 在 25 款公開遊戲全通關，行動數比首玩人類少 57.4%；GPT-5.6 Sol 也達 99.00。論文稱這是首個不靠程序合成、僅憑視覺輸入就達滿分的系統。
  * **解決痛點 / 推薦場景**：**一次性視覺編碼丟掉的細節，長程推理時要不回來。** 傳統 VLM 把圖編碼一次就丟掉原圖，上下文一滿早期觀察還會被壓縮或刪掉；VISTA 讓模型按需回看、按需放大，把「看什麼、何時回看」變成可推理的動作。消融實驗顯示無損記憶加視覺檢查是最大功臣（70.05 → 94.10）。同一套 Harness 幾乎零改動遷移到 GameWorld（成功率 63.3%，超越新手人類）、BabyVision（41.0% → 63.2%），開源模型 GLM-5.3 Flash 也從 1.89 拉到 66.93。適合**長程交互式視覺任務**、**具身智能**、**遊戲與 GUI Agent** 的 Harness 設計參考。
  * **資源**：[📄 論文](https://arxiv.org/abs/2610.02200) | [🐙 GitHub](https://github.com/joshhhhhan/VISTA)


---

### 🔄 Agent 工作流 (Workflow) 入門指南
AI Agent 的強大不在於單打獨鬥，而在於流程設計。以下精選教學幫助您從零建構多智能體系統：
* **基礎掃盲**：[萬字長文綜觀 Agent 發展史](https://zhuanlan.zhihu.com/p/29833831482) | [Agentic AI 的核心區別](https://zhuanlan.zhihu.com/p/705935464)
* **實戰架構**：[從單一 Agent 到複雜 Workflow 的演進](https://zhuanlan.zhihu.com/p/32491596217) | [什麼是 Agentic 工作流程？](https://zhuanlan.zhihu.com/p/32709535995)

---

### 💼 領域專用 Agent 實戰案例 (Finance & Coding)

* [CADDesigner](https://github.com/NiJingzhe/SimpleCADAPI) [2026] 🔥 [CAD建模] [AI智慧體] [ECIP範式] [計算機輔助設計]
  * **核心優勢**：**首創由 LLM 驅動的概念 CAD 設計智慧體與顯式上下文命令式範式 (ECIP)，透過一致性 API 設計、聲明式約束與智慧錯誤回饋機制，在概念 CAD 模型生成任務上超越代表性基線。**
  * **解決痛點**：傳統 LLM 生成 CAD 腳本常面臨微調成本高昂、API 狀態複雜容易產生幻覺，以及空間坐標計算與對象尋找困難的問題；改善方式是透過中間層智慧體範式，讓模型僅聲明設計意圖與功能標籤，由 SDK 自動處理幾何計算與自診斷修復，實現意圖驅動的參數化設計。

* [text-to-cad](https://github.com/earthtojake/text-to-cad) [2026-07-22] 🔥 [CAD建模] [Agent技能] [build123d] [硬體設計]
  * **核心優勢**：**首創面向 CAD、機器人與硬體設計的 Agent 技能集合，透過整合 LLM、build123d 與 OpenCascade 內核，實現自然語言一鍵生成工業級 STEP、STL 與 DXF 檔案，並具備 Python 源碼可見與 git diff 可追溯性。**
  * **解決痛點**：傳統 CAD 軟體需繁瑣手動點擊且學習曲線陡峭，而學術界 Text-to-CAD 模型往往停留在實驗室階段、缺乏工程工作流閉環；改善方式是將其封裝為 Codex 與 Claude Code 的本地 Agent 技能插件，由 LLM 生成可控的參數化原始碼，結合工業級幾何內核與本地預覽工具，實現從設計描述到製造輸出的無縫工程閉環。

* **[FinRobot (開源金融 AI 代理)](https://deepwiki.com/AI4Finance-Foundation/FinRobot)**
  * **應用場景**：專為金融分析打造的 Agent 框架，支援最新 Gemini 2.5 模型，能自動化執行財報分析、市場預測等量化任務。[👉 AlphaXiv 論文解析](https://www.alphaxiv.org/zh/overview/2405.14767)
* **[Jupyter-AI (程式碼編寫代理)](https://deepwiki.com/jupyterlab/jupyter-ai)**
  * **應用場景**：將生成式 AI 原生接入 Jupyter Notebook，支援 Gemini 2.5，能理解您的數據上下文並自動生成、除錯 Python 程式碼，是數據科學家的最強副駕。

---

### 🧩 2026 必備 AI Agent 開源框架與開發工具 (依據應用場景分類)

在 Agentic AI 時代，選擇正確的框架能讓開發事半功倍。以下依據「應用場景」精選目前 GitHub 上最活躍、最具生產力的 AI Agent 開源專案：

* **[Harness² (Google Research)](https://github.com/google-research/harness2)** `[2026-10]` 🔥 `[Agent自我優化]` `[Harness工程]` `[遞歸自我改進]` `[無需Grader]` `[Apache 2.0]`
  * **核心優勢**：**模型權重不動，效能照樣漲：把「調 harness」本身變成一條會學習的管線。** Harness 是包在模型外的整層配置：system prompt、工具、記憶、編排與護欄。Harness² 的任務級遞歸走對比式 Propose–Probe–Compose：editor 對八個可編輯元件（system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins）提出候選改法，probe 把候選實際在同一任務上跑一遍，composer 從執行行為的差異中挑出真改進、合成新 harness，全程不需要標準答案或外部評分器。第二層 harnessing 級遞歸把每個任務定稿的 harness 與站得住腳的 lessons 存進常駐的 improvement harness，成為下一個任務的編輯起點。遞歸預算用 --k 控制：parallel 同時探 K 個通用加 K 個領域候選，sequential 串行精煉 K 步；執行器預設 OpenCode，可換 Codex。
  * **解決痛點 / 推薦場景**：**生產環境的任務大多沒有標準答案，傳統獎勵訊號拿不到，harness 只能靠人肉試錯。** 論文（arXiv:2610.14224）與官方實測：GLM-5 與 Gemini 3.5 Flash、四種模型與 harness 配置、對照各自的原廠預設 harness，單步遞歸即全面提升：WorkBuddy-Bench 最高 +11.5 分、JobBench +4.5 分、法律 LAB 部分通過率 +11.8 個百分點，加大 --k 還能再漲。極度適合**企業 Agent 平台的 harness 自動調校**、**無 grader 場景的持續優化**、**研究「配置與權重何者決定 Agent 上限」**。⚠️ 官方 README 自己寫明：執行器網路存取不受限、Codex 沙箱預設關閉、公開 benchmark 的評分 rubric 在網路上可及，評測前須自行加網路限制，否則分數可能被「上網查答案」灌水；且 guardrails 本身就是可編輯元件之一，被污染的 memory 或 skill 等於改寫 Agent 的判斷邏輯，harness 檔案必須進版控並審計每次 diff；repo 亦聲明非 Google 官方支援產品、不在 Google 開源漏洞獎勵範圍。
  * **資源**：[🐙 GitHub](https://github.com/google-research/harness2) | [📄 論文 (arXiv:2610.14224)](https://arxiv.org/abs/2610.14224) | [🌐 專案頁](https://harness2.github.io)

#### 1. 個人全自動化助理與通用 Agent (Personal & General Assistants)

* **[nanoMuse](https://github.com/nano-muse/nanoMuse)** `[2026-09]` 🔥 `[個人智能體]` `[跨裝置協作]` `[開源Muse路線]` `[Goals+Routines]` `[Hands螢幕操作]`
  * **核心優勢**：**手機一句話，電腦接著做：開源個人智能體第一次把「多設備」做成一等公民。** 浙大三位作者發起的獨立社群專案（與 Meta 無關），致敬 Meta Muse 路線：手機 App、桌面端、瀏覽器與中繼全部開源（GPL-3.0）。手機上 `@Mac 編譯一下項目` 就能把任務丟給在線電腦，執行結果與審批卡片送回手機；對話預設跨設備同步（只同步主對話）；Goals＋Routines 做長期目標追蹤與定時任務，每天還生成 Feed。模型可換：社區中繼免費額度（每帳號 ¥10 用量）或自帶 20 家服務商 Key，中繼也可自托管。18 天破千星，最新 1.0.5。
  * **解決痛點 / 推薦場景**：**雲端 Agent 夠不著你自己的設備，單機 Agent 又走不出那台手機。** Meta Muse 跑在雲 VM，OpenMinis 只活在一台手機；nanoMuse 讓每台設備各跑一個 Agent，經中繼互相委託。沒有 API 的 App 就用 Hands 直接操作螢幕（Android／桌面可，iOS 系統不允許）；刪檔、發送、付款三級審批，密碼驗證碼一律交給用戶。極度適合**手機指揮電腦跑編譯與長任務**、**跨設備的個人自動化**、**想自托管整套個人智能體的人**。
  * **資源**：[🐙 GitHub](https://github.com/nano-muse/nanoMuse) | [📄 論文](https://arxiv.org/abs/2610.08699) | [🌐 官網](https://nanomuse.cn) | [📖 隱私說明](https://github.com/nano-muse/nanoMuse/blob/main/docs/privacy.md)
  * **⚠️ 隱私注意**：社區中繼 0.9 起新帳號預設開啟「幫助改進 AI 模型」（保留部分聊天文字與工具調用做訓練），與對話同步是兩個獨立開關，都可在設定裡關閉並刪除已保留數據。

* **[Meta Muse](https://ai.meta.com/)** `[2026-09-08]` 🔥 `[目標驅動個人Agent]` `[Muse Secure VM]` `[Sentinel安全守衛]` `[跨端硬體延展]` `[Agentic Commerce]`
  * **核心優勢**：**打破「對話框諮詢顧問＋人工手動執行」的舊範式，Meta 正式發布以獨立數位身份長程接管系統與商業交易的個人 AI Agent 系統！** 核心架構捨棄傳統輕量 API 函數掛載，為每個智能體在雲端分配獨立高隔離度的 **Muse Secure VM**（配備專屬檔案系統、無頭瀏覽器、Bash 終端與網路棧），並引入獨立安全監視體 **Sentinel** 對網路出站流量與高危調用進行即時硬體級攔截與注入防護。在交互端由「提示詞問答」躍遷至「宏觀目標驅動」，獲取授權後可直接穿透 macOS 底層檔案系統、Mail 客戶端、行事曆與備忘錄；並在 Meta Connect 大會上延伸至 Ray-Ban 智慧眼鏡與 Muse Charm 便攜硬體，建構全域無所不在的 Agent 交互層。此外，系統賦予 Agent 專屬電子郵件地址，串接 Walmart、Best Buy、Sephora 等零售通路並綁定 Shop Pay 與 PayPal 實現代客自動化結帳。
  * **解決痛點 / 推薦場景**：徹底解決傳統 LLM+RAG 模式「無狀態單次請求銷毀、僅依賴文字 Guardrail 無法抵禦多步越權攻擊」以及「使用者必須在十幾個視窗間手動切換比對與填單」的工程痛點。 展現了 Agent Runtime 在沙盒隔離、狀態持久化與多步回滾上的生產級架構。同時成為探討「使用者授權不等於平台准入（遭遇 Amazon.com 平台防火牆封鎖阻斷）」 以及「高權限客戶端 0-day 導致權限放大效應（Privilege Amplification）」的指標性案例。極度適合作為**個人全自動化數位管家與長程目標託管系統**、**跨桌面系統原生應用深度整合中樞**，以及**次世代環境式穿戴裝置（智慧眼鏡/便攜硬體）的統一代理層參考實現**。
  * **資源**：[🌐 Meta AI 官方平台](https://ai.meta.com/) | [📱 Meta Connect 產品發布](https://about.meta.com/) | [🛡️ Patrick Wardle 0-day 漏洞揭露研究](https://objective-see.org/)

* **[OpenMuse](https://github.com/CopilotKit/OpenMuse)** `[2026-09-22]` 🔥 `[Meta Muse開源平替]` `[自託管個人助理]` `[常開瀏覽器會話]` `[背景非同步任務]` `[寫操作人機確認]` `[MIT協議]`
  * **核心優勢**：**打破商業閉源 Agent 數據壟斷，CopilotKit 開源首個支援完全二次開發與自託管的個人 AI 助理系統！** 專案採 MIT 協議開源，iOS、Android 與 Web 三端共用單一程式碼庫。系統核心搭載三大生產級基建：**常開 Chromium 瀏覽器**（保留網站登入態無須反覆驗證，並內建「Take control」一鍵人工即時接管機制）、**持久化後台任務引擎**（任務在伺服器端維持進度與執行紀錄，即使關閉應用程式或伺服器重啟也能無痛斷點續傳，避免重複執行）、以及**隔離 Linux 容器終端**（指令上限 30 秒、終端本體不直連外網且全量記錄輸出）。整合 Gmail 與 Google 日曆，原生落實「寫操作強制人機確認」原則；並具備 PDF 表單智慧欄位解析、周期性去重網頁監控與 CSV 帳單支出分析等多任務處理能力。
  * **解決痛點 / 推薦場景**：**完美解決了 Meta Muse 等商業雲端 Agent「資料與控制權完全受制於大公司、無法客製化二次開發」，以及傳統對話機器人「關掉網頁任務即中斷、涉及發信改日曆等寫操作容易誤動作脫韁」的致命痛點。** 提供 Render 與 Railway 一鍵部署模板，大幅簡化自架伺服器門檻。極度適合**注重資料主權與隱私的技術團隊自託管專屬私人助理**、**開發者研究 Agent 中斷恢復與操作審批確認流架構**，以及作為**個人自動化網頁監控、信件檢索與文件處理的開源原型基底**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/CopilotKit/OpenMuse)

* **[OpenBot (CopilotKit)](https://github.com/CopilotKit/OpenBot)** `[2026-08]` 🔥 `[企業AI同事]` `[Agent治理]` `[審計]` `[AG-UI]` `[自建部署]`
  * **核心優勢**：**開源 AI 同事，但先回答安全評審的三個問題：數據去了哪、誰能看什麼、Agent 動過哪些手。** CopilotKit 出品（MIT），每個 Agent 配一台獨立電腦（獨立容器、獨立瀏覽器登錄態、獨立檔案），所有動作只走一個網關：先裁定、再記錄、最後才執行。預設帶通用助理加公司知識問答兩個同事（配置而非代碼），另有 10 個金融崗位角色範本。任意 AG-UI Agent（LangGraph、Mastra、CrewAI、Pydantic AI、Google ADK）都能接入成同事。跑在你自己的機房：Docker Compose 起步，生產用 Helm chart；官方明說這是模板不是產品，無託管版。
  * **解決痛點 / 推薦場景**：**Agent 進公司最大的阻力不是聰明不聰明，是出了事查不清。** OpenBot 把治理做進底座：策略按工具、意圖、發起人、頁面 URL、命令、檔案等欄位裁定，fail-closed（規則缺失或寫錯一律拒絕）；審計不留「發生了但沒記錄」的路徑；密钥加密保存且永不進日誌；撞上登錄牆可人工接管。它是 OpenMuse 的同門兄弟（個人版走手機 App），兩者共用 AG-UI 協議與 Intelligence 記憶底座，未來可能拼在一起：個人端在手機上跑，重活兒丟給公司這套有治理的機器。極度適合**要在內網落地的企業 Agent 專案**、**需要完整審計軌跡的金融與合規場景**。
  * **資源**：[🐙 GitHub](https://github.com/CopilotKit/OpenBot) | [🌐 官方頁](https://copilotkit.ai/openbot)
  * **⚠️ 落地成本**：對話持久化、記憶與自動學習技能來自獨立服務 CopilotKit Intelligence，不在 MIT 許可內；本地 Mac 有免費開發者計畫（30 天許可可續）。Alpha 階段，官方提醒預期粗糙與 bug。

* **[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)** `[2026-08-13]` 🔥 `[Agent作業系統]` `[一切皆插件]` `[Cordis內核]` `[受控執行流水線]` `[多提供方接入]`
  * **核心優勢**：**打破 Agent 應用產品思維，DeepSeek 釋出首個以「一切皆插件 (Everything is a Plugin)」為核心哲學的開源 Agent 基礎設施底座！** 其設計思想源自論文《A Programming Paradigm for Spatiotemporal Composability》，底層依托 Cordis 共享上下文，將模型適配器、工具註冊表、會話日誌、Agent 循環、檔案系統、沙箱、審批策略與 Web UI 全部插件化解耦。系統提供 `web` 與 `headless` 兩種 Profile，僅需 78 行配置即可定義完整運行時；前端憑證採只寫與脫敏引用架構（支援 DeepSeek、Anthropic、OpenAI 及自建 Gateway 多提供方接入），工具呼叫皆經過權限與審批流水線，並支援五級目錄掃描的任務專用指令（Skill）按需動態載入。
  * **解決痛點 / 推薦場景**：完美解決了傳統成品 Agent 工具「與特定模型/用戶端深度綁定、內部黑盒無法更換底層檔案系統與沙箱，以及全量載入提示詞導致 Token 冗餘浪費」的架構性痛點。 透過將模型視為可替換能力，賦予開發者自由替換模型、檔案系統與沙箱的極致可定製性。極度適合**自建企業內部私有化 Agent 基礎設施與作業系統級工作區**、**需跨模型（DeepSeek/Claude/GPT）無縫切換的進階開發者**，以及**打造受嚴格安全策略與權限審批控制的自動化任務工作流**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/deepseek-ai/deepseek-harness) | [📖 官方文件站](https://deepseek-harness.github.io/deepseek-harness/) | [📦 npm 套件 (@deepseek-ai/dsh)](https://www.npmjs.com/package/@deepseek-ai/dsh) | [🌐 官方產品頁](https://www.deepseek.com/harness/)

* **[Resource2Skill](https://github.com/microsoft/Resource2Skill)** `[2026-06]` 🔥 `[Skill工廠]` `[多模態經驗蒸餾]` `[分層Skill-Wiki]` `[動態缺口補全]` `[微軟開源]`
  * **核心優勢**：**打破 Agent 技能（Skill）依賴人工手寫的產能瓶頸，微軟聯手 UCSC 與上交大開源首個將多模態人類資源「煉」成可執行技能的自動化工廠！** 論文（arXiv:2606.29538）建立「發現資源 ➔ 經驗蒸餾 ➔ 組織成 Wiki ➔ 選擇組合 ➔ 執行補缺」五步標準流水線；透過 `yt-dlp`、`ffmpeg` 結合 Gemini 提取教學影片的時間序列操作、代碼模式與視覺關鍵幀，組織成結合結構化文字、代碼、視覺範例與來源追溯的分層多模態 Skill Wiki（Hierarchical Multimodal Skill Wiki）。主實驗橫跨 Web、Excel、PPT、Blender、CAD、UE5 與 Reaper 七大領域 28 個比較單元，平均任務成功率從 45.0% 提升至 56.8%（GPT-5.4 於 UE5 任務暴漲 38.2 個百分點，人類盲測偏好率達 85.5%）；更具備在線能力缺口自適應獲取機制，在新能力任務上帶來 21.6 個百分點的增益。
  * **解決痛點 / 推薦場景**：完美解決了企業與團隊在構建 Agent 時「人工編寫與維護 SKILL.md 成本高昂、散落在教學影片與代碼庫的隱性經驗無法直接復用」，以及「全量注入知識導致上下文爆炸與檢索噪聲干擾」的致命痛點。 實現將成熟操作經驗轉化為可檢索、組合與評測的可執行資產，並在執行時透過層級瀏覽縮小範圍以極致壓縮上下文。極度適合**需持續生產與維運多 Agent 技能庫的平台團隊**、**沉澱海量歷史教學影片與專案資產的企業組織**，以及**高度依賴複雜 GUI/工具鏈與程序性步驟的軟體工程團隊**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/microsoft/Resource2Skill) | [📄 arXiv 論文 (2606.29538)](https://arxiv.org/abs/2606.29538) | [🌐 官方專案頁](https://microsoft.github.io/Resource2Skill/) | [🤗 Hugging Face 資料集](https://huggingface.co/datasets/microsoft/RESOURCE2SKILL) | [🎬 官方專案影片](https://www.youtube.com/watch?v=03gtIwEZX7s)

* **[OpenClaw (原 Moltbot/Clawdbot)](https://openclaw.ai/)** `[2026-01-20]` 🔥 *(2026現象級專案)*
  * **特色**：你電腦上的全天候數位管家。可直接串接 Line、Telegram、WhatsApp 等通訊軟體，接收指令並**實際操作你的電腦**（如整理信箱、操作網頁）。
  * **必讀資源**：
    * [官方簡體中文文件](https://docs.openclaw.ai/zh-CN)
    * [深度技術與資安風險分析](https://deep-learning-101.github.io/LLM/OpenClaw-Moltbot-Clawdbot)
    * [白話文分析 ](https://blog.twman.org/2026/02/OpenClaw.html)
    * [ZeroClaw (低功耗部署版)](https://github.com/zeroclaw-labs/zeroclaw)
    * [DeepWiki](https://deepwiki.com/openclaw/openclaw)
    * [Zread](https://zread.ai/openclaw/openclaw)
    * [公眾號解讀 1](https://mp.weixin.qq.com/s/yFi8lWLWp7NPDO-zD6QW_Q)
    * [公眾號解讀 2](https://mp.weixin.qq.com/s/1ikfiU_eGnL5FRaPRddA2Q)
    * [知乎解讀](https://zhuanlan.zhihu.com/p/1999109634909303005)
    * [2026年OpenClaw Skills排行榜：Top 20必裝清單](https://mp.weixin.qq.com/s/wCoo-h4dEkxLjZo-lOsVmQ)

* **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** `[2025-06-25]`：將 Google Gemini 轉化為終端機 (Terminal) 開源代理，開發者日常指令輔助利器。

* **[smolagents (Hugging Face 出品)](https://github.com/huggingface/smolagents)** `[2025-01-03]`：主打「程式碼即工具」，只需極少 Python 程式碼就能將任何開源 LLM 轉化為智能體。

---

#### 2. 複雜工作流與多智能體編排 (Workflow & Multi-Agent)
* **[skill-distill (sybil-solutions：把一次成功的前沿模型工作階段，蒸餾成開源權重模型能照做的技能)](https://github.com/sybil-solutions/skill-distill)** `[2026-11-21 補登]` `[Agent技能]` `[技能蒸餾]` `[開源權重]` `[Claude Code]` `[驗證迴圈]`
  * **核心優勢**：**把「前沿模型做得很好的那一次」變成便宜模型也能重現的做法：老師（Claude Code 或 Codex 等前沿模型）在一次成功的工作階段結束時跑 skill-distill，把做法寫成一份技能；學生（例如 omp 配 DeepSeek-V4.1-Flash 的開源權重模型）在 tmux 的乾淨起始狀態照技能重做、比對輸出，第一次分歧就回頭修技能，每個版本跑三試，直到學生穩定重現。** 關鍵設計有三道防線：技能裡不准放成品輸出（學生必須自己做出來，不是背答案）；轉接器支援 omp、pi、Codex、Claude Code、opencode 五種 harness；最終驗收留給人類，不由機器自己說了算。
  * **解決痛點 / 推薦場景**：**解決了「開源權重小模型跑 Agent 總是差前沿模型一截，但寫死的提示詞又沒人驗證過到底行不行」的痛點。** 舊方法：人工憑感覺寫 SKILL.md，學生照做失敗也不知道是哪句話害的；或直接請前沿模型每次重做，成本與速度都划不來。甜點區：想把團隊裡前沿模型的成功做法複製給便宜的本地模型、或把一次成功的複雜操作沉澱成可重用技能的團隊；以及研究「技能本身能不能被驗證」的人。只適合有明確成功案例的任務：沒有一次做得很好的工作階段就沒有可蒸餾的東西。
  * **量化基準**：官方倉庫與報導皆未給任何效能數字（重現成功率、成本節省皆無），條目不編造。社群熱度可查：倉庫建立當天（2026-11-21）即拿 256 顆星，11 月 23 日已 453 顆，GitHub Trending Python 分類一度衝到第 8 名。
  * **資源**：[🐙 GitHub 官方倉庫 (sybil-solutions/skill-distill)](https://github.com/sybil-solutions/skill-distill) | [📈 Trendar 星數追蹤](https://trendar.org/repo/sybil-solutions/skill-distill)
  * **查證狀態**：倉庫授權為 MIT License（GitHub 倉庫頁面明示）。

* **[DeepSeek dsh-superagent-prototype（主動式程式碼代理原型：監聽一個 GitHub 倉庫，授權請求各自開工單平行處理、以 PR 回覆）](https://github.com/deepseek-ai/dsh-superagent-prototype)** `[2026-10-31]` 🔥 `[程式碼代理]` `[多工單平行]` `[開源原型]` `[MIT]` `[GitHub自動化]` `[授權治理]`
  * **核心優勢**：**把「@ 一下 Agent 就幫你改程式」做成一個有治理的團隊成員：監聽單一 GitHub 倉庫（可選接 Feishu），被授權的人一提需求就開一張獨立工單，各自在自己的 session 與目錄裡平行幹活，最後以 PR 回到原對話交差，主 session 只在需要人決策時才出聲。** dsh-superagent 是 DeepSeek Harness 的套件化原型，設計哲學寫在文件第一句：用最少的人類注意力、換最大的價值；Agent 只有在被點名、或團隊寫好的規則允許時才動手，只在有人必須行動或能用上結果時才發言。架構文件編號齊全：000 哲學、001 領域模型（Source、Trigger、Thread、Ticket、Mandate、Executor）、002 授權、003 執行、004 提示詞、005 面板、006 部署、007 架構、008 擴充食譜。授權是本專案最值得抄的設計：訊息與引用文件只能當輸入、改不了權限；白名單、准入表（admission table）與三種接受模式（off、預設 observe、auto）決定誰能開工、推論候選要不要接；每個工單的授權範圍寫進 Mandate，版本一變就重驗，失敗即撤銷；工單結束後人類在原對話追問可直接續作，不必重新審批。
  * **解決痛點 / 推薦場景**：**解決了「把 coding agent 接進團隊頻道後，注意力成本爆炸：每則訊息都吵人、每個路人留言都可能被當成指令、平行任務互相踩檔」的痛點。** 舊方法：Agent 要嘛只敢在對話框裡等指令、要嘛一接上頻道就對所有訊息有反應，授權靠口頭約定、出了事沒有可稽核的決策紀錄。甜點區：想把一個 GitHub 倉庫交給 Agent 值班的團隊（issue triage、修 bug、做小功能、回 PR 評論）、以及想研究「主動式代理該怎麼治理」的團隊：工單隔離（worker session 與目錄、worker slot 併發上限、背景工作 30 分鐘上限）、交付規則（預設 auto-merge 僅限該工單的 PR、已通過必要審核、增刪合計少於 200 行）與重試／重啟復原流程皆已寫成文件，可直接照抄或改寫。部署方式：照 SETUP.md 請自己的 coding agent 一步步帶著裝，一次問一個問題、最後給完整計畫再安裝設定。
  * **量化基準**：官方 README 與文件未給任何基準數字（成功率、速度、成本皆無），條目不編造、不引用次級整理的不一致說法；本條目價值在架構與治理設計，不在效能數字。
  * **資源**：[GitHub 官方倉庫](https://github.com/deepseek-ai/dsh-superagent-prototype) | [官方 README（研究原型聲明）](https://github.com/deepseek-ai/dsh-superagent-prototype) | [官方授權文件 002](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md) | [官方執行文件 003](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)
  * **查證狀態**：發布當下僅 1 個 commit、無 release，屬首日公開狀態。定位誠實標示：README 開宗明義寫明這是研究原型、不是 DeepSeek 正式產品，可能含 bug、工程風格不一致，且公開版與內部版及同名文章《Exploring Super-agent Design: Towards a More Autonomous Agent System》所述實作不完全相同，文章中部分設計是未來方向、未在原型實作，使用前須自行審查改寫。安全紅線必須照抄官方文件原意：Executor session 以操作者的作業系統使用者身分無核准執行指令，Blocked Commands 清單只是預設值、不是安全邊界，worker 仍可用絕對路徑執行程式；切勿把本原型直接接上生產倉庫或高權限帳號。授權 MIT 已於倉庫頁親驗；語言以 TypeScript 為主，pnpm check 跑型別檢查、測試與建置。

* **[Microsoft Agensh（無中央編排、1,024 個 coding agent 自組織框架）](https://github.com/microsoft/Agensh)** `[2026-10-24]` 🔥 `[多智能體]` `[無編排]` `[Coding Agent]` `[MIT]` `[ProgramBench]` `[自組織]`
  * **核心優勢**：**把多智能體協調從「主管 agent」搬進基礎設施：沒有中央編排者，1,024 個 worker 照同一條五步迴圈自認領、自驗證、自合併，agent 數量本身成為新的擴展維度。** 每個 worker 非同步跑同一迴圈：蒐集上下文、認領子任務（發 CLAIM、重疊用私訊協調）、動手並及早分享發現、按驗收標準驗證、合併進共享 repo 再重複；迴圈寫在提示詞裡而非執行期程式碼，每個 worker 除 ID 外拿同一份提示。支撐三件套：Gitea 共享工作區（分支、PR、合併衝突）、Mattermost 團隊頻道＋私訊、源自 DeLM 的共享情境板（OBSERVED、FACT、FAIL、CLAIM、PATCH_SUMMARY 五類筆記）。底層接單 agent 框架，實驗用 GitHub Copilot CLI（ACP 會話），論文稱可用輕量轉接器接 Claude Code 等框架。預設單節點 Docker Compose 跑 8 個 worker，6 小時一任務；1,024 agent 實驗為 16 節點 × 64 agent，每 worker 上限輸入 272,000 token、輸出 128,000 token、記憶體 64 GiB。MIT 授權。
  * **解決痛點 / 推薦場景**：**解決了「主管 agent 成為多智能體瓶頸：規劃、派工、合併全卡在一個人身上，agent 一多就塞車」的痛點。** 舊方法：Claude Code agent teams、Codex 子 agent、Copilot fleet、Kimi Agent Swarm 皆由主管拆解派工，規模一拉大協調成本先爆。甜點區：ProgramBench 最難 5 題（FFmpeg、gromacs、pandoc、PHP-src、ctags，離線從行為重建程式、6 小時預算），GPT-5.6-sol 高推理 effort 下 5 題平均測試通過率從 1 agent 的 19.31% 升到 128 agent 的 28.78%（相對提升約 49%）；pandoc 單題從 33.89%（1 agent）升到 55.06%（1,024 agent），且 128 agent 在 30 分鐘就通過 30%，32 agent 需 60 分鐘、8 agent 需 90 分鐘。極度適合**有硬性時限、任務夠大值得上百 agent 分工的重建／重構任務**，以及**研究「agent 數量擴展律」的團隊**（實驗還觀察到未寫死的自發分工：8 agent 自行協調介面、32 agent 同儕審查、128 agent 固定整合流程、1,024 agent 出現整合者角色並接手失敗任務）。小任務別硬上：1 agent 到 8 agent 平均只加 1.37 點，划不來。
  * **資源**：[🐙 GitHub 官方倉庫（MIT）](https://github.com/microsoft/Agensh) | [🌐 官方專案頁](https://agens-harness.github.io/project/) | [📄 arXiv 論文 (2609.26781)](https://arxiv.org/abs/2609.26781)
  * **查證狀態**：GPT-6.1-sol 的 pandoc 數字（1 agent 56.19% → 32 agent 79.59%）只出現在 README，不在論文 v1 版內，引用時要分開標示。Token 成本未公布；實跑另需模型 API token 與 ProgramBench v1.2.5，Linux＋Docker Engine＋Compose v2＋systemd＋cgroup v2＋Python 3.11 以上。

* **[DeerFlow 2.0 (字節跳動)](https://github.com/bytedance/deer-flow/blob/main/README_zh.md)** `[2026-03-26]`：從 Deep Research 升級的 Super Agent Harness，將 sub-agents、memory 和 sandbox 有機組織，能處理極度複雜任務。
* **[Cangjie Skill 倉頡 (kangarooking：把書、長影片、播客蒸餾成可呼叫的 Agent Skill)](https://github.com/kangarooking/cangjie-skill)** `[2026-04-16]` 🔥 `[書籍蒸餾]` `[Agent Skill]` `[知識資產化]` `[MIT]`
  * **核心優勢**：**把「讀過」變成「叫得出來用」：不做摘要，而是把一本書的方法論、決策框架、操作規則與清單拆成原子化能力卡，再編譯成 Agent 能在真實情境直接呼叫的 Skill。** 方法論稱 RIA-TV++：先 Adler 式整書理解產出 BOOK_OVERVIEW，5 個 agent 並行提取候選方法論單元，經三重驗證與「晉級門」篩選後以 RIA++ 構造成能力卡，再用 Zettelkasten 方式互連、壓力測試，最後編譯交付，兩種模式：single (單一路由 Skill) 或 pack (路由加多個獨立 Skill)。輸入吃 PDF、EPUB、TXT、字幕與轉寫稿，且明文禁止「憑記憶蒸餾」：沒有文本就停下來索取。官方已預蒸餾多本成品可直接裝：《窮查理寶典》12 個決策與判斷技能、《黃帝內經》22 個、《第一性原理》10 個、《不拘一格》(No Rules Rules) 10 個，各自獨立 repo。支援 OpenClaw、Claude Code、DeepSeek Harness，另有官方網站 cangjie-skill.com 可瀏覽 Skill Pack。
  * **解決痛點 / 推薦場景**：**解決了「讀完就忘、筆記躺在倉庫裡，遇到問題調用不出來」的痛點。** 傳統 AI 摘要只產生大綱與金句，何時應用仍靠人腦記憶；Cangjie 把書變成常駐的決策工具：職涯選擇時呼叫書中的決策框架比較 offer、寫作時呼叫文案方法論當審稿工具、做判斷時拿認知偏差清單逐項對照。邊界也劃得清楚：它不做書摘、讀後感與作者角色扮演 (那是同生態 nuwa-skill 的領域，它蒸餾的是「人」)。
  * **量化與狀態 (2026-11-10 查核)**：GitHub 12,658 星、1,493 forks，2026-04-16 建立、查核當日仍在更新；現行 v2.5.0 (2026-09-13 刷新版)，授權 MIT (README 標示)。此為方法論工具、無效能基準數字，品質靠流程內的三重驗證與壓力測試把關，無第三方評測。
  * **資源**：[🐙 GitHub 官方倉庫 (MIT)](https://github.com/kangarooking/cangjie-skill) | [🌐 官方網站](https://cangjie-skill.com/) | [📦 《窮查理寶典》預蒸餾 Skill 包 (12 個技能)](https://github.com/kangarooking/poor-charlies-almanack-skill) | 同生態：[Reading Pipeline (五層蒸餾、多本書橫向整合)](https://github.com/noahnan-max/reading-pipeline) | [Sansheng Distill (蒸餾成果做成互動 HTML 知識地圖)](https://github.com/sanshengai/sansheng-distill) | [Book Distillation Skill (作者方法論提煉)](https://github.com/macrochen/book-distillation-skill)
  * **⚠️ 注意**：蒸餾產物是 AI 對原書的再詮釋，可能誤解或過度簡化；涉及投資、健康與重大決策時，關鍵結論要回原書核對。版權上只用合法取得的文本，蒸餾成果不宜公開散布受版權保護的內容。
  * **查證狀態**：原文的「三步安裝法」(在 WorkBuddy／Codex 建資料夾、提示詞安裝、`npx skills add kangarooking/cangjie-skill`) 未見於官方 README (英／簡中) 與 SKILL.md：官方路徑是下載 Release 包、把 cangjie-skill 目錄裝進支援的 Agent 平台、用 `scripts/cangjie.py doctor` 自檢，再以提示詞餵入文本路徑；`npx skills add` 是通用 skills CLI 的慣例命令，非本專案文件所載。同生態三個項目的規模與主角差距極大 (2026-11-10 星數：Reading Pipeline 8、Sansheng Distill 67、Book Distillation Skill 0 且 2026-04 後未再更新)，原文表格未標示，引用時要留意。

* **[DeepTutor](https://github.com/HKUDS/DeepTutor)** `[2026-04]` 🔥 `[Agent原生工作區]` `[終身個性化學習]` `[三層可審計記憶]` `[多引擎RAG]`
  * **核心優勢**：**打破多工具切換的學習孤島，港大 HKUDS 團隊開源首個將 Chat、Quiz、Research 等六大模式裝進單一運行的 Agent 原生終身學習工作區！** 論文（arXiv:2604.26962）提出結合引用基礎問題輔導與難度校準問題生成的統一框架，並建立 TutorBench 基準。在混合個性化引擎驅動下，平均提升個性化指標 10.8%，加強基礎模型代理推理能力 29.4%。系統搭載可審計的三層記憶架構（L1 Trace / L2 Surface Summary / L3 Synthesis 及 Memory Graph 證據溯源），同時整合 LlamaIndex、PageIndex、GraphRAG 與 LightRAG 等多檢索引擎，支援隨時召喚 CLI 子 Agent（Claude Code/Gemini/Codex 等）與 EduHub 技能擴展。
  * **解決痛點 / 推薦場景**：**完美解決了自學者與研究人員在 ChatGPT、Notion、刷題 App 與學術搜尋間來回切換導致「學習進度碎片化、上下文斷裂且工具缺乏長期記憶」的致命痛點。** 讓學習從「切換工具」升級為「同一個 AI 內切換模式（Chat / Quiz / Research / Visualize / Solve / Mastery Path）」，並支援直連 Obsidian Vault。極度適合**系統化學習新領域的自學者**、**需自動化文獻調研與論文協作 (Co-Writer) 的研究生/學者**，以及**打造自適應學習路徑的教育者與開發者**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/HKUDS/DeepTutor) | [📄 arXiv 論文 (2604.26962)](https://arxiv.org/abs/2604.26962) | [🌐 官方網站](https://deeptutor.info) | [📖 官方文檔](https://docs.deeptutor.info)

* **[Scholar Loop](https://github.com/renee-jia/scholar-loop)** `[2026-06-15]` 🔥 `[自主科研閉環]` `[8專職Agent小隊]` `[防獎勵黑客]` `[單GPU預算]` `[隨時間衰減技能庫]`
  * **核心優勢**：**打破傳統 AI 只會「讀論文復讀」的局限，首創將博士研究員「讀文獻➔提假設➔跑實驗➔反思➔寫論文」完整循環工程化的自主科研架構！** 系統將科研流程拆解為 Director、Lit Scout、Reasoner、Debate Panel、Funnel、Runner、Reflector、Advisor 及 Writer+Reviewer 等 8 個專職智能體，透過 typed JSON-schema 與共享稽核軌跡（audit trace）協作。底層由平行人口漏斗（Parallel Population Funnel）、自動停止治理器（Self-stopping Governor）、預測-驗證校準（CalibrationLog）與相關性排序情境注入（SkillLibrary）四大確定性支柱支撐。更首創兩階段凍結評分、編輯允許列表、VerifiedRegistry 數字可溯源機制及對抗性作弊引擎（Cheater Engine），在代碼層面徹底杜絕 AI 相互打勾與獎勵黑客（Reward Hacking）作弊問題。
  * **解決痛點 / 推薦場景**：完美解決了現有 AI 科研助手「僅能單次摘要、缺乏假設驗證與反思閉環」、以及讓 AI 評判 AI 導致「幻覺數據與指標作弊層出不窮」的致命痛點。 內建預算感知的「三層篩選漏斗（Smoke ➔ Verify ➔ Full Run）」讓壞想法在低成本推理階段即被淘汰，並搭配隨時間衰減的技能庫避免過度固守歷史偏見。原生支援真實 PyTorch 運行、提供 108 個單元測試與免 GPU/API Key 的 MockLLM 快速驗證環境。極度適合**算力預算受限但需持續探索新假設的科研團隊與實驗室**、**演算法工程師進行自動化 Baseline 驗證與消融實驗**，以及**打造具備嚴格確定性紀律的次世代 AI 科研 Agent 管線**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/renee-jia/scholar-loop)

* **[autoarxiv](https://autoarxiv.org)** `[2026-06]` 🔥 `[一鍵論文復現]` `[autoresearch]` `[最小化實驗]` `[環境自動修復]` `[算力成本預估]`
  * **核心優勢**：**打破「讀論文容易、跑論文崩潰」的落地高牆，alphaXiv 首創「改一個 URL」即可全自動修復環境並完成單卡最小化復現的 Agent 服務！** 奠基於 Paper2Agent 框架（arXiv:2509.06917），只需將 arXiv 網址中的 `arxiv` 替換為 `autoarxiv`，系統即可自動定位 GitHub 開源代碼庫。AI 智能體能自主閱讀 `README.md` 並分析實驗依賴，將原本需 4 張 H100 等龐大硬體條件自主壓縮為單卡可執行的「最小化復現」方案（包含模型降級、限制訓練步數為 40 步、開啟 LoRA、自動編寫啟動腳本 `run.sh` 與評估摘要 `summarize_eval.py`）。系統即時同步損失曲線與指標面板，驗證初始 Claim 並精準估算完整復現所需的算力與時間成本，更支援用戶接入自有算力基礎設施與自定義 Agent。
  * **解決痛點 / 推薦場景**：完美解決了機器學習領域中「依賴版本漂移、路徑硬編碼、多卡硬體假設與隱性預處理，導致大量研究代碼在 Setup 階段即報錯死亡、無人能驗證數值」的骨灰級痛點。 實測可將手動排查環境與復現實驗的數小時工作量壓縮至十餘分鐘。極度適合**需快速評估論文代碼真實可用性的科研人員與演算法工程師**、**進行 Baseline 快速初篩與復核的學術團隊**，以及**預先進行 GPU 算力預算評估的企業研發實驗室**。
  * **資源**：[🌐 autoarxiv 服務入口](https://autoarxiv.org) | [🤖 alphaXiv 官方助手](https://www.alphaxiv.org/assistant) | [📄 Paper2Agent 論文 (arXiv:2509.06917)](https://arxiv.org/abs/2509.06917) | [📝 官方發布公告](https://x.com/askalphaxiv/status/2067593673072877833)

* **[Polaris](https://github.com/ZJU-REAL/Polaris)** `[2026-06]` 🔥 `[全流水線AI科研]` `[Voyage可恢復架構]` `[Human-Gated]` `[ResearchWiki]` `[Elo辯論評審]`
  * **核心優勢**：**打破問答工具的零碎輔助，浙江大學 ZJU-REAL Lab 開源首個將「文獻調研➔想法生成➔想法評審➔實驗執行➔論文寫作➔論文評審」六階段串聯的端到端科研流水線！** 架構將重活交由確定性代碼（PyMuPDF/pgvector），LLM 僅負責判斷與評審；首創 **Voyage（航程）** 長任務機制，由 Navigator 規劃、Helm 執行與 Sextant 自驗證三循環驅動，支援 Worker 崩潰斷點續傳與預算熔斷。系統整合四大核心模組：**Research Wiki**（每日增量讀取 arXiv、概念網狀鏈接並支援一鍵導出 Obsidian）、**Idea Forge**（多信號差距分析與四維評分）、**Elo Debate**（多 AI 評審員正反辯論錦標賽排序）與 **Experiment Lab**（Fernet 加密 SSH 連接遠端 GPU 自動規劃除錯，GSM8K 實測節省約 68% 上下文 Token）。後端寫作強制對賬真實實驗指標，並在評審端逐條校驗引文存在性，偽造引用直接打回。
  * **解決痛點 / 推薦場景**：**完美解決了科研人員在「文獻讀不完、實驗調參反覆、論文修改繁瑣」且現有 AI 科研助手「缺乏長流程推進能力、互相打勾造假、崩潰無法恢復」的致命痛點。** 嚴格遵循「流程交接處設置 Human-Gated 人閘」機制，從想法晉級、動用 GPU 預算到確認投稿，關鍵決定權始終留在研究者手中。支援團隊多租戶文獻共享與用量透明管控，並透過 MCP 協議對外暴露文獻與實驗資產。極度適合**高校與科研機構課題組打造可審計、自動化的 AI-for-Science 科研實驗室**、**演算法工程師進行自動化 Baseline 復現與消融實驗**，以及**需高可靠文獻追蹤與論文寫作審核的科研團隊**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/ZJU-REAL/Polaris) | [📖 產品與文檔站](https://zju-real.github.io/Polaris/) | [🌐 在線體驗 (訪客模式)](http://101.37.174.109:8080)

* [Arbor](https://ruc-nlpir.github.io/Arbor/)] [2026-06-11] 🔥 [自主科研] [Agent框架] [Hypothesis-Tree] [Autonomous Optimization]
  * **核心優勢**：**首創基於假設樹精煉 (HTR) 與洞察回傳的自主科研架構，在六個真實自主優化 (AO) 任務上取得超過基線 2.5 倍的相對增益，並在 MLE-Bench Lite 上以 GPT-5.5 創下 86.36% Any Medal 的 SOTA 成績。**
  * **解決痛點**：傳統 LLM Agent 隨著任務變長容易退化為線性的局部盲目試錯，缺乏結構化的研究狀態與經驗沉澱；改善方式是透過長期 Coordinator 與短期 Executor 分離架構、外化 Hypothesis Tree，並將實驗洞察沿樹狀結構反向回傳與使用 held-out 驗證閘門，實現知識的結構化積累、長期規劃與防止過擬合。

* **[[OpenWorker]](https://github.com/andrewyng/openworker)** `[2026-07-23]` 🔥 `[開源智能體桌面應用]` `[本地優先]` `[模型隨你挑]` `[無人值守]`
  * **核心優勢**：**由吳恩達 (Andrew Ng) 與 Rohit Prasad 聯手打造的桌面級 AI 同事開源神作，喊出「交給你的是成品，而不是待辦清單」！** 徹底打破傳統智能體只能在對話框流連的侷限，將研究端的抽象能力（規劃、工具調用）翻譯成桌面上一個具備分層風險模型、無人值守 inbox、self-wake 喚醒機製與 25+ 連接器的可信賴同事。支援跨檔案、終端與主流企業應用的端到端自動化執行，並原生對接 aisuite 基礎庫與 Claude Desktop/Cursor 的 MCP 生態。
  * **解決痛點 / 推薦場景**：**完美解決了使用者「敢不敢讓 AI 自作主張在電腦上跑」的信任危機，並免除被單一閉源模型綁定的遷移成本。** 透過四級風險防護、運行模式約束與任務級常駐規則，將失敗的爆炸半徑壓到最低；同時藉由 ProviderRouter 支援 30+ 企業級模型與 Ollama 本地部署，實現零摩擦的模型切換。是打造**桌面級個人助理**、**自動化文件交付**與**長時程知識工作無人化代理**的工業級參考實現。
  * **資源**：[🐙 GitHub 專案](https://github.com/andrewyng/openworker) | [🌐 官方網站](https://openworker.com) | [📦 基礎庫 aisuite](https://github.com/andrewyng/aisuite)

* **[AnySearch (AI Agent 專屬跨域搜尋基礎設施)](http://www.anysearch.com)** `[2026-05]` 🔥
  * **核心優勢**：**打破大模型「表層網路」的資訊盲區，專為 AI Agent 打造的真實世界搜尋基礎設施！** 徹底拋棄傳統面向人類的網頁搜尋引擎 (SERP)。AnySearch 透過統一的 API、MCP Server 或 Agent Skill 介面，讓 AI 能直接穿透「深網 (Deep Web)」。它內建強大的智慧意圖路由 (Intent Classifier)，精準跨域抓取 GitHub 生產級程式碼、即時金融數據、法院裁決書與威脅情報等異質資料；並透過 RRF 融合與多維品質重排序過濾雜訊，直接回傳高資訊密度的結構化 Markdown，實測可大幅省下 60~70% 的 Token 消耗。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 RAG 與 AI 搜尋「充斥 SEO 垃圾農場、無法穿透專業資料庫」，以及「多源 API 串接維護成本過高與 Token 嚴重浪費」的致命痛點。** 具備零保留 (Zero Retention) 隱私保護架構，查詢即焚、不留痕跡。極度適合**企業開發者**與**資安/金融分析團隊**打造**高可靠性的 Deep Research Agent (深度調研智能體)**、**跨域威脅情報 (IOC) 分析大腦**，以及**自動化競品與法務盡職調查副駕**。
  * **資源**：[🌐 官方網站](http://www.anysearch.com) | [🐙 GitHub 官方組織](https://github.com/anysearch-ai) 
  <br>`[Agent基礎設施]` `[DeepResearch]` `[MCP原生支援]` `[穿透深網]`

* **[LLM Wiki (自主學習的個人知識庫)](https://github.com/nashsu/llm_wiki)** `[持續更新]` 🔥
  * **核心優勢**：**將 Andrej Karpathy 的 AI 知識庫理念完美落地的神作！從被動 RAG 檢索進化為具備「深度研究 (Deep Research)」與「視覺化知識圖譜」的自主學習大腦。** 徹底顛覆傳統 RAG 每次查詢都要重新檢索比對的低效模式。透過獨創的「兩步鏈式思考錄入（先分析後生成）」機制，大語言模型會先完整「吃透」您的文件，再自動提煉並建構出具備交叉引用的 Wiki 頁面與動態知識圖譜。內建 SHA256 增量快取與持久化佇列，確保海量文件處理不中斷，且檔案結構完全相容於 Obsidian。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 RAG 系統「跨文件推理能力極差」、「無法察覺知識盲區」的致命痛點。** 最強大的殺手鐧在於其「知識缺口洞察」功能，能透過圖譜演算法找出孤立頁面，並自動觸發 **Deep Research (深度研究)** 機制，自主呼叫網路搜尋引擎 (如 Tavily API) 抓取資料來補全知識庫。極度適合研究人員、學術界與重度知識工作者用來打造**專屬的第二大腦 (Second Brain)**、**企業級私有化本地知識庫**，或是進行長篇文獻的深度整理與洞察。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/nashsu/llm_wiki) | [📦 軟體安裝包下載 (v0.3.13)](https://github.com/nashsu/llm_wiki/releases/tag/v0.3.13)
  `[第二大腦]` `[Deep Research]` `[視覺化知識圖譜]` `[Obsidian相容]`

* **[Academic-Search (科研智能體專屬文獻檢索技能)](https://github.com/ustc-ai4science/academic-search)** `[2026-05]` 🔥
  * **核心優勢**：**打破大模型學術檢索的資訊孤島，專為 AI Agent 打造的跨平台文獻調研「外掛技能 (Skill)」！** 由中科大 (USTC) 認知智能全國重點實驗室開源。它將文獻檢索從粗糙的「網頁爬蟲」升級為結構化的智慧工作流，一鍵整合 arXiv、Google Scholar、Semantic Scholar 等七大主流學術平台。內建「查詢自動擴展」與貼近人類閱讀節奏的「兩遍精讀策略」，能自動過濾冗餘並優先呈現 SOTA 論文，直接輸出完美適配 LLM 閱讀的 JSON/Markdown 格式（含 BibTeX 與開源程式碼連結）。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 RAG 系統在進行學術調研時，因檢索源單一、關鍵字過窄導致「文獻漏檢」，以及「大模型難以解析非結構化網頁」的致命痛點。** 採用標準化封裝，原生支援無縫接入 AutoGPT、LangChain 等 Agentic AI 框架。極度適合學術機構與企業研發團隊打造**全自動文獻綜述大腦 (Deep Research Agent)**、**前沿技術熱點追蹤系統**，以及**論文 Baseline 自動對比與彙整副駕**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/ustc-ai4science/academic-search)
  `[科研 Agent]` `[DeepResearch]` `[跨平台檢索]` `[Agent Skill]`

* **[DeepXiv (科研 Agent 的文獻基建)](https://github.com/DeepXiv/deepxiv_sdk)** `[2026-05]` 🔥
  * **核心優勢**：**終結 AI 硬啃 PDF 的低效窘境，將 2 億篇科技文獻轉化為 Agent「隨插即用」的結構化數據基建！** 智源研究院 (BAAI) 領銜開源，徹底顛覆依賴 GUI 搜尋引擎與 PDF 爬蟲的傳統流程。首創「分層數據消費」機制，Agent 可透過 `--brief` (摘要速覽)、`--head` (章節概覽) 到 `--section` (章節精讀)，像人類學者一樣將運算資源 (Tokens) 集中在關鍵實驗數據上，並直接輸出原生 JSON 或 Markdown 格式。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 RAG 系統「強行塞入整份 PDF 導致上下文溢出、幻覺嚴重與算力浪費」的致命痛點。** 內建專屬搜索引擎與深度調研 Agent，更原生支援 CLI、Python SDK 與 MCP 協議。極度適合學術機構與企業研發團隊打造**全自動深度調研大腦 (Deep Research Agent)**、**Baseline 對比數據自動彙整副駕**，以及**前沿技術熱點追蹤流水線**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/DeepXiv/deepxiv_sdk) | [📄 官方技術報告](https://arxiv.org/abs/2603.00084) | [🌐 API 開發文檔](https://data.rag.ac.cn/api/docs)
  `[科研 Agent]` `[DeepResearch]` `[MCP支援]` `[文獻解析自動化]`

<a id="upd-sico-gui"></a>
* **[Sico-GUI (Microsoft：四檔開源 Android 螢幕操作 Agent 模型、MIT 授權、9B 版 AndroidWorld 61.5%)](https://huggingface.co/microsoft/Sico-GUI-9B)** `[2026-12-04]` `[開源權重]` `[GUI Agent]` `[電腦操作]` `[Android]` `[MIT]` `[Qwen3.5]`
  * **核心優勢**：**Microsoft 在 12 月 4 日悄悄上架 HF 的 Sico-GUI：四檔 Android 螢幕操作 Agent 模型，看截圖、一次回一個動作（點按、輸入、捲動、導覽或回答），0.8B、2B、4B、9B 四種尺寸，MIT 授權。** 9B 版在 AndroidWorld 116 項任務上成功率 61.5%，較底座 Qwen3.5-9B 的 45.4% 提升 16.1 個百分點；4B 版 54.3%（底座 37.4%）、2B 版 41.1%（底座 12.1%）、0.8B 版 29.0%（底座 12.4%），四檔全勝底座。做法是資料與模型共進化：七輪迴圈裡模型邊做邊蒐集軌跡、評估器挑出成功軌跡再訓下一輪，訓練期 2026 年 10 至 11 月。權重可直接以 vLLM 0.24.0 架起 OpenAI 相容端點，自架在電腦上驅動手機或模擬器。
  * **解決痛點 / 推薦場景**：**解決了「手機 App 自動化想自架，卻缺開源權重模型」的痛點。** 舊方法：GUI Agent 多半走閉源 API，螢幕畫面得送出雲；或用開源底座模型直接操作，成功率低到不能用。甜點區：想自架手機操作 Agent 的 QA 與自動化團隊、研究資料與模型共進化訓練方法的研究者。誠實講定位：只支援 Android，不支援桌面與網頁；訓練資料來自 AndroidWorld 基準 App 本身的互動，評測也只在 AndroidWorld 上做，換到真實 App 表現未驗證；約四分之一的「已完成」宣稱是誤判（見查證狀態）。
  * **量化基準 (皆 Microsoft 官方公布，尚未獨立複現)**：AndroidWorld 116 項任務、三次平均：9B 61.5%（底座 Qwen3.5-9B 45.4%）、4B 54.3%（37.4%）、2B 41.1%（12.1%）、0.8B 29.0%（12.4%）。9B 依難度拆分：61 項簡單任務 77.0%、55 項中高難度任務 44.2%。架構：Qwen3.5 微調（LoRA，七輪資料與模型共進化）、多模態解碼器（圖像加文字輸入、文字輸出）、9B 版上下文 262,144 token；訓練期 2026 年 10 至 11 月，七輪共進化共用 8 張 NVIDIA H20、約 4.5 天（Microsoft 公布）。權重 BF16：0.8B 1.71GB、2B 4.43GB、4B 9.08GB、9B 18.82GB。
  * **資源**：[🤗 HF 模型卡 (microsoft/Sico-GUI-9B)](https://huggingface.co/microsoft/Sico-GUI-9B) | [🤗 HF 模型卡 (microsoft/Sico-GUI-4B)](https://huggingface.co/microsoft/Sico-GUI-4B) | [📰 i10X 報導 (含四檔對照表與兩項提醒)](https://i10x.ai/news/microsoft-sico-gui-open-android-gui-agent-androidworld-specs-license)
  * **查證狀態**：HF 倉庫建立於 2026-12-04 07:06 UTC，換算台北 12 月 4 日 15:06，落在昨日窗口內，本日為漏收補登。所有基準皆 Microsoft 官方公布，尚未獨立複現；訓練任務由 AndroidWorld 基準 App 本身的互動合成，評測僅在 AndroidWorld 上進行，換到真實裝置與 App 的表現未驗證。誠實提醒：9B 版約 26.4% 自稱「已完成」的嘗試未通過基準檢查（底座為 30.5%），流程若直接信任模型的完成訊號須另加查核；多步驟任務的逐次變異頗大。授權注意：Microsoft 權重為 MIT，但底座 Qwen3.5 採 Apache 2.0，模型卡明言使用亦受底座授權約束。本次為無部落格、無論文、無微軟研究頁面的悄悄上架，公開說法以模型卡與技術報告為準。

* **[DeepCode](https://github.com/HKUDS/DeepCode)** `[2026-08]` 🔥 `[Paper2Code]` `[Agentic Coding]` `[V2中央廚房]` `[Text2Web/Text2Backend]`
  * **核心優勢**：**打破「任務流水線」壁壘，港大 HKUDS 團隊升級開源首個打通「論文到生產」的 Agentic Coding 中央廚房！** 專注於結構化文檔適配與「資訊過載 vs. 上下文瓶頸」的信道優化問題，提出 Blueprint 藍圖蒸餾、CodeMem 狀態化代碼記憶、CodeRAG 與 Verification 閉環糾錯四維架構。在 PaperBench 評測上，科研編碼（73.5%）超越 PaperCoder（51.1%），商用 Agent 子集達 84.8%（超越同底座 Cursor/Claude Code 58.7%）。v1.3.0 V2 架構全面統一 Agent 內核與事件協議，支援 CLI/Web/Headless 模式、企業級權限沙箱、專案記憶及多代理並行協作。
  * **解決痛點 / 推薦場景**：完美解決了開發者在「閱讀複雜論文、寫網頁前端、寫後端服務」時，因各工具管線獨立導致上下文斷裂、以及論文動輒幾十頁造成 LLM 信道飽和「細節錯、接口斷、跑不通」的致命痛點。 實測僅需 15 分鐘即可將 arXiv 論文演算法還原為含測試的可執行 Python 套件，5 分鐘生成能跑的 React + Tailwind 前端後台。極度適合**需將學術論文快速轉化為生產級代碼的研究人員與演算法工程師**、**全端自動化開發團隊**，以及**打造全場景 AI 編程環境的開發者**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/HKUDS/DeepCode) | [📄 arXiv 論文 (2512.07921)](https://arxiv.org/abs/2512.07921) | [📦 v1.3.0 Release Notes](https://community.qtorque.io/HKUDS/DeepCode/releases)

* **[deepagents](https://github.com/langchain-ai/deepagents)** `[2026-04]` 🔥 `[ClaudeCode開源版]` `[AgentHarness]` `[LangGraph上層封裝]` `[免模型綁定]`
  * **核心優勢**：**打破 Claude Code 封閉綁定與模型鎖定，LangChain 團隊打造首個開箱即用的「Batteries-included Agent Harness」開放框架！** 建立於 LangGraph 之上，將規劃（Planning/`write_todos`）、子代理隔離（Sub-agents/`task`）、檔案系統抽象（Filesystem）、上下文管理、持久化記憶、MCP 接入、人機協作（HITL）、Shell 與技能載入（Skills）等九大能力完全封裝進單一 `create_deep_agent()` 函式中。官方實證僅透過系統提示、工具與 middleware 調優的 Harness 工程（固定 `gpt-5.2-codex` 模型），便讓 CLI 在 Terminal Bench 2.0 基準從 52.8% 提升至 66.5%（排名衝入 Top 5）。支援 Python 與 JS/TS 雙端，並自帶終端程式設計子專案 `dcode`，可無縫介接 GPT-5.5、Claude Sonnet 4.5、Qwen3-Coder 或本地 Ollama。
  * **解決痛點 / 推薦場景**：**完美解決了開發者想使用類似 Claude Code/Cursor 的全自動終端編程與多代理協作體驗，卻受限於閉源 SaaS 綁定 Claude 模型、無法自訂 Middleware/日誌/沙箱、以及從頭手寫 LangGraph 複雜狀態機耗時費力的致命痛點。** 實測僅需 5 行代碼即可啟動自主規劃、調工具、讀寫檔案與摘要反饋的閉環 Agent，比從頭搭建節省 80% 工作量。極度適合**已在使用 LangGraph 的團隊進行零成本升級**、**自研企業內部私有化 Coding Agent 的工程師**，以及**評估開源替代方案以符合資安合規的技術決策者**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/langchain-ai/deepagents) | [📦 Python 官方文檔](https://docs.langchain.com/oss/python/deepagents/overview) | [💻 Deep Agents Code 文檔](https://docs.langchain.com/oss/javascript/deepagents/code/overview) | [📝 Harness 工程方法論](https://langchain.com/blog/improving-deep-agents-with-harness-engineering)

* **[NVIDIA NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard)** `[2026-03]` 🔥 `[LLM智慧路由層]` `[Rust高效代理]` `[多協議翻譯]` `[CodingAgent解耦]` `[成本驟降74%]`
  * **核心優勢**：**打破編碼代理對單一閉源模型的深度綁定，NVIDIA NeMo 團隊開源首個 Rust 打造的「鐵路編組站」式 LLM 智慧路由調度層！** 論文（arXiv:2603.20895）提出學習式 Prefill 路由器（Learned Prefill Router），結合 Provider 無關的中性類型與三層抽象（LLM Client / Target / Route），實現 OpenAI Chat、Anthropic Messages 與 OpenAI Responses 三大協議雙向互轉。內建 Random、LLM Classifier、Stage Router（階段路由，依工具 activity 判斷能力級別）與 Escalation Router 四種路由演算法，提供獨立 HTTP 代理（`switchyard-server`）與嵌入式庫（`switchyard-libsy`）雙形態。實測在 LangChain 145 個多輪 Agent 任務中，於 Nemotron 3.5 Lightning 與 Claude Opus 間動態升級，**成本暴力降低 74%**（僅 7% 呼叫打到旗艦模型）；在 Cognition Devin 基準測試中，於 Opus 與 Kimi 間動態分流，準確率維持 2.8% 誤差內且**成本降低 28%**。
  * **解決痛點 / 推薦場景**：完美解決了 Claude Code、Codex、OpenClaw 等編碼代理「因 API 方言不通被迫綁定閉源高價模型」、「每一步工具呼叫/探索都打到旗艦模型導致速度慢且 Token 成本爆炸」，以及「企業敏感程式碼/IP/主機名容易洩漏出境」的三大落地痛點。 讓 Agent 在本地「說母語 API」，底層卻能無縫將流量路由至本地 vLLM、NVIDIA NIM 或 Ollama。極度適合**自建企業內部私有化 Coding Agent 的基礎設施工程師**、**需大幅壓低多步驟 Agent 工作流 Token 成本的技術團隊**，以及**進行多模型 A/B 測試與效能成本權衡的 AI 系統架構師**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/NVIDIA-NeMo/Switchyard) | [📄 arXiv 論文 (2603.20895)](https://arxiv.org/abs/2603.20895) | [📝 NVIDIA 官方技術部落格](https://developer.nvidia.com/blog/route-ai-agent-workloads-across-models-with-nvidia-nemo-switchyard) | [📖 NeMo Relay 整合文檔](https://docs.nvidia.com/nemo/relay/dev/configure-plugins/switchyard/about)

* **[[google-colab-cli]](https://github.com/googlecolab/google-colab-cli)** `[2026-06-05]` 🔥
  * **核心優勢**：**Google 官方重磅發布！將 Colab 雲端算力原生注入本地終端機與 AI Agent 核心工作流的破局神作！** 徹底擺脫瀏覽器 GUI 的笨重束縛，透過極簡的 CLI 命令，即可直接調度遠端 T4/L4/H100 GPU 與新一代 TPU 算力資源。其最驚豔的 **Shebang 魔法寫法 (`#!/usr/bin/env -S colab run --gpu L4`)**，能讓任何普通的本地 Python 腳本瞬間退化為「自帶 L4 GPU 的可執行檔」，實現本地撰寫、遠端核心（Kernel）狀態持久化執行的絲滑體驗。
  * **解決痛點 / 推薦場景**：**完美解決了傳統網頁版 Colab「網頁重新整理狀態全毀」、「CI/CD 自動化難以非互動式租借 GPU」，以及「Claude Code/Gemini CLI 等終端 AI Agent 無法跨越 GUI 點擊連接 runtime」的致命痛點。** 內建背景 keep-alive 守護行程，且異常退出碼（Exit Code）與標準輸出（stdout）皆能完美對齊。是 **Mac 本地缺乏獨顯的 ML 實驗工程師**、**需要自動化進行 QLoRA 微調的技術團隊**，以及**打造全自動化終端 Agentic 運作管線**的工業級必備基建。*(⚠️ 註：目前僅原生支援 Linux 與 macOS，不支援 Windows。)*
  * **資源**：[🐙 GitHub](https://github.com/googlecolab/google-colab-cli) | [📝 官方發佈公告](https://developers.googleblog.com/2026/06/introducing-the-google-colab-cli.html) | [📦 PyPI 套件頁](https://pypi.org/project/google-colab-cli/) | [📊 微調範例資料集](https://huggingface.co/datasets/philschmid/gretel-synthetic-text-to-sql) | [🤖 Gemma 3-1B 模型基座](https://huggingface.co/google/gemma-3-1b-it)

* **[Hugging Face ml-intern](https://github.com/huggingface/ml-intern)** `[2026-04]` 🔥
  * **核心優勢**：**重新定義「AI 幫我做研究」！能自主讀論文、找資料、寫腳本並提交 GPU 訓練的開源 ML 實習生。** 建立在 `smolagents` 框架之上，它打破了傳統 AI 只能「寫程式碼」的局限。透過內建的三階段閉環迭代（Research -> Plan & Validate -> Implement），它能自主爬取 arXiv 論文、追溯引用圖譜、篩選或合成 Hugging Face 數據集，甚至在遇到 reward collapse 時自主排查問題並重新訓練，完成真正意義上的端對端機器學習研究工作流。
  * **解決痛點 / 推薦場景**：**完美解決了 AI 研究員在進行模型微調或 RLHF 時，需要耗費數天在環境配置、數據清洗與反覆調整參數的「煉丹」苦工。** 實測在 PostTrainBench 基準上，僅用 Qwen3-1.7B 模型就能在 10 小時內達成 32% 的驚人成績，甚至超越了 Claude Code。極度適合**AI 實驗室/研究員**進行模型後訓練探索，或**開發者**用來自動化合成邊緣案例資料集。支援 CLI 與具備視覺化進度的 Web UI 雙重部署。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/huggingface/ml-intern) | [🌐 線上立即體驗 (Spaces)](https://huggingface.co/spaces/smolagents/ml-intern) | [📖 smolagents 底層文件](https://huggingface.co/docs/smolagents)
  `[自主ML代理]` `[自動化微調]` `[HuggingFace生態]` `[取代煉丹師]`

* **[OpenCLI (網頁與私域數據 CLI 化神器)](https://github.com/jackwener/OpenCLI)** `[持續更新]` 🔥
  * **核心優勢**：**終結 Agent 視覺解析的高昂成本，將全網與本地應用直接化為 AI 專屬的「命令行 API」神作！** 徹底顛覆傳統 Browser-use 依賴大模型「看截圖、猜座標」的笨重模式。OpenCLI 透過自動化適配器，將 Bilibili、小紅書等百大網站，甚至是微信 (WeChat)、Notion、Cursor 等本地 Electron 應用程式，直接封裝成標準、確定性的 CLI 指令。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 AI Agent 網頁自動化「Token 消耗極大、極易點錯」，以及「難以無縫提取私有通訊紀錄」的致命痛點。** 由於操作指令直接在本地瀏覽器或系統環境執行，達成了驚人的「零 Token 消耗」與 100% 執行確定性。極度適合開發者用來打造**極低成本的自動化 RPA 智能體**、**私域知識庫 (如微信對話/飛書) 的 RAG 語料抓取**，或是作為取代純視覺 Web Agent 的高效底層控制中樞。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/jackwener/OpenCLI)
  `[Agent自動化]` `[零Token消耗]` `[私域數據提取]` `[Web-to-CLI]`

* **[Awesome-Design-MD (AI 視覺設計說明書)](https://github.com/VoltAgent/awesome-design-md)** `[2026-03-31]` 🔥
  * **核心優勢**：**終結 AI 生成 UI「千篇一律」的痛點，用純文字 Markdown 讓 AI 秒懂大廠級設計規範的開源神作！** 徹底拋棄繁瑣的 Figma 匯出與複雜的 JSON 設定檔。基於 Google Stitch 提出的全新標準，只要將一個 `DESIGN.md` 檔案放入專案根目錄，AI 程式設計助手（如 Cursor、Claude Code、v0 等）就能直接讀取包含色彩、字體、元件樣式與陰影深度的完整設計系統，並輸出視覺高度統一的精緻前端程式碼。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 AI 寫扣時「懂語法卻不懂美學」、反覆微調前端樣式導致開發效率低下的致命痛點。** 專案內建超過 60 款全球頂尖科技與消費品牌（如 Stripe、Linear、Vercel、Apple、Claude 等）的開箱即用設計規範。極度適合**全端工程師**、**獨立開發者 (Indie Hacker)** 與 **新創團隊**，在缺乏專業 UI/UX 設計師的場景下，利用 Agentic Workflow 零成本、極速打造具備商業級質感的現代化 Web 應用介面。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/VoltAgent/awesome-design-md) | [📝 Tenten 深度解讀與實戰](https://tenten.co/learning/awesome-designmd/)
  `[前端生成神器]` `[DESIGN.md]` `[Agent開發副駕]` `[UI設計自動化]`

* **[ai-website-cloner-template (AI 網頁逆向與生成神器)](https://github.com/JCodesMore/ai-website-cloner-template)** `[持續更新]` 🔥
  * **核心優勢**：**徹底顛覆前端切版與逆向工程的繁瑣流程，一鍵將任何網站轉化為生產級 Next.js 程式碼！** 它不僅僅是暴力的 HTML 爬蟲，而是一個結合了 AI 代理（支援 Cursor、Claude Code、Windsurf 等十餘種工具）的全自動化前端產線。透過獨創的「五階段工作流」（偵察設計系統、初始化配置、撰寫元件規格、平行建置、組裝與視覺品檢），能精準還原目標網站的互動邏輯與響應式佈局，並輸出高品質的 TypeScript + Tailwind CSS 專案。
  * **解決痛點 / 推薦場景**：**完美解決了開發者在看到精美網站想「致敬學習」、或是需要極速構建 MVP (最小可行性產品) 時，手刻前端介面極度耗時的痛點。** 讓 AI 代理接管繁瑣的 CSS 數值計算與元件切割，開發者只需專注於後端架構與業務邏輯。極度適合**全端工程師**、**獨立開發者 (Indie Hacker)** 進行**快速商業點子驗證 (Rapid Prototyping)**，或是企業接案團隊打造自動化建站流水線。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/JCodesMore/ai-website-cloner-template)
  `[網頁逆向工程]` `[Next.js實戰]` `[Agent前端副駕]` `[自動化建站]`

* **[Skyvern (視覺化網頁自動化 Agent)](https://github.com/Skyvern-AI/skyvern)** `[持續更新]` 🔥
  * **核心優勢**：**顛覆傳統爬蟲與 RPA，用一句自然語言指令搞定全自動網頁操作的視覺智能體！** 徹底拋棄脆弱且易失效的 XPath、CSS 選擇器與 DOM 解析。Skyvern 結合了大語言模型與電腦視覺技術，直接「看懂」並理解網頁佈局，讓 AI 能像真人一樣進行邏輯推斷（如比對不同網站的同款商品）、填寫複雜表單、處理 2FA 雙重驗證，甚至編排多步驟的商業工作流。
  * **解決痛點 / 推薦場景**：**完美解決了傳統網頁自動化腳本「網站一改版，程式碼就報廢」的致命痛點。** 由於無需預先適配特定網站結構，極度適合企業與獨立開發者打造**跨平台電商價格監控系統**、**自動化求職與表單填寫機器人**，以及建構**發票批次下載與報表整理的 RPA 助手**。這款開箱即用的開源神器將大幅降低自動化系統的維護成本。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/Skyvern-AI/skyvern) | [🌐 官方網站](https://www.skyvern.com/) | [📊 WebBench 基準測試論文參考](https://arxiv.org/abs/2403.04121)
  `[視覺Agent]` `[免寫選擇器]` `[RPA自動化]` `[網頁操作]`

* **[CLI-Anything (Agent 專屬軟體 CLI 生成器)](https://github.com/HKUDS/CLI-Anything)** `[2026-05]` 🔥
  * **核心優勢**：**徹底終結 GUI 自動化的脆弱惡夢，一鍵將「任何」開源軟體轉化為 AI Agent 可直接驅動的穩定 CLI 工具！** 港大 HKUDS 團隊的革命性專案。透過 Claude Code 插件執行一條指令，即可全自動掃描 GIMP、Blender 或 LibreOffice 等龐大軟體的原始碼庫，並生成包含 REPL 互動模式、標準 JSON 輸出與 100% 測試覆蓋率的生產級命令列介面 (CLI)。它不是模擬滑鼠點擊，而是真實呼叫軟體底層 API。
  * **解決痛點 / 推薦場景**：**完美解決了傳統電腦操作 Agent (如 RPA) 高度依賴截圖辨識，導致「按鈕位置一變就報廢」的致命痛點。** 賦予 Agent 像資深工程師一樣精準、穩定控制專業軟體的能力。極度適合企業用來打造**自動化影音/3D渲染流水線**、**文件批次處理 Agent**，或是將現有開源專案無痛升級為「Agent-Native (智能體原生)」的基礎設施。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/HKUDS/CLI-Anything)
  `[電腦操作]` `[Agent基礎設施]` `[GUI轉CLI]` `[零妥協自動化]`

* **[Vercel Agent Browser (AI 原生瀏覽器自動化引擎)](https://github.com/vercel-labs/agent-browser)** `[2026-05-18]` 🔥
  * **核心優勢**：**專為 AI Agent 量身打造的革命性瀏覽器自動化工具，上下文 Token 消耗暴力銳減 93%！** 傳統 Playwright 框架強制 AI 吞下數萬行的混亂 HTML DOM 樹，一次登入即燒掉 20,000 個 Token。Vercel Labs 另闢蹊徑，透過 Rust CLI 將網頁精簡重構為 AI 專用的「無障礙樹」，自動過濾裝飾性元素，並為每個可互動元件指派穩定的 Ref 編號（如 `@e1`, `@e2`）。AI 看到的不再是天書，而是極簡清單，實現「指哪打哪」的極致效能。
  * **解決痛點 / 推薦場景**：**徹底終結傳統自動化腳本「因前端改版、CSS 選擇器變動而集體報廢」的易碎惡夢，並斬斷高昂的 Token 呼叫成本。** 只要網頁互動結構不變，Ref 編號便具備極強的抗改版魯棒性。原生適配 Claude Code 與 Cursor 等 AI 編程代理，是打造**工業級智慧網頁爬蟲**、**自動化資料採集智能體**，以及免程式碼快速原型驗證（MVP）的 AI-First 首選基礎設施。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/vercel-labs/agent-browser) | [🌐 專案主頁](https://www.skyvern.com/) *(註：官方源碼與技術說明依據 Vercel Labs 最新發布頁面為準)*

* **[Vercel Labs agent-desktop（電腦操作工具：不看截圖、讀系統無障礙樹，用編號操作桌面 App）](https://github.com/vercel-labs/agent-desktop)** `[2026-10-31]` 🔥 `[電腦操作]` `[Agent基礎設施]` `[Apache-2.0]` `[無障礙樹]` `[跨平台]` `[低Token]`
  * **核心優勢**：**電腦操作 Agent 第一次不必「看截圖、猜像素」：直接讀作業系統的無障礙樹，給每個可操作元件一個編號，Agent 按編號下指令、再快照驗證，介面一變也不會點到隔壁按鈕。** agent-desktop 是 Vercel Labs 的 Rust CLI 與 C 函式庫（libagent_desktop_ffi），給任何能跑終端機指令的 Agent 用，本身不內嵌語言模型、沒有圖形介面；安裝只要 `npm install -g agent-desktop`。迴圈固定為快照、按編號操作、再快照驗證：每個指令回傳單一 JSON 信封，UI 一變就回 STALE_REF 或 AMBIGUOUS_TARGET，叫 Agent 重新快照再動手，不會用舊編號誤觸。預設無頭模式：操作走無障礙 API，不動滑鼠、不搶焦點，使用者可以一邊工作、Agent 一邊在背景操作；另有 headed 模式才允許實體輸入。命令共 60 個名稱、56 個可實際執行，涵蓋觀察、按編號操作、鍵盤滑鼠、視窗管理、通知、剪貼簿、等待與工作階段追蹤；密集 App（如 Slack、VS Code、Notion）先以骨架快照探路、再鑽進單一區域，避免整棵樹一次塞爆上下文。
  * **解決痛點 / 推薦場景**：**解決了傳統電腦操作 Agent「靠截圖辨識座標：解析度一變、視窗一移、按鈕一換位置就點錯，截圖本身還要吃掉大量 Token」的痛點。** 舊方法：每步一張截圖加像素估算，成本高、成功率隨 UI 漂移而崩；或針對每個軟體手寫自動化腳本，維護成本更高。甜點區：要讓 coding agent 操作本機桌面軟體的團隊（整理檔案、跑專業軟體、跨 App 作業）、想讓多個 Agent 並行工作又不搶使用者焦點的場景，以及把 agent-browser（管網頁）與 agent-desktop（管桌面）拼成完整電腦操作的基礎設施。平台覆蓋 macOS（AX API）、Windows（UI Automation）、Linux（AT-SPI），x64 與 ARM64 皆有原生二進位；macOS 需授權 Accessibility 權限、Windows 在終端機權限等級內不需額外授權、Linux 需圖形工作階段與 at-spi2-core。
  * **量化基準（皆建造者官方自報，尚未有獨立複現與公開電腦操作成功率基準）**：建造者自稱相較完整傾印無障礙樹，骨架探路可省 Token 78% 至 96%；自稱 Apple Maps 一景從 3,811 個 Token 壓到 273 個 Token。以上皆為建造者自家量測，非第三方基準，條目不寫成已驗證效能；README 本身未給成功率或速度基準，網頁操作仍留給 agent-browser，不由本工具處理。
  * **資源**：[GitHub 官方倉庫](https://github.com/vercel-labs/agent-desktop) | [MarkTechPost 10 月 31 日報導（發布時序佐證）](https://www.marktechpost.com/2026/10/31/vercel-labs-agent-desktop-computer-use/)
  * **查證狀態**：限制誠實標示：沒有無障礙樹的 App 就操作不到；自動化品質隨各 App 暴露介面的完整程度而異；README 明言快照、剪貼簿讀取與指令輸出可能含私人桌面內容，不可進公開日誌。授權 Apache-2.0 已於倉庫頁親驗；Token 節省數字為建造者自稱，尚未獨立驗證。

* **[OpenHarness (港大 HKUDS)](https://github.com/HKUDS/OpenHarness)** `[2026-04]` 🔥
  * **核心優勢**：**將 Agent 從「黑盒」變「白盒」的極致輕量框架**。僅用 1.1 萬行 Python 程式碼，就完美復刻了 Anthropic 官方 Claude Code（高達 51 萬行 TypeScript）的核心架構。內建引擎循環、MCP 協議支援、多代理協作與三級權限沙箱，並**完全相容 Claude 官方的 Skills 與 Plugins 生態**。
  * **解決痛點 / 推薦場景**：完美解決了商業 Agent 框架過於臃腫、開發者難以窺探底層邏輯與二次開發的痛點。無論你是想從零拆解學習 Agent 的運作機制，還是需要一個能直接在終端機 (CLI) 執行檔案讀寫、Bash 腳本、Git 操作與 PR 審查的專屬 AI 開發副駕，這都是目前最具啟發性的開源平替神作。
  * **資源**：[🐙 GitHub](https://github.com/HKUDS/OpenHarness)
  * **⚠️ 關鍵警告 (PR 156, 159 中修復)**：[CVE-2026-6819] 遠端插件管理漏洞 (CVSS: 8.8 High)、[CVE-2026-40515] 權限繞過漏洞 (CVSS: 8.7 High)、[CVE-2026-6729] 對話劫持漏洞 (CVSS: 9.x Critical)
    <br>`[ClaudeCode平替]` `[白盒框架]` `[開發者副駕]` `[極易擴展]`

* **[OpAgent](https://github.com/codefuse-ai/OpAgent)** `[2026-02-20]` 🔥
  * **核心優勢**：**視覺驅動的 Web 智能體霸主，WebArena 成功率 71.6% 榮登榜首。** 由螞蟻集團研發，打破傳統對 HTML 代碼的過度依賴，改採網頁截圖直接進行空間佈局理解。結合線上強化學習（Online RL）與「規劃、執行、反思、總結」四位一體的協作架構，賦予 AI 像真人一樣在複雜網頁中試錯與導航的能力。
  * **解決痛點 / 推薦場景**：**完美解決了傳統網頁腳本因 UI 改版就失效、以及無法處理跨頁面複雜邏輯的問題。** 無需預設腳本，僅憑一條指令即可在亞馬遜（Amazon）等真實電商平台自主完成搜尋、識別與加購操作，是建構自動化電商助理與 RPA 流程的頂級引擎。
  * **資源**：[🐙 GitHub](https://github.com/codefuse-ai/OpAgent) | [🤗 HuggingFace](https://huggingface.co/codefuse-ai/OpAgent-32B) | [📄 Technical Report](https://arxiv.org/pdf/2602.13559) | [🌐 線上 Demo](https://huggingface.co/spaces/exias/OpAgent)

* **[OpenHands (Devin 平替)](https://github.com/All-Hands-AI/OpenHands)** `[2025-05-25]`：具備完整沙盒執行環境，能自主寫 Code、修 Bug。

* **[context-mode](https://github.com/mksglu/context-mode)** `[2026-10-12]` 🔥 `[ContextWindow優化]` `[MCP伺服器]` `[CodingAgent]` `[會話記憶]`
  * **核心優勢**：**把 MCP 工具的原始輸出擋在 context window 之外：AI coding agent 的「上下文節流閥」。** 機制四招：沙箱工具只回傳結果摘要（官方宣稱 315 KB → 5.4 KB，98% 縮減）；SQLite 追蹤所有檔案編輯、git 操作、任務、錯誤與使用者決策，會話壓縮後用 FTS5＋BM25 只取回相關片段；「Think in Code」典式：讓模型寫程式做分析，而非把 50 個檔案讀進 context（官方例：47 次 Read＝700 KB → 1 次 ctx_execute＝3.6 KB）；刻意不強制簡潔寫作風格（官方引 Moonshot 研究：激進的簡潔提示會傷害 coding／reasoning 基準）。客觀指標：GitHub 27,383 star、1,950 fork、2,230 commits，10-12 登上 GitHub trending daily 第 3 名（AI 相關僅次於 REA），支援 Claude Code、Codex、Cursor、GitHub Copilot 等 17 個平台。
  * **解決痛點 / 推薦場景**：**完美解決了 AI coding agent「用越久越笨」的上下文失血痛點。** 舊方法：每個 MCP 工具呼叫都把原始資料傾倒進 context（一個 Playwright 快照 56 KB、20 個 GitHub issue 59 KB），30 分鐘燒掉 40% 上下文；會話一壓縮，agent 連自己在改哪些檔案都忘了。甜點區：工具輸出沙箱化、會話記憶外置索引、資料處理交給程式碼而非模型閱讀。極度適合**長時間多輪的 AI 結對編程**、**大型 monorepo 的 agent 重構任務**，以及**被 token 帳單刺痛的團隊**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/mksglu/context-mode)（倉庫根目錄另有 BENCHMARK.md，數字未獨立驗證）
  * **⚠️ 授權注意**：README 徽章標示 Elastic License v2，但 GitHub 倉庫頁顯示 License: Other（NOASSERTION），兩者不一致，商用採用前請自行確認。

---

#### 5. Manus 開源平替專區 (Manus Alternatives)
Manus 在 2025 年掀起了全自動代理狂潮，以下為開源社群的最強復刻版本：
<a id="upd-ash-vla"></a>
* **[Ash (Multiverse Computing：把開源 VLA π0.5 壓到約 1.5B、邊緣端可跑、模擬基準反勝原版)](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)** `[2026-12-04]` `[開源權重]` `[VLA]` `[機器人]` `[邊緣運算]` `[模型壓縮]` `[CompactifAI]`
  * **核心優勢**：**Multiverse Computing 在 12 月 4 日推出的 Ash：把 Physical Intelligence 的開源視覺語言動作模型 π0.5（3.62B）以自家 CompactifAI 壓到約 1.5B，Ash-Droid 通用型 1.51B、Ash-Libero 桌上型專家 1.46B，權重檔從 7.47GB 縮到約 3GB。** 壓完反而在三項模擬基準上都勝過原版：MolmoSpaces 30.8% 對 20.5%、RoboLab 41.8% 對 30.6%、LIBERO-PRO 58.1% 對 53.7%。關鍵是能跑在機器人自己身上：8GB 的 Jetson Orin Nano Super 上每步決策 230 毫秒、約 2.9GB 記憶體，原版在同一張卡上連記憶體都裝不下；H200 上每步決策中位數從 30.2 毫秒降到 17.1 毫秒。支援 openpi 與 LeRobot 兩種跑法，可直接當 DROID 或 LIBERO 設定的底座微調。
  * **解決痛點 / 推薦場景**：**解決了「機器人 VLA 想落地，卻塞不進機器人本機算力」的痛點。** 舊方法：原版 π0.5 要上雲或配大顯卡，本機跑不動；或改用更小的 VLA，成功率掉一截。甜點區：想在工廠、倉庫、無網路場域的邊緣裝置上跑開源 VLA 的團隊；想以 Ash-Libero 為底座微調固定工作站的開發者。誠實講定位：三項成績皆為模擬基準、非真機實測，絕對成功率仍低（MolmoSpaces 僅 30.8%），不適合無人監督使用；授權有年營收門檻（見查證狀態）。
  * **量化基準 (皆 Multiverse 官方公布，尚未獨立複現)**：MolmoSpaces（Ai2，9 項家務拾取、放置、開門任務）：Ash-Droid 30.8%（π0.5 DROID 20.5%，+10.3 個百分點，95% 信賴區間 +9.1 至 +11.4，九項全勝、未用 MolmoSpaces 資料訓練）；RoboLab：Ash-Droid 41.8%（30.6%）；LIBERO-PRO：Ash-Libero 58.1%（53.7%）。延遲：H200 每步決策中位數 17.1 毫秒（原版 30.2 毫秒）；Jetson Orin Nano Super 8GB：Ash-Droid 230 毫秒、Ash-Libero 221 毫秒、約 2.9GB，原版裝不進記憶體；Raspberry Pi 5 同樣 INT8 量化：Ash-Droid 每步 7.1 秒（原版 16.9 秒）。規模：3.62B 壓到 1.51B（Ash-Droid，少 58.3%）、1.46B（Ash-Libero，少 59.7%）；權重檔 7.47GB 縮到約 3GB。
  * **資源**：[📝 HF 部落格 (Ash: a leading Physical AI model built for the edge)](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) | [🤗 HF 模型卡 (MultiverseComputingCAI/Ash-DROID)](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) | [🌐 Multiverse 官方新聞稿 (Ash launches)](https://multiversecomputing.com/resources/ash-first-optimized-model-physical-ai-robotics)
  * **查證狀態**：HF 部落格發表於 2026-12-04 15:30 UTC，換算台北 12 月 4 日 23:30，落在昨日窗口內，本日為漏收補登。所有基準皆 Multiverse 官方公布，尚未獨立複現；三項成績皆為模擬基準、非真機實測，且最終檢查點以同一批基準挑出、無獨立保留測試集，引用時請連此限制一起講。授權注意：各採自訂 Ash 授權條款 v1.0，非 Apache 2.0 等寬鬆開源授權；年營收 2,000 萬美元以下組織可免費商用，超過須另簽商業授權；HF 下載須登入並提供使用者名稱與電子郵件（自動存取門檻）。底座 π0.5 本身為 Apache 2.0。

* **[NVIDIA Nemotron for Science (NVIDIA：科學 Agent 開發套件、開源化學資料集 LitmusBench v0.2 加後訓練配方)](https://www.hpcwire.com/bigdatawire/this-just-in/nvidia-introduces-nemotron-for-science-to-accelerate-discoveries-with-agents/)** `[2026-11-16]` 🔥 `[科學Agent]` `[開源權重]` `[化學資料集]` `[後訓練配方]` `[LitmusBench]` `[OpenMDW-1.1]`
  * **核心優勢**：**NVIDIA 把科學 Agent 的三件套一次打包：開源視覺語言模型 Nemotron 3.5 Super VL (120B 總參／12B 激活、百萬上下文、OpenMDW-1.1) 加近 5 萬題開源化學資料集 LitmusBench v0.2，再加 SFT 與 RL 後訓練配方與技術部落格，研究者照著配方就能把通用模型調成自己領域的科學 Agent。** 模型吃文字、圖片、影片，吐文字，可接 CUDA-X 加速工具做科學計算；資料集 47,118 題訓練加 2,056 題測試、共 49,174 題，涵蓋 126 種分子性質與 12 項檢驗指標，底料為 ChEMBL v36 加 ExpansionRx 與 Biogen 資料、部分題目用 RDKit 描述子，ChEMBL 衍生題採 CC-BY-SA-4.0、其餘採 OpenMDW-1.1。模型已針對 128GB DGX Spark 單機本地執行優化，不必只靠資料中心。
  * **解決痛點 / 推薦場景**：**解決了「科學 Agent 想自己練、卻缺三樣東西：夠強的開源底座、可驗證的科學訓練資料、能照著做的後訓練配方」的痛點。** 舊方法：拿通用閉源模型問化學，答案無法以實驗數據驗證；或自己從頭湊資料、摸索 RL 配方，成本高、重現性差。甜點區：生命科學與化學研究團隊 (藥物與材料探索、蛋白質設計、實驗規劃、分子動力學設定修復)，以及想把 Agent 接進實驗室自動化流程的機構。合作實證：Terray 以後訓練讓模型從科學圖表抽反應物、產物與反應條件，RxnScribe 測試約 76%；Lila Sciences 設計自動化實驗室流程、實驗室回饋後訓練讓量子點合成準確率近乎翻倍到 61%，勝過 GPT-6 Astra 的 54%、推論成本低 10 至 20 倍；Therna 的 mRNA 治療設計，蛋白表達區間預測準確率近乎翻倍、解釋偏好 96%；KTH 的 Agent 一夜修好 81% 的 GROMACS 分子動力學設定錯誤，全部由 GROMACS 自行驗證。
  * **量化基準 (皆 NVIDIA 官方公布，尚未獨立複現；跨家數字宜打折看)**：LitmusBench v0.2：49,174 題 (訓練 47,118、測試 2,056)，126 種分子性質、12 項檢驗指標。合作夥伴實測：Terray RxnScribe 約 76% 反應還原率；Lila 量子點合成準確率 61% (GPT-6 Astra 54%，推論成本低 10 至 20 倍)；Therna mRNA 蛋白表達區間預測準確率近乎翻倍、解釋偏好 96%；KTH GROMACS 設定修復 81% (單台 DGX Spark 一夜執行)。部署面：Argonne 國家實驗室把 Nemotron 接進 StructBioReasoner 多 Agent 系統、設計評估蛋白質治療候選物；RIKEN 經 RIKYU 平台的 RiVault 推論閘道提供 Nemotron 模型；Jülich 超算中心同步整合進藥物與科學發現 Agent。
  * **資源**：[📰 NVIDIA 官方新聞稿 (BigDATAwire 轉載全文，2026-11-16)](https://www.hpcwire.com/bigdatawire/this-just-in/nvidia-introduces-nemotron-for-science-to-accelerate-discoveries-with-agents/) | [🤗 HF 模型 nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16 (OpenMDW-1.1)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16) | [🤗 HF 資料集 nvidia/Nemotron-RL-litmus-bench-v0.2](https://huggingface.co/datasets/nvidia/Nemotron-RL-litmus-bench-v0.2) | [📝 證據檢視 (XenoSpectrum，含模型與資料集卡片日期對照)](https://xenospectrum.com/en/nvidia-nemotron-for-science-agents-evidence-review/)
  * **查證狀態**：底座模型與資料集的 HF 卡片皆早於宣布日：模型卡 2026 年 10 月 12 日 (10 月 15 日上架)、資料集卡 2026 年 10 月 12 日 (前身 v0.1 為 3 月 15 日)，11 月 16 日新增的是套件整合、後訓練配方、技術部落格與合作夥伴實測結果，引用時請勿寫成模型與資料集皆於 11 月 16 日首發。所有成效數字皆 NVIDIA 或合作夥伴自報，尚未獨立複現；LitmusBench 以已知分子實測值驗答案，不能直接驗證未知化合物的預測。

* **[Gemini Robotics 2.5 (Google DeepMind：最強 VLA 換代、賓士產線人形機器人分揀 96%、附開源安全基準)](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)** `[2026-11-10]` 🔥 `[閉源]` `[VLA]` `[具身智能]` `[工廠實測]` `[推理時安全引導]` `[ASIMOV-Jailbreak]` `[Gemini 4 Argon]`
  * **核心優勢**：**DeepMind 最強視覺語言動作 (VLA) 模型換代：200 多項任務實測，成功率較前代高三成到一倍、速度快兩到三成；Apptronik Apollo 2 人形機器人在賓士兩條產線上做汽車套件分裝，成功率 96%，是 VLA 第一次在真實工廠產線連續作業的公開實證。** 系統為雙模型分工：具身推理模型 Gemini Robotics ER 掌握工作流程、Gemini Robotics 2.5 動作模型控制手臂與手部；支援多種機器人本體，含 Apollo 2 (五指 SharpaWave 手、22 個自由度) 與 Franka Duo 雙指夾爪平台。安全面新增推理時安全引導 (inference-time reasoning guidance)，即時繞開物理危險；同步釋出開源基準 ASIMOV-Jailbreak (數百則偽裝成正常請求的越獄提示、橫跨數十個場景)，Gemini 4 Argon 的越獄抵抗率達 99.5%，前代基線 Gemini Robotics ER 2 為 82%。研發由 Gemini 4 Argon 加速：以真實相機畫面生成數千種模擬練習與數位孿生，並從影片推測失敗原因、在模擬與真機上驗證改進。本次僅向合作夥伴推出 (Agile Robots、Apptronik、Boston Dynamics，另有 100 多位受信測試者)，無公開 API 與價格。
  * **解決痛點 / 推薦場景**：**解決了「機器人困在實驗室：換個擺法、換個物件就得重練；靈巧操作成功率低；安全只能靠事後圍欄，進不了真實產線」的痛點。** 舊方法：實驗室任務成功率高、上產線就崩，或只敢做固定節拍的單一動作；安全靠硬編碼規則，遇到沒見過的危險就失靈。甜點區：要把單調重複的分裝、取放交給人形機器人、讓技師專注複雜裝配的產線團隊，以及要在非結構化環境做精細操作 (用鑷子夾取、繫蝴蝶結、移液) 的具身智能團隊。不適合一般開發者現階段取用：模型不公開、無 API、無價格；96% 是概念驗證、不是量產承諾，剩餘 4% 的失誤在產線節拍下仍是待解問題 (DeepMind 主管 Kanishka Rao 親口稱追平人類可靠度是一段陡峭的路)。
  * **量化基準 (皆 DeepMind 官方自報，尚未有獨立複現；跨家數字宜打折看)**：200 多項任務 (用鑷子夾取食物、繫禮盒蝴蝶結、移液等)，成功率較前代基線高 30%–100% (依任務類型)、任務完成快 20%–30%。賓士概念驗證：Apollo 2 在匈牙利凱奇凱梅特與德國辛德爾芬根兩條產線上做汽車套件分裝，成功率 96%。推理時安全引導：障礙物周邊的安全任務完成率提升 33%、人員周邊提升 43%。ASIMOV-Jailbreak：Gemini 4 Argon 越獄抵抗率 99.5%，對照前代基線 Gemini Robotics ER 2 的 82%。
  * **資源**：[🌐 Google DeepMind 官方部落格 (Gemini Robotics 2.5: Accelerating Physical Intelligence)](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/) | [📰 Ars Technica 報導 (2026-11-10)](https://arstechnica.com/google/2026/11/deepmind-reveals-gemini-robotics-2-5-and-open-safety-benchmark-asimov-jailbreak/) | [📰 The Decoder 報導 (2026-11-10)](https://the-decoder.com/google-deepminds-gemini-robotics-2-5-scores-96-percent-sorting-metal-parts-in-a-mercedes-benz-assembly-pilot/) | [📝 發布整理 (MLQ.ai，含 ASIMOV-Jailbreak 授權說法)](https://mlq.ai/news/google-deepmind-releases-gemini-robotics-2-5-to-partners-and-an-open-asimov-jailbreak-robot-safety-benchmark/)
  * **查證狀態**：ASIMOV-Jailbreak 的 HF 上架名稱本次未以 API 直接查實，CC BY 4.0 授權說法來自 MLQ 次級整理，取用前請以 DeepMind 部落格連結為準。模型不公開、無 API、無價格，一般開發者目前無法取得；100 多位受信測試者為官方說法。所有數字皆為廠商自報，尚未有獨立評測。

* **[Scientific Agent Skills (K-Dense)](https://github.com/K-Dense-AI/scientific-agent-skills)** `[2026-10-14]` 🔥
  * **核心優勢**：**把通用 AI Agent 直接升級成「AI 科學家」：177 個經過 CI 測試的科學研究程序知識技能，全部 MIT 開源。** 每個技能是一個「程序知識」目錄：版本化、可讀的指令檔＋參考資料＋可執行腳本，Agent 只在任務需要時才載入。覆蓋生物資訊、化學資訊與藥物研發、臨床研究、材料科學、實驗室自動化等 20 個領域，對接 100+ 科學資料庫。遵循 open Agent Skills 標準，支援 Cursor、Claude Code、Codex、Google Antigravity、Pi，也可打包成 Agent Plugin。客觀指標：repo 抓取當日 49,462 star／4,427 fork，CI 對每個技能跑 skill tests＋security scan。
  * **解決痛點 / 推薦場景**：**完美解決了「通用模型給你能跑的程式碼，卻不保證分析方法在該領域站得住腳」的科學研究痛點。** 舊方法：Agent 自行寫的分析腳本選錯統計檢定、用錯識別碼命名空間、沒附必要免責聲明：看似能跑，實則同行一翻就倒。甜點區：生物資訊、基因組學、藥物虛擬篩選、質譜蛋白質體、臨床證據工作流：技能把「該領域認可的程序選擇」直接寫成可載入的知識。極度適合**做科學計算的個人研究者**（把 Claude Code／Cursor 變成會做 single-cell RNA-seq 或分子對接的助手）、**藥物研發團隊的自動化管線**，以及**需要可重現、可引用分析流程的實驗室**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/K-Dense-AI/scientific-agent-skills) | [📄 論文《Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents》(arXiv:2609.00065)](https://arxiv.org/abs/2609.00065)
`[AI科學家]` `[Agent技能]` `[科學計算]` `[藥物研發]` `[生物資訊]`

* **[[Huobao Drama]](https://github.com/chatfire-AI/huobao-drama)** `[2026-05]` 🔥
  * **核心優勢**：**打破傳統影視製作高牆，首款將「創意劇本➔分鏡➔音效➔成片」全流程打通的開源自動化短劇生產線！** 基於 Mastra AI 框架自主編排 5 大工程智能體（劇本改寫、角色場景提取、分鏡拆解、音色分配、提示詞生成），後端採用 Hono 與 Drizzle ORM，極速驅動 SQLite、Sharp 與 FFmpeg 進行視訊、音訊、字幕的單鏡高能合成與整集拼接。模型層採多廠商解耦設計，支援隨時切換 MiniMax、OpenAI、Gemini、火山等最新影音大模型，開創了「人還在，只是從拍一條變成調一條流水線」的工業化新範式。
  * **解決痛點 / 推薦場景**：完美攻克短劇小團隊與個人創作者在內容生產中「中間碎活無窮無盡、跨工具鏈協同成本極高」的焦慮死結。 繞開學術界過度糾結的「單鏡頭完美幾何檢索」，從產品通量出發，將「霸總出現 7 次自動合併人物卡」等實用去重做到極致。實測在 GitHub 狂攬 11.3k Stars 與 2.1k Forks，極度適合自媒體團隊進行**模板化劇情批量生產**、**低成本爆款素材矩陣測試**，或開發者直接打包成 **SaaS 影音短劇生成平台**進行商業變現。
  * **資源**：[🐙 GitHub](https://github.com/chatfire-AI/huobao-drama) | [📄 深度解讀](https://deepwiki.com/chatfire-AI/huobao-drama)

* **[Claude for Legal (Anthropic)](https://github.com/anthropics/claude-for-legal)** `[2026]` 🔥
  * **核心優勢**：**Anthropic 官方開源的法律業專屬 Agent 智慧體全家桶，無縫接入 20+ 專業系統的自動化法務大腦！** 採用高度模組化的設計，將法律實務精準拆解為 12 個垂直領域與 70+ 個專業 Agent（定時任務與技能）。最大亮點是內建強大的 MCP (Model Context Protocol) 連接器，能直接打通 iManage、Ironclad、DocuSign 等法務標準資料庫。開發者無需撰寫複雜程式碼，僅透過編輯 Markdown 與 JSON (`CLAUDE.md`) 即可零門檻定製團隊專屬的法務 Playbook。
  * **解決痛點 / 推薦場景**：**完美解決了傳統法務工作「繁瑣合約比對耗時」、「法規追蹤易漏」與「跨系統資料孤島」的三大致命痛點。** 系統能自動執行 NDA 風險分級、供應商合約紅線標註 (Redline) 以及 GDPR 隱私合規 (DSAR) 的標準回應。極度適合**大型律師事務所**、**跨國企業法務部門**建構專屬的 AI 法律工作流 (Workflow)，讓律師從重複性的審閱泥淖中徹底解放，專注於高階決策。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/anthropics/claude-for-legal)
  `[法務Agent]` `[MCP生態系]` `[工作流自動化]` `[Anthropic官方]`

* **[Remotion Skills (AI 代碼驅動影片框架)](https://github.com/remotion-dev/skills)** `[持續更新]` 🔥
  * **核心優勢**：**顛覆「黑盒文生影片」，用 AI 寫 React 程式碼來「精確渲染」影片的工程化革命！** 建立在知名的 React 影片框架 Remotion 之上，將影片視為「隨時間變化的 UI」。它內建專為大模型設計的動畫模式庫與 MCP 協議，讓 AI 代理能直接聽懂自然語言指令（如：做一個 30 秒科技風產品介紹），並自動輸出 100% 確定性、可編輯、支援版本控制的 TypeScript/React 影片代碼。
  * **解決痛點 / 推薦場景**：**完美解決了主流生成式 AI 影片無法精確控制排版、無法修改錯字，以及傳統圖形化剪輯軟體無法自動化批量生產的痛點。** 告別手動拖曳時間軸，極度適合企業開發者打造**自動化 RPA 影片生產工廠 (如每日新聞摘要、電商財報可視化)**、**社群媒體短影音批量生成**，是將影片製作從「手工藝」升級為「軟體工程」的開源首選。
  * **資源**：[🐙 Remotion 主專案](https://github.com/remotion-dev/remotion) | [🐙 Remotion Skills (AI技能包)](https://github.com/remotion-dev/skills)
`[程式碼生影片]` `[Agent原生支援]` `[零誤差渲染]` `[自動化剪輯工廠]`

* **[OpenMontage (代理式 AI 影片全自動生產系統)](https://github.com/calesthio/OpenMontage)** `[持續更新]` 🔥
  * **核心優勢**：**號稱全球首款開源的「代理式影片製作系統 (Agentic Video Production)」，將影片剪輯從「手工藝」徹底升級為「軟體工程」！** 顛覆傳統 AI 生成影片需反覆人工微調的碎裂流程。它放棄了死板的 Python 狀態機，首創「Agent-First」架構，利用 YAML 定義管線與 Markdown 撰寫高達 500+ 個智能體操作技能 (Skills)。開發者只需在 Claude Code 或 Cursor 中輸入一句自然語言指令，系統便能自主完成調研、寫稿、呼叫生成 API (如 Kling/FLUX)、配樂及字幕合成。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 AI 影片製作中「工具過於碎片化」以及「缺乏敘事邏輯與時間軸管理」的致命痛點。** 內建 12 條實戰級生產流水線（涵蓋動畫解說、虛擬主播、播客轉影片、多語言本地化等），且具備斷點續傳 (Checkpoint) 與審批閘門機制。極度適合**自媒體與內容創作者**以極低成本（實測 60 秒高畫質短片僅需 $1.33）打造**全自動化短影音工廠**，也是企業與研發團隊研究複雜 Agent 工作流編排的頂級開源教材。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/calesthio/OpenMontage) | [🌐 官方網站與 DEMO](https://openmontage.dev) | [📝 AISignal 深度架構分析](https://www.aisignal.dev/analysis/calesthio-openmontage)
  `[Agentic Video]` `[自動化剪輯工廠]` `[Markdown技能驅動]` `[全自動生產線]`

* **[HyperFrames (HeyGen 代碼驅動影片渲染框架)](https://github.com/heygen-com/hyperframes)** `[2026-05]` 🔥
  * **核心優勢**：**顛覆「提示詞生影片」的盲盒模式，讓 AI Agent 透過編寫 HTML/CSS 來「精準剪輯」影片的工業級神作！** 由全球知名 AI 視覺公司 HeyGen 開源。它徹底拋棄了傳統的圖形化剪輯軟體，底層結合 Node.js、Puppeteer 與 FFmpeg，實現了「Write HTML, Render Video」的新範式。最驚豔的是，它原生內建了專為 Claude、Cursor 等 AI 代理設計的技能包，讓 AI 能直接理解並輸出結構化代碼，達成 100% 確定性、零誤差的影片渲染。
  * **解決痛點 / 推薦場景**：**完美解決了傳統生成式 AI 影片「難以精確控制轉場與排版」、「無法保證每次輸出一致」以及「難以大規模批量自動化生產」的致命痛點。** 支援 WebGL Shader 轉場特效、導入 CSV 數據自動生成動態圖表，甚至能輸入 URL 將整個網頁轉化為影片演示。極度適合**自媒體團隊打造自動化短影音流水線工廠 (RPA)**、**企業批量生產數據可視化報表影片**，以及開發者建構**端到端的全自動影片製作智能體 (Video Agent)**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/heygen-com/hyperframes) | [📝 官方介紹與實作案例](https://github.com/heygen-com/hyperframes%3Ftab%3Dreadme-ov-file%23examples)
  `[代碼驅動影片]` `[Agent原生支援]` `[自動化剪輯工廠]` `[HeyGen開源]`

### 🏢 企業落地案例 (Enterprise Deployment Cases)

* **[Anglian Water × Aiimi（英國水務 AI 加速器公布早期成果：控制室每人每天省約兩小時、污染事件一件大幅緩解、一件降到零衝擊）](https://itbrief.co.uk/story/anglian-water-ai-tools-cut-handover-time-pollution)** `[2026-11-24]` 🔥 `[企業落地]` `[水務]` `[控制室]` `[已上線]` `[污染防治]`
  * **核心優勢**：**不是試點簡報、是已經在控制室日常運作的工具：英國水務公司 Anglian Water 與 Aiimi 的 AI Accelerator 計畫公布早期成果，情境感知儀表板把即時營運數據整理成換班交接可用的資訊，控制室人員每人每天省約兩小時；另一支污染事件助理能在數秒內從數十萬筆歷史事件找出可能根因、過去的緩解做法與懂相關業務的人員，上線頭兩個月就大幅緩解一起潛在污染事件、另一件降到零環境衝擊。** 工具至今已使用數千次，計畫已找出 50 多個潛在 AI 用例；儀表板已作微服務供其他部門使用，不只留在一個團隊。開發流程內建安全、資料保護、模型風險管理與可解釋性，工具先在受控條件下測試再擴大部署；微軟英國提供生產指導與員工訓練補助。
  * **解決痛點 / 推薦場景**：**解決了「公用事業想上 AI、卡在監管與環境責任：控制室換班要靠人工拼湊零散數據、污染事件發生時要從海量歷史紀錄裡翻找對策，慢一步就是環境衝擊與監管壓力」的落地痛點。** 舊方法：通用大模型直接上線、水務場景對不上，或試點做在沙箱、上線遙遙無期。甜點區：公用事業與基礎設施業想看「窄而深的任務型 AI」怎麼落地：不追求通用大模型，而是針對換班交接、污染應處這種具體任務做專用工具。監管背景：英國水務正處 AMP8 監管期，環境表現與生產力壓力同步升高；Anglian Water 與 Aiimi 為多年合作關係，另有數百萬英鎊、最長八年的技術協議。
  * **量化基準 (皆 IT Brief 具名報導引述 Anglian Water 與 Aiimi 官方自報，未經獨立稽核)**：控制室儀表板每人每天省約兩小時；上線頭兩個月：一起潛在污染事件大幅緩解、一件降到零環境衝擊；工具使用數千次；已識別 50 多個潛在用例。未公布的數字：節省金額、合規分數的具體變化，皆未公布，不編造。部署範圍：控制室情境感知儀表板（已作微服務供其他部門使用）加污染事件助理；工具先在受控條件下測試再擴大部署。
  * **資源**：[📰 IT Brief 報導 (Anglian Water AI tools cut handover time & pollution，2026-11-24)](https://itbrief.co.uk/story/anglian-water-ai-tools-cut-handover-time-pollution)
  * **查證狀態**：來源說明：本條目以 IT Brief 具名記者報導為主要來源，數字為 Anglian Water 與 Aiimi 官方自報、未經第三方核實；供應商 Aiimi 為合作方，微軟英國提供生產指導。

* **[Hitachi Digital × 匿名房地產企業 (Agentic AI 擴至 10 個以上產品團隊：發版從每季一次變成雙週一次、交付人力省約 41%、20 多種語言同步出貨)](https://www.hitachidigital.com/insights/client-stories/ai-governance-release-cadence-enterprise-scale/)** `[2026-11-25]` `[企業落地]` `[Agentic AI]` `[房地產]` `[已上線]` `[發版加速]`
  * **核心優勢**：**不是單一團隊試點，是整套工程模式換掉：一家未具名的房地產企業與 Hitachi Digital 合作，把各自為政的 AI 導入收斂成跨 10 個以上產品團隊的共享工程模式：同一份規格驅動需求、程式生成與測試，發版前先過自動化檢查加人工核准，並定期量測 AI 採用率與影響。** 成果是發版節奏從每季一次 (每年 4 次) 加速到雙週一次 (每年 26 次)，交付人力省約 41%，在地化從最多落後一年變成每次發版同步出 20 多種語言，共享做法在 10 個以上團隊的日常採用率達 96% 至 98%，UI 測試自癒成功率 86%。
  * **解決痛點 / 推薦場景**：**解決了「AI 導入愈鋪愈散：各團隊自己試、沒有共同治理與驗證標準，發版慢、非英語市場永遠落後一年」的落地痛點。** 舊方法：只加人手擴產能，成本上升、瓶頸不動；或各團隊各玩各的 AI 工具，出事沒人說得清。甜點區：產品線多、市場多、發版節奏被拖住的企業，想看 agentic AI 怎麼從單點試點變成全公司共用的交付模式。另一個可複製的點：從願景到可用的 agentic 原型只要三週，先做出來再決定要不要擴大，比先寫半年規格書便宜。
  * **落地企業與範圍**：房地產企業 (Hitachi Digital 客戶故事未公開客戶名稱)，全球產品組合、10 個以上產品團隊；共享工程模式已在日常工作中採用。**量化成效 (皆 Hitachi Digital 官方自報，未經獨立稽核)**：發版從每年 4 次增至 26 次 (增幅約 550%)；交付人力省約 41%；每次發版同步出貨 20 多種語言 (舊模式非英語市場最多落後一年)；單一團隊每年省約 33 萬美元運行成本；UI 測試自癒成功率 86%。未公布的數字：整體節省金額、營收影響，皆未公布，不編造。
  * **資源**：[📰 Hitachi Digital 客戶故事 (2026-11-25)](https://www.hitachidigital.com/insights/client-stories/ai-governance-release-cadence-enterprise-scale/)
  * **查證狀態**：來源說明：本條目以 Hitachi Digital 官方客戶故事為主要來源，客戶名稱未公開，數字為供應商自報、未經第三方核實。

<a id="upd-nokia-ai-ran"></a>
* **[Nokia × NVIDIA × T-Mobile AI-RAN (洛杉磯體育場實地試點：同一張商用 5G 網路同時跑通訊與 Physical AI，機器人回應快近一倍)](https://www.globenewswire.com/news-release/2026/12/01/3412670/0/en/nokia-and-nvidia-validate-ai-ran-for-real-world-physical-ai-applications-with-t-mobile.html)** `[2026-12-01]` `[企業落地]` `[AI-RAN]` `[Physical AI]` `[邊緣運算]` `[試點]` `[5G]`
  * **核心優勢**：**Nokia、NVIDIA 與 T-Mobile 在 12 月 1 日公布 AI-RAN 里程碑：從商用網路上的第一通 AI-RAN 通話，推進到在洛杉磯 AEG Dignity Health 體育場的同一張 T-Mobile 商用網路上跑真實 Physical AI 應用，通訊與 AI 工作負載共用同一套加速運算基礎設施。** 場內兩個應用已在跑：Vaidio Vision AI 看即時攝影機畫面、算停車位占用與車流、安全警示與自然語言影片搜尋，資料留在場館內、不做人臉辨識；Serve Robotics 的互動機器人在場邊跟球迷聊天、玩運動 trivia，感知模型（NVIDIA Cosmos 3 Nano）直接跑在場館邊緣的 AI-RAN 上。Serve 實測：同一顆 GPU 上，Cosmos 3 Nano 在 AI-RAN 回傳視覺感知只要 276 毫秒，雲端資料中心要 502 毫秒，快了將近一倍。
  * **解決痛點 / 推薦場景**：**解決了「電信網路只會傳資料、AI 應用各要各的基礎設施」的落地痛點。** 舊方法：每個 AI 應用各建一套邊緣系統，場館、工廠、園區重複投資；或把感知送上雲端，延遲與頻寬先卡住。甜點區：電信商與場館、園區營運方想看同一張網路能不能同時接通訊與 AI 工作負載；想把機器人、影像分析這類延遲敏感應用搬到場館邊緣的團隊。誠實講定位：這是一座場館的實地試點，不是全網商用；除延遲外未公布其他量化成效（停車營運改善未給數字），商業模式與擴大部署的證據尚未看到。
  * **落地企業與範圍**：Nokia（AI-native anyRAN 軟體）、NVIDIA（Aerial RAN Computer、Metropolis、VSS Blueprint、Cosmos Reason）、T-Mobile（商用網路）、Serve Robotics（互動機器人）、Vaidio（影像 AI）、AEG（場館營運）；洛杉磯 Dignity Health 體育場（LA Galaxy 主場）實地試點，兩個應用上線。**量化成效（皆廠商官方公布，未經獨立稽核）**：Serve 實測 Cosmos 3 Nano 視覺感知延遲 276 毫秒（AI-RAN 邊緣）對 502 毫秒（雲端資料中心同一 GPU），快近一倍。未公布的數字：停車營運改善幅度、部署成本、定價模式、後續擴大規模，皆未公布，不編造。
  * **資源**：[📰 Nokia 官方新聞稿 (GlobeNewswire，2026-12-01)](https://www.globenewswire.com/news-release/2026/12/01/3412670/0/en/nokia-and-nvidia-validate-ai-ran-for-real-world-physical-ai-applications-with-t-mobile.html) | [📰 Serve Robotics 新聞稿 (276 毫秒對 502 毫秒實測)](https://finviz.com/news/428218/serve-robotics-nvidia-t-mobile-and-nokia-demonstrate-real-time-conversational-ai-in-5g-ai-ran-field-trial)
  * **查證狀態**：來源說明：本條目以 Nokia 官方新聞稿為主要來源，Serve Robotics 新聞稿交叉核對延遲數字；276 毫秒對 502 毫秒為 Serve 自家實測。定位：場館實地試點（field trial），非全網商用；商業案例尚未驗證。
---


---

## Tools
**🛠️ 開發工具 (Tools & Protocols)**

標準化開發工具鏈能解決 80% 的模型部署相容性問題。 導入 vLLM 或 Ollama 等引擎，可將 API 響應時間從 2000ms 壓縮至 300ms 以下，並節省 50% 記憶體開銷。統一協議能無縫介接上層 Agent，實現底層模型熱抽換。

### 🔍 RAG 檢索增強生成：從入門到次世代架構 (Retrieval-Augmented Generation)

本節內容已整併至 [RAG 完整指南](https://deep-learning-101.github.io/RAG)：該頁涵蓋 Chunking、混合檢索、Rerank、無向量視覺檢索與企業權限控管的完整實作與選型。本頁不再重複維護 RAG 條目，避免兩處內容不一致；RAG 相關更新請見該頁。

### 🔌 MCP 協議生態與實戰工具 (Model Context Protocol)

MCP (Model Context Protocol) 是賦予大語言模型「使用外部工具」與「讀取本地端資料」的關鍵標準協議。以下精選 2025 下半年最具代表性的 MCP 伺服器建置框架與應用模組，幫助開發者快速打通 AI 與外部系統的任督二脈：

* **[Auto Ontology (NVIDIA)](https://github.com/NVIDIA/auto-ontology)** `[2026-10]` 🔥 `[企業語義層]` `[Ontology]` `[Text-to-SQL]` `[MCP工具]` `[NVIDIA NIM]` `[Apache 2.0]`
  * **核心優勢**：**Agent 查企業數據最怕的不是慢，是算錯：先給它一層認證過的業務定義，再讓它寫 SQL。** NVIDIA 開源（GTC Berlin 隨 Agent Knowledge Foundation 公開），把資料庫中繼資料編譯成本體：業務術語對應到物理欄位、指標用經審核的 SQL 表達式（SQL attributes）固定算法、表間關聯（含橋接表）先解析好。語義編譯流水線逐表讀 schema、欄位剖析與資料樣本，由模型生成術語、描述與推斷關聯，存入 Postgres 加 pgvector 供檢索；人在 Web UI 裡審核、修改、認證後才算數。問答時先檢索相關術語與候選、再由 LLM 合成 SQL、校驗過濾值並自動修復才執行，每個答案都附實際執行的 SQL 與推理步驟可供核對；本體覆蓋不了的問題，先用 check_answerable 擋下要求澄清，而不是自信地編一個數字。已有語義模型的企業可透過 Apache Ossie YAML 匯入匯出接續使用，定位是補充而非取代。
  * **解決痛點 / 推薦場景**：**把 schema 整包塞進 context window，模型只能靠欄位名猜口徑：同名指標不同算法、一對多關聯把總額放大、比值該用總量之比還是逐行平均，全靠運氣。** 透過 MCP（9 個唯讀工具：check_readiness、search_terms、check_answerable、ask_question 等，按登入使用者權限執行）、CLI 與 REST API 供任何 Agent 框架取用；支援 10 個資料引擎（PostgreSQL、MySQL、Databricks、Snowflake、ClickHouse、Trino、Kyuubi、HeavyDB、DuckDB、SQLite），四個模型角色（推理／非推理／嵌入／重排）預設走 NVIDIA NIM、可用環境變數換自架或 OpenAI 相容端點，Docker Compose 或 Helm 部署。極度適合**企業 BI 問答與 Text-to-SQL 落地**、**指標口徑治理**、**給 Agent 平台補一層可稽核的數據上下文**。⚠️ 上線前必看三件事：未設定 Vault 時，透過 UI 新增的資料庫憑據（含密碼）是未加密存進 Postgres 的（官方文件原文），Vault 設定不完整還會自動退回明文；FastAPI 後端信任前端轉發的身份頭，3001/3002 埠絕不可直接對外、用戶端只能走 Next.js 閘道；語義編譯會讀取資料樣本並送進你配置的推論端點，接入生產庫前要先過資料治理審查。另注意：自動生成的定義只是草稿，SQL 執行成功不等於口徑正確，認證責任在團隊；官方評測 repo（BIRD 等四個基準）只有 harness、尚未公布任何準確率成績，效果要自己驗；預測類問題若啟用 KumoRFM 會把連接的表格上傳到其託管服務（預設上限 20 表）。
  * **資源**：[🐙 GitHub](https://github.com/NVIDIA/auto-ontology) | [📊 評測 Repo](https://github.com/NVIDIA/auto-ontology-eval) | [🔌 MCP 文件](https://github.com/NVIDIA/auto-ontology/blob/main/docs/mcp.md) | [🔐 連線與憑據文件](https://github.com/NVIDIA/auto-ontology/blob/main/docs/connections.md)


#### 1. 基礎設施與伺服器快速建置 (Infrastructure & Server Setup)
解決傳統手動編寫 MCP 伺服器耗時、繁瑣的痛點，實現快速封裝與部署。

* **[playwright-mcp](https://github.com/microsoft/playwright-mcp)** `[2025-03-14]`
  * **核心優勢**：微軟開源的 AI 網頁自動化神器！結合強大且穩定的 Playwright 引擎，讓你的 AI Agent 透過 MCP 具備模擬人類點擊、滾動瀏覽器，以及抓取動態網頁資料的能力。[📝 知乎解讀](https://zhuanlan.zhihu.com/p/30178146112)

#### 3. 開發者工具與程式碼理解 (Developer Tools & Codebase)
讓 AI 成為你的最強 Code Reviewer，直接對接龐大的專案架構。

### 🖱️ 深度聚焦：Browser-use 生態系與實戰路徑 (Browser Automation & Manus Alternatives)

從 2025 到 2026 年，AI Agent 正式從「純文本對話」進化為「代替人類操作電腦 (Actionable AI)」。以下精選目前最強大的開源瀏覽器自動化與 RPA (機器人流程自動化) 框架，它們是商用工具（如 Manus）的最佳免費平替方案：

| 框架/工具名稱 | 開發團隊/生態 | 💡 解決什麼痛點？ (核心優勢) | 🚀 推薦適用場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **OpenClaw** | 🌐 **開源社群** | **跑在本地的 AI 助手**。強調在地端環境運行，保障隱私與資料安全。 | 本地端資料處理、隱私優先企業<br>`[本地部署]` `[隱私安全]` |
| **Browser-use** | 🌐 **國際開源社群** | **讓 AI 像人一樣上網**。支援錄製工作流，一次錄製永久自動操作網頁。 | 網頁自動化測試、動態網頁爬蟲<br>`[瀏覽器自動化]` `[可錄製]` |
| **Gemini Computer Use** | 🇺🇸 **Google** | **直接操控作業系統**。Google 官方推出的代理工具，讓 AI 能直接理解並操作你的電腦介面。 | 跨 APP 自動化操作、系統級 RPA<br>`[Google生態]` `[系統控制]` |
| **OmniParser** | 🇺🇸 **Microsoft** | **精準解析 UI 元素**。微軟開源的強大視覺智能體，能看懂手機與電腦畫面的按鈕與架構。 | UI 自動化測試、多模態輸入<br>`[微軟開源]` `[UI解析]` |
| **OpenManus / suna** | 🇨🇳/🌐 **開源社群** | **Manus 的開源平替**。解決商用 Agent 昂貴的問題，提供高度相似的任務執行能力。 | 個人開發者、快速概念驗證<br>`[Manus平替]` `[低成本]` |

---

#### 🔍 深度聚焦：Browser-use 生態系與實戰路徑
在上述框架中，**Browser-use** 因其極高的開源活躍度，已發展出完整的工具鏈。如果您想讓 AI 幫您自動訂票、抓取動態網頁資料或執行重複性任務，請參考以下學習路徑：

* **核心底層與原理解析**
  * **[Browser-use 官方 GitHub](https://github.com/browser-use/browser-use)**：專案核心庫。
  * **[原理解析：讓 AI 像人類一樣使用瀏覽器](https://zhuanlan.zhihu.com/p/20038156945)** `[2025-01-23]`：初學者必讀！深入了解其底層邏輯與 DOM 樹解析技術。

* **零程式碼 / 視覺化操作 (WebUI)**
  * *痛點：不想寫複雜的 Python 腳本來啟動 Agent？*
### 🕵️‍♂️ 深度研究 (Deep Research) 與多智能體工作流

面對海量文獻與複雜專案，傳統的單一 AI 已經不夠用。以下精選 2025-2026 年最強大的深度研究與多智能體編排框架，幫助企業與學術界打造自動化的「研究大腦」：

| 框架/工具名稱 | 開發團隊/生態 | 💡 解決什麼痛點？ (核心優勢) | 🚀 推薦適用場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **Tongyi DeepResearch** | 🇨🇳 **阿里巴巴** | **開源版深度研究霸主**。通義團隊全面開源，標榜其長文本檢索與邏輯梳理效能超越 OpenAI 的閉源研究框架。 | 學術文獻統整、深度產業報告生成<br>`[大廠開源]` `[深度研究]` |
| **Agno** | 🌐 **開源社群** | **高效能 Multi-agent 協作**。專注於多個 AI 智能體之間的底層協作、任務分發與記憶體共享。 | 複雜專案拆解、軟體開發協作<br>`[多智能體]` `[高效能]` |
| **FlowGram** | 🇨🇳 **字節跳動** | **Coze 核心引擎開源**。提供強大且直覺的視覺化工作流引擎，適合構建具備複雜條件分支的邏輯鏈。 | 企業級 AI 服務編排、Chatbot 後台<br>`[工作流引擎]` `[可視化]` |
| **AutoAgent** | 🇭🇰 **香港大學** | **學術界最強大腦**。由港大團隊打造的開源 Deep Research 工具，具備深厚的學術底蘊與嚴謹的文獻引用機制。 | 大學研究室、論文自動化分析<br>`[學術開源]` `[文獻分析]` |

---

### 📊 AI 簡報生成神器 (AI PPT & Slides Automation)

傳統的 PPT 製作耗時且高度依賴排版技巧。隨著生成式 AI 的進步，AI 簡報工具已從初期的「生硬套用模板」，進化到「無模板自由生成」與「像素級逆向還原」。以下為目前 GitHub 上最受關注的開源解決方案：

#### 1. 學術前沿與無模板自由生成 (Advanced & Template-Free)
解決傳統 AI 簡報工具「排版死板、只能套模板」的致命痛點，真正實現高度自由的內容渲染。

* **[PPTAgent V2](https://github.com/icip-cas/PPTAgent)** `[2026-03-03]` 🔥
  * **核心優勢**：中科院團隊重磅升級！徹底打破傳統套模板的限制，實現**無模板自由生成**。內建的 DeepPresenter 模組刷新了產業榜單，支援渲染後即時糾錯與修改程式碼，是將長篇論文轉化為高品質 PPT 的學術級首選。[📝 公眾號推薦](https://mp.weixin.qq.com/s/2AEZpsC4wphAcpp5LtGqnw) | [📝 知乎原理解讀](https://zhuanlan.zhihu.com/p/18105237248)
* **[PaperBanana](https://dwzhu-pku.github.io/PaperBanana/)** `[2026-02-24]`：基於「參考驅動 + 多智能體合作」的 AI 簡報生成器。它不直接生圖，而是先理解、規劃、美化，最後迭代優化出高品質 PPT。[📄 論文](https://arxiv.org/pdf/2601.23265)  
* **[Edit-Banana](https://github.com/BIT-DataLab/Edit-Banana)** `[2026-02-23]`
  * **核心優勢**：北理工與亞利桑那大學聯手打造。具備極強的「像素級逆向還原能力」，不盲目生圖，而是理解、規劃再優化，成功打通 AIGC 繪圖與簡報排版落地的最後一哩路。

#### 2. 快速生成與本地部署方案 (Local Deployment & Quick Gen)
適合企業內部使用，解決雲端生成可能帶來的商業機密外洩風險，或追求極致的生成速度。

* **[LangChat Slides](https://github.com/langchat/langchat-slides)** `[2026-01-04]`
  * **核心優勢**：提供流暢的生成式 AI 互動體驗與現代化介面。[🌐 線上 DEMO](https://slides.langchat.cn/) | [📝 掘金深度解讀](https://juejin.cn/post/7591861857465778214)
### 🌍 知識管理革命：NotebookLM 開源平替生態

Google 的 NotebookLM 改變了我們與長篇文獻互動的方式，但「資料上雲」的資安疑慮也讓許多企業卻步。以下精選 GitHub 上最受矚目的 NotebookLM 開源替代方案，讓您在保障資料隱私的前提下，打造專屬的第二大腦：

#### 📊 核心解決方案比較表

| 專案名稱 | 核心定位 | 💡 解決什麼痛點？ (核心優勢) | 🚀 推薦適用場景 & 規格標籤 |  
| :--- | :--- | :--- | :--- |  
| **Open NoteBook** | 企業私有化 | **隱私優先的知識庫**。完美復刻對話體驗，支援完全本地化部署，機密文件絕不外流。 | 企業內部文件庫、離線筆記本<br>`[本地部署]` `[重視隱私]` |  
| **PageLM** | 學習與培訓 | **互動式學習神器**。把學習材料丟進去，自動提煉並生成互動式學習內容。 | 教育培訓、長篇報告快速消化<br>`[互動學習]` `[文件分析]` |  
| **notebooklm-py** | 開發者自動化 | **終端機知識管線**。支援命令列操作，讓工程師能用語法批次處理海量文件。 | 批次資料處理、CLI 愛好者<br>`[命令列工具]` `[自動化管線]` |  
| **Auto-Slides** | 語音播客生成 | **讓論文開口說話**。復刻 "Audio Overview" 殺手級功能，生成雙人對談的解說音訊。 | 學術論文導讀、語音知識吸收<br>`[Audio Overview]` `[語音生成]` |  

#### 📂 專案下載與部署資源
* **[notebooklm-py](https://github.com/teng-lin/notebooklm-py)** `[2026-01-20]`：將 NotebookLM 完整接入命令列環境，讓 AI 知識處理邁入自動化新紀元。[📝 公眾號推薦](https://mp.weixin.qq.com/s/rATp6AhcQOzFe4t2QnA07w)
* **[Notex](https://github.com/smallnest/notex)** `[2026-01-04]`：一個輕量、開箱即用的 NotebookLM 替代方案實作。[🌐 線上 DEMO](https://notex.rpcx.io/) | [📝 公眾號推薦](https://mp.weixin.qq.com/s/65epWwIC7Lqalwh-WuoP3Q)
### 🧹 資料前處理與 AI 爬蟲神器 (Data Parsing & Web Scraping)
*「垃圾進，垃圾出 (Garbage In, Garbage Out)」。* 在建構 RAG 或微調模型之前，如何將混亂的網頁與 PDF 轉換為 AI 讀得懂的乾淨格式，是決定系統成敗的關鍵。

#### 1. 網頁爬蟲與資訊擷取 (Web Scraping)
* **[Crawl4AI](https://zread.ai/unclecode/crawl4ai)** `[2025-11-26]`
  * **核心優勢**：對 LLM 最友善的網頁爬蟲工具。能一鍵將網頁內容轉化為乾淨、適合大模型處理的 Markdown 格式，是構建 RAG 與智能代理資料管道的必備神器。[📝 公眾號解讀](https://mp.weixin.qq.com/s/5cNfBbKOHHjGin5I7XYlpw)
* **[Logics-Parsing-Omni (阿里通義)](https://github.com/alibaba/Logics-Parsing/tree/main/Logics-Parsing-Omni)** `[2026-03-12]` 🔥
  * **核心優勢**：阿里最新釋出的「全模態 (Omni)」終極解析框架！打破傳統 OCR 的極限，採用單一模型端對端 (End-to-End) 架構，能將極度複雜的排版、數學公式、甚至是化學結構式 (SMILES)，精準轉化為帶有邏輯標籤的乾淨 HTML。
  * **解決痛點**：解決傳統 RAG 系統前處理需要串接多個模型的「碎片化」痛點。主打「證據錨定 (Evidence anchoring)」，確保解析出來的結構化知識 100% 溯源，是目前企業對付複雜 STEM (理工科) 文件的最強清洗機。
* **[markitdown](https://github.com/microsoft/markitdown)** `[2024-12-15]`：微軟官方開源的轉換神器，能將各種檔案格式（PDF, Word, Excel）轉化為乾淨的 Markdown。
* **[OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)** `[2025-03-25]`：為掃描版 PDF 加上可搜尋的文字層，老牌且強大的 OCR 解決方案。

---

### 🔧 開發者與個人資訊自動化 (Personal Automation & Dev Tools)
解救你的知識焦慮！這些工具能幫你將四散的資訊聚合，並透過 LLM 轉化為個人生產力。

### 🎨 視覺化畫布與 AI 創作引擎 (Visual Canvas & Creation)
打破傳統 ChatGPT「單線對話框 (Chat UI)」的限制，提供全局鳥瞰的空間思維，適合複雜企劃與長篇寫作。

* **[Refly (畫布式 AI 創作引擎)](https://github.com/refly-ai/refly)** `[持續更新]`
  * **核心優勢**：一款極具創新力的「無限畫布式 (Canvas)」開源 AI 原生創作引擎。內建整合 13+ 主流大語言模型，提供類似 Miro 結合 Notion AI 的白板工作流。
  * **解決痛點**：解決使用 AI 進行深度寫作或腦力激盪時「上下文容易丟失、邏輯難以串聯」的痛點。開發者與創作者可以在畫布上自由展開節點、對比多個模型的生成結果，是個人與團隊進行複雜 AI 內容協作的完美開源平替方案。[📖 官方中文文檔](https://docs.refly.ai/zh)

### 🖥️ 本地推論引擎 (Local Inference Engines)

在地端跑開源權重模型，推論引擎決定了同一張卡能跑多大的模型、回應有多快、以及開發者升級依賴時會不會被 breaking change 打破。llama.cpp 是這個領域事實上的標準：Ollama、LM Studio 與一眾本地 AI 產品底層都靠它；2026 年 11 月 13 日它發出第一個 1.0 穩定版。

* **[llama.cpp v1.0.0 (本地 AI 推論引擎首個穩定版：公開 C API 定版、FP8 KV 快取、MoE 專家快取)](https://github.com/ggml-org/llama.cpp)** `[2026-11-13]` 🔥 `[本地推論]` `[開源框架]` `[語義化版本]` `[MIT]`
  * **核心優勢**：**跑本地模型第一次有「升級不會悄悄打破程式」的正式承諾：libllama 與 libggml 雙雙進入 1.0.0，往後公開 C API 的破壞性變更只會隨主版本號出現。** 3 年半以來專案一直以 commit 編號 (b1234 之類) 發版，下游應用只能憑感覺升級；1.0.0 同時清掉 35 個已棄用函式、把 NextN 推測解碼 API 扶正進主標頭檔 llama.h。功能面同步加強：OCP FP8 KV 快取 (f8_e4m3，省長上下文記憶體)、主機記憶體 MoE 專家快取 (可設 CPU 分擔比例)、外部 PLE shard 載入；新支援 Kimi-K3.1-Pro、Ripple-65B-Preview、xing4_0 三種文字架構、drama-3 語音合成、MageVL-Cowork 與 Kimi-K3.1 視覺；llama-server 補上 SSRF、CORS、DNS rebinding 防護與 MCP 工具取消，並新增 OpenAI 相容的 /v1/audio/speech 端點；網頁介面重做 (聊天群組加 Markdown 編輯器)。專案支援 150 種以上架構變體，發行管道涵蓋預編譯檔、Docker、Debian、Homebrew、conda-forge、MacPorts、Winget 與 XCFramework。
  * **解決痛點 / 推薦場景**：**完美解決了「本地 AI 產品不敢升級依賴」的痛點。** 舊方法：llama.cpp 只有 commit 號、沒有版本語義，升級可能在任何一次拉取後打破編譯，下游只能釘死舊版、錯過新模型支援與安全性修復。甜點區：以 llama.cpp 為底層的產品與工具開發者 (Ollama、LM Studio 及各類本地 Copilot)、在地端跑 Kimi-K3.1-Pro 或 Ripple 等新架構的研究者、需要 FP8 KV 快取壓長上下文記憶體的部署。先提醒：1.0.0 本身就是一次 breaking cleanup (刪 35 個舊函式)，升級前先對照移除清單，不是無痛直升。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/ggml-org/llama.cpp) | [📝 HF 官方部落格](https://huggingface.co/blog/ggml-org/llama-cpp-v1) | [📄 v1.0.0 發布頁](https://github.com/ggml-org/llama.cpp/releases/tag/v1.0.0)
  * **查證狀態**：GitHub 實查 135,092 stars、25,626 forks (2026-11-15)，MIT 授權；專案現由 Hugging Face 的 ggml-org 團隊維護。

---

### ⚡ 推論加速與投機解碼 (Inference Acceleration & Speculative Decoding)

* **[DFly2 (騰訊混元：借目標模型稀疏 KV 快取的投機解碼草稿模型、0.85B、長上下文解碼最高 4.2 倍)](https://arxiv.org/abs/2611.34776)** `[2026-11-26]` `[開源權重]` `[投機解碼]` `[推論加速]` `[稀疏注意力]` `[Apache 2.0]` `[長上下文]`
  * **核心優勢**：**騰訊混元 AI Infra 團隊開源的投機解碼草稿模型 DFly2，專為原生稀疏注意力大模型設計：只有 0.85B 參數，不建自己的 KV 快取，直接共用目標模型已算好的稀疏 KV 快取與注意力索引選擇，每個草稿 token 最多只看約 2,000 個位置，上下文再長注意力成本也不膨脹，連預填步驟都省掉。** 做法是 KV Share 加 Index Share：三層 MoE 草稿層各自配對目標模型的一層稀疏注意力層，沿用該層已選定的位置；預填到解碼的轉移只多傳一個末層隱藏狀態。官方數字：通用任務平均每步接受 3.96 個 token，勝過 DSpark 的 3.81 與 DFlash 的 3.58；長上下文與 Agent 任務為 4.11，對照 DSpark 3.20、DFlash 3.16；DeepSeek-V4.1-Flash 上長上下文解碼快 2.87 倍、端到端快 2.11 倍，Agent 任務解碼快 3.10 倍、端到端快 1.50 倍，生成速度峰值最高 4.2 倍。隨附 Hy4 Flash、DeepSeek-V4.1-Flash、GLM-5.3-Flash 三款目標模型的草稿權重，訓練程式碼併入 AngelSpec 框架。
  * **解決痛點 / 推薦場景**：**解決了「稀疏注意力模型省了記憶體、推論加速卻跟不上：傳統草稿模型要自建 KV 快取，長上下文下快取與預填成本把加速吃掉」的痛點。** 舊方法：投機解碼的草稿模型各自維護 KV 快取，百萬上下文場景下快取記憶體與預填延遲隨長度膨脹，加速效益打折。甜點區：正在用 Hy4 Flash、DeepSeek-V4.1-Flash 或 GLM-5.3-Flash 跑長上下文與 Agent 任務的部署團隊，想在不改輸出內容的前提下壓解碼延遲；以及想自己為稀疏模型訓草稿模型的研究者，AngelSpec 提供混合線上線下訓練模式與 DFly-OPD 輕量線上蒸餾。提醒：4.2 倍是生成速度峰值，端到端加速明顯較低，評估請以端到端數字為準；vLLM 的 DFly2 支援仍在進行中，SGLang 已有 DFLY 演算法。
  * **量化基準 (皆騰訊官方公布，尚未獨立複現；跨家數字宜打折看)**：平均接受長度 (貪心解碼、併發為一)：通用任務 (GSM8K、MATH-500、AIME25、MBPP、HumanEval、LiveCodeBench、MT-Bench) 3.96，對照 DSpark 3.81、DFlash 3.58；長上下文與 Agent 任務 4.11，對照 DSpark 3.20、DFlash 3.16。加速比 (NVIDIA H20、單 TP8 實例)：DeepSeek-V4.1-Flash 長上下文解碼 2.87 倍、端到端 2.11 倍；Agent 任務解碼 3.10 倍、端到端 1.50 倍；生成速度峰值最高 4.2 倍 (長上下文與 Agent 任務)。訓練語料 DFly-SFT：989,861 段對話、74.2 億 token，橫跨十個能力領域。規模：草稿模型 0.85B 參數 (三層 MoE，每層 128 個路由專家)，目標模型 Hy4 Flash 為 220B 總參、約 12B 激活、百萬上下文。
  * **資源**：[📄 論文《DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity》(arXiv:2611.34776)](https://arxiv.org/abs/2611.34776) | [🐙 GitHub (tencent/AngelSpec，訓練框架)](https://github.com/tencent/AngelSpec) | [📰 MarkTechPost 報導 (2026-11-27)](https://www.marktechpost.com/2026/11/26/tencent-dfly2-speculative-decoding-sparse-models/) | [📰 i10x 實測整理 (2026-11-27)](https://i10x.ai/news/tencent-dfly2-speculative-decoding-drafter-sparse-kv-cache-end-to-end-speedup)
  * **查證狀態**：授權注意：草稿模型權重為 Apache 2.0，目標模型 Hy4 Flash 本身採騰訊 Hy License，兩者授權不同，商用前請分開確認；程式碼倉庫 AngelSpec 為 Apache 2.0。vLLM 的 DFly2 支援依模型卡標示仍在進行中，部署前請確認版本。所有加速與接受長度數字皆騰訊官方自報 (貪心解碼、併發為一、H20 單機)，尚未獨立複現。
<a id="upd-nvidia-nim-tuning"></a>
* **[NVIDIA NIM 調校 (NVIDIA：不換模型只調執行期設定、開源模型每 GPU 吞吐最高約 2 倍、37 模型幾何平均 1.39 倍)](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)** `[2026-12-04]` `[推論加速]` `[NIM]` `[vLLM]` `[投機解碼]` `[KV 快取]` `[基準報告]`
  * **核心優勢**：**NVIDIA 在 12 月 4 日公布的 NIM 調校成果：不用換模型、不用換精度，只調推論執行期設定，開源模型的每 GPU 輸出 token 吞吐最高約 2 倍。** 做法是量測把關的自動化迴圈：AI Agent 看先前的基準數據提設定假設、確定性排序演算法挑最多五個不衝突的候選、做成設定補丁後在 Hopper 與 Blackwell 實機上跑分，通過才寫進 NIM 2.1.6 版的官方設定檔。37 個模型、58 組模型加 GPU 組合測下來，幾何平均增益 1.39 倍；單項最高為 Gemma 4 26B A4B IT 在單張 H200 上 2.01 倍、Llama-3.1-8B-Instruct 在 GB300 NVL72 上 1.96 倍。對照組是同一模型跑預設開源引擎設定，延遲上限卡在平均 token 間延遲 20 毫秒、首 token 10 秒以內。
  * **解決痛點 / 推薦場景**：**解決了「開源模型一上生產就得花數週調執行期設定、框架一升級又得重驗」的痛點。** 舊方法：KV 快取精度、批次上限、CUDA graph、核心選擇、投機解碼逐項手調，調完還得自己驗延遲與正確性。甜點區：已在用 NIM 部署開源模型的團隊，直接拿 2.1.6 版設定檔當起點；想複現驗證的團隊可用 NVIDIA 開源的 Dynamo AIPerf 照同一套流量重跑。誠實講定位：增益因模型與硬體而異，三組組合幾乎沒動（見查證狀態）；設定檔裝在 NIM 微服務裡，不是獨立開源程式碼。
  * **量化基準 (皆 NVIDIA 官方公布，尚未獨立複現)**：37 個模型、58 組模型加 GPU 組合，幾何平均增益 1.39 倍（對照預設開源引擎設定）。單項最高：Gemma 4 26B A4B IT 單張 H200（TP1、BF16、併發 8）2.01 倍，基準 258 token／秒／GPU、平均 token 間延遲 14.5 毫秒、首 token 1.2 秒；Llama-3.1-8B-Instruct GB300 NVL72（TP1、NVFP4、併發 32）1.96 倍，基準 1,027 token／秒／GPU、15.4 毫秒、334 毫秒；Nemotron 3.5 Lightning 30B 單張 B200（TP1、BF16、併發 64）1.88 倍，基準 3,035 token／秒／GPU、11.8 毫秒、1.5 秒；GPT-OSS-120B 單張 B200（MXFP4 KV、EAGLE3 投機解碼、併發 16）1.82 倍，基準 1,291 token／秒／GPU、7.1 毫秒、278 毫秒。最小增益：Nemotron 3 Nano（B200）、Nemotron 3.5 Content Safety（H200）、Mistral Small 4（H200）三組與預設引擎差距約 3% 以內；Mistral Small 4 在 B200 上有 1.63 倍、在 H200 上無增益。流量：Dynamo AIPerf，Agent 工作負載約 64K 輸入、400 輸出 token，多輪對話約 8K 輸入、1,000 輸出 token。
  * **資源**：[🌐 NVIDIA 技術部落格 (How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models)](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/) | [📰 ai.info 報導轉錄 (含四組單項對照)](https://ai.info/news/nvidia-nim-tuning-open-model-throughput)
  * **查證狀態**：技術部落格發表於 2026-12-04 17:49 UTC，換算台北 12 月 5 日 01:49，落在窗口內。所有數字皆 NVIDIA 官方公布，尚未獨立複現；對照組為預設開源引擎設定（以 vLLM 配方為主），非其他商業推論服務。注意口徑：2 倍是單項最高、幾何平均為 1.39 倍，引用時兩組數字須一起講；三組組合幾乎無增益，預設設定已近最佳。調校設定檔隨 NIM 2.1.6 微服務出貨，非獨立開源程式碼；可獨立複現的是 NVIDIA 開源的 Dynamo AIPerf 基準工具。測試時權重、檢查點、精度、GPU 型號與數量、上下文長度皆固定，只動執行期設定。

<a id="upd-uno-plus"></a>
* **[Uno-Plus (MBZUAI IFM：K2-Horizon 專用投機解碼轉接器、整塊 token 一次起草、單流最高 2.4 倍、輸出與原模型完全一致)](https://github.com/MBZUAI-IFM/uno-plus)** `[2026-12-06]` `[開源權重]` `[投機解碼]` `[推論加速]` `[K2-Horizon]` `[SGLang]` `[MIT]`
  * **核心優勢**：**MBZUAI 基礎模型研究所 (IFM) 在 12 月 6 日推出的 Uno-Plus：給自家 K2-Horizon 模型系列用的投機解碼轉接器，不動底座權重、不另訓草稿模型，一次前向就起草一整塊 token，再由凍結的底座逐一驗證，貪心解碼下輸出與原模型完全一致。** 做法是區塊擴散 LoRA（rank 128、alpha 2048，覆蓋全部 Transformer 層）加輕量因果修正頭（rank 256）：LoRA 負責整塊起草，修正頭讓每個草稿位置參考前面已提議的 token；隨機取樣下則保證輸出分布一致。官方數字：7B 版在單張 H200 上，併發為一時比自迴歸基線快 2.40 倍，併發 64 時仍有 1.47 倍；375B 與 MoVA 版單流峰值各為 1.68 倍。三檔轉接器齊發，對應 K2-Horizon 7B、375B-A23B 與 MoVA-36B-A4B；訓練與部署程式碼 MIT 開源，部署走 SGLang。
  * **解決痛點 / 推薦場景**：**解決了「投機解碼要嘛多養一個草稿模型、要嘛得改架構，小團隊想加速卻付不起額外訓練與維運成本」的痛點。** 舊方法：傳統投機解碼要另外訓練、部署與維護一個草稿模型，兩套權重、兩套版本，改版就得同步重訓；架構式加速（如改注意力機制）則要動模型本體、重跑評測。甜點區：已在用 K2-Horizon 模型跑服務、想壓解碼延遲又不願改輸出內容的團隊，掛上轉接器即可；以及想自己為其他模型訓同類轉接器的研究者，訓練配方與程式碼全公開。誠實講定位：目前只支援 K2-Horizon 三個尺寸，沒有其他模型可用；加速比隨併發量與模型尺寸縮水，大模型單流峰值只有 1.68 倍，評估請按自己的模型與併發量看表，不要只看 7B 單流峰值。
  * **量化基準 (皆 IFM 官方公布，尚未獨立複現)**：加速比（五項基準 GSM8K、MATH500、HumanEval、MBPP、MT-Bench 的 token／秒幾何平均；T=1.0、top-p 0.95、top-k 20、最多 4,096 個新 token）：7B 版（單張 H200）：併發 1 為 2.40 倍、8 為 2.23 倍、16 為 2.07 倍、32 為 1.68 倍、64 為 1.47 倍；375B-A23B 版（8 張 H200、TP8）：併發 1 為 1.68 倍、8 為 1.30 倍、16 為 1.42 倍、32 為 1.42 倍、64 為 1.35 倍；MoVA-36B-A4B 版（單張 H200）：併發 1 為 1.68 倍、8 為 1.68 倍、16 為 1.54 倍、32 為 1.49 倍、64 為 1.46 倍。平均接受長度（7B 版，每輪起草驗證接受的 token 數）：區塊 4 為 3.69、區塊 8 為 4.42、區塊 16 為 4.67，樹狀取樣最高 5.27。訓練：16 張 H200 節點、自產 OpenThoughts-3 軌跡、區塊大小 8、位置加權蒸餾損失、9,375 步、學習率 5e-5。7B 版轉接器檔案約 1.9 GB。建議預設區塊 8；單流求最低延遲用區塊 16，併發 64 以上改區塊 4。
  * **資源**：[🐙 GitHub (MBZUAI-IFM/uno-plus，訓練與部署程式碼)](https://github.com/MBZUAI-IFM/uno-plus) | [🤗 HF 模型卡 (IFM/K2-Horizon-7B-Uno-Plus)](https://huggingface.co/IFM/K2-Horizon-7B-Uno-Plus) | [🤗 HF 模型卡 (IFM/K2-Horizon-375B-A23B-Uno-Plus)](https://huggingface.co/IFM/K2-Horizon-375B-A23B-Uno-Plus) | [🤗 HF 模型卡 (IFM/K2-Horizon-MoVA-36B-A4B-Uno-Plus)](https://huggingface.co/IFM/K2-Horizon-MoVA-36B-A4B-Uno-Plus)
  * **查證狀態**：三檔轉接器 HF 建立時間皆為 2026-12-05 22:38 UTC，換算台北 12 月 6 日 06:38；GitHub 倉庫建立於 2026-12-05 21:29 UTC，換算台北 12 月 6 日 05:29，皆落在窗口內。授權注意：訓練與部署程式碼為 MIT 授權；底座 K2-Horizon 模型為 Apache 2.0；轉接器權重本身的授權標示未在模型卡上明示，商用前請以倉庫 LICENSE 檔案為準。所有加速與接受長度數字皆 IFM 官方公布，尚未獨立複現；2.40 倍為 7B 版單流峰值，375B 與 MoVA 版峰值各為 1.68 倍，引用時須連模型與併發條件一起講。前代 Uno 於 2026 年 9 月 3 日隨 K2-Horizon 首發，當時未公布加速數字；Uno-Plus 為改進訓練配方後的新版，數字不可回推到前代。



---

{% include ai-share.html %}
