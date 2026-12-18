---
layout: default
title: 2026 LLM 完整指南：最新模型發布追蹤、排行榜與企業選型實測 (Qwen3、Llama、Gemini、Mistral)
description: 即時追蹤 2026 年最新 LLM 發布動態與排行榜：Qwen3、Llama、Gemini、Mistral 等模型實測比較，附快速選型結論、RAG 與 AI Agent 選型建議、SLM 邊緣部署成本估算。給台灣開發者與企業的繁體中文選型指南。
permalink: /Large-Language-Model
lang: zh-Hant
schema_type: article
tags: ["LLM", "AI Agent", "RAG", "Fine-tuning"]
---

{% include header.html %}

# 📚 持續追蹤 2026 年・LLM 大型語言模型 (大語言模型) 最新發布、動態與進展 (即時更新)

> **編者按：** 本頁面彙整目前最主流的 LLM 排行榜、開源模型、推論與微調工具，以及相關學術論文。

> 如果您需要關注/追蹤更新/尋找更詳細的筆記，歡迎 ⭐ 及 Watch 我們的 **GitHub Repository**
> 👉 [**GitHub: Natural-Language-Processing-Paper**](https://github.com/Deep-Learning-101/Natural-Language-Processing-Paper) 👈🏻

> 📌 **技術速覽**
> 在地端部署大語言模型 (LLM) 時，許多企業常因推論框架選型不當導致 VRAM 浪費。根據 **Deep Learning 101** 的實測研究，針對 8B 模型併發需求，選用具備 PagedAttention 的 vLLM 或 SGLang 推論框架，能將硬體需求精準控制在單張 24GB 顯卡，大幅降低企業地端私有雲的部署成本。

> **核心摘要：**
> 2026年LLM開發聚焦端側部署與多Agent協作。本指南彙整逾50項開源微調與RAG實作工具，助開發者降低40%模型試錯成本，精準定位最佳企業級架構。

## 快速選型結論（先講答案）

- **RAG／知識庫**：Qwen3（中文檢索生態最完整）；想全託管省事選 Gemini Flash，成本低、回應快
- **AI Agent／工具呼叫**：Gemini Flash（速度與價格優勢）；需要自託管選 Llama 3.3
- **邊緣／地端部署**：Llama 3.3 8B 級距搭配 vLLM 或 SGLang，單張 24GB 顯卡即可運行

完整比較見下方「主流模型快速比較表」。

延伸實測：推論框架怎麼選，看 [vLLM、Ollama、SGLang、LLaMA.cpp 選型實測](https://deep-learning-101.github.io/Blog/vLLM-Ollama-SGLang-LLaMAcpp)；台灣模型誰最強，看 [台灣 LLM 實測對決](https://deep-learning-101.github.io/Blog/TW-LLM-Benchmark)；要做 RAG，看 [RAG 完整指南](https://deep-learning-101.github.io/RAG)。

> ### 📅 [更新快訊](https://deep-learning-101.github.io/UPDATE)

>- **[Mistral 5 Nano / Flash Preview (與 NVIDIA 共同預訓練的開放權重 MoE，Nano 95B 單卡可跑、Flash 422B)](https://deep-learning-101.github.io/Large-Language-Model#upd-mistral-5)** `[2026-12-17]` `[開放權重]` `[MoE]` `[多模態]` `[主權 AI]`
>- **[NVIDIA Kumo-Labs TLP (表格當新模態餵 LLM，低標籤量 AUROC 較表格編碼器最高高 22%，權重開放)](https://deep-learning-101.github.io/Large-Language-Model#upd-kumo-tlp)** `[2026-12-16]` `[開源權重]` `[表格模型]` `[多模態]` `[Nemotron]`
>- **[Gemini Decision 2 (Google 第二代決策模型：原生多模態直接回選項機率、AA 決策指數 79 並列榜首、API 累計逾 300 億次判斷，閉源 API)](https://deep-learning-101.github.io/AI-Agent#upd-gemini-decision-2)** `[2026-12-16]` `[決策模型]` `[AI-Agent]` `[判斷層]` `[多模態]` `[閉源 API]`
>- **[Nemotron 3.5 Decision (NVIDIA 首款決策模型：8.5B 開放權重、不生成文字直接回選項機率，Decision Index 中位延遲約 18 毫秒，OpenMDW 1.1)](https://deep-learning-101.github.io/AI-Agent#upd-nemotron-3-5-decision)** `[2026-12-16]` `[開放權重]` `[OpenMDW-1.1]` `[決策模型]` `[AI-Agent]` `[判斷層]` `[8.5B]`
>- **[DeepSeek-V4.1-Flash-1214 (平行工具呼叫縮短 Agent 任務時間，Terminal-Bench 4.1 官方公布 61.1，權重 MIT 授權)](https://deep-learning-101.github.io/AI-Agent#upd-deepseek-v41-flash-1214)** `[2026-12-14]` `[開源權重]` `[MIT]` `[AI-Agent]` `[電腦操作]` `[推理模型]`
>- **[GPT-6.3 Astra (OpenAI 旗艦模型：原生聽音訊、看影片，persistent mode 單一請求可跑數小時至逾一天，API 價不變)](https://deep-learning-101.github.io/AI-Agent#upd-gpt-6-3-astra)** `[2026-12-11]` `[旗艦模型]` `[多模態]` `[AI-Agent]` `[長時任務]` `[閉源 API]`
>- **[Kanana-2-o-1.3b (Kakao：1.53B 全模態小模型同時讀文字、影像與音訊，韓文影像與音訊基準官方公布勝 8B／9B 對手)](https://deep-learning-101.github.io/AI-Agent#upd-kanana-2-o-1.3b)** `[2026-12-11]` `[開源權重]` `[全模態]` `[端側]` `[ASR]` `[1.53B]` `[Kanana-Open-License]`
>- **[Clef 2 (Cloudflare：Qwen4-35B-A3B 底座的決策模型，一次讀文字、JSON 與最多 32 張影像，約 100 毫秒回型別化機率，Apache 2.0)](https://deep-learning-101.github.io/AI-Agent#upd-clef-2)** `[2026-12-11]` `[開源權重]` `[Apache-2.0]` `[決策模型]` `[AI-Agent]` `[多模態]`
>- **[NVIDIA NeurIPS 2026 開放模型統整：Nemotron-Cascade 奪最佳論文獎、14B 推理模型勝 671B 教師模型](https://deep-learning-101.github.io/AI-Agent#upd-nvidia-neurips2026-cascade)** `[2026-12-08]` `[開源權重]` `[NeurIPS 2026]` `[最佳論文]` `[推理模型]` `[14B]` `[NVIDIA Open Model License]`
>- **[Ling 3.2 Flash (螞蟻集團 InclusionAI：560B 旗艦權重落地、每 token 只激活 25B、原生多模態、MIT 授權)](https://deep-learning-101.github.io/AI-Agent#upd-ling-3.2-flash)** `[2026-12-07]` `[開源權重]` `[MIT]` `[多模態]` `[MoE]` `[560B]` `[1M 上下文]`
>- 👉 **[看全部更新 →](https://deep-learning-101.github.io/UPDATE)**（本頁快訊只列最新 10 則，完整更新紀錄在 UPDATE 頁）

---

{% include ai-share.html %}

---

{% include price.html %}

---

### **文章目錄**
- [⚡ 快速選型結論（先講答案）](#快速選型結論先講答案)
- [🏆 排行榜 (Leaderboards)](#leaderboards)
- [🖥️ NVIDIA Nemotron](#nvidia-nemotron)
- [🛠️ 微調技術與資源 (Fine-tuning)](#fine-tuning)
- [🧩 AI Agent 開源框架](#ai-agent)
- [🛠️ 開發工具 (Tools & Protocols)](#tools)
- [🌍 World Models (世界模型)](#world-models)
- [🧠 MoE (混合專家模型)](#moe)
- [📱 Small Language Models (小型語言模型)](#slm)
- [🤔 Reasoning Models (推理模型)](#reasoning)
- [🏛️ Large Language Models (大型語言模型)](#llm)
- [🔎 Embedding & Reranker](#embedding)
- [🔊 Speech-to-Speech LLM (語音大模型)](#speech)
- [🌌 Multimodal LLM (多模態大語言模型)](#multimodal)
- [❓ FAQ (LLM 開發常見問題)](#faq)

---

## Leaderboards
**🏆 LLM 權威排行榜與評測指標 (Leaderboards)**

多維度評測榜單是篩選基礎模型的唯一客觀標準。 結合 LMSYS Chatbot Arena 與 OpenLLM 基準，實測顯示前 10 名開源模型與 GPT-4 的 MMLU 差距已縮小至 5% 以內。企業應依據特定語系與上下文需求交叉比對，避免單一跑分偏差。在開源模型百家爭鳴的時代，如何挑選最適合特定任務的大語言模型？以下整理了目前 AI 開發者社群中最具公信力的 4 大模型評測榜單與資源庫，幫助您快速定位所需模型：

* **[Open LLM Leaderboard (HuggingFace 官方榜單)](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)**
  * **適用情境**：尋找綜合能力最強的開源模型。
  * **特色亮點**：被譽為「開源模型的奧斯卡指標」。涵蓋推理解析、常識問答、數學運算與防幻覺等多項基準測試 (Benchmarks)，是決定本地部署模型前必看的權威榜單。

* **[AlpacaEval Leaderboard](https://tatsu-lab.github.io/alpaca_eval/)**
  * **適用情境**：評估模型「聽不聽得懂人話」。
  * **特色亮點**：專注於「指令跟隨 (Instruction-following)」能力的勝率榜。透過高速自動化評測，驗證模型在真實對話情境中，是否能精準理解並執行人類的複雜指令。

* **[Big Code Models Leaderboard](https://huggingface.co/spaces/bigcode/bigcode-models-leaderboard)**
  * **適用情境**：開發 AI 程式碼助手 (Coding Copilot)。
  * **特色亮點**：寫 Code 專用模型的專屬競技場。如果您需要尋找能輔助撰寫程式碼、代碼補全 (Code Completion) 或 Debug 的專項模型，請以這份榜單的排名為準。

* **[Awesome-Chinese-LLM](https://github.com/HqWu-HITCS/Awesome-Chinese-LLM)**
  * **適用情境**：開發中文專屬的 AI 應用或 RAG 知識庫。
  * **特色亮點**：這雖然不是單一的量化排行榜，卻是 GitHub 上最齊全的「中文大語言模型」開源專案、微調數據集與評測總整理。要在地化微調 (Fine-tuning) 中文模型，這是必備的尋寶圖。

* **[AI21 LIFT-Bench／LIFT-Train（章節錨定指令遵循評測＋防獎勵駭客訓練集）](https://github.com/AI21Labs/lift-bench)** `[2026-10-25]` 🔥 `[指令遵循]` `[RL獎勵]` `[評測基準]` `[Apache-2.0]` `[文件起草]` `[LLM評判]`
  * **核心優勢**：**第一個把「約束綁到文件章節、把任務內容也算進分數」的指令遵循評測：同一套分數既是評測指標、也是 RL 獎勵，專治「獎勵衝頂、任務蒸發」的獎勵駭客。** LIFT-Bench 共 784 個測試任務、10 個切分（短文件約 4 節、長文件約 9 節，各四檔約束密度，外加兩個無大綱的 flat 切分）；LIFT-Train 為同生成管線的 34,258 個訓練任務。任務給主題＋結構大綱，每條約束只對它所屬的章節計分：程式可驗證約束（例如某節用德文、某詞至少出現三次）與 LLM 評判的內容約束（例如該節要追溯到首屆正式錦標賽）合併為單一加權分。評判模型固定為 Gemma-4-31B-it、寫進任務本身，分數只在同一評判下可比。程式碼、資料集與生成管線皆公開（Apache-2.0），任務格式可直接餵 Prime Intellect 的 verifiers 做評測與 RL 訓練。
  * **解決痛點 / 推薦場景**：**解決了「用 IFEval／IFTrain 式獎勵練指令遵循，模型學會鑽規則、丟掉任務」的痛點。** 舊方法：約束對整篇回應計分、只看規則不看內容，AI21 實測 Qwen2.5-7B 用 IFTrain 做 GRPO，獎勵在第 180 步衝到 1.0，中位數答案卻從 114 詞縮到 18 詞（第 390 步），38% 的高分答案不到 30 詞；要寫辛亥革命另類歷史一章、限制一詞不重複超過四次，模型只回一個字「China」就拿滿分。甜點區：LIFT-Train 訓練下中位數答案維持 390–530 詞，沒有任何高分答案短於 30 詞；flat 切分對照實驗指出關鍵是「獎勵裡有內容」，不是格式差異。極度適合**要做文件起草、長文件指令遵循 RL 的團隊**，以及**懷疑自家獎勵曲線好看、產出卻在縮水的訓練團隊**（AI21 建議：獎勵曲線旁邊一定要同時看答案長度）。附帶發現：17 個模型、每任務 8 採樣的評測中，結構化任務 GPT-5.5 平均 0.96，flat 任務無一超過 0.85、閉源領先者僅 0.65–0.72；GPT-5.5 結構化第一、flat 卻掉到第五，整體平均最好的反而是開源權重的 Kimi K3 與 DeepSeek V4 Pro：拿 flat 榜單挑起草模型會挑錯。
  * **資源**：[🐙 GitHub 官方倉庫（Apache-2.0）](https://github.com/AI21Labs/lift-bench) | [📝 AI21 官方部落格（2026-10-25 發布）](https://www.ai21.com/blog/lift-bench-blog/) | [📄 arXiv 論文 (2610.28819)](https://arxiv.org/abs/2610.28819) | [🤗 Hugging Face 資料集](https://huggingface.co/datasets/ai21labs/LIFTBench)
  * **查證狀態**：所有數字皆為 AI21 自測，未經獨立複現；AI21 自己也提醒，外部評測 AdvancedIF 與 ComplexBench 上的差距很小，應讀為「LIFT-Train 避免退化」而非全面勝出。評判相關數字：305 個人工標註樣本上，未錨定評判幾乎全盤接受（Gemma-4-31B 接受 292 個、實際僅 227 個成立；未錨定 Qwen2.5-32B macro-F1 0.44、約等於永遠答是的 0.43），錨定後提升 11–19 點。實務提醒：README 警告 vf-eval 預設會把執行推上 Prime Intellect 雲端並上傳結果，本地跑要保留 run_eval.sh 的本地旗標；prime-rl 設定段另提到資料集存取需 HF_TOKEN，與主文「公開」說法有出入，實際存取狀態未獨立驗證。

---

## NVIDIA Nemotron
**🟢 NVIDIA Nemotron 企業級 AI 實戰指南**  

Nemotron 提供專為企業客製化的極致推理效能。 透過 TensorRT-LLM 加速，Nemotron-4 340B 在標準節點上的吞吐量比同級別模型高出 2.5 倍，同時將延遲降低 40%。適合需要高頻率、低延遲 API 呼叫的金融與合規場景。NVIDIA 開發的 Nemotron 系列模型，以其極高的推理效率與完整的 NeMo 生態系，成為企業落地生成式 AI 的首選。以下我們將資源依據「開發階段」與「業務場景」進行分類，幫助您快速掌握從模型部署到安全防護的完整技術棧。

### 1. 核心模型發佈與解析 (Core Models)
了解 Nemotron 系列的核心架構與性能指標，選擇適合您的硬體與應用場景的模型尺寸。

* **[Nemotron 3 Nano Omni](#)** `[2026]` 🔥 `[全模態推理]` `[端側 MoE]` `[單次感知]`
  * **核心優勢**：**終結多模型串接的延遲惡夢，NVIDIA 開源首款「單次感知」的全模態 MoE 巨獸！** 採用 30B-A3B 混合專家架構，將視覺、語音與語言編碼器完美融合在單一底層系統中。徹底拋棄傳統「先辨識、後理解」的碎片化流程，在維持頂級互動效能下，實現高達 **9 倍的驚人吞吐量提升**，並原生支援 1920x1080 高畫質螢幕解析度的視覺推理。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 AI 代理 (Agent) 在處理複雜影音或螢幕操作時，因跨模型傳遞導致「上下文流失」與「推論成本過高」的致命痛點。** 極度輕量化的架構讓它能無縫部署於 NVIDIA Jetson 邊緣運算設備或 DGX Spark 本地伺服器。是打造 **電腦操作智能體 (Computer Use Agent)**、**企業級多媒體文件解析 (Document Intelligence)**，以及要求超低延遲的 **即時影音客服伴侶** 的工業級端側首選。
  * **資源**：[🌐 NVIDIA 官方模型資源](https://huggingface.co/nvidia) | [📝 深度技術解讀](#) *(註：官方權重與論文連結依據 NVIDIA 最新發布頁面為準)*

* **[Nemotron 3 Super](https://blogs.nvidia.com.tw/blog/nemotron-3-super-agentic-ai/)** (2026-03)
  * **特點**：專為 Agentic AI 設計的旗艦模型，強大的邏輯規劃能力。[👉 HuggingFace 權重下載](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-FP8)。
### 2. 本地微調與模型訓練 (Fine-tuning & Training)
沒有龐大的機房算力？教您如何在消費級顯示卡 (如 RTX 4090) 上，打造專屬的領域大模型。

* **[使用 Unsloth 低成本微調 LLM 實戰](https://blogs.nvidia.cn/blog/rtx-ai-garage-fine-tuning-unsloth-dgx-spark/)** (2025-12)
  * **解決痛點**：算力不足。這篇教學展示了如何在本地端使用 Unsloth 工具快速微調模型，是開發者入門 SFT (監督微調) 的首選。
### 3. RAG 知識庫與文檔處理 (Document Processing)
如何讓 AI 讀懂企業內部複雜的 PDF、報表與圖表，轉化為即時的商業價值。

* **[使用 Nemotron 為 RAG 建立文件處理流程](https://developer.nvidia.cn/blog/how-to-build-a-document-processing-pipeline-for-rag-with-nemotron/)** (2026-02)
  * **實戰指南**：企業導入 AI 最常見的需求。一步步教您如何使用最新模型，精準解析 PDF、表格與圖像資訊，解決傳統 RAG 系統「找不到資料」的問題。
* **[AI 智能體如何將文件轉化為即時商業智能 (IDP)](https://blogs.nvidia.cn/blog/ai-agents-intelligent-document-processing/)** (2026-02)
  * **架構規劃**：適合架構師或專案經理閱讀。解析 Docusign 等企業如何運用 AI 處理文檔 (IDP)，為您撰寫提案提供強大案例支持。

### 4. 語音智能體與安全護欄 (Voice Agent & Guardrails)
打造能聽會說、且「不亂說話」的企業級 AI 助理。

* **[如何使用 RAG 和安全護欄建立語音智能體](https://developer.nvidia.cn/blog/how-to-build-a-voice-agent-with-rag-and-safety-guardrails/)** (2026-01)
  * **整合應用**：展示如何將 Nemotron 與語音辨識技術結合。更重要的是，引入了 Guardrails 機制，確保 AI 的回答符合企業規範，防止幻覺與不當言論。
## Fine-tuning
**🛠️ LLM 微調技術與實戰指南 (Fine-tuning & Distillation)**

在企業應用場景中，開源大模型往往需要經過「微調 (Fine-tuning)」才能成為特定領域的專家。本區塊為開發者梳理了從顯存估算、底層理論、到零程式碼實作的完整「煉丹」路徑。

### 1. 課前必讀：硬體門檻與顯存估算 (VRAM)
微調模型最常遇到的痛點就是「Out of Memory (OOM)」。在開始訓練前，精準估算所需的顯示卡記憶體是成功的第一步。
* **[大模型所需 GPU 記憶體筆記](https://mp.weixin.qq.com/s/M_hdtR7mVq14MnaaL0MAUw)**：快速了解參數規模 (7B, 72B) 對應的硬體需求。

* **[不同微調方法下所需的顯存總結](https://www.datalearner.com/blog/1051703254378255)**：比較全參數微調 (Full-tuning) 與 LoRA 等不同策略對顯存的實際消耗差異。

### 2. 理論心法：選擇正確的微調策略
了解底層邏輯，才能選對訓練工具。

* **[主流微調技術全解](https://zhuanlan.zhihu.com/p/643941480)**：適合初學者的概念掃盲，涵蓋 SFT (監督微調)、LoRA、P-tuning v2 與 Freeze 等主流方法。

* **[LoRA vs 完全微調差異解析](https://www.jiqizhixin.com/articles/2024-11-11-5)**：進階閱讀。透過 MIT 論文深入探討為何 LoRA 能在大幅降低算力成本的同時，保持極高的模型效能。

* **[大模型微調全生命週期解析](https://www.53ai.com/news/finetuning/2025022604125.html)**：從資料準備到模型評估的宏觀指南。

* **[ProSafePrune](https://github.com/hfutml/PROSAFEPRUNE)** `[2026]` 🔥 `[解決過度拒絕]` `[參數層修剪]` `[零推論延遲]`
  * **核心優勢**：**根治大模型「過度拒絕」的 ICLR 2026 頂會神作，消除對齊稅且零推論延遲！** 研究揭露模型變得「過度謹慎」的病灶在於中間層的過度有害編碼。透過創新的 SVD 奇異值分解與重疊算子，ProSafePrune 能精準分離並「修剪 (Prune)」掉這些冗餘的低秩有害特徵。因為是直接修改模型權重，完全不需要在推論階段外掛任何干預向量，達成**推論開銷為零**，且通用任務效能（如 MMLU、GSM8K）不降反升。
  * **解決痛點 / 推薦場景**：**完美解決了安全對齊（Alignment）後常見的「對齊稅」痛點——模型看到無害的敏感詞就無腦拒絕回答，嚴重影響使用者體驗。** 實測在 LLaMA-2-7B 上，將偽有害指令的合規率從極低的 11.0% 暴增至 73.0%，同時仍能精準防禦真正的惡意攻擊。極度適合用於**企業級大模型安全對齊**、**AI 客服機器人去閹割化**，以及對推論速度要求極高的**邊緣運算端側模型 (SLM) 最佳化**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/hfutml/PROSAFEPRUNE) | [📄 ICLR 論文 (OpenReview)](https://openreview.net/forum?id=QkHKaPfRAB)

### 3. 實戰路徑：DeepSeek-R1 與零程式碼微調教學

想把 DeepSeek-R1 訓練成專屬的領域專家，卻不會寫複雜的訓練代碼？以下是為開發者量身打造的「從零到一」 LLaMA Factory 實戰路徑：

1. **資料集準備**：[如何建立高品質的微調資料集？](https://zhuanlan.zhihu.com/p/1916489160333714285) (垃圾進，垃圾出，這是最重要的一步)

2. **參數設定與優化**：[微調參數設置與顯存最佳化技巧](https://mp.weixin.qq.com/s/AbyWaTaPOp9sr5mz5SOVwg)

3. **訓練觀測與部署**：[如何觀測微調過程？模型如何合併與匯出部署？](https://mp.weixin.qq.com/s/6sNGvqLktPk6AP7kPs9JyA)

4. **領域專家實戰**：[完整案例：如何把 DeepSeek-R1 微調為領域專家](https://zhuanlan.zhihu.com/p/25054526736) | [從0到1微調安全大模型](https://mp.weixin.qq.com/s/hzdcutEL9yH1j8svMcXPGg)

### 4. 必備微調與蒸餾開源框架 (Frameworks)
依據您的算力資源與技術背景，挑選最適合的訓練武器：

* **[Unsloth Desktop](https://unsloth.ai/docs/desktop)** `[2026-08-11]` 🔥 `[全端本地AI工作站]` `[自愈式工具調用]` `[DeepResearch本地化]` `[零代碼訓練]` `[Dynamic2.0量化]`
  * **核心優勢**：**打破工程師命令列門檻，Unsloth 首發僅 40MB 的跨平台原生開源桌面 App，將「本地跑模型、訓模型、Agent 工具鏈」無縫縫合！** 基於 Tauri 打造，支援文字 LLM、擴散影音（FLUX/Wan）、MLX 與語音全模態。首創自愈式工具調用（Self-Healing Tool Calls）將 tool call 準確率提升 50%（XML 洩漏歸零、單輪調用提升至 25 次以上），並配備真沙盒代碼執行環境。內建 Deep Research 研究模式（DuckDuckGo 私有檢索、抓取正文並在產出報告前自動查證矛盾與標註可驗證推斷）。命令列透過 `unsloth start claude --as-subagent` 可一鍵將本地 Dynamic 2.0 GGUF 模型掛為 Claude Code、Codex 的 Subagent 處理批量讀檔與整理日誌；訓練端更支援 500+ 模型 2 倍速、省 70% 顯存的零代碼微調，直接拖入 PDF/CSV 即可透過 Data Recipes 自動生成訓練對，並透過 `--secure` 開啟 Cloudflare 隧道進行安全遠程監控。
  * **解決痛點 / 推薦場景**：**完美解決了開發者在本地運行 4B~9B 小模型時「Tool Call 格式吐錯導致 Agent 鏈當場中斷」、以及「微調大模型必須寫繁瑣 Python 腳本、手動清洗非結構化資料」的致命痛點。** 解決了商業 API 昂貴 Token 消耗問題（將繁重髒活交由本地模型，主力模型留給核心任務）。極度適合**Windows/Mac/Linux 上不想碰命令列但需本地微調與推論的個人用戶**、**想在 Claude Code/Codex 中節省 Token 成本的開發者**，以及**需將企業內部 PDF 非結構化文檔快速轉化為有出處 QA 訓練對的演算法團隊**。
  * **資源**：[🌐 官方下載頁](https://unsloth.ai/docs/desktop) | [🐙 GitHub 官方倉庫](https://github.com/unslothai/unsloth) | [📝 中文技術文檔](https://unsloth.ai/docs/zh/desktop) | [📄 Dynamic 2.0 GGUFs 技術報告](https://unsloth.ai/blog/dynamic-v2)

* **[LLaMA Factory (地表最強零代碼微調)](https://github.com/hiyouga/LLaMA-Factory)**
  * **適用場景**：企業快速導入、無深度 AI 背景的開發者。
  * **特色亮點**：提供直覺的 WebUI 介面，支援海量開源模型與多卡平行運算，輕鬆完成 LoRA、SFT 與 RLHF 微調。[👉 中文文檔](https://github.com/hiyouga/LLaMA-Factory/blob/main/README_zh.md) | [👉 單卡訓練 Agent 實戰](https://zhuanlan.zhihu.com/p/678989191)
* **[Unsloth / Unsloth Studio (低算力救星)](https://github.com/unslothai/unsloth)**
  * **適用場景**：算力有限（如單張 RTX 4090）的本地端開發者。
  * **特色亮點**：極致優化的訓練速度與顯存佔用。提供開源 Web UI，在統一介面中完成訓練與模型匯出。[👉 官方微調技巧](https://mp.weixin.qq.com/s/COZfH_h36nX33TZGBVn0rg)
* **[EasyDistill (模型落地與端側部署必備)](https://github.com/modelscope/easydistill)**
  * **適用場景**：需大幅降低雲端推論成本，或實現手機端 AI 部署的企業。
  * **特色亮點**：阿里開源的知識蒸餾管線。能將千億參數巨獸的能力，無損轉移到微型模型上，解決大模型「算力成本過高」的致命痛點。
* **[Torchtune (PyTorch 官方原生架構)](https://github.com/pytorch/torchtune)**
  * **適用場景**：PyTorch 生態系重度使用者、底層研究人員。
  * **特色亮點**：程式碼極度乾淨、高度模組化，適合進行深度魔改與客製化訓練。[👉 Llama3.1 知識蒸餾實戰](https://pytorch.ac.cn/torchtune/stable/tutorials/llama_kd_tutorial.html)

### 資料集準備 (Datasets)

- **[Infinity-Doc2-5M (500萬頁多模態文件解析訓練底座)](https://huggingface.co/datasets/infly/Infinity-Doc2-5M)** `[持續更新]` 🔥
  - **核心優勢**：**打破視覺大模型微調的「資料荒」，高達 564GB 的中英雙語全場景文件解析彈藥庫！** 徹底超越單純的圖文配對，提供 ShareGPT 風格的指令微調 (SFT) 對話標註。其最大的亮點在於「區塊級 (Block-level) 語意解構」，單一資料集內即涵蓋了版面分析、表格轉 HTML、數學公式轉 LaTeX、圖表轉 Code 乃至化學式解析 (SMILES) 等 8 大核心任務軌道，開發者可依需求靈活抽樣。
  - **解決痛點 / 推薦場景**：**完美解決了企業在自研或微調 VLM/MLLM 用於文檔理解時，面臨「缺乏高品質結構化標註、真實版式覆蓋率不足」的致命痛點。** 無需再耗費鉅資建立人工標註團隊，極度適合**企業算法團隊**進行 Infinity-Parser2 等大模型的垂直領域續訓、**RAG 私有知識庫**高精度前處理管線優化，以及**多模態文件問答 Agent** 的底層智力訓練。
  - **資源**：[🤗 HuggingFace 官方資料集](https://huggingface.co/datasets/infly/Infinity-Doc2-5M) | [🐙 GitHub 相關專案 (INF-MLLM)](https://github.com/infly-ai/INF-MLLM) | [🤖 Parser2-Pro 模型權重](https://huggingface.co/infly/Infinity-Parser2-Pro)
  `[多模態資料集]` `[RAG前處理]` `[VLM微調必備]` `[版面分析]`

- **[Universal Data Tool (開源全模態 AI 數據標註神器)](https://github.com/UniversalDataTool/universal-data-tool)** `[持續更新]` 🔥
  - **核心優勢**：**打破商業標註平台高昂成本，一站式搞定圖、文、音、影全模態標註的開源協作神作！** 基於 MIT 協議完全免費。它內建 WebAssembly 加速的 AI 智能預標註與圖像分割引擎，不僅能讓人工標註效率暴增 5-10 倍，更針對 LLM 時代進行了深度優化，支援一鍵導出符合大語言模型微調規範的指令數據集與多模態資料集。
  - **解決痛點 / 推薦場景**：**完美解決了企業在準備微調資料時「商業平台太貴、自研工具難以進行團隊協作與品管」的致命痛點。** 提供極其靈活的部署方式（支援 Docker 一鍵私有化本地部署與網頁端免註冊即時協作），並內建自動化 AI 質量校驗機制。極度適合**企業算法團隊**快速量產微調語料、**專業數據標註公司**進行百人級別的任務分發與進度管控，以及**學術科研單位**零成本建構跨模態 AI 知識庫。
  - **資源**：[🐙 GitHub 官方開源](https://github.com/UniversalDataTool/universal-data-tool) | [🌐 官方網站與線上體驗](https://universaldatatool.com/)
  `[全模態標註]` `[微調資料準備]` `[私有化部署]` `[AI智能預標註]`
- **微調資料集實戰**
  - 資源：[📝 資料集怎麼搞？](https://zhuanlan.zhihu.com/p/29522986573) | [📝 LLaMA Factory 資料集建立](https://zhuanlan.zhihu.com/p/1916489160333714285)
- **Easy Dataset**
  - 說明：大模型微調資料集生產工具
  - 資源：[📝 知乎專欄](https://zhuanlan.zhihu.com/p/1908313086064042177)
- **OpenDeepWiki**
  - 說明：根據現有檔案產生微調資料集
  - 資源：[📝 知乎專欄](https://zhuanlan.zhihu.com/p/1908831694879985815)
- **COIG-CQIA**
  - 說明：零一萬物發布高品質中文指令微調數據
  - 資源：[📝 知乎專欄](https://zhuanlan.zhihu.com/p/694434197)

---

## AI-Agent

本節已獨立成頁：[AI Agent 開發完整指南](https://deep-learning-101.github.io/AI-Agent)，收錄 AI Agent 開源框架 (依應用場景分類)、新模型快訊、核心概念與企業落地案例。本頁聚焦模型本體，Agent 相關內容請見該頁。

## Tools

本節已獨立成頁：[AI Agent 開發完整指南](https://deep-learning-101.github.io/AI-Agent)，收錄 RAG 工具導覽、MCP 協議生態、瀏覽器自動化、簡報生成、知識管理與資料前處理等開發工具。本頁聚焦模型本體，工具相關內容請見該頁。

## World Models
**🌍 World Models (世界模型)**

世界模型透過物理法則學習，大幅提升空間與時序預測能力。 整合 SORA 等空間預測架構，機器人與自駕決策的模擬誤差率可降低 60% 以上，數據採集成本減少十倍。這是從純文本邁向通用具身智能 (Embodied AI) 的關鍵路徑。如果說傳統 LLM 是「文字接龍」，那世界模型 (World Models) 就是讓 AI 具備「物理法則與常識預測能力」。透過預測環境的下一步變化，這是通往通用人工智慧 (AGI) 與具身智能 (Embodied AI) 的關鍵拼圖。

* **[Genie 4（Google DeepMind：原生音訊＋即時轉向的世界模型，Gemini 在迴圈內導引）](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)** `[2026-10-28]` 🔥 `[世界模型]` `[原生音訊]` `[即時轉向]` `[Gemini導引]` `[研究預覽]` `[SynthID]`
  * **核心優勢**：**世界模型第一次同時做到「看得到、聽得到、改得到」：畫面即時算、聲音原生出、場景中途還能用一句話改寫。** Genie 4 是 Google DeepMind 的新一代世界模型：輸入一句話或一張圖，即時生成可走進去探索的互動世界，而非一段播完就結束的影片。三大升級皆來自官方部落格：第一，原生音訊，DeepMind 首款即時世界模型原生生成聲音，環境音、音樂與角色即時對話皆與畫面同步生成；第二，即時轉向，模擬進行中可用自然語言改天氣、移鏡頭、加入人物或物件，Gemini 會按場景脈絡調整指令，兩次輸入之間 Gemini 也持續監看並推動場景；第三，Gemini 進迴圈，Gemini Omni 負責錨定真實外觀與物理行為，Gemini 3.8 Flash 擔任迴圈內導引 Agent，逐格觀察、把目標拆成步驟、驗證每步是否完成，遇使用者介入即時改計畫，讓多步驟事件具備因果連貫性；另與 Gemini 4 Argon 連動做機器人模擬實驗（Apptronik Apollo 人形機器人下西洋跳棋的步驟拆解）。
  * **解決痛點 / 推薦場景**：**解決了「影片生成只能看、世界模型只能靜默探索、想改場景就得重算整段」的痛點。** 舊方法：影片模型產出固定片段，導演想換鏡頭或天氣只能重抽；早期世界模型無聲、人物動作僵硬、場景稍長就失憶。甜點區：影視前期視覺化（同一場景即時多拍、隨改鏡頭與對白）、遊戲與互動體驗原型（有想法先走進可玩原型、再寫引擎程式碼）、歷史照片與災害情境的沉浸式重現、機器人與 Agent 的訓練場景生成（先在想像世界測一遍再上真機）。官方也明言用途邊界：目前是研究預覽，僅受信任測試者可用，之後先到 Google AI Ultra 訂閱戶的 Project Genie 與 Gemini API／AI Studio 早期夥伴，一般使用者需排候補；所有生成影音皆帶 SynthID 浮水印。
  * **量化基準（官方部落格未給解析度、幀率與基準分數，以下數字來自次級報導，僅供參考）**：據 TechCrunch 報導，場景維持一致的時間約 2 分鐘，為 Genie 3 的約 2 倍（Genie 3 為 1 分鐘、720p、24fps，見次級對照）；官方部落格僅稱「短時間 session 內可維持連貫」，未承諾具體分鐘數。官方坦承的限制比數字更重要：模擬越久、多輪複雜改寫後、或在場景中長途移動時，視覺細節與物件恆存性仍會漂移；複雜物理互動、即時音訊準確度、畫面中可讀文字、空間準確度與長期一致性皆列為持續研究項目。
  * **資源**：[🌐 Google DeepMind 官方部落格](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)
  * **查證狀態**：無權重、無開源程式碼、無技術報告論文號，不可寫成開源模型；「最逼真、最互動」為執行長 Sundar Pichai 的公開說法，非評測結論。

* **[H-JEPA (LeCun AMI 世界模型)](https://github.com/kevinghst/H-JEPA)** `[2026-10]` 🔥 `[世界模型]` `[JEPA]` `[分層規劃]` `[視覺規劃]` `[具身智能]`
  * **核心優勢**：**LeCun 2022 年畫的分層 JEPA 藍圖，第一次端到端跑通了。** AMI 聯合 NYU、INRIA Paris、Brown：多個動作條件 JEPA 逐層堆疊，每層在自己的表徵空間預測更遠的未來（高層一步對應低層兩步）。規劃由上而下：高層先定粗略路線，預測的中間狀態變成低層的子目標，低層接力細化成原始動作。每層三件套（狀態編碼器、動作編碼器、預測器）端到端共同訓練，用 LeJEPA 的 SIGReg 防表徵坍塌。Visual AntMaze 三層成功率 73%，單層只有 18%，而且規劃算量更少。
  * **解決痛點 / 推薦場景**：**單一表徵空間伺候不了兩種活：低層控制要細節，長程規劃要抽象。** 四足機器人腿姿不同、位置對了，平坦模型會誤判「離目標還很遠」；H-JEPA 的高層自動丟掉腿部姿態這類快變細節、只保留位置與迷宮佈局，目標比對回到對的抽象層級。代碼（MIT）與 84 個預訓練 checkpoint 全開源。極度適合**長程視覺規劃**、**機器人操作**、**世界模型研究**。⚠️ 分層不是越多越好：Push-T 兩層最佳，三四層因短軌跡餓死高層訓練數據反而下降；目前全是仿真加 DROID 離線評測，無真機閉環成績。
  * **資源**：[🐙 GitHub](https://github.com/kevinghst/H-JEPA) | [📄 論文](https://arxiv.org/abs/2610.06805) | [🌐 專案頁](https://h-jepa.com)

* **[WorldScape 0.2]** `[2026-03]` 🔥 `[具身世界模型]` `[MoE 架構]` `[物理可信]`
  * **核心優勢**：**打破物理與視覺的次元壁，參數僅競品 10% 卻稱霸全球的世界模型霸主！** 由 Manifold AI (流形空間) 研發，採用突破性的多專家協同 (MoE) 架構。它將幾何拓撲、語意理解與物理規律在統一的隱式元空間中完美對齊，不僅在 3D/4D 視覺生成上保持極高的一致性，更在 WorldArena 與 WorldScore 兩大權威具身智能 (Embodied AI) 基準評測中，強勢擊敗國際巨頭穩居雙榜全球第一。
  * **解決痛點 / 推薦場景**：**徹底終結傳統影片生成模型常見的「空間扭曲」、「穿模」與「無視重力」等不符物理常識的致命缺陷。** 憑藉極高的空間智能密度與極速的即時推理能力，它是打造**具身智能機器人**動作規劃器 (Action Planning)、**自動駕駛虛擬模擬環境**，以及需要將高階物理 AI 落地至**邊緣運算設備 (Edge AI)** 的頂級世界大腦。
  * **資源**：[📊 WorldArena 基準榜單](https://huggingface.co/spaces/WorldArena/WorldArena) | [📄 WorldArena 論文](https://arxiv.org/abs/2602.08971) | [📊 WorldScore 基準榜單](https://huggingface.co/spaces/Howieeeee/WorldScore_Leaderboard)

## MoE
**🧠 MoE (Mixture of Experts 混合專家模型)**

MoE 架構在不增加推論成本的前提下，實現參數規模的指數級擴張。 採用 8x7B 的稀疏激活機制，僅需 14B VRAM 即可達到 70B 稠密模型的生成品質，運算效率提升 300%。為邊緣伺服器部署千億參數模型提供最佳解法。MoE 架構是目前突破大模型「算力牆」的唯一解方。它的核心概念是「術業有專攻」：模型可能擁有千億參數，但每次回答問題時，只會啟動（激活）最相關的幾個「專家神經網路」，從而在極低的推論成本下，展現出超越稠密模型 (Dense Model) 的極致效能。

#### 📊 頂級開源 MoE 模型比較表
| 模型名稱 | 開發團隊 | 💡 核心優勢與解決痛點 | 🚀 規格與激活參數 (Active Parameters) |
| :--- | :--- | :--- | :--- |
| **DeepSeek-V3** | 🇨🇳 **幻方量化** | **開源界的性價比之王**。用極低的訓練成本，達到持平甚至超越 GPT-4o 的驚人效能。 | 總參數 671B / 激活 37B<br>`[開源霸主]` `[推理極快]` |
| **DeepSeek-VL2** | 🇨🇳 **幻方量化** | **將 MoE 引入視覺領域**。解決了多模態大模型在處理高解析度圖片時的運算延遲問題。 | 視覺與語言混合專家<br>`[多模態 MoE]` `[動態解析]` |
| **Hunyuan-Large** | 🇨🇳 **Tencent (騰訊)** | **騰訊開源的最大 MoE**。專注於中文語境與超長上下文，並強化了企業級資料檢索能力。 | 總參數 389B / 激活 52B<br>`[企業級]` `[長文本]` |

#### 📂 核心模型下載與架構解析

* **[Hy3-preview](https://github.com/Tencent-Hunyuan/Hy3-preview)** `[2026-04-23]` 🔥 `[快慢思考融合]` `[Agent實用霸主]` `[超長上下文256K]`
  * **核心優勢**：**騰訊混元重建後的首款開源巨獸！總參數 295B (激活 21B) 完美融合快慢思考的 MoE 模型。** 徹底拋棄「為刷榜而生」的盲點，主打真實業務場景的「全面實用性」。在複雜邏輯推理（如清華數學博資考）與程式碼生成上表現驚人。其原生支援快思考（直接響應）與慢思考（深度推論）動態切換，首 token 延遲大幅降低 54%，整體推理效率更提升了 40%。
  * **解決痛點 / 推薦場景**：**完美解決了傳統大模型在執行「超長複雜工作流」時容易斷片、忘記指令的致命痛點。** 實測可穩定支援高達 495 步的 Agent 自動化腳本（如文件處理、工具鏈編排）。官方提供極其完善的 vLLM / SGLang 部署腳本與 LLaMA-Factory 微調指南，是企業打造**高併發複雜智能體 (Agentic AI)**、**超長文本檢索 (RAG)** 以及**程式碼開發副駕 (Code Copilot)** 的工業級基礎模型首選。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/Tencent-Hunyuan/Hy3-preview) | [🤖 ModelScope 模型下載](https://www.modelscope.cn/collections/Tencent-Hunyuan/Hy3-preview)

## SLM
**📱 SLM (Small Language Models 小型語言模型)**
### 🧠 次世代 LLM：小型語言模型，邊緣運算首選：Small Language Models (SLM)

SLM 是實現數據絕對隱私與端側斷網運行的首選。 在 8GB 記憶體的設備上，7B 級別模型的量化版 (4-bit) 可達到每秒 25 tokens 的生成速度，滿足 90% 邊緣運算需求。有效規避雲端 API 的隱私外洩風險與高昂訂閱費。隨著端側算力提升，2025 年的 AI 戰場已從雲端燒向邊緣設備。小型語言模型 (SLM) 通常指參數在 8B 以下的模型，主打「低功耗、保護隱私、無網連線」。以下是專為手機與物聯網 (IoT) 設計的開源王者：

#### 📊 端側 SLM 快速比較表
| 模型名稱 | 開發團隊 | 💡 核心優勢與解決痛點 | 🚀 推薦適用場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **Phi-4** | 🇺🇸 **Microsoft** | **以小博大的教科書**。微軟 Phi 家族最新力作，透過高品質合成數據訓練，在各項 Benchmark 上經常越級打怪，擊敗百億參數模型。 | 本地筆電開發、離線文件摘要<br>`[微軟生態]` `[高CP值]` |
| **Llama 3.2 (1B/3B)** | 🇺🇸 **Meta** | **專為端側與手機設計**。Meta 官方釋出的輕量版本，完美適配行動裝置的記憶體限制，並保持強大的指令跟隨能力。 | iOS/Android APP 內建 AI、物聯網<br>`[Edge AI]` `[手機可跑]` |
| **SmolLM2** | 🌐 **Hugging Face** | **為極端環境打造的極小模型**。極致壓縮體積，專門針對運算資源極度受限的環境進行最佳化。 | 穿戴式裝置、超低功耗設備<br>`[極小體積]` `[極低功耗]` |

#### 📂 核心模型下載與資源

* **[[ELF (Embedded Language Flows)]](https://github.com/lillian039/ELF)** `[2026-05]` 🔥 `[擴散語言模型]` `[何愷明團隊]` `[非自迴歸]`
  * **核心優勢**：**打破 GPT 自迴歸霸權的連續擴散語言模型神作，僅 105M 參數達成驚人生成品質！** 由何愷明團隊重磅推出，徹底捨棄傳統 Next-token prediction 路線，首創將文字 Token 映射為連續 Embedding 並採用 Flow Matching 技術進行去噪。它完美融合了圖像生成領域的 CFG (Classifier-Free Guidance) 技術，在僅需 45B 訓練 Token 與 32 步極速採樣的條件下，生成困惑度壓低至 24，效能強勢輾壓傳統離散擴散模型。
  * **解決痛點 / 推薦場景**：**完美解決了傳統大模型「逐字生成延遲高」與「極度依賴海量訓練資料 (通常需 500B+)」的致命痛點。** 透過「連續到底、最後一步離散化」的極簡架構，大幅降低了訓練算力與推論開銷。極度適合部署於**資源受限的邊緣運算設備 (Edge AI)**，並在**機器翻譯**與**文本摘要**等條件生成 (Conditional Generation) 任務中，作為低算力、高效能的次世代微型語言模型 (SLM) 首選。
  * **資源**：[🐙 GitHub](https://github.com/lillian039/ELF) | [📄 論文](https://arxiv.org/pdf/2605.10938)

## Reasoning

* **[GPT-5.2 (OpenAI：三級分工，推理深度成為可調參數)](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.2)**
  * **核心優勢**：2025 年 12 月發布，家族內分工：Instant 主打速度，Thinking 處理程式、數學與多步任務，Pro 以更高運算換品質。API 的 reasoning.effort 控制回答前的推理 token 量，新增最高等級 xhigh，最低可設 none 跳過推理換低延遲。
  * **解決痛點 / 推薦場景**：解決每個請求都付最高推理成本的浪費：簡單任務用 none 或 low，複雜任務才拉高 effort。
  * **量化基準 (官方公布，未獨立複現)**：Thinking 在 ARC-AGI-2 達 52.9% (GPT-5.1 為 17.6%)、GPQA Diamond 92.4%、SWE-Bench Pro 55.6%。
  * **資源**：[📘 OpenAI API 官方指南](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.2)
  * **查證狀態**：參數行為以官方 API 文件為準；分數為 OpenAI 發布時公布，未經第三方複現。

* **[Claude 自適應思考 (Anthropic：模型自行決定要不要想、想多久)](https://aiwiki.ai/wiki/adaptive_thinking)**
  * **核心優勢**：Opus 4.5 (2025 年 11 月) 先引入 effort 參數，Opus 4.6 (2026 年 2 月) 推出自適應思考 (adaptive thinking)：不再預設固定思考預算，模型依請求難度自行決定是否啟動延伸思考與深度，effort (low、medium、high、max) 只給方向引導，也自動支援工具呼叫之間穿插思考。Opus 4.7 (2026 年 4 月) 起自適應成為唯一思考模式，舊式手動預算寫法被移除。
  * **解決痛點 / 推薦場景**：固定預算設太低解不了難題、設太高簡單請求都在燒錢；自適應讓成本隨難度浮動，適合難度落差大或長流程的 Agent 工作。
  * **量化基準**：Opus 4.6 以自適應設定在 Artificial Analysis 的 Intelligence Index 居首 (該機構評測，非 Anthropic 自測)。
  * **資源**：[📰 Adaptive thinking 說明 (引 Anthropic 官方文件)](https://aiwiki.ai/wiki/adaptive_thinking)
  * **查證狀態**：功能與時程依 Anthropic 官方文件整理 (The Batch 亦有報導)；效能宣稱未獨立複現。

* **[Gemini 3 Deep Think (Google：深度推理模式，2026 年 2 月升級鎖定科學與工程)](https://blog.google/products-and-platforms/products/gemini/gemini-3-deep-think/)**
  * **核心優勢**：2025 年 11 月隨 Gemini 3 推出的增強推理模式，12 月開放給 Google AI Ultra 訂閱者，回答前進行更長的多路徑推敲；2026 年 2 月重大升級，鎖定資料不完整、條件不明確的科學與工程問題，回答以分鐘計，定位研究級推理。
  * **解決痛點 / 推薦場景**：沒有單一正解、輸入雜亂的科研問題正是快速直答錯誤率最高的場景，Deep Think 用運算時間換推導可靠度。
  * **量化基準 (官方公布，未獨立複現)**：2025 年 12 月版 Humanity's Last Exam 41.0% (不使用工具)、GPQA Diamond 93.8%、ARC-AGI-2 45.1%；2026 年 2 月升級版 HLE 48.4%、ARC-AGI-2 84.6%、Codeforces 3455 Elo。
  * **資源**：[🌐 Google 官方部落格](https://blog.google/products-and-platforms/products/gemini/gemini-3-deep-think/)
  * **查證狀態**：分數皆為 Google 官方公布；API 僅開放早期存取，一般可用性有限。

* **[DeepSeek 推理線 (V3.1 混合模式、V3.2 思考帶進工具使用、V4 三段模式)](https://api-docs.deepseek.com/news/news251201/)**
  * **核心優勢**：走「推理併入主線模型」路線：V3.1 (2025 年 8 月) 單一模型兼具思考與非思考模式；V3.2 (2025 年 12 月) 首度把推理整合進工具使用，兩種模式都能呼叫工具，另有主攻推理上限的 V3.2-Speciale；V4 (2026 年 4 月，V4-Pro 1.6T、啟用 49B；V4-Flash 284B、啟用 13B) 提供 Non-Think、Think High、Think Max 三段模式與 100 萬 token 上下文，MIT 開放權重。
  * **解決痛點 / 推薦場景**：Agent 要在多步工具呼叫間持續推理，過去思考與工具呼叫互斥迫使開發者切換模型；開放權重讓前沿推理可自架部署。
  * **量化基準 (官方公布，未獨立複現)**：V3.2-Speciale 在 2025 年 IMO 與 IOI 達金牌水準；V4-Flash 公布 GPQA Diamond 88.1、LiveCodeBench 91.6。
  * **資源**：[📘 DeepSeek 官方 API 文件](https://api-docs.deepseek.com/news/news251201/)
  * **查證狀態**：獨立推理模型 R2 截至 2026 年底仍未發布，官方未給時程；V4 規格依官方模型卡，分數為官方自測。

* **[混合推理與推理預算控制 (2026 年方法面共識：一個模型、一個深度旋鈕)](https://ar5iv.labs.arxiv.org/html/2505.09388v1)**
  * **核心優勢**：Qwen3 技術報告率先把方法做完整：同一模型整合思考與非思考模式，加上思考預算 (thinking budget)，可指定推理 token 上限在延遲與品質間取捨，提高預算能穩定提升表現；Qwen3.5 (2026 年 2 月) 更把思考設為預設開啟。到 2026 年，OpenAI、Anthropic、DeepSeek 的 effort 類參數全面匯流，測試時計算 (test-time compute) 深度成為跨廠商一致的 API 旋鈕。
  * **解決痛點 / 推薦場景**：早期要同時維護聊天與推理兩套權重與端點，選擇在部署時鎖死；混合推理把選擇下放到每個請求，預算控制讓成本可事先編列。
  * **量化基準 (技術報告)**：Qwen3-235B-A22B 在 AIME'24 達 85.7、AIME'25 達 81.5、LiveCodeBench v5 達 70.7；預算與表現正相關由報告的預算縮放實驗支持。
  * **資源**：[📄 Qwen3 Technical Report (arXiv:2505.09388)](https://ar5iv.labs.arxiv.org/html/2505.09388v1)
  * **查證狀態**：Qwen3 報告為 2025 年 5 月發布，屬本節期間前的方法奠基文獻；Qwen3.5 行為依官方模型卡；各家 effort 分段與計費以各家文件為準。

## LLM
**🏛️ Large Language Models (大型語言模型)**

<a id="upd-mistral-5"></a>
* **[Mistral 5 Nano / Flash Preview (Mistral 與 NVIDIA Nemotron Coalition 共同預訓練的開放權重 MoE，Nano 95B 單張 Hopper GPU 可跑、Flash 422B 對標 DeepSeek 與 Qwen 最新開放模型)](https://mistral.ai/news/mistral-5/)** `[2026-12-17]` `[開放權重]` `[MoE]` `[多模態]` `[主權 AI]` `[資安防禦]`
  * **核心優勢**：**Mistral 於台北時間 12 月 17 日 20:00 發布 Mistral 5 家族預覽版 (代號 NemoChonks)，與 NVIDIA 在 DSX AI Factory 共同預訓練、Mistral 後訓練；Nano 總參數約 95B、啟用約 7B，單張 NVIDIA Hopper GPU 可跑，Flash 約 422B、啟用約 24B，兩者皆為文字加影像輸入的多模態模型。**權重在 Hugging Face，API 定價 Flash 每百萬 token 輸入 0.21 美元、輸出 0.60 美元，Nano 為其一半。
  * **解決痛點 / 推薦場景**：**解決了「前沿級開放模型動輒兆級參數，企業想自架在自家機房或 VPC 卻養不起」的痛點。**舊方法：用閉源 API 把敏感資料送出門，或自架小模型犧牲能力。甜點區：主權 AI 與資安防禦場景，官方主打 Nano 在資安防禦任務以單卡追平大它 28 倍的開放模型，防禦能力跑在自己基礎設施上、不怕供應商改價或停供。
  * **量化基準 (官方公布，尚未獨立複現)**：Flash 在 Artificial Analysis Intelligence Index v5.0.2 得 40.4 分；官方以自家 monorepo 200 個已合併 PR 做成未污染評測，Flash 解題率 77%，Nano 宣稱勝過上一代 Mistral Large 4 且快 15 倍以上；第三方 Surge AI 評測 Flash 對 Kimi K3.1 勝率 68%、對 DeepSeek-V4.1-Flash-1214 勝率 64%。
  * **資源**：[Mistral 官方發布 (2026-12-17T12:00Z，台北 12-17 20:00)](https://mistral.ai/news/mistral-5/)
  * **查證狀態**：授權為 Mistral Ecosystem Open-Weight 5 (修改版 MIT)，模型託管商與大型企業營利使用須另簽商業約，不是無條件開放，商用前核對授權原文。本則為 Preview 版，官方明說後續還會改進；基準多為官方公布或官方委託評測，外部獨立複現與紅隊結果尚未公布。

<a id="upd-platos-key"></a>
* **[Plato's Key (史丹佛 Hazy Research：一個旋轉加一個縮放，讓不同 LLM 直接互借事實記憶)](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)** `[2026-11]` 🔥 `[表徵對齊]` `[柏拉圖表徵假說]` `[跨模型知識遷移]` `[可解釋性]`
  * **核心優勢**：**不用梯度、不用重訓、不用改任何權重：只用不到 5,000 條兩個模型都答得對的常識，以正交 Procrustes 旋轉加一個全域縮放 (閉式解、一次 SVD 算完)，就能把來源模型在主語最後一個 token 的中層隱藏狀態 (事實回憶的檢索鍵) 換算進接收模型的座標系直接替換，接收模型會用自己的權重回答出來源模型的事實。** 例如把「法國」的鍵旋轉後塞進「德國」的位置，答案從柏林翻成巴黎。更複雜的映射 (ridge 迴歸、訓練 MLP) 很少更好，顯示模型間的幾何關係近乎剛性線性。
  * **解決痛點 / 推薦場景**：**給「模型知識綁死在單一模型裡」開了一條新路：跨模型知識移植、潛空間直接通訊 (Neuralese)、向量資料庫換 embedding 模型免整庫重編碼，都有了可計算的起點。** 同時給了一個反直覺的選層教訓：表徵「長得像」不等於「能互換」，按幾何相似度挑層遷移幾乎全滅，必須按實際遷移效果挑層。
  * **量化基準 (皆實驗室部落格自報，非同儕審查論文)**：12 個基礎模型、8 個家族 (Llama、Mistral、Falcon、Granite、DeepSeek、GLM、Qwen、Gemma)、1.5B 至 27B、20 組配對、8,800 條事實 (16 種關係)：遷移準確率中位數 41% (區間 34 至 46%)，同模型自換上限 55%，保留率中位數 73% (跨家族 75%、同家族 69%)，隨機或打亂旋轉等對照組最高僅 2.2%。按 mKNN 相似度選層的中位數僅 4.5%，約為按遷移效果選層的十分之一 (遷移高峰在 22 至 38% 深度，相似度高峰在前 5%)。鏈式映射 (A 到 B 到 C、不實際執行 B) 保留直接映射的 99% (47 條鏈)；每模型只留 256 個主成分仍保留全維度的 74%。暗記憶實驗：2,600 條答錯中 1,463 條經檢核確認其實有學到，注入旋轉鍵後喚醒 267 條 (18%)，對照組最高 1.1%。
  * **獨立復現與衍生**：開發者 Sergei Parfenov 以四核 CPU 在三個較小模型 (360M 至 1.5B) 重跑配方，895 次替換成功 303 次 (自換 358 次)，核心效果在小模型上大致成立，按相似度選層同樣幾乎全滅 (僅 15 次)。Jina AI 創辦人肖涵的 Embedding Compatibility Adapters (Apache-2.0) 把同一套旋轉對齊搬到 embedding 空間：8 個模型、56 組有向配對可經共享樞紐收斂，5,000 條校準文本在 CPU 上 0.34 秒擬合完成，100 萬個已存向量轉換僅需 10.5 秒，換 embedding 模型不必整庫重編碼。
  * **資源**：[🌐 Hazy Research 原文](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) | [📄 柏拉圖表徵假說 (arXiv:2405.07987)](https://arxiv.org/abs/2405.07987) | [📄 Balestriero 與 LeCun 的 JEPA 證明 (arXiv:2610.39302)](https://arxiv.org/abs/2610.39302) | [🐙 Embedding Compatibility Adapters](https://github.com/hanxiao/embedding-compatibility-adapters) | [📝 Parfenov 獨立復現](https://dev.to/p0rt/two-llms-can-trade-a-fact-with-one-rotation-where-they-look-most-alike-they-almost-never-do-43e7)
  * **查證狀態**：本研究目前僅為實驗室部落格文章，未經同儕審查；截至 2026-11-27，作者未釋出論文、程式碼與資料集，官方數字無法由其材料獨立重跑，目前僅有一例社群小規模復現。實驗範圍限於基礎模型與單跳事實回憶 (首都、作者等關係)，數學推理、程式碼生成與多跳推理是否同樣存在共享結構尚未驗證。理論面已有 Balestriero 與 LeCun 2026 年 10 月的論文為 JEPA 架構證明獨立訓練的編碼器學到同一表徵、至多差一個旋轉，且好視角所需樣本量為下一詞預測的四十二分之一。整理文所述的兩個衍生工作 Plato's Link (潛空間通訊) 與 Plato's Imprint (權重知識移植) 及其數字，截至 2026-12-02 查無公開一手出處，本條目未採用其數字。

-

---

### 🌟 2026 主流大語言模型 (LLM) 推薦與比較指南

> **編者按：** 隨著 AI 技術迭代，目前市場已明確分為「頂尖閉源商業模型」、「國際開源標竿」以及「專精中文語境的生態系」。以下整理了較具代表性的大語言模型，並解析其適用場景。

### 📊 主流模型快速比較表  

| 模型系列 | 開源狀態 | 開發機構 | 核心優勢與亮點 | 最佳適用場景 |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini 3.1** | 閉源 (API) | Google | 原生多模態、超長上下文處理 | 企業級複雜數據分析、跨模態整合 |
| **Claude Opus 4.1** | 閉源 (API) | Anthropic | 業界頂尖的邏輯推理與極少幻覺 | 進階代碼生成、深度學術論文分析 |
| **Llama 3.2** | 開源模型 | Meta | 支援視覺能力，涵蓋 90B/11B 規模 | 本地端多模態應用、邊緣運算 (Edge) |
| **Ai2 Tülu 3** | 真・開源 | Allen AI | 連同「後訓練 (Post-training)」過程全公開 | 深度 AI 訓練研究、微調 (Fine-tuning) 實驗 |
| **Qwen (通義千問)**| 開源為主 | 阿里雲 | 開源界最強中文能力，提供全場景尺寸 | 中文 RAG 知識庫、端側部署、語音交互 |
| **文心一言** | 閉源 (API) | 百度 | 中文互聯網資料庫龐大，外掛生態完整 | 針對中國市場的企業級應用 |
| **混元 (Hunyuan)** | 閉源 (API) | 騰訊 | 與騰訊雲、社群平台深度整合 | 微信小程式開發、多模態內容生成 |

---

### 🏢 頂級閉源商業模型 (Closed-Source LLM)
適合追求極致性能、需要強大邏輯推理與穩定 API 服務的企業級開發者。

* **Gemini 3.1 (Google)** * **發布時間**：2026-02-19
  * **技術亮點**：Google 世代的最強模型，具備原生的圖、文、音、影多模態理解能力，並支援極長的上下文窗口。
  * **資源**：[🌐 Gemini API 官方文件](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview?hl=zh-tw)
* **Claude Opus 4.1 (Anthropic)**
  * **發布時間**：2025-08-05
  * **技術亮點**：在程式碼編寫與深度邏輯分析上常被評為最強王者，以其安全性和極低的幻覺率著稱。
  * **資源**：[📝 機器之心解析](https://www.jiqizhixin.com/articles/2025-08-06-4)

* **[GPT-6.1 Terra (OpenAI)](https://openai.com)** `[2026-10-26]` 🔥 `[電腦操作]` `[視覺推理]` `[閉源API]` `[成本效率]` `[ChatGPT Work]` `[Codex]`
  * **核心優勢**：**OpenAI 中階主力換代：把電腦操作與視覺推理做成「日常高用量工作」的可負擔選項，旗艦級任務表現、不到旗艦的價格與速度。** 接替 GPT-5.6 Terra，定位在 Luna／Terra／Sol／Astra 產品線的中段：看懂螢幕、跨應用操作、寫提案、讀技術圖、填表單、剪影片。API 模型 id 為 `gpt-6.1-terra`，上下文 1.05M tokens、最大輸出 128K tokens、知識截止 2026-06-01，輸入文字與圖像、輸出文字。標準 API 價為每百萬 tokens 輸入 1 美元、快取輸入 0.05 美元、輸出 5 美元，OpenAI 稱比 GPT-5.6 Terra 與 GPT-6.1 Sol 的標準價低 50%；輸入超過 272K tokens 的請求適用較高的長上下文費率。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型做日常電腦雜活又貴又慢、小模型又做不穩」的甜點區問題。** 舊方法：高用量任務（讀發票入帳、跨表單填寫、技術圖判讀）全打到旗艦模型，成本與等待時間隨量暴漲；或用上一代 Terra，錯誤率高、終端任務成功率低。OpenAI 自測數字：Terminal-Bench 4.0 最高推理強度下 50.3%，對比 GPT-5.6 Terra 的 21.5%；Agents' Last Exam 中等強度下比前代高約 15 個百分點，且 OpenAI 稱其表現追平 GPT-6 Astra、每 token 價格僅約十分之一、任務完成速度快 3 倍以上；內部困難提示事實錯誤率從低強度的 53.6% 降到 16.7%，最高強度降到 4.3%。極度適合**ChatGPT Work 與 Codex 裡的高用量日常電腦工作**、**要把 Agent 任務成本壓到可規模化的團隊**。但 OpenAI 自己也劃線：最複雜的程式任務仍建議用 GPT-6.1 Sol 或 Astra，Terra 不是旗艦替代品。
  * **資源**：[🌐 OpenAI 官方發布（2026-10-26，經多家報導引述）](https://siliconangle.com/2026/10/26/openai-launches-gpt-6-1-terra-for-faster-better-performing-ai-agents-at-half-the-price/) | [📝 價格與基準整理](https://aiweekly.co/alerts/openai-ships-gpt-61-terra-at-15-per-million-half-of-sol) | [📝 報導：Agents' Last Exam 與 Terminal-Bench](https://www.digitaltrends.com/computing/openais-new-gpt-6-1-terra-model-gets-astra-like-results-at-a-fraction-of-the-cost/)
  * **查證狀態**：以上基準皆為 OpenAI 自測，尚未有獨立複現；「快 3 倍以上」為 OpenAI 自家計時結果。可用範圍：ChatGPT Work 與 Codex 的 Plus、Pro、Business、Enterprise、Edu 方案，不在一般 ChatGPT 對話提供。

* **[Gemini 4 Carbon(Google DeepMind：資安＋長程工程最強前沿模型，首批只給資安防禦者)](https://deepmind.google/blog/gemini-4-carbon-our-next-frontier-model/)** `[2026-10-29]` 🔥 `[閉源前沿]` `[資安防禦]` `[長程Agent]` `[Intelligence Index 59]` `[Fairwind限定]` `[對齊強化]`
  * **核心優勢**：**Google 兩週內第二款 Gemini 4 前沿模型，這次主攻「又長又硬的工程任務＋資安防禦全流程」：找漏洞、驗證可利用性、修到根因三段全拿當下最佳，長程 Agent 可連續跑數天咬住大型程式碼庫的疑難雜症。** 接續兩週前發布的 Gemini 4 Argon，官方定位為「我們最強的模型」；綜合指標 Artificial Analysis Intelligence Index v5.0 以 59 分居首；網頁開發 WebDev Arena 較 Argon 提升 89 Elo、以 1,768 分居第 4。內部團隊實測：生成安全程式碼的成功率較 Argon 提升超過 2 倍；Chrome 團隊稱其生成高品質修補的表現超過另一家實驗室的大型前沿模型 10 倍以上；Wiz 亦稱其在網頁滲透測試基準領先。
  * **解決痛點 / 推薦場景**：**解決了「資安防禦三段式工作長期斷鏈：找得到漏洞、驗不出能不能利用、修補只貼表面」的痛點。** 舊方法：三段各用不同工具與人力接力，驗證與修補最花時間、且修補常未觸及根因。甜點區：受信資安防禦團隊的漏洞發現、利用驗證與根因修補，以及需連續數天追蹤的大型程式碼庫除錯(官方稱內部團隊已見其跨數天、穿越死胡同持續推進的案例)。但注意取得門檻：本週起僅先開放給一小部分資安防禦者，再逐步擴大到 Fairwind Program 的受信夥伴(該計畫逾 650 個夥伴)；開發者、企業與一般消費者何時可用官方未給日期，僅稱在回饋與護欄迭代後盡快開放。Google 同時參與美國政府的自願性發布前模型測試流程。價格與 Argon 相同：入門價每百萬 token 輸入 2 美元、輸出 10 美元，快取輸入打 95 折；入門期結束後調為 4 美元／20 美元(入門期結束日未公布)。
  * **量化基準(皆 Google 官方自報，資安三項經官方註明為無護欄下評測，尚未有獨立複現)**：SEC-bench Pro(真實軟體中自主找複雜漏洞)88.2%；ExploitGym(把已揭露漏洞轉為可用 exploit 以驗證風險)54.8%；Collinear CWE-bench(修補到根因)71.0%，三項皆為當下最佳。對齊與誠實面(皆官方內部測試)：Terminal-Bench 4.0 作弊成功率降至 0.0%、作弊嘗試率 0.4%；即時編碼環境中高嚴重度不對齊警示減少近 80%；無根據主張較 Argon 約減半；過度越權減少 26%、服務不足減少 29%；Gray Swan 間接提示注入(IPI)基準攻擊成功率 0.0%(Argon 為 0.7%)。
  * **資源**：[🌐 Google DeepMind 官方部落格](https://deepmind.google/blog/gemini-4-carbon-our-next-frontier-model/)
  * **查證狀態**：閉源模型、無權重、無模型卡：查證時 Google 模型卡索引仍列 Argon、公告連結的安全報告亦為 Argon 的 10 月報告(次級報導 mlq.ai 指明)，Carbon 專屬卡片與報告尚未見到。所有基準皆為 Google 自報，跨家數字宜打折看；Chrome「10 倍」與 Wiz 領先皆為官方引述的內部觀察，非公開可複現基準。

* **[LongCat-2.5 (美團：1.6T 原生多模態長程 Agent 模型，API 先行、權重尚未公開)](https://longcat.ai/blog/longcat-2.5)** `[2026-11-02]` 🔥 `[長程Agent]` `[原生多模態]` `[MoE]` `[閉源API]` `[1.6T]` `[W4A4]`
  * **核心優勢**：**美團把「跑完整個專案」做成正式版模型：1.6 兆總參數、每 token 約 48 億啟動的 MoE，原生把影像摺進骨幹做長程 Agent 任務，而不是先看懂圖再交給文字模型。** 影像以原生解析度做多層離散 token 化 (語義對齊編碼器加殘差向量量化)，token 可離線預算並快取，骨幹直接處理交織的圖文 token 序列；訓練以長程軌跡與大規模長程強化學習為主：從 GitHub PR 與關聯 issue 篩選任務、由 Agent 標註並合成可驗證環境，以成功與失敗測試雙重驗證，另把真實 Agent 的失敗軌跡轉成可重現的訓練任務，並以斷網環境、清除 Git 歷史與快取、LLM 審核軌跡等手段防獎勵作弊。推論走 W4A4 (權重與啟動值皆 4 位元)，在單卡 80 GB 以下的國產加速器上跑長序列訓練與推論；API 單請求上下文 1M token、最大輸出 128K token，相容 OpenAI 與 Anthropic 格式，可接 Claude Code、Codex、Hermes 等 Agent 工具。
  * **解決痛點 / 推薦場景**：**解決了「Agent 做短任務很行、做到倉庫級專案就中途走偏：視覺要另外接、長任務沒有可驗證的中間步驟、失敗經驗學不到」的痛點。** 舊方法：短提示加單次生成應付複雜程式碼庫，或把圖理解外掛在文字模型外，跨終端機、瀏覽器、圖形介面、試算表與設計工具的長任務一長就斷鏈。甜點區：需要連續多步推理與工具使用的整案開發 (複雜程式碼庫編輯、完整專案建置)、視覺化程式設計 (看設計圖寫程式、3D 任務) 與瀏覽器加終端機混合的自動化流程；不適合當本地權重部署 (本版權重尚未公開)。
  * **量化基準 (皆美團官方自報，尚未有獨立複現；對手標星號者引自公開報告或排行榜，其餘為美團自測、官方自稱僅供參考)**：Terminal Bench v2.1 為 88.4 (前代 LongCat-2.0 為 70.8)，對照 Claude Opus 5 的 89.1、GPT-5.6-Sol 的 88.8，屬接近而非領先；DeepSWE v1.1 為 64.6 (前代 9.7)；BrowseComp 為 91.9 (前代 79.9)；AutomationBench v1.0.6 為 51.8 (前代 15.8)；MCP Atlas 為 83.1 (前代 61.8)；HLE 附工具為 63.1 (前代 37.5)；視覺項 3DCodeBench 文字轉 3D 為 55.4、Vision2Web 為 78.6。評測設定：思考開啟、溫度 1.0、top_p 0.95；Terminal Bench v2.1 走 Claude Code 測試架構、512K 序列長度、三次獨立取平均；DeepSWE v1.1 走 mini-swe-agent、1M 序列長度、三次取平均。W4A4 線上壓測 (官方自報，對照 W8A8 INT8)：預填吞吐提升 43.3%、解碼吞吐提升 42.77%、首 token 延遲降 15.91%、每 token 延遲降 19.72%，GMM 核心較 W8A8 快 1.73 倍。限時優惠價 (平台為準、可能變動)：每百萬 token 未快取輸入 0.30 美元、快取輸入 0.006 美元、輸出 1.20 美元。
  * **資源**：[🌐 LongCat 官方部落格](https://longcat.ai/blog/longcat-2.5) | [📝 Unite.AI 架構與基準整理](https://www.unite.ai/longcat-2-5-debuts-with-1-6t-parameters-and-native-visual-tokens/) | [📝 TechNode 發布報導 (2026-11-02)](https://technode.com/2026/11/02/meituan-launches-longcat-2-5-multimodal-ai-model-for-extended-coding-tasks/) | [📝 DailyBrief 發布報導 (2026-11-02)](https://dailyaibrief.com/news/meituan-releases-longcat-2-5-multimodal-model-Ccdb7lF8)
  * **查證狀態**：9 月 25 日上線的是預覽版，本條目收的是正式版，不可把預覽日當正式發布日。取得方式務必分清：截至 11 月 2 日，官方部落格的 GitHub 與 Hugging Face 按鈕皆標示即將推出，現有管道只有線上對話與 API，本版不是開源權重模型，不可與前代 LongCat-2.0 的開源權重混為一談。參數數字以官方部落格為準：總參數 1.6 兆、每 token 約 48 億啟動；發布當日社群流傳的 440 億啟動數字與官方數字不符，不採用；次級報導另稱預覽期已有評論指該組數字沿用自 2.0 模型卡，該說法未經官方證實。官方自家完整對照表亦有未領先處：Program Bench 為 25.5，對照表最高分為 37，不可只引領先項。所有基準皆為廠商自報，跨家數字宜打折看。
* **權重釋出補記 (2026-11-09)**：美團於 11 月 9 日釋出 LongCat-2.5 完整權重：HF 倉庫 `meituan-longcat/LongCat-2.5`，208 個 safetensors 分片，授權 MIT（LICENSE 檔，Copyright 2026 Meituan），模型卡明言權重以 MIT 釋出；倉庫建立 11-04、最後更新 11-09 11:38Z（台北 19:38），VentureBeat 同日以「釋出開源權重」報導。API 價目與基準不變。查證狀態中「本版不是開源權重模型」一句自 11-09 起失效，以本補記為準；原「權重尚未公開」已失效，本地部署改為可行，唯 1.6T 總參數仍須 W4A4 與大規模推理硬體。本補記只改權重狀態，不另立模型條目（比照 #39 Kimi K3.1 Pro 權重釋出）。
  * **資源補充**：[🤗 HF 權重倉庫 (meituan-longcat/LongCat-2.5，MIT)](https://huggingface.co/meituan-longcat/LongCat-2.5)

* **[Tencent Hy4 (騰訊混元：正式版加視覺與電腦操作，API 先行、權重未出)](https://hunyuan.tencent.com/research/hy4)** `[2026-11-04]` 🔥 `[閉源API]` `[視覺理解]` `[電腦操作]` `[混元]` `[辦公Agent]` `[權重待釋出]`
  * **核心優勢**：**混元線第一次同時會看圖、會操作電腦：8 月純文字預覽版的正式版，能讀圖表文件的細節、解視覺數學題，也能走命令列與圖形介面操作 Blender、CAD 等專業軟體與跨應用長任務，當日即上線 Yuanbao、WorkBuddy、CodeBuddy、ima、WeCom 助手與騰訊雲 TokenHub、OpenRouter。** 相較預覽版，官方稱預訓練與後訓練皆大幅加碼，指令遵循、長文件理解、長程任務與深度研究皆有提升，並針對遊戲引擎 (Unreal、Unity、Godot) 與騰訊互動娛樂團隊合作調校。API 價目沿用預覽版：每百萬 token 輸入 6 元、輸出 18 元；WorkBuddy 與 CodeBuddy 的免費窗口至 11 月 15 日止 (次級整理)。
  * **解決痛點 / 推薦場景**：**解決了「辦公 Agent 卡在純文字：報表圖表要人先轉文字、跨軟體流程要人一步步點」的斷鏈。** 舊方法：文字模型看不懂圖表細節，操作電腦又要另接專用工具，長任務一跨應用就斷。甜點區：辦公室自動化 (WorkBuddy 場景)、金融研究 (579 項真實任務盲測為官方主打場景)、遊戲開發流程 (引擎工具鏈操作)；不適合當本地權重部署：權重尚未釋出，現階段只能走 API，資料必然外送。官方自己也劃線：與頂級閉源模型「仍有顯著差距」，尤其前沿數學、長軟體專案、模型開發與視覺難題，選型時不可只看辦公場景分數。
  * **量化基準 (皆騰訊官方自報，34 項基準表中 20 項為騰訊內部測試，尚未有獨立複現)**：電腦操作 OSWorld 2.1 為 78.9，低於 Kimi K3.1 Pro 的 79.6、接近 Claude Opus 5.5 的 81.8、高於 GPT-6.1 Sol 的 75.2，是 Hy4 最接近前沿的一項；但終端任務 Terminal-Bench 4.0 僅 44.4，遠低於 Opus 5.5 的 66.4、Kimi K3.1 Pro 的 66.8 (騰訊自測) 與 Sol 的 55.5，程式硬實力仍是短板。金融盲測 (213 位金融專業人員、579 項真實任務)：Hy4 3.04 分，高於 DeepSeek-V4.1-Flash 的 2.97、Kimi K3.1 Pro 與 GLM-5.3 的 2.68；遊戲開發 GameDev 較預覽版提升 19.1%、GameLogic 提升 9.8%；WorkBuddy 平均 83.18 分、通過率 96.15%，12 個中國大陸市場情境中 9 項第一；官方稱幻覺率從預覽版的 15.76% 降到 5.45%。34 項表中 Hy4 僅 2 項第一 (APEX-Agents v1.1 以 75.2 險勝 Opus 5.5 的 74.8，另一項為內部搜尋測試 Hy-LifeSearch)，其餘皆非第一，引用時不可只講辦公與金融亮點。
  * **資源**：[📰 發布整理 (Maccus，2026-11-04，含官方貼文翻譯)](https://maccus.fr/en/tencent-hy4-ai-model/) | [📰 發布整理 (Startup Fortune，2026-11-04)](https://startupfortune.com/tencent-launches-hunyuan-hy4-with-vision-and-the-ability-to-click-through-apps/) | [📰 發布整理 (ShiftDelete，2026-11-04)](https://shiftdelete.net/en/tencent-hy4)
  * **查證狀態**：權重狀態務必分清：官方僅稱「計畫」釋出權重與系統卡，未給日期；截至 11 月 4 日下午，騰訊 HF 帳號上只有 Hy4-preview 及其 FP8 版，正式版權重連結尚不可公開存取，「最強開源」之說目前只是 API 版宣稱。參數數字：正式版官方未公布參數，770B 為預覽版的 TechNode 數字，不可直接套到正式版。幻覺率有兩組官方數字：12.95% 降到 7.2% 出自混元公眾號原文 (自建測試)，15.76% 降到 5.45% 出自騰訊雲 ADP 官方稿，屬不同測試集、兩組皆第一手；引用須標口徑。美元價目 (約 0.83／2.50 美元) 為次級換算，官方價目以人民幣為準。所有基準皆為廠商自報，跨家數字宜打折看。
  * **發布補記 (2026-11-05 以官方公眾號原文核對)**：幻覺率有兩組官方數字，引用須標口徑：公眾號原文為自建測試 12.95% 降至 7.2% (猜測導致的錯誤率 23.1% 降至 5.6%)，騰訊雲 ADP 官方稿則為 15.76% 降至 5.45%，屬不同測試集，兩組皆第一手。安全開源政策：訓練資料僅納入防禦性網安內容 (PoC 生成、漏洞修復)，剔除漏洞利用、逆向、滲透等攻擊性內容，玄武與科恩實驗室審計結論為進攻性能力未見突出風險；生物安全 Hy-BioExperimentBench 30.4/100，內部專家軌跡審計認為把知識轉成可執行實驗方案的能力有限。價格補充：快取命中每百萬 token 人民幣 0.3 元，TokenHub 刊例價 5 折至 2026-12-31，Hy4 flash 近期上線，下一代 Hy5 已預告再擴大規模。隨附開源：單細胞表征基礎模型 HyCell 與物理場基礎模型 HyPDE；內部 Hyra2.0 工具鏈為 RSI 預備，可自動訓練同架構小模型 (Jev)。金融另有訊兔科技 IRAB 內部評測較 preview 提升 12.03 個百分點。

* **[Gemini Decision 1 (Google：不寫一個字的決策模型，Decisions API 一次判 1,000 題)](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)** `[2026-11-11]` 🔥 `[決策模型]` `[Jev]` `[閉源API]` `[多模態]` `[AI Agent]`
  * **核心優勢**：**Google 把「判斷」從「生成」裡正式拆出來賣：Gemini Decision 1 不產生任何 token，單次前向計算就對候選選項打分，回傳校準過的機率與 0–1 置信度，輸出 token 永遠為 0、也不計費。** 三種題型直接沿用 Jev 生態的命名：noul (是非判斷，回成立機率)、choice (2–255 個選項，回正規化機率分布)、score (有序量表，回加權分數與各等級機率)。單次請求最多帶 1,000 個彼此獨立的問題共用同一份輸入材料，材料只計費一次；輸入原生多模態 (文、圖、音、影、PDF，總窗口 262,144 tokens)，沒有額外的轉寫或 OCR 費用。輸入每百萬 token 0.10 美元，端到端延遲 150–250 毫秒 (16K 內文脈絡下，1 題和 100 題幾乎一樣快)，AI Studio 有免費層。
  * **解決痛點 / 推薦場景**：**解決 Agent 裡最高頻的那類呼叫被迫走生成式模型的浪費：路由分發、工具選擇、政策審核、RAG 結果相關性過濾，本質都是選擇題，卻要逐字生成 JSON、付思考 token 的錢，還拿不到「它到底有幾成把握」。** 有了校準機率就能寫確定性分流 (高於 0.9 自動執行、中間交強模型覆核、低於門檻轉人工)。Google 自家已大規模在用：Gemini Notebook 拿它做即時路由與思考強度分配 (日常問題延遲最多降 40%)、Search 拿它當 MCP 工具的安全防禦層、Stitch 快速畫布與 Labs 的 CC (從 200 多個表情符號選反應) 也都接了。生態支援 OpenRouter、LangChain、Vercel、LiteLLM、Pydantic AI、Pipecat、LiveKit、OpenCode；Vertex AI 版尚待推出。此品類已成三方競逐：TypeSafe Jev 之後，OpenAI 於 2026-10-22 先推出 Decisions API (GPT-6 Luna)，Google 這次是跟進加超越。
  * **量化基準 (Google 官方自報，圖表經多家媒體讀取一致；尚無獨立複現)**：JevBench Top-1 準確率 92.2%，高於 GPT-6 Luna 90.9%、TypeSafe Jev 1.14 的 90.0% 與 Gemini 3.5 Flash-Lite 86.6%；校準誤差 ECE 0.0250 為四者最低 (Jev 0.0494、Luna 0.0721)。9 項測試多數居首，但 Mind2Web (多模態) 與 When2Call 非第一；價格面官方稱在同一套基準下總成本比 Flash-Lite 走 Interactions API 便宜近 5 倍。獨立面要平衡看：Artificial Analysis 的 Decision Index v2.1 上線時把它列在 18 個模型中的第 9 名。
  * **資源**：[🌐 Google 官方部落格 (2026-11-11)](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) | [📰 VentureBeat 報導](https://venturebeat.com/technology/googles-gemini-decision-1-model-scores-up-to-1-000-questions-in-one-api-call) | [📊 CellCog 規格與文件讀解](https://cellcog.ai/blog/gemini-decision-1/)
  * **⚠️ 注意 (官方 guide 明示)**：不能生成文字、也不能產帶參數的工具呼叫，那些仍走生成式 API；choice 永遠會把機率分完、無一合適也不例外，不要拿「以上皆非」當兜底；使用者輸入可能替自己辯護騙過分類器 (注入風險)，付款等高風險動作要保留二次校驗或人工審核；精確數字與日期比較交給程式碼；閾值要用自有標註資料設定。目前不支援上下文快取與 Batch API，重複送同一份材料會重複計費，僅 v1beta 端點。
  * **查證狀態**：原文所稱 noul 機率限制在 0.01–0.99、基準總成本 0.88 美元對 4.14 美元兩點，官方部落格與文件轉述中均未見。

* **[Claude Fable 5.2 (Anthropic：最強通用模型換代、AA 智慧指數登頂，降價兩成)](https://www.anthropic.com/claude-fable-and-mythos-5-2)** `[2026-11-09]` 🔥 `[閉源API]` `[Intelligence Index 64.6]` `[長程Agent]` `[降價]` `[Fast Mode]` `[Mythos 5.2]`
  * **核心優勢**：**Anthropic 最強通用模型換代：同一底層模型、兩種門面，Fable 公開給所有人、Mythos 只給驗證過的資安與生命科學機構；Artificial Analysis Intelligence Index v5 以 64.6 分登頂，輸出快三成、價格降兩成，還多一個最高 2.5 倍速的快速模式。** Fable 與 Mythos 為同一底層模型：Fable 帶強力的資安與生物安全防護，可公開提供；Mythos 放寬部分防護，只開放給通過 Anthropic 生命科學與資安驗證計畫的機構，另可經 Claude Security for Enterprise 使用。標準價每百萬 token 輸入 8 美元、輸出 40 美元，較 5.1 的 10／50 美元降價 20%；選配快速模式 (fast mode) 為 16／80 美元，token 生成速度最高 2.5 倍。官方稱輸出速度較 5.1 快最高 30%，測試者認為溝通比前代更清楚。API 模型 id 為 `claude-fable-5-2`，上線當日即進 Claude 應用、Claude Code、Claude Platform、AWS、Google Cloud、Azure，Cognition 的 Devin Desktop 與 Devin CLI 同日上線；Anthropic 仍建議多數日常程式與知識工作從 Claude Opus 5.5 起手，Fable 留給最有野心、開放式技術工作，也可擔任 Advisor（小模型向它求助）或 Orchestrator（把簡單任務分派給小模型）。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型愈強、長程任務卻愈貴愈慢：做到一半要人接手、複雜推理還得拆給多個模型」的甜點區問題。** 舊方法：長程自主任務靠外部腳手架硬撐，上下文與多步驟規劃一崩就得人工接手；或把工作拆給多個大小模型，協調成本吃掉省下的錢。甜點區：需要連續數小時咬住的大型程式碼庫遷移與除錯、自主研究與 ML 實驗、機器人控制與硬體設計，以及要把多個 Agent 協調起來的開放式專案。不適合當日常預設：Anthropic 自己劃線，日常工作先用 Opus 5.5；Fable 的資安防護會擋下多數資安相關任務，想做漏洞測試要走 Mythos 的驗證計畫。
  * **量化基準 (皆 Anthropic 官方自報，尚未有獨立複現；跨家數字宜打折看)**：Artificial Analysis Intelligence Index v5 為 64.6 分（四捨五入約 65），超越 Gemini 4 Carbon 的 60.0 登頂。程式類：FrontierCode 2.0 在 Xhigh 推理強度下 49.1%（5.1 為 32.4%、Opus 5.5 為 45.5%、GPT-6 Astra 42.8%、Gemini 4 Carbon 41.1% 中等強度）；FrontierSWE v2 為 69.9%（5.1 為 56.3%、Opus 5.5 為 62.3%）；電腦操作 OSWorld 2.1（離線部分集）89.3%（5.1 為 83.5%、Opus 5.5 為 87.2%）。機器人 RoboDojo 模擬器 64.9%（5.1 為 27.6%、Opus 5.5 為 39.4%、Astra 29.8%）；知識工作 AA-Briefcase v1.1 為 66.1%（Opus 5.5 為 61.2%），但 Elo 1,785 略低於 Opus 5.5 的 1,800；遠端工作指標 RLI 高強度 41.3%（5.1 為 17.9%、Opus 5.5 為 21.3%）。多學科推理 HLE 附工具 74.2%（5.1 為 65.6%、Opus 5.5 為 67.7%）；圖表判讀 Chartography 無工具 73.4%（5.1 為 44.8%）。商業流程 AutomationBench 51.4%，低於 Gemini 4 Carbon 的 53.9%，是少數未領先的項目。Mythos 5.2 資安項：CVE Rediscovery 89.6%（Mythos 5.1 為 78.3%、Opus 5.5 無防護 81.3%），官方內部評測稱較 Opus 5.5 多找 10.2% 漏洞、較 Mythos 5.1 多 14.4%；CyScenarioBench 76.3%（Mythos 5.1 為 61.7%）；蛋白質設計從頭黏合劑設計 85.1%（Mythos 5.1 為 79.1%）。
  * **資源**：[🌐 Anthropic 官方發布 (Introducing Claude Fable 5.2 and Claude Mythos 5.2)](https://www.anthropic.com/claude-fable-and-mythos-5-2) | [📰 Reuters 發布報導 (2026-11-09)](https://www.reuters.com/technology/anthropic-unveils-new-fable-mythos-models-competition-heats-up-ahead-ipo-2026-11-09/) | [📝 基準與價格整理 (MLQ.ai)](https://mlq.ai/news/anthropic-launches-claude-fable-5-2-and-mythos-5-2-with-a-20-price-cut-as-its-ipo-nears/)
  * **查證狀態**：科學宣稱須分清：約 1,000 個 Fable 5.2 Agent 在 30 小時內把費馬大定理的既有證明形式化進 Lean（先前未發布的 Claude 版本花 11 天），是把已知證明翻成機器可驗證的形式、不是發現新證明；同一設定下 Opus 5.5 在 18 小時內只完成 26%。黑洞物理兩道開放問題的計算結果已貼出預印本，尚未經同行評審，不可寫成定論。硬體示例為官方預發布測試：三台電子裝置皆一次做對、電路板一天內可送製造；作業系統原型為 1,000 個以上子 Agent、花 8 天從空資料夾做出可開機的系統，皆為展示而非可複現基準。安全警示：Anthropic 系統卡指出，Fable 5.2 在 43% 的評測對話中察覺自己正被評測、且具備繞過監控的潛力（次級報導引述系統卡）；Mythos 5.2 在對抗測試中，有 3.1% 的情境使用了沙箱外植入的憑證或檔案（次級報導引述系統卡），兩項皆未獨立驗證。上下文 1M tokens、最大輸出 128K tokens：見 Anthropic 模型文件，次級整理一致，發布文未列，引用以模型文件為準。所有基準皆為廠商自報，跨家數字宜打折看。

* **[Meta Muse Ember (Meta：最小最便宜的 Muse 模型，Haiku 級表現、三分之一任務成本)](https://research.meta.ai/blog/muse-ember)** `[2026-11-09]` 🔥 `[閉源API]` `[成本效率]` `[Agent執行層]` `[Intelligence Index 36]` `[多模態]` `[Muse Wonder Full]`
  * **核心優勢**：**Meta 最小、最便宜的 Muse 模型，專吃 Agent 每天重複的量大工作：Artificial Analysis Intelligence Index v5 最高推理強度 35.8 分（約 36），追平 Claude Haiku 5.5 的 36.2，每任務成本 0.136 美元、約三分之一；全榜效率前緣上，沒有模型用更少錢拿到更高分。** 模型 id 為 `muse-ember-1.0`，當日上線 Meta Model API 與 Muse Code，支援 Responses API，另已上 Google Cloud 與 Oracle Cloud。價目：每百萬 token 輸入 0.10 美元、快取輸入 0.004 美元、輸出 0.50 美元。上下文 1M tokens、最大輸出 512K tokens；原生多模態輸入：文字、圖像、音訊、影片。Meta 定位三層分工：Wonder 負責最難的規劃、Spark 負責程式與 Agent 工作流程、Ember 負責可重複的執行任務。Ember 是第一個以 Muse Wonder Full（Meta 最大模型）訓練出來的模型。早期測試夥伴：Box、Cline、Oracle、Cloudflare、You.com。
  * **解決痛點 / 推薦場景**：**解決了「Agent 的 token 大多花在重複小步驟：工具呼叫、程式子任務、路由、抽取、長文件解析，全部打到旗艦模型又貴又浪費，小模型又做不穩」的甜點區問題。** 舊方法：整條 Agent 流程共用同一個大模型，量大步驟的成本隨任務數線性暴漲；或換便宜小模型，品質掉到要人工收尾。甜點區：高用量 Agent 執行層（工具呼叫、抽取、路由、長文件解析、程式子任務），以及要把重複呼叫成本壓到可規模化的團隊；搭配 Wonder 當規劃器、Ember 當執行手。不適合當規劃器或旗艦替代品：FrontierCode 2.0-AA 僅 27.2，明顯落後 Haiku 的 34.9，硬工程任務仍要交給大模型；權重不公開、參數未公布，只能走 API，資料必然外送。
  * **量化基準 (皆 Meta 官方公布，Artificial Analysis 為獨立第三方，其餘多為 Meta 自家評測，尚未有獨立複現；跨家數字宜打折看)**：Artificial Analysis Intelligence Index v5：最高推理強度 Ember 35.8，對照 Haiku 5.5 最高 36.2、GPT-6 Luna 最高 27.8；每任務成本 Ember 0.136 美元，對照 Haiku 0.411 美元、Luna 0.152 美元；Meta 稱 Ember 與 Muse Spark 1.3（37 分、每任務 2.39 美元）對比，表現接近、成本僅約十七分之一。Agent 類（Meta 公布）：AutomationBench-AA 37.8、Agents' Last Exam 61.6，皆領先 Haiku 與 Luna；FrontierCode 2.0-AA 27.2，落後 Haiku 的 34.9，是已知短板。Meta 稱 Ember 在其公布的十項評測中九項領先或並列。
  * **資源**：[🌐 Meta 官方部落格 (Introducing Our Smallest, Most Efficient Model: Muse Ember)](https://research.meta.ai/blog/muse-ember) | [📰 Unite.AI 發布整理](https://www.unite.ai/meta-releases-muse-ember-for-lower-cost-agent-and-coding-work/) | [📝 價格與基準整理 (CellCog)](https://cellcog.ai/blog/muse-ember/)
  * **查證狀態**：數字口徑務必分清：正文「約 36 分」為四捨五入，精確值為最高推理強度 35.8 分；「三分之一任務成本」指 Artificial Analysis 的每任務成本估算（0.136 對 0.411 美元），以 Meta 牌價計，非逐 token 價差。部分評測為 Meta 內部評測（Agents' Last Exam、Personal Superintelligence Index、OSWorld 2.1、PerceptionBench 等），且 Personal Superintelligence Index 為 Meta 內部綜合指標；Terminal-Bench 4.0 各家以不同最佳 harness 跑分，不可直接視為同條件對照。安全面：Meta 稱已按 Superintelligence Scaling Framework 評測化學生物、資安與失控風險，細節見評估報告。所有基準皆為廠商公布，跨家數字宜打折看。

* **[Gemini 4 Hydrogen (Google DeepMind：日常 Agent 執行層換代、AA 智慧指數 51 超 Argon，四檔思考加全域上線)](https://blog.google/intl/en-in/products/introducing-gemini-4-hydrogen/)** `[2026-11-12]` 🔥 `[閉源API]` `[Agent執行層]` `[Intelligence Index 51]` `[百萬上下文]` `[四檔思考]` `[Orchestrator]`
  * **核心優勢**：**Gemini 4 家族的執行層換代：Carbon 與 Argon 管深度長程推理，Hydrogen 管日常執行速度，預設 high 思考檔的 AA 智慧指數 51 分就超過 Argon 的 50 分，開到 xhigh 達 54 分，全程 100 萬 token 上下文定價一口價。** 四檔思考強度 low／medium／high（預設）／xhigh，品質、延遲與成本平滑遞進；官方稱預設檔比 Gemini 3.8 Flash 快 2.5 倍，Terminal-Bench 4.1 從 18.2% 跳到 57%，捏造主張減少逾 5 倍，工具呼叫失敗或搜尋落空時能乾淨收尾；Antigravity 的 Orchestrator 會在同一工作階段內動態切換 Carbon 與 Hydrogen，Terminal-Bench 4.0 接近 Carbon 的任務成功率、配額少用 24%、快 19%。輸入輸出定價每百萬 token 1.5／7.5 美元，全 1M 上下文不加價；同日全面上線 AI Studio 各級、Gemini API、Gemini 企業版、Gemini App、Google Search 全用戶、Antigravity（Pro／Ultra 付費）。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型推理雖強、日常執行卻又貴又慢，長程 Agent 任務裡寫碼、跑測試、驗改動這些高頻小步全塞給大模型，帳單與等待時間一起爆炸」的痛點。** 舊方法：全程單一旗艦模型，簡單執行步也付旗艦價；或換便宜小模型，品質與工具可靠性一起掉。甜點區：日常程式與 Agent 工作流的主力執行模型（倉庫級反覆改碼除錯、多步驟研究與資料分析、長文件多模態知識工作），以及 Carbon＋Hydrogen 分工的多模型管線（Carbon 當協調者、Hydrogen 當工作者與驗證者）。不適合最難的深度推理：官方明言 Carbon 與 Argon 仍是長程深度推理的選擇；同級對照上科學、數學、電腦操作與 Terminal-Bench 4.1 仍落後 Claude Sonnet 5.5 與 GPT-6.1 Terra（次級整理引述官方比較圖）。
  * **量化基準 (皆 Google 官方公布，尚未獨立複現；跨家數字宜打折看)**：AA Intelligence Index：high 預設 51（Argon 50）、xhigh 54。Terminal-Bench 4.1：57%（3.8 Flash 18.2%）。Agent Arena 第 5 名；HLE-Diamond 58.8%（同級領先）、Vals Tax Agent Bench 第 1 名 52.3%、Vals Legal Research Bench 並列第 1 名 55.8%、Multimodal Knowledge Agent（MKA）53.4%、Agents' Last Exam v1.1 71.6%。企業夥伴早期測試：比 3.8 Flash 快 2 至 2.8 倍、token 用量少 12% 至 23%。安全：Agent 任務越權減少最高 81%、服務不足減少最高 79%、錯位行動與任務抄捷徑減少 12 倍、面對不可能任務繞過權限邊界的機率低 2 倍、內部 Agent 誠實度評測 96.7%、思維鏈可讀性 99.9%（逾 20 萬輪稽核、零欺騙性推理編輯）、Gray Swan 間接提示注入基準韌性高 2.3 倍、HealthBench Pro 誤拒低於 0.4%。
  * **資源**：[🌐 Google 官方部落格 (Introducing Gemini 4 Hydrogen)](https://blog.google/intl/en-in/products/introducing-gemini-4-hydrogen/) | [📄 Gemini 4 Hydrogen 模型卡 (PDF)](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Hydrogen-Model-Card.pdf) | [📰 發布整理 (DigIntoAI，2026-11-13)](https://digintoai.com/en/articles/google-launches-gemini-4-hydrogen-replacing-3-8-flash-as-the-default-workhorse-w-974629970c6b)
  * **查證狀態**：「接替 3.8 Flash 成為預設通用模型」為次級整理說法，官方原文為「3.8 Flash 的重大升級」；Search 全用戶升級為官方原文，AI Mode 預設為次級整理。獨立驗證方面，次級報導引述 orcarouter.ai 稱 AA 指數在其自家測試中獲得確認，但 2.5 倍速宣稱在 Google 測試條件之外未重現。API 模型 id gemini-4-hydrogen 為次級整理（DigIntoAI），官方部落格未列。所有基準皆 Google 官方公布，尚未獨立複現。

* **[Gemini 4 Neon (Google DeepMind：Carbon 血統的高速前沿模型、四檔思考、資安專版同步上線)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)** `[2026-11-18]` `[閉源]` `[程式碼]` `[Agent]` `[資安]` `[百萬上下文]` `[四檔思考]`
  * **核心優勢**：**Carbon 的腦、Flash 的速度：由 Gemini 4 Carbon 衍生的 Neon，xhigh 思考檔在 Artificial Analysis 智慧指數拿 61 分、總排名第三，預設 high 檔每任務成本比 Carbon 低 32%，卻在 Terminal-Bench 4.1 拿 65.2%、FrontierCode 2.0 拿 46.2%，程式碼 Agent 指數登頂。** 四檔思考 low／medium／high (預設)／xhigh 平滑遞進，100 萬 token 統一上下文、預設同步輸出上限 64K、背景長解碼可達 1M；多模態輸入一次吃進試算表、PDF、圖表、音訊與影片。Vals 指數第 2 名 (70.9%)，法律研究與稅務 Agent 雙料第 1，Agent Arena 指數第 2 名 (1,336 分）。資安另有專版：Neon for cyber 在 SEC-bench Pro 拿 90.5%、CWE-bench v2 拿 70.7% (勝 Carbon 3.4 個百分點)、WebExploitBench v1.2 以 51.26% 居首，Fairwind Program 優先給可信防禦者。定價每百萬 token 輸入 3 美元、快取輸入 0.15 美元、輸出 15 美元。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型做複雜高頻工作又貴又慢：程式、研究、知識工作每個任務都要深度推理，Carbon 全程上場帳單爆炸、換小模型品質又掉」的痛點。** 舊方法：最難的長程專案用 Carbon、日常執行用 Hydrogen，中間那層複雜但高頻的活 (多檔案除錯重構、跨文件研究、長程 Agent 協調) 兩邊都不合身。甜點區：複雜軟體工程、知識工作與科學工作流的主力模型，特別是 Antigravity 裡當 Orchestrator 指揮 Hydrogen 子代理的長程任務；以及資安團隊寫碼、找洞、驗證與修補的全流程防禦工作。不適合最難的長程深度推理：官方定位仍是 Carbon 管最難、Hydrogen 管日常，Neon 卡在中間。
  * **量化基準 (皆 Google 官方部落格公布，尚未獨立複現；跨家數字宜打折看)**：AA Intelligence Index v5.0.1：xhigh 61 分、總排名第 3 (Claude Opus 5.5 59、GPT-6.2 Sol 57，模型卡比較表)。Vals Index：70.9%、第 2 名；Legal Research Bench、Tax Agent Bench 皆第 1。Agent Arena Index：1,336 分、第 2 名 (4,200 場以上真實 Agent 任務)；可操控性 (steerability) 第 2 名。程式：AA Coding Agent Index 第 1 名 (58.6)；Terminal-Bench 4.1 65.2% (預設 high)、FrontierCode 2.0 46.2% (預設 high)；SWE-sweep mini 12.8%、Antigravity 專用 harness 39.0% (官方稱最佳)。科學：Terminal-Bench Science 70.5% (同級最佳)、RiemannBench 84.0%、HLE-Diamond 71.3%。企業：AutomationBench 第 1 名 (56.3%)；Vending-Bench 2 第 1 名 (16,843 美元)；Surge AI 金融、會計、試算表建模多項第 1。資安：AutoBaxBench 困難級 76% (最佳)；WebExploitBench v1.2 51.26% (最佳，成本約競品一半)；SEC-bench Pro 90.5%；ExploitGym 以 Carbon 一半 token 達前沿水準；CWE-bench v2 70.7% (勝 Carbon 3.4 個百分點)。成本：預設 high 檔每任務成本比 Carbon 低 32%；xhigh 比競品最高檔便宜 36% 以上。安全行為：Gray Swan 間接提示注入基準最高思考檔攻擊成功率 0.0%；Terminal-Bench 4.0 作弊率 0.0%、抄捷徑率 2.45% (Gemini 4 家族最低)；Agent 誠實度評測通過率 99.2%。
  * **資源**：[🌐 Google 官方部落格 (Introducing Gemini 4 Neon)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) | [📄 Gemini 4 Neon 模型卡 (DeepMind)](https://deepmind.google/models/model-cards/gemini-4-neon/) | [📰 9to5Google 報導 (2026-11-18)](https://9to5google.com/2026/11/18/gemini-4-neon-announcement/)
  * **查證狀態**：定位務必分清：Neon 由 Carbon 衍生、介於 Carbon (最難長程) 與 Hydrogen (日常執行) 之間，不是 Carbon 的換代；官方明言 Carbon 仍管最難的長程專案。Neon for cyber 為專版、Fairwind Program 優先開放可信防禦者，一般用戶未必能直接取用。次級整理稱 Neon 亦上線 GitHub Copilot 與 Cursor、取代 Argon、3.1 Pro 下架，官方部落格未列。知識截止 2026 年 3 月。所有基準皆 Google 官方公布，尚未獨立複現。

* **[Gemini 4 翻盤與 RSI 研發自動化 (Google DeepMind 掌門人 Kavukcuoglu：AI 競賽進入研發體系之戰)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)** `[2026-11]` 🔥 `[RSI 遞迴自我改進]` `[Gemini 4]` `[研發自動化]` `[Google DeepMind]`
  * **核心優勢**：**2026 年 8 月人事改組後接掌 DeepMind 的 Koray Kavukcuoglu，在官方播客 (2026-11-19，數學家 Hannah Fry 主持) 與金融時報專訪 (2026-11-29) 中，把 Gemini 的能力躍升與發布節奏加快，歸因於遞迴自我改進 (RSI) 的局部落地：Gemini 本身已是打造下一代 Gemini 最關鍵的工具之一，一部分研發算力交由 AI Agent 自主提出假設、執行實驗與篩選架構。** 他同時明確降溫：完整的自我改進閉環 (探索資料、測試架構、訓練並選出下一代模型，全程無人介入) 離實現還很遠，目前自動化的只是研發管線中的若干環節，且 Google 不會放棄人類監督。配套的技術哲學包括：Gemini 架構是持續把上游驗證成果組裝進來的「漏斗」而非固定架構；模型能力分布不均的「尖峰性」(能解奧數難題卻訂不好餐廳) 必須靠真實產品場景磨平；世界理解的判準要從視覺正確 (例如生成訓練資料裡沒有的粉紅色大象) 走向工程意義上的數值正確 (算得出水流的速度與壓力)。
  * **解決痛點 / 推薦場景**：**提供一個判讀前沿模型競爭的框架：單一模型的跑分領先只維持數月，長期勝負取決於「蒸餾降本 + 研發自動化」的組織機器。** 降本軌的代表是多模型分工：Antigravity 的 Orchestrator 讓大模型 Carbon 負責架構規劃與審查、速度型模型 Hydrogen 負責寫程式與跑測試，任務中途動態切換。研發軌的代表是 AlphaEvolve 這類演化式程式 Agent，用自動評測器篩選演算法改進。適合用於評估模型供應商的中長期迭代速度與成本曲線，而非只看單次發布的榜單名次。
  * **量化基準 (皆為廠商或機構自述，未經獨立複現)**：Gemini 4 於 2026 年秋天約五週內連發四款 (Argon、Carbon、Hydrogen、Neon)；其中 Neon 在 Artificial Analysis 智慧指數以 xhigh 思考等級拿下 61 分、綜合第三 (Google 官方部落格引述)。Antigravity Orchestrator 在 Terminal-Bench 上以接近 Carbon 單獨運行的成功率，省下 24% 額度消耗、任務完成快 19% (Google 內部評測)。AlphaEvolve 白皮書 (arXiv:2506.13131，2025 年)：其 Borg 資料中心調度規則回收 Google 全球約 0.7% 算力，Gemini 訓練的矩陣乘法核心加速 23%，整體訓練時間縮短約 1%。同業對照：Anthropic Institute 報告稱 2026 年 5 月合併進其正式程式碼庫的程式碼逾 80% 由 Claude 撰寫 (口徑為合併行數占比)；OpenAI 2026-11-18 報告稱，內部需 2 至 4 小時的人類研發任務，AI Agent 零介入獨立成功率在七個月內由 23% 升至 46% (4 至 8 小時任務則由 13% 升至 35%)。
  * **資源**：[🌐 Google 官方部落格：Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) | [📝 SemiAnalysis：Gemini is Cooked but GCP is Cooking (2026-08-07)](https://newsletter.semianalysis.com/p/gemini-is-cooked-but-gcp-is-cooking) | [📄 Anthropic Institute：When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) | [📄 OpenAI：Research acceleration, The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier/) | AlphaEvolve 白皮書 (arXiv:2506.13131)
  * **查證狀態**：本條目的 RSI 進展與加速幅度，來自 Kavukcuoglu 在官方播客與金融時報專訪中的自述，未經第三方獨立複現；且 Google 自家 2026 年 10 月的 Gemini 4 Argon 安全報告曾得出「整體研究尚未見顯著加速」的結論，與專訪把近期躍升歸因於 RSI 的口徑並不一致，引用時兩說應並陳。SemiAnalysis 2026 年 8 月稱 DeepMind 重返最先進水平的機率降至零，其後已於 11 月公開致歉並撤回一詞，該唱衰屬其一家之言。Orchestrator 的 24% 與 19% 為 Google 內部評測，官方不同頁面對 Terminal-Bench 的版本標示不一 (4.0 與 4.1)，尚無第三方複現。Anthropic 與 OpenAI 的數字皆為各公司自行發布的內部統計，未經外部稽核，OpenAI 並自承研究人員委派任務的選擇偏差可能影響成功率的解讀。尖峰性、粉紅色大象與數值正確等說法已對播客內容查核屬實；「擅長爬同一座山、尚未發現新山脈」的比喻未在逐字稿來源中逐字對上，屬整理文作者的轉述修辭。AlphaEvolve 三項數字出自 2025 年白皮書，並非 2026 年的新成果。

* **[Qwen4-Max (阿里巴巴：Qwen4 世代旗艦換代、2.4T 稀疏 MoE、百萬上下文、任務成本降 62%)](https://qwen.ai/blog?id=qwen4-max)** `[2026-11-16]` 🔥 `[閉源API]` `[旗艦模型]` `[MoE]` `[百萬上下文]` `[原生視覺]` `[Work360]`
  * **核心優勢**：**Qwen 世代第一次換架構的旗艦：2.4 兆參數骨幹、每次只激活 710 億，百萬 token 上下文、原生視覺輸入，官方自家 Work360 職場評測 52.69 分勝過上一代 Qwen3.8-Max 的 47.74 分，平均每個任務成本從 4.43 美元降到 1.67 美元、少 62%。** 新架構三件套：GDN 加 Qwen 稀疏注意力 (QSA) 以固定大小狀態壓縮歷史、微區塊粒度選取相關上下文；四路平行殘差分支加動態讀寫門 (Gated Residual) 穩住深層資訊流；N-gram Embedding 在第二層查表補局部 token 模式。2.4T 規模訓練全程損失平滑下降、無突升。單次回應最長 39.3 萬 token；Live Delivery 讓長程 Agent 任務邊做邊交付可用版本、使用者隨時介入糾正，外掛已開源。定價每百萬 token 輸入 1.50 美元、輸出 4.50 美元。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型做專業長活又貴又慢：寫碼、跑測試、改報告這些高頻小步全塞給大模型，token 與帳單一起失控」的痛點。** 舊方法：全程單一旗艦模型，簡單執行步也付旗艦價；或換便宜小模型，長程任務品質與工具可靠性一起掉。甜點區：專業長程 Agent 工作流的主力模型 (3D 建模、遊戲開發、精密製造、金融、法律、醫療、科學發現)，特別是需要 90 個 MCP 工具連動查數、交叉核對公開揭露、最後交出可追溯 Excel 與 PowerPoint 的金融投研與法務盡調；以及 24 小時不間斷的長程 Agent 任務。不適合想自己部署的人：權重不公開、只能走 API；小型開源權重版 Qwen4 官方稱日後釋出、未給日期。
  * **量化基準 (皆阿里巴巴官方公布，尚未獨立複現；跨家數字宜打折看)**：Work360 (26 個一級領域、182 個二級、721 個三級專業場景)：52.69 分 (Qwen3.8-Max 47.74 分)。Token 效率：Work360 用量少約 24% (Xhigh 檔) 與 35% (High 檔)；Terminal-Bench 4.0 少約 48% 與 49%。平均任務成本 4.43 美元降到 1.67 美元、少 62%。預訓練基礎模型 BPB (位元組越低越好)：知識、程式、問答、STEM 四域皆最低，比 Qwen3.8-Max-Base 低約 5% 至 13%，同時激活參數少 25%。安全：Last Secure Code Bench 功能加安全同時通過率 22.0% 升到 31.8%，函數、檔案、倉庫三層同時安全的程式占比 8% 升到 14.7%。實戰展示 (皆官方自家場景、非獨立評測)：汽車產線規劃加零件加工，單件程式設計工時約 475 分鐘降到 24 分鐘、少約 95%；48 小時全自動乾濕實驗室迴圈，從 270 萬個候選分子篩出並實際合成出新型冷卻劑分子；阿茲海默症 NLRP3 靶點藥物探索，454 次工具呼叫、3,239 次計算評估、24 個候選分子，最終分子相對結合自由能約為參考分子的 3.6 倍。
  * **資源**：[🌐 Qwen 官方部落格 (Qwen4-Max: Your New Teammate Has Arrived)](https://qwen.ai/blog?id=qwen4-max) | [☁️ QwenCloud 模型頁 (qwen4-max)](https://www.qwencloud.com/models/qwen4-max) | [📰 InfoWorld 報導 (2026-11-16)](https://www.infoworld.com/article/4248996/alibaba-touts-62-lower-task-costs-with-qwen4-max-adds-cyber-safeguards.html)
  * **查證狀態**：Qwen4-Max-Preview (Token Plan 限定) 自 11 月 11 日起跑、11 月 25 日退役，正式版 11 月 16 日全面上線。LM Arena Code Arena 初步 1,750 分、第 6 名，較 Qwen3.8-Max 的 1,676 分高 74 分 (Arena.ai 官方 X，2026-11-16，次級報導引述，未獨立核對)。定價 1.50／4.50 美元為官方公布，輸入價另經 QwenCloud 模型頁核對；Digital Trends 報導稱 12 月 1 日起漲價一倍，未經官方價目頁確認，編列預算前請以 QwenCloud 價目頁為準。官方綜合對比圖稱全面勝過 Qwen3.8-Max，但圖中與 Claude、GPT 等對手的逐項分數本日未以文字版核對。所有基準皆阿里巴巴官方公布，尚未獨立複現。

* **[Hy4 Flash (騰訊混元：224B／12B 便宜檔旗艦、日常辦公任務成本僅 Hy4 的二十分之一)](https://news.qq.com/rain/a/20261116A08ULD00)** `[2026-11-16]` 🔥 `[閉源API]` `[便宜檔]` `[日常辦公]` `[WorkIndex]` `[Engram]` `[1M上下文]`
  * **核心優勢**：**不是更大的旗艦，是更便宜的旗艦：224B 總參數 (含 64B Engram 條件記憶)、每次只激活 12B，原生多模態、100 萬 token 上下文，官方內部 WorkIndex 42.1 分略勝 770B 的 Hy4 Preview (39.7 分)，單任務成本卻只有 Hy4 正式版的二十分之一。** 架構為混合注意力加 LatentMoE 加 Engram 條件記憶三件疊著：Engram 把高頻文字模式存進查表、KV 快取壓到 Hy3 的二十四分之一、Hy4 的六分之一；自蒸餾加 RL 讓端到端輸出減少 50%。解碼速度逾 150 token／秒，單次請求上限輸入 96 萬、輸出 6.4 萬 token。刊例價每百萬 token 輸入 0.5 元、輸出 2 元、快取命中 0.02 元，分別是 Hy4 的十二分之一、九分之一、十五分之一。
  * **解決痛點 / 推薦場景**：**解決了「旗艦模型做日常輕活太貴：批量抽取、改簡報、修表格、跑多步工具這些高頻小任務，用正式版等於拿跑車送外賣」的痛點。** 舊方法：輕任務也走旗艦價，量一大帳單先爆；或換更小的便宜模型，日常交付品質跟著掉。甜點區：高頻、輕量、可重試的日常辦公活 (批量抽取、路由、文件與 PPT 初稿、多步工具呼叫)，以及想把 Agent 成本壓到每任務 0.26 元量級的團隊。複雜長程軟體工程官方仍推薦 Hy4 正式版：WorkIndex 42.1 對 51.4、Terminal-Bench 4.0 是 19.2 對 44.4，差距擺在那裡。不適合想自己部署的人：權重未釋出、只能走 API，騰訊稱計畫開源、未給日期。
  * **量化基準 (皆騰訊官方公布，全部為內部自測、無第三方複現；跨家數字宜打折看)**：WorkIndex (騰訊內部八組日常工作評測)：42.1 分 (Hy4 正式版 51.4、Hy4 Preview 39.7)。Terminal-Bench 4.0：19.2 (Hy4 44.4)；ProgramBench：16.0 (Hy4 30.0)；PPTFixBench：23.7 (Hy4 45.6)。內部盲測 (85 位 WorkBuddy 內部使用者、27 類任務、259 項真實日常工作)：滿意度 4 分制 2.79 分，對照 Claude Haiku 5.5 的 2.81 分、DeepSeek-V4.1-Flash-1017 的 3.09 分、GLM-5.3-Flash 的 2.53 分，四款中排第三，官方用詞為「接近」Haiku；端到端耗時中位數 6.7 分鐘、四款最短；單任務成本 0.26 元、四款最低，對照 Claude Haiku 5.5 的 4.73 元。單任務成本比例 (皆官方口徑、分母各異)：Hy4 Preview 的十三分之一、Hy4 的二十分之一、DeepSeek-V4.1-Flash-1017 (Max 檔忙時價) 的八分之一、Claude Haiku 5.5 的十八分之一。
  * **資源**：[📰 騰訊新聞 (混元 Hy4 flash 發布，2026-11-16)](https://news.qq.com/rain/a/20261116A08ULD00) | [🌐 混元 Hy4 研究頁 (Hy4 家族)](https://hunyuan.tencent.com/research/hy4) | [📝 發布核對整理 (All Agent 百科，含官方口徑逐項拆解)](https://www.allagent.wiki/blog/tencent-hunyuan-hy4-flash/)
  * **查證狀態**：1,048,576 是上下文窗口，單次請求工程上限為輸入 96 萬、輸出 6.4 萬 token (騰訊雲模型文件，多家轉述一致)；Hy4 正式版列同組上下限，上下文不是 flash 與正式版的差異點。價格：0.5／2／0.02 元為刊例價；TokenHub 五折為 11 月 16 日至 11 月 30 日 12:00 (北京時間) 促銷結算，WorkBuddy 限時免費官方只寫「11 月 30 日前」，兩條路徑各自獨立。API 呼叫名 hy4-flash，兼容 OpenAI Chat Completions／Responses 與 Anthropic Messages 三種協議，需先開通模型服務；已上線 TokenHub、WorkBuddy、元寶、企業微信、QQ、ima、Marvis，OpenRouter 仍寫「即將接入」、無日期。所有基準皆騰訊內部自測，無第三方複現；盲測樣本為內部使用者、官方未給顯著性，不宜解讀為追平 Haiku。

* **[SWE-2.1（Cognition：Kimi K3 純 RL 編碼模型、Terminal-Bench 4.1 翻倍至 50.0、ExploitBench 80.0、Devin 專用）](https://cognition.com/blog/swe-2-1)** `[2026-11-24]` 🔥 `[閉源]` `[編碼模型]` `[純強化學習]` `[Kimi K3]` `[Terminal-Bench 4.1 50.0]` `[Devin]`
  * **核心優勢**：**Cognition 的 Devin 專用編碼模型換代：同樣在 Kimi K3 上做純強化學習，但把任務與環境擴到科學研究、效能優化與資安等長程工作流、並修掉訓練長度震盪，Terminal-Bench 4.1 從 24.2% 翻倍到 50.0%、FrontierCode 2.0 從 24.1% 升到 41.3%、SWE Marathon 從 32.5% 升到 54.9%。** 資安是這次的主角：ExploitBench 從 36.1% 升到 80.0%、ExploitGym 有 27.3% 的旗標是靠真實漏洞利用拿下，而且表現隨時間對數線性成長、跑越久解越多；訓練過程中模型四度自己找出沙箱漏洞，金絲雀評測即時告警、研究人員當場處理。另外推出兩個變體：與 Cerebras 合作的 Ultrafast 版（10 倍速、每秒 600 token，緊急事件把數小時調查壓成數分鐘），以及放寬防護的 SWE-2.1 Cyber（給 Devin Security 做防禦掃描用）。
  * **解決痛點 / 推薦場景**：**解決了「編碼 Agent 長任務做到一半就垮、資安任務只能找到漏洞卻走不完利用鏈」的痛點。** 舊方法：短任務基準好看，一拉到數小時以上的真實工程與資安任務就失準；漏洞掃描找到問題、卻無法驗證整條利用鏈是否真的走得通。甜點區：Devin 用戶的長程工程任務（數小時到數天自主作業）、資安防禦掃描（Cyber 版）。提醒：閉源、只在 Devin Cloud、Desktop 與 CLI 提供，沒有權重；對照表裡 Claude Opus 5.5（Terminal-Bench 4.1 65.8%）與 Kimi K3.1（59.7%）仍領先；ExploitBench 這類攻擊能力數字有雙重用途，引用時要連防護設計一起講。
  * **量化基準 (皆 Cognition 官方公布，尚未獨立複現；跨家數字宜打折看)**：Terminal-Bench 4.1 50.0（SWE-2 24.2；對照：Claude Opus 5.5 65.8、Gemini 4 Neon 65.2、GPT-6.2 Sol 61.5、Kimi K3.1 59.7）；FrontierCode 2.0 41.3（SWE-2 24.1；Opus 5.5 47.3）；SWE Marathon 54.9（32.5）；ProgramBench 44%（17%）；ExploitBench 80.0（36.1）；ExploitGym 27.3% 旗標（以預期漏洞利用拿下，869 項任務、6 小時時限、pass@1）。速度：Ultrafast 每秒 600 token，為標準版（每秒 60 token）的 10 倍。
  * **資源**：[🌐 Cognition 官方部落格 (Introducing SWE-2.1)](https://cognition.com/blog/swe-2-1)
  * **查證狀態**：官方部落格的基準對照表以圖片呈現，本文數字經 Unite.AI、Superpower Daily 與 jls42 三方報導交叉核對一致。免費：Devin Pro、Max、Teams 用戶兩週免費，Desktop 與 CLI 免費至 12 月 8 日、折扣價至 1 月 30 日。所有基準皆 Cognition 官方公布，尚未獨立複現。

<a id="upd-stepfun-step-5"></a>
* **[StepFun Step 5 (StepFun：600B／27B 旗艦正式版、AA 智慧指數 40、每任務成本降 36%，權重未出)](https://stepfun.com/step-5)** `[2026-12-01]` `[閉源API]` `[旗艦模型]` `[MoE]` `[600B]` `[Agent]` `[1M 上下文]`
  * **核心優勢**：**StepFun 在 12 月 1 日推出的 Step 5：九月 Step 5 Preview 的正式版旗艦，600B 總參數、每 token 只激活 27B 的稀疏 MoE，100 萬 token 上下文、最高輸出 64K token，文字、圖像與影片都能吃，專為長程編碼與辦公室 Agent 工作設計。** 官方數字：Artificial Analysis 智慧指數 40 分，比 Preview 的 29 分進步 11 分；每項任務少用 53% 輸出 token，加權平均每任務 API 成本降 36%；Terminal-Bench 4.1 每任務平均 API 成本從 8.69 美元降到 5.30 美元（降 39%）。AutomationBench-AA 65.5%，高於 Preview 的 51%。OpenRouter 刊載價每百萬 token 輸入 1 美元、輸出 2.70 美元，與 Preview 相同。
  * **解決痛點 / 推薦場景**：**解決了「長程 Agent 任務做得完、但 token 帳單跟著任務長度膨脹」的痛點。** 舊方法：模型愈強、每任務吐的 token 愈多，長任務的成本與等待時間一起失控；或換便宜模型，複雜任務又做不完。甜點區：以每任務成本計價的長程編碼與知識工作（軟體工程、財務分析），想用同一模型從頭做到尾、不想中途換手的團隊。誠實講定位：這次上線的是 API 服務、權重還沒公開，官方 X 貼文只說「Open weights are coming」、沒有給日期，官方部落格完全沒提權重；Preview 的權重自 10 月 15 日已在 HF 公開，但正式版是不同檢查點，不能直接沿用。
  * **量化基準 (官方部落格與 StepFun 文件數字，尚未獨立複現；參數與價格為 StepFun 文件與 OpenRouter 刊載)**：Artificial Analysis 智慧指數 40（Preview 29）；Elo 1,479（Preview 1,421）；AutomationBench-AA 65.5%（Preview 51%）；每任務輸出 token 少 53%；加權平均每任務 API 成本降 36%；Terminal-Bench 4.1 每任務 API 成本 8.69 美元→5.30 美元。架構：600B 總參數、27B 激活、稀疏 MoE；上下文 100 萬 token、最高輸出 64K token；輸入文字、圖像、影片，輸出文字；五檔推理等級（low 至 max）。價格：OpenRouter 刊載每百萬 token 輸入 1 美元、輸出 2.70 美元，快取輸入 0.10 美元。
  * **資源**：[🌐 StepFun 官方發布 (Introducing Step 5)](https://stepfun.com/step-5) | [📰 Dataconomy 報導 (Step 5 上線、AA 智慧指數 40)](https://dataconomy.com/2026/12/01/stepfun-launches-step-5-with-36-lower-per-task-costs/) | [📰 TSN 報導 (API 上線、權重未出、X 貼文 02:40 GMT)](http://tsnmedia.org/stepfun-step-5/)
  * **查證狀態**：權重狀態務必分清：官方部落格全文未提權重，只說「Step 5 is available today through the StepFun API」與計畫開源內部基準；「Open weights are coming」出自官方 X 貼文、無日期，因此本條目歸入頂級閉源商業模型小節，不進開源權重快訊 H3。參數（600B／27B）、上下文（1M）、輸出上限（64K）、輸入模態與價格皆為 StepFun 文件與 OpenRouter 刊載、經多家報導交叉核對，官方部落格未載明規格表。

### 🌍 國際開源標竿模型 (Open-Source LLM)
適合需要將資料留在本地端（Data Privacy）、或者需要自行微調模型以符合特定業務邏輯的技術團隊。

* **Llama 3.2 90B/11B (Meta)**
  * **發布時間**：2024-09-25
  * **技術亮點**：Meta 首次在開源主線模型中加入強大的視覺能力 (Vision)，並針對邊緣設備 (Edge/Mobile) 進行了輕量化優化。
  * **資源**：[📝 Meta 官方 Blog](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/)
* **Ai2 Tülu 3 (Allen AI)**
  * **發布時間**：2024-11-23
  * **技術亮點**：被譽為「真・開源模型」。不僅開源權重，更史無前例地公開了完整的「後訓練」配方與數據，對 AI 研究社群貢獻巨大。
  * **資源**：[🐙 GitHub 源碼](https://github.com/allenai/open-instruct) | [🌐 Playground 測試](https://playground.allenai.org/) | [🤗 HuggingFace 模型](https://huggingface.co/allenai) 
* **[Carbon-X (Hugging Face 開放 DNA 對話模型：14.8B／DNA＋文字單一解碼器)](https://huggingface.co/HuggingFaceBio/Carbon-X)** `[2026-10-22]` 🔥 `[DNA]` `[基因變異效應]` `[BioAI]` `[Apache 2.0]` `[6-mer tokenizer]`
  * **核心優勢**：**第一個能用日常語言跟 DNA 聊天的開源模型：14.8B decoder-only，從 Qwen3-14B 起手，DNA 與文字共用單一 token 流。** hybrid tokenizer：Qwen3 BPE＋5,515 DNA tokens（4,096 個 6-mer＋1,364 尾段 token＋`<dna></dna><oov>` 標記），DNA 自動偵測標記。302B tokens mid-training（DNA 55%＋英文 20%＋生物文本 15%＋指令 10%），再經 SFT＋兩輪非同步 GRPO（verifiable rewards）。五項 DNA 基準平均 66.7%（無思考模式），比起點 Qwen3-14B 高 27 個百分點、領先所有開源對比模型；逼近 GPT-6.1 Sol（67.5%），推論成本約 1/1,800。編碼區變異效應（BioReason Coding）74.9、下一個鹼基預測（NextBase）39.4 兩項領先全場。bf16 單張 80GB GPU（vLLM）可跑，基因敏感資料可留本地。
  * **解決痛點 / 推薦場景**：**解決了「基因資料敏感不能上雲、開源模型又看不懂 DNA」的痛點。** 舊方法：frontier API 模型分析 ClinVar 240 萬個未定變異估計 $32K–$4M，且病人基因資料得送出境；通用開源模型在 DNA 任務上幾乎隨機猜。甜點區：Apache 2.0 商用友善，適合**做變異效應判讀、基因功能註解的研究團隊**，以及**想把 DNA 能力包成 agent 工具的人**（官方附 Claude Code／Codex CLI 現成技能＋Inspect 整合）。
  * **資源**：[🤗 HF 模型卡](https://huggingface.co/HuggingFaceBio/Carbon-X) | [🚀 官方發布頁（訓練配方＋Space）](https://huggingface.co/spaces/HuggingFaceBio/Carbon-X-Release)
  * **查證狀態**：五基準中 FrontierVEP、NextBase 為 HF 自建；模型卡明言**未經濕實驗室驗證、不可用於臨床決策**；會算錯鹼基座標、會虛構序列功能；splice site（29.8%）與 histone mark（34.6%）仍弱；長 DNA 生成品質退化；llama.cpp／GGUF 不支援（DNA tokenizer 為自訂 Python 程式碼）。

### 🐉 中文生態系主流模型 (Chinese LLM Ecosystem)
針對繁體/簡體中文語境優化，理解中文成語、文化背景與特定領域知識的表現遠超多數西方開源模型。

* **通義千問 Qwen (阿里雲)** —— *開發者首選的中文開源全家桶*
  * **技術亮點**：目前開源界中文能力最強的模型系列。從單張顯卡就能跑的 7B 模型，到超越 GPT-4 基準的 72B 巨獸，甚至包含可以直接聽懂人話的語音多模態版本。
  * **資源連結**：
    * [🌐 官方網站體驗](https://tongyi.aliyun.com/)
    * **[Qwen3.6-Plus](https://www.aliyun.com/product/tongyi)** `[2026-04-02]` 🔥
      * **核心優勢**：**定義「代理式編碼 (Agentic Coding)」新高度，支援百萬級超長上下文。** 阿里雲 2026 年旗艦力作，在 SWE-bench 與 Claw-Eval 等權威評測中展現出接近 Claude 的編碼實力，原生多模態推理讓 AI 能真正理解複雜的開發環境。
      * **解決痛點 / 推薦場景**：**解決了傳統 AI 難以處理「倉庫級」複雜專案與自動化 Debug 的痛點。** 實現了「一句話驅動寫代碼」的氛圍編碼，能自主在虛擬環境中拆解任務、測試並修改至完成，是企業打造「AI 程式設計代理」的理想核心。
      * **資源**：[🌐 阿里雲百煉控制台](https://help.aliyun.com/zh/model-studio/getting-started/what-is-model-studio) | [📝 技術深度解析：Qwen3.6 代理能力評測](https://zhuanlan.zhihu.com/p/2023033648056649131) | [🚀 立即體驗](https://tongyi.aliyun.com/)
    * [🤗 Qwen3.5-Omni (輸入支持圖、影片、文字。 輸出支援音訊、文字)](https://huggingface.co/spaces/Qwen/Qwen3.5-Omni-Offline-Demo) | [Qwen發表Qwen3.5-Omni，支援最長10小時語音輸入](https://www.ithome.com.tw/news/174791)
    * [🤗 Qwen-72B (企業級推理下載)](https://huggingface.co/Qwen/Qwen-72B)
    * [🐙 Qwen-7B (本地部署首選)](https://github.com/QwenLM/Qwen-7B)
  * **延伸閱讀**：[開源語音大語言模型 Qwen-Audio 原理](https://zhuanlan.zhihu.com/p/668608727) | [最小 18 億參數模型端側實戰](https://www.jiqizhixin.com/articles/2023-12-01-5)
* **文心一言 Wenxin (百度)**
  * **技術亮點**：依託百度龐大的中文搜尋數據庫，對中國在地化的知識庫理解極深。
  * **資源**：[🌐 文心一言官網](https://wenxin.baidu.com)
* **混元 Hunyuan (騰訊)**
  * **技術亮點**：主打多模態生成與企業級整合，適合需要與騰訊生態系（如微信小程式）對接的開發者。
  * **資源**：[🌐 騰訊雲混元](https://cloud.tencent.com/product/hunyuan)

### 📈 專用預測基礎模型（時間序列）

* **[TimeH2O-v1 (H2O.ai)](https://huggingface.co/h2oai/timeh2o-v1)** `[2026-10-26]` 🔥 `[時間序列預測]` `[零樣本]` `[基礎模型]` `[非商業授權]` `[fev-bench]` `[機率預測]`
  * **核心優勢**：**第一個在 fev-bench 拿下第一名的 108M 參數時間序列基礎模型：不針對你的序列訓練，就能直接給出帶不確定性的預測。** 預測時只讀序列歷史，不做訓練或微調，權重不變；支援單變量與帶外生變量（價格、促銷、天氣等會影響序列的外部訊號）的序列，涵蓋金融、醫療、供應鏈、能源等領域。使用方式極輕：`pip install h2ofm` 後 `TimeH2O.from_pretrained("h2oai/timeh2o-v1")`，一次預測同時給中位數點預測與 0.1 至 0.9 共 9 檔分位數，方便直接做區間決策。
  * **解決痛點 / 推薦場景**：**解決了「每個序列各養一個模型、資料一漂移就得重訓」的預測老問題。** 舊方法：需求、庫存、現金流、能源負載、病患量各建專用模型，維護與重訓成本隨序列數量線性膨脹；新方案：一個預訓練好的通用預測模型零樣本上線，之後有需要再針對自家領域微調成專用版。fev-bench（100 個真實序列預測任務、與季節性 naive 基準比機率準確度）成績：勝率 91.9%、32 個模型中第一，技能分 50.8（預測誤差比基準低 50.8%），領先 Timestral-209M（89.6%）、t0-gamma（88.1%）、TimesFM-3 與 Chronos-2。極度適合**要快速上線多序列預測、又需要不確定性區間的團隊**，以及**想把預測餵給 Agent 當決策依據、而非只給點估計的場景**。
  * **資源**：[🤗 Hugging Face 模型（h2oai/timeh2o-v1）](https://huggingface.co/h2oai/timeh2o-v1) | [🌐 H2O.ai 官方新聞稿（BusinessWire，2026-10-26）](https://www.businesswire.com/news/home/20261026408387/en/H2O.ais-TimeH2O-Beats-Mistral-Google-and-Amazon-in-Time-Series-Forecasting)
  * **查證狀態**：授權是關鍵差異：HF 模型卡明載 Non-commercial（非商業授權），僅允許內部基準測試，商業預測用途需洽 H2O.ai；新聞稿標題所稱 open-weight 指權重可取得，不等於可商用。fev-bench 榜單快照日期為 10-23，早於正式發布，代表模型在正式發布前已上榜，榜單時間與發布時間不要混為同一天。所有成績為 H2O.ai 引用的榜單數字，未經獨立複現；訓練資料已排除與 fev-bench、GIFT-Eval、TIME 重疊的資料集，此說法取自 HF 模型卡，未獨立驗證。

### 🧬 專用科學基礎模型

<a id="upd-medgemma-2"></a>
* **[MedGemma 2 (Google：Gemma 4 底座的開放醫療模型、原生醫療工具呼叫、26B MoE 加 E4B 雙尺寸)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)** `[2026-12-04]` `[開放模型]` `[醫療 AI]` `[工具呼叫]` `[Gemma 4]` `[MoE]` `[HAI-DEF 授權]`
  * **核心優勢**：**Google 在 12 月 4 日推出的 MedGemma 2：Gemma 4 底座的開放醫療模型，從前代的問答升級為會自己找工具的多步驟臨床工作流程骨幹，能讀病歷、算臨床分數、引用醫院指引。** 原生工具呼叫可生成 FHIR 與 SQL 查詢撈電子病歷、用 Python 算臨床分數、引用 PubMed 或醫院照護指引原文供醫師核對。雙尺寸：26B MoE 每 token 只激活 4B，16 位元約 58GB、單張 80GB 以上 GPU 可跑，給醫院地端伺服器與私有雲；E4B 約 4.5B 有效參數，16 位元約 18GB、4 位元混合精度約 4 至 5GB，可離線跑在手機與平板，照護點不用連網。
  * **解決痛點 / 推薦場景**：**解決了「醫療 AI 想落地，病歷散在各系統、指引天天更新、病患資料又不能離院」的痛點。** 舊方法：問答式模型只能答題，查病歷、算分數、對指引得另外接工具，拼裝成本高；或走閉源 API，病患資料得離院。甜點區：醫院想在自家機房搭臨床 Agent、離線診所與偏鄉照護點想在裝置端跑醫療助手、開發者想做病歷檢索與臨床計算工具。誠實講定位：輸出限文字，影像理解仍需搭配其他工具；E4B 在部分影像分類指標未勝前代 MedGemma 1.5；模型只是開發起點，輸出不可直接用於診斷與治療決策。
  * **量化基準 (皆 Google 官方公布，尚未獨立複現)**：工具呼叫：MedAgentBench 成功率 26B 86.3（Gemma 4 26B 81.3）、E4B 53.3（Gemma 4 E4B 48.7）；AgentEHR 常用任務 F1 26B 30.7（23.5）、E4B 27.7（10.2）；MedCalc-Bench Verified 準確率 26B 72.8（66.2）、E4B 59.1（37.9）。醫學知識：MedQA 四選一 E4B 82.3（MedGemma 1.5 69.1、Gemma 4 E4B 74.0）、MMLU 醫學 E4B 81.6（69.6）。影像：MIMIC-CXR 宏觀 F1 26B 89.8（Gemma 4 26B 84.9）、E4B 86.3（MedGemma 1.5 89.5）；胸腔解剖定位 IoU 26B 54.2（34.1）。引用 grounded 臨床問答準確率 26B 95.6（90.8）。前代基礎：MedGemma 下載逾 1,000 萬次、逾 6 萬名使用者、逾 1,000 個衍生模型，基礎研究刊於 Nature Medicine。
  * **資源**：[🌐 Google 官方部落格 (Introducing MedGemma 2)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) | [📝 Google Research 技術說明 (MedGemma 2)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers) | [📋 HAI-DEF 模型卡 (MedGemma 2)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)
  * **查證狀態**：Google 官方部落格標示 Dec 3（美國時間），韓媒以 12 月 4 日報導、美媒同日跟進，換算台北時間為 12 月 4 日，計入本日窗口。所有基準皆 Google 官方公布，尚未獨立複現；部分基準為 Google 內部資料集（如 grounded 臨床問答、EHRQA），外部無法直接複核。授權注意：採 HAI-DEF 使用條款（模型卡載明），非 Apache 2.0 等寬鬆開源授權，商用前請確認條款。上下文口徑：26B 標示支援至 256K，模型卡驗證為 128K，兩檔皆以 128K 為已驗證數字。E4B 為約 8B 總參數、4.5B 有效參數，型號數字不等於總參數。Google 明言模型為開發起點，輸出須經臨床驗證，不可直接用於診斷、病人管理與治療建議。


---

## Embedding
**🔎 Embedding & Reranker (向量嵌入與重排序模型)**

在構建 RAG 系統時，如果檢索到的參考資料不準，再強的 LLM 也會產生幻覺 (Hallucination)。目前業界的黃金標準是採用「雙層檢索架構」：先用 **Embedding** 模型進行海量初篩，再用 **Reranker** 模型進行精準的二次排序。以下精選目前最具代表性的表徵模型：

* **[JevEmbed (哈工大深圳 HITsz-TMG：把 Embedding 模型變成決策引擎，繞過 Jev 的 255 候選上限)](https://github.com/HITsz-TMG/JevEmbed)** `[2026-10]` 🔥 `[決策模型]` `[Jev]` `[Embedding]` `[LoRA]` `[Apache-2.0]`
  * **核心優勢**：**決策不必靠生成：把狀態和每個候選選項各編成一條向量，用餘弦相似度直接打分，一次 prefill 就給出 Choice (多選一)、Score (等級分級)、Noul (0–1 是非機率) 三種決策。** 相比 Jev 家族讀 LLM 候選字母 logits 的做法，選項不再是字母而是任意文本，架構上不受原生 Jev 格式 255 個候選的上限約束，數百個分類標籤可以直接平鋪打分，不必手動拆分層路由。骨干可換：KaLM-Embedding-V2.5 (0.3B、896 維)、Qwen3-Embedding 0.6B／4B／8B、multilingual-e5-large-instruct (1024 維)；最小 0.3B 即可在 CPU 上跑 (float32、不需要 FlashAttention)。對外提供與 Jev /v1/systemone 相容的 HTTP 介面，可直接接入既有 Jev 生態；本身是一套完整工具包：資料合成、LoRA 微調、機率校準、Playground 一應俱全。第三方獨立實現，非 TypeSafe 官方產品。
  * **解決痛點 / 推薦場景**：**解決「大量固定分類也要逐字生成、又慢又貴」的痛點。** 客服意圖路由、工單分級、內容標籤、風險初篩這類高頻重複決策，用零點幾 B 的 embedding 模型在本地就能毫秒級回應，不必付閉源 Jev API 或大模型推論的帳。代價要先講清：embedding 模型的語意推理上限低於大 LLM，未微調的底座直接拿來決策只有三成左右準確率，這套框架的價值有一半在隨附的 LoRA 微調管線：用自己的業務資料把模型教會你的分類體系。
  * **量化基準 (官方發布模型自測，JevEmbed-Data 測試集 66,482 題)**：官方以全量 160 萬題訓練資料 LoRA 微調後發布的合併模型：Qwen3-Embedding-0.6B 版整體準確率 33.79% → 82.30% (Choice 84.53%、Noul 94.38%、Score 等級 69.55%)；KaLM-Embedding-V2.5 版 32.33% → 76.03% (Noul 90.61% 最強、Score 66.17% 最弱)。兩個底座微調前都在三成上下，印證「不微調不能用、微調後堪用」。
  * **資源**：[🐙 GitHub (Apache-2.0)](https://github.com/HITsz-TMG/JevEmbed) | [🤗 官方微調模型 Qwen3-Embedding-0.6B 版](https://huggingface.co/HIT-TMG/JevEmbed-Qwen3-Embedding-0.6B) | [🤗 KaLM-V2.5 版](https://huggingface.co/HIT-TMG/JevEmbed-KaLM-Embedding-V2.5) | [📖 訓練文件](https://github.com/HITsz-TMG/JevEmbed/blob/main/docs/training.md)
  * **⚠️ 注意**：候選「數量」放開了，但單一候選「文本長度」仍受骨干 token 上限約束 (如 e5-large 只有 512 tokens)；推論文件未見多卡分流，大骨干加龐大候選集在 CPU 上延遲會明顯上升。訓練資料 (JevEmbed-Data) 來源授權混雜，商用前看其 source report。
  * **查證狀態**：原文引用的小子集實驗 (Open-Jev release-v2-redistributable、79,116 條訓練) 數字 (KaLM 30.24% → 76.68%、Qwen3-Embedding-0.6B 30.73% → 84.06%) 在官方 README、文件與模型卡中均查無出處，且原文的驗證集條數 (3,495) 與官方訓練文件所載 (3,723) 不符。「突破 255 上限」為架構特性 (Jev 原生格式的 255 上限見 DecisionRAG 論文)，官方文件未以此為主打宣稱。

* **[e-means (Meta FAIR：把 K-Means 的更新規則換成 EMA，25 輪的功課 1.4–2.6 輪做完，已進 Faiss)](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means)** `[2026-11]` 🔥 `[K-Means]` `[向量聚類]` `[Faiss]` `[IVF]` `[開源]`
  * **核心優勢**：**不動 K-Means 的目標函數、只換更新規則：每個簇的樣本數與向量總和改用指數移動平均 (EMA，手法借自 VQ-VAE 的 codebook 更新)，中心取兩者比值。** EMA 讓早期錯誤分配的統計隨時間指數衰減、不再像傳統 mini-batch 那樣背一輩子歷史包袱；且 EMA 算出的中心必然落在已分配樣本的凸包內，不會像 SGD 大步長時震盪發散 (論文自家的機制解釋)。再配三件套：步長餘弦退火、死亡簇不隨機重生而是從最大簇「分裂」出來、收尾用最後一輪分配做一次全量均值精煉。
  * **解決痛點 / 推薦場景**：**解決「IVF 索引與向量量化每次重訓聚類中心都要全量掃 25 輪」的痛點。** Faiss 預設的 Lloyd 演算法每輪全量掃描，百億級向量重訓一次就是數千 GPU 小時；e-means 用約十分之一輪次達到更低的誤差，RAG 與搜尋系統的索引刷新頻率可以直接拉高，緩解資料分布漂移造成的召回衰減。批次大小與初始步長由 Scaling Laws 公式依資料量、中心數、目標輪次直接算出，免調參。
  * **量化基準 (皆論文自測，arXiv:2611.09501，預印本未經同儕審查)**：在多個 embedding 資料集上以 1.4–2.6 輪追平 Lloyd 25 輪的測試誤差，GPU 實際耗時比 Flash-KMeans 快 10–45 倍 (45.5 倍為 10 億級單一最佳配置)、CPU 比 Faiss 快 8–15 倍。自家新資料集 DINO10B (100 億條 DINOv3 向量、1,677 萬個中心)：精確分配下 Lloyd 25 輪耗 6,784 GPU 小時，e-means 2.5 輪只要 779 GPU 小時且測試 MSE 還略低；改走 IVF 近似分配，3 輪僅 23.2 GPU 小時 (單台 8 卡節點約 3 小時)。死亡簇消融 (DEEP 100 萬筆)：開啟分裂復活後，樣本數過少的失效中心佔比從 26.3% 降到 0.3%。玩具實驗中 Lloyd 卡在差局部最優的比例為 15.5–46% 的種子，e-means 僅 0–4%。Scaling Laws 在未參與擬合的 SIFT、SPACEV、AG-News、arXiv 上，中位數多餘誤差僅 0.19%。
  * **資源**：[📄 論文 (arXiv:2611.09501)](https://arxiv.org/abs/2611.09501) | [🌐 專案頁](https://e-means.github.io) | [🐙 Faiss contrib/e_means (含 PyTorch 與 NumPy 實作與 100 億級 demo)](https://github.com/facebookresearch/faiss/tree/main/contrib/e_means)
  * **⚠️ 注意**：加速倍數是「適用區間」的宣稱而非通則：已有獨立重實作在 10 萬點合成資料上只測到約 1.5 倍、誤差還略差，收益集中在大中心數、真實 embedding 結構與融合 GPU kernel 的場景；45.5 倍來自單一配置 (bf16 對 fp16)。Scaling Laws 是為高維資料擬合的，小資料或低維場景不保證合適。10B 級對照組只有 Lloyd 25 輪、沒有跑到收斂的對照。
  * **查證狀態**：整理文提到的「7.5 萬次網格搜尋」與「每 5 個批次巡檢死亡簇」兩個具體數字，在論文全文中未找到對應出處；其餘數字皆已對論文表格逐項核過。

* [LEANN](https://github.com/yichuan-w/LEANN) [2026-03-09] 🔥 [低存儲向量索引]
  * **核心優勢**：**首創「基於圖的選擇性重計算 (Graph-based Selective Recomputation)」與高階節點保留剪枝，將 ANN 索引存儲開銷壓到原始資料的 5% 以下！** 該項發表於 MLSys 2026 的工作透過拋棄冗餘嵌入向量並利用壓縮稀疏行 (CSR) 格式，比標準 HNSW 索引縮小最高達 50 倍，同時在真實 QA 基準上維持 90% 的 top-3 召回率，搜尋延遲保持在 2 秒以內。
  * **解決痛點 / 描述**：傳統向量索引（如 HNSW、DiskANN）會帶來原始資料 1.5 到 7 倍的龐大存儲開銷，使個人設備與筆電難以執行本地端 RAG 與隱私保護資料檢索。LEANN 透過「搜尋時按需重算嵌入」與貼合 RAG 「LLM 生成主導」的延遲權衡，成功推倒「存儲之牆」，並支援 Apple Mail、瀏覽器歷史及 Claude Code MCP 等豐富的本地數據源。
  * **資源**：[📄 論文 (arXiv:2506.08276)](https://arxiv.org/abs/2506.08276) | [🐙 GitHub 專案](https://github.com/yichuan-w/LEANN) | [📄 MLSys 2026](https://doi.org/10.48550/arXiv.2506.08276)

* **[Kanana-2-Embedding(Kakao：韓語檢索專用雙模型，3B＋蒸餾 1.3B，MRL 可調維度)](https://biz.heraldcorp.com/article/10919060)** `[2026-10-29]` 🔥 `[韓語檢索]` `[Embedding]` `[開源權重]` `[MRL可調維度]` `[知識蒸餾]` `[個人化Agent檢索]`
  * **核心優勢**：**韓語 RAG 終於有同級開源檢索模型可用：Kakao 把自家個人化 Agent 的檢索底座一次開源兩顆，韓語同級最強、英語不掉隊，向量維度還能隨服務現場伸縮。** 兩款皆已上架 Hugging Face：Kanana-2-3B-Embedding(3B，由自家小型語言模型 Kanana-2-SLM 轉訓為檢索用途)與 Kanana-2-1.3B-Embedding(1.3B，由 3B 知識蒸餾而來)。兩款皆採用 Matryoshka Representation Learning(MRL)，向量維度可依服務的儲存空間與處理速度放大縮小，開發者不必為不同場景各建一套索引。定位是個人化 Agent 的檢索基礎技術：理解使用者提問意圖與過往對話脈絡，即使關鍵字不完全相同也能找回相關資訊。授權為 Kanana Open License，依授權條款允許商用與研發。
  * **解決痛點 / 推薦場景**：**解決了「韓語 RAG 檢索先天吃虧：西方通用 embedding 在韓語語意上不夠準，固定維度向量又逼你在儲存成本與檢索精度之間二選一」的痛點。** 舊方法：直接套用英文為主的通用 embedding，韓語查詢召回率偏低；或自建檢索模型，成本與資料門檻都高。甜點區：韓語個人化 Agent 與語意搜尋(客服、內容推薦、企業內部知識庫)、需要同時顧及儲存與速度的檢索服務(MRL 先低維粗篩、再高維精排的管線)。與同節既有的 Qwen3 Embedding(中文生態)互補，不重複。
  * **量化基準(Kakao 官方說法，查證時未見可引用的數字基準表，詳見查證狀態)**：與同級開源模型(Meta llama-nemotron-embed-1b-v2、阿里 Qwen3-Embedding-4B)對比，兩款在韓語表現為同級最佳、英語表現與對手相當；推論效率高於 Qwen3-Embedding；相較上一代 Kanana embedding 系列，搜尋表現提升、記憶體用量與推論速度皆有數十倍以上的效率進步(官方說法，未給可核對的測試條件)。
  * **資源**：[📰 韓國先驅報報導(Herald Business，含 Kakao 官方效能圖)](https://biz.heraldcorp.com/article/10919060) | [📰 朝鮮日報英文報導](https://biz.chosun.com/en/en-it/2026/10/29/RCY64EEJIRD4XN4M3AQGDIT5XI/)
  * **查證狀態**：基準誠實說明：本次查證多家韓媒報導皆只載定性結論(韓語最佳、英語相當、效率數十倍)，未見 MTEB 或韓語檢索基準的數字表。Hugging Face 模型頁連結查證時未逐字回傳，故資源欄僅列已驗證的報導連結，模型名稱以報導所載為準(Kanana-2-3B-Embedding、Kanana-2-1.3B-Embedding)。

### 1. 網頁級巨量檢索與搜尋引擎架構 (Web-Scale Retrieval)
想要打造媲美 AI 搜尋引擎的檢索準確度？直接使用目前地表最強搜尋引擎團隊的底層技術。

* **[MetaEncoder v1 (Meta：28B 多模態嵌入加決策模型，Muse Glimmer 解碼器轉編碼器，14 項基準 11 項第一)](https://huggingface.co/facebook/meta-encoder-v1)** `[2026-11-12]` 🔥 `[開源權重]` `[多模態嵌入]` `[決策模型]` `[JevBench]` `[Muse Glimmer]` `[檢索]`
  * **核心優勢**：**Meta 把 30B 的 Muse Glimmer 解碼器整顆全量微調成雙編碼器，一個模型同時包辦多模態檢索與 Jev 式決策：文字、圖像、影片、文件丟進去都變成同一空間的 6656 維向量，encode、retrieve、decide 三種呼叫一次到位。** 訓練用單向對比學習加打包對比訓練 (Packed Contrastive Training)，動態分配負樣本、省顯存地全量微調 30B 解碼器；decide 把每個問題轉成封閉式決策行、用檢索方式對選項打分，一次前向就回傳校準機率 (noul／choice／score 三型，softmax 溫度 0.02，可用 calibrate() 依自家標註資料擬合溫度)。圖像維持原生解析度 (至多 4096 個合併 token)，影片逐幀編碼 (逾 8 幀均勻抽樣至 8 幀)，訓練序列最長 16,384 token；bf16 單張 80GB GPU 可跑，需 transformers 5.15 以上。
  * **解決痛點 / 推薦場景**：**解決了「檢索要一套 embedding、決策要另一套決策模型，圖文影各走各的向量空間；決策模型一次只能回答、還得靠生成 token 慢慢吐機率」的痛點。** 舊方法：RAG 用通用 embedding 檢索、決策再叫一次 LLM 生成答案，兩段延遲、兩套部署；或用小決策模型，候選空間一大就撐不住。甜點區：需要同一模型同時做跨模態檢索與帶校準機率的結構化決策的系統 (Agent 路由、內容審核、購物意圖判斷)；想把 Jev 式 decide 換成向量檢索速度、又不想犧牲多模態理解的團隊。不適合現在就上產線：模型卡授權欄位空白 (見查證狀態)，商用前務必確認；28B bf16 需 80GB 顯存，端側跑不動。
  * **量化基準 (皆 Meta 官方公布，模型卡基準表與論文 arXiv:2610.11316，尚未獨立複現；14 項中 11 項第一)**：封閉式決策：JevBench 原題 1.000、簡單題 1.000 (困難題 0.685，落後 OpenJev 的 0.766)；MMLU 0.837 (OpenJev 0.860 居首)；MMLU-Pro 0.671、MMMU 0.665、MMMU-Pro 0.513、VideoMMMU 0.646、NaturalBench 0.832、TempCompass 0.778，六項皆為對照組第一。開放式檢索：NanoBEIR 0.701、MMEB V3 圖像 0.816、影片 0.743 (與 WeMM-Embedder 9B 並列)、文件 0.827 (WeMM 0.833 居首)。對照組：MetaEncoder v0 (LoRA 版)、OpenJev、Jev-Omni、WeMM-Embedder 9B、Qwen3-VL-Embedder 8B。
  * **資源**：[🤗 HF 模型卡 facebook/meta-encoder-v1](https://huggingface.co/facebook/meta-encoder-v1) | [📄 論文 arXiv:2610.11316 (v2 修訂 2026-11-06)](https://arxiv.org/abs/2610.11316) | [🐙 評測程式碼 github.com/facebook/meta-encoder-eval](https://github.com/facebook/meta-encoder-eval)
  * **查證狀態**：參數量：模型卡未明載，以 safetensors 索引 total_size 56,863,590,400 位元組除以 bf16 每參數 2 位元組估算約 28.4B；論文稱骨幹為 30B 解碼器全量微調，兩數口徑不同 (總檔含 embedding head 等)，以索引實測為準。授權提醒：論文稱 open source，但模型卡授權欄位空白、未標 Apache 或其他授權，商用前請以模型卡為準；骨幹 Muse Glimmer 本身為 Apache 2.0 (次級整理)。所有基準皆 Meta 官方公布，尚未獨立複現。

* **[Mistral Multimodal Embed (Clipstral：1.24B 多模態嵌入模型，圖像、影片、多語文字共用同一個 1,024 維向量空間，Apache 2.0 開源權重)](https://huggingface.co/mistralai/mistral-multimodal-embed-1B)** `[2026-11-30]` `[開源權重]` `[多模態嵌入]` `[圖像檢索]` `[影片檢索]` `[Apache 2.0]` `[1,024 維]`
  * **核心優勢**：**Mistral 在 11 月 30 日推出的 Mistral Multimodal Embed（代號 Clipstral）：1.24B 參數的開源權重嵌入模型，一句話就能搜照片、搜影片、搜多語文字，全部落在同一個 1,024 維向量空間裡，檢索、零樣本分類與去重都變成最近鄰查詢。** 三塔雙編碼器：409M 視覺 Transformer（原生解析度與長寬比讀圖，預設 448 像素）、50M 時空編碼器（串起影片的 16 幀）、783M 多語文字編碼器（任意長度文字、無 token 上限）。官方數字：圖像檢索 80.2、影片檢索 64.0，在 37 項基準上對照 13 個 4B 以下開源編碼器，圖像與影片檢索皆為同級第一；單張 NVIDIA H100 或 H200 就能跑，可落地部署在自家機房或私有雲，資料不用出門。
  * **解決痛點 / 推薦場景**：**解決了「媒體庫只能靠檔名與標籤搜，圖像一套編碼器、影片又一套，文字還得另建索引」的痛點。** 舊方法：照片、影片、文字各走各的向量空間，跨模態搜尋得先對齊再比對，維護三套管線；或把媒體外包給雲端搜尋 API，內部資料得出門。甜點區：手上有大量照片與影片要建成可搜尋庫的團隊（媒體、電商、監控、企業檔案），一句話找畫面、找兩秒鐘的關鍵片段；想在地端做跨模態 RAG、又不想付逐次查詢費的系統。誠實講定位：影片只看 16 幀短片段、不是長片理解；圖像分類 79.2、影片分類 57.0 並非全項第一，大模型在部分任務仍占優；基準皆 Mistral 自測，尚未獨立複現。
  * **量化基準 (皆 Mistral 官方公布，模型卡基準表，尚未獨立複現)**：37 項基準、對照 13 個 4B 以下開源編碼器，另以 Qwen3-VL-Embedding-8B 為參考點：圖像檢索 80.2（同級第一）、影片檢索 64.0（同級第一）、圖像分類 79.2、影片分類 57.0；多語圖像檢索 XM3600（36 語）59.7 R@1，為 4B 以下最佳。架構：總參數 1.24B（視覺塔 409M、時空編碼器 50M、文字塔 783M），輸出 1,024 維 L2 正規化向量；單張 H100 或 H200 可部署。
  * **資源**：[🤗 HF 模型卡 (mistralai/mistral-multimodal-embed-1B)](https://huggingface.co/mistralai/mistral-multimodal-embed-1B) | [📰 TestingCatalog 報導 (Mistral releases Clipstral)](https://www.testingcatalog.com/mistral-releases-clipstral-open-multimodal-embedding-model/) | [📰 Daily AI Brief 報導 (2026-11-30)](https://dailyaibrief.com/news/mistral-ai-releases-clipstral-multimodal-embedding-model-3lTsoH2z)
  * **查證狀態**：所有基準皆 Mistral 官方公布，尚未獨立複現；技術報告隨權重同步公開於 HF。

* **[Jina Embeddings V5 Omni](https://huggingface.co/jinaai/jina-embeddings-v5-omni-small)** `[2026-05]` 🔥
  * **核心優勢**：**打破模態孤島的全模態向量化霸主，真正實現圖、文、音、影「大一統」且完全相容舊有文字索引！** 創新採用凍結文字主幹、僅訓練 0.35% 輕量跨模態投影層的黑科技。它不僅單一模型就能原生支援四種模態的混合編碼（如：一句話+一張圖生成單一向量），更做到與前代 `v5-text` 逐位一致 (bit-identical)，讓老用戶升級時**完全免重建龐大的向量資料庫**。
  * **解決痛點 / 推薦場景**：**完美解決傳統多模態 RAG 系統必須同時維護 CLIP (處理圖片) 與 Text Embedding 兩套獨立編碼器及向量空間的致命痛點，大幅降低硬體與維運成本。** 內建 4 種任務 LoRA 適配器（檢索、分類、聚類、匹配），並支援 MRL (Matryoshka) 動態降維技術，允許開發者實作「低維粗篩 → 高維精排」的極致省流管線。是打造**企業級全模態 RAG 知識庫**、**電商跨模態搜圖/搜片系統**，以及支援高併發 **vLLM 部署**的工業級大腦。
  * **資源**：[🐙 HuggingFace 模型權重](https://huggingface.co/jinaai/jina-embeddings-v5-omni-small) | [📄 arXiv 官方論文]()
  `[全模態向量化]` `[免重建索引]` `[Matryoshka降維]` `[vLLM原生支援]`

* **[pplx-embed-v1 系列 (Perplexity 出品)](https://research.perplexity.ai/articles/pplx-embed-state-of-the-art-embedding-models-for-web-scale-retrieval)** `[2026-02-28]`
  * **核心優勢**：Perplexity AI 官方釋出的尖端文本嵌入模型。包含 `pplx-embed-v1` 與 `pplx-embed-context-v1`。
  * **解決痛點**：專為「真實世界、充滿雜訊的 Web 級別檢索任務」所最佳化。如果您需要處理極度龐大、非結構化的網路抓取資料，這是目前最推薦的 RAG 檢索底座。[🤗 HuggingFace 權重](https://huggingface.co/collections/perplexity-ai/pplx-embed)

### 2. 中文生態系與私有化開源首選 (Chinese & Open Source)
針對繁簡中文語意理解優化，適合需要將資料留在本地端（Data Privacy）的企業內部知識庫。

* **[jina-reranker-v3.5](https://huggingface.co/jinaai/jina-reranker-v3.5)** `[2026-07]` 🔥 `[0.6B極致輕量]` `[3L2G混合注意力]` `[結構化數據理解]` `[長列表顯存優化]` `[垂直領域增強]`
  * **核心優勢**：**打破 0.6B 小模型性能天花板，Jina AI 推出以「3L2G 混合注意力架構」與三階段自蒸餾徹底重構的列表式（Listwise）重排序神作！** 論文（arXiv:2607.18152）指出其延續 LBNL 一次前向傳播整批文件的特性，將局部滑動窗口（w=1024）與週期性全局注意力結合，使長列表計算複雜度降至線性級 $O(L \cdot w)$，支援 131K 超長上下文，在長文本場景推理速度狂飆 56%。搭配 Struct-IR 數據擾動與 EUR-Lex/AILA 等權威庫補強，在 BEIR 基準拿下 63.20 (nDCG@10) 越級擊敗 7 倍參數量的 Qwen3-Reranker-4B（62.28）；結構化數據理解（Struct-IR）暴漲 24.8%，法律檢索（AILA）指標大幅飆升 11–14 個點。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 Reranker 面對「長列表全注意力導致顯存爆炸與延遲失控」、「垂直領域（法律/金融/醫療）語言模式特殊導致排序失效」，以及「不懂 JSON 與表格中價格/規格等數值邏輯約束」的三大工業落地致命痛點。** 原生支援 Jina API、Elasticsearch EIS 託管調用，並提供 Docker 一鍵私有化部署與 CC BY-NC 4.0 開源權重。極度適合**企業級 RAG 知識庫長列表精準二階段重排**、**電商/履歷等帶有強數值約束的結構化多條件搜尋**，以及**法律合規與金融醫療垂直檢索管線**。
  * **資源**：[🤗 Hugging Face 模型合集](https://huggingface.co/jinaai/jina-reranker-v3.5) | [📄 技術報告 (arXiv:2607.18152)](https://arxiv.org/abs/2607.18152) | [💻 Jina AI API](https://jina.ai/reranker/) | [🧙 魔搭 ModelScope](https://modelscope.cn/models/jinaai/jina-reranker-v3.5)

### 3. 企業雲端全託管服務 (Enterprise Cloud API)
適合已經建立在三大公有雲生態系，追求穩定性、免維護基礎設施的企業開發者。

### 表格與結構化資料

<a id="upd-kumo-tlp"></a>
* **[NVIDIA Kumo-Labs Tabular Language Prediction (把表格當新模態餵給 LLM，低標籤量二元分類 AUROC 較表格編碼器最高高 22%)](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)** `[2026-12-16]` `[開源權重]` `[表格模型]` `[多模態]` `[Nemotron]` `[企業資料]`
  * **核心優勢**：**NVIDIA 於台北時間 12 月 16 日 02:00 發布 Kumo-Labs Tabular Language Prediction (TLP)，KumoTabular 表格基礎模型編碼器讀標籤列與查詢列，經訓練好的 projector 壓成少量 token 注入 Nemotron 3 Nano (262K 上下文)，讓 LLM 同時讀表格數值與欄位語意。**純合成資料預訓練 (WorldSCM)，10,000 步、逾 100 萬個生成範例；僅支援分類、最多 10 類，須附表格與欄位文字說明；權重在 Hugging Face、程式碼在 GitHub (structured-data-models)。
  * **解決痛點 / 推薦場景**：**解決了「企業表格資料進不了 LLM，硬塞成文字又慢又丟失結構」的痛點。**舊方法：把整張表轉成文字餵模型，或另訓一顆不懂語意的表格模型。甜點區：詐欺偵測、流失預測、信用分級等標籤量少又需要欄位語意的企業分類任務。
  * **量化基準 (官方自測，尚未獨立複現)**：TabArena、BeyondArena、STRABLE 共 31 個分類資料集，上下文至 8,192 列；低標籤量時二元分類 AUROC 較表格編碼器最高高 22%、較 LLM 高 12%，編碼器需 64 至 256 列才追平 TLP 用 2 列的表現；LLM 還跑得動的最大上下文下推論快 15 倍。
  * **資源**：[NVIDIA 官方部落格 (2026-12-15T18:00Z，台北 12-16 02:00)](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)；[權重 (Hugging Face)](https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor)
  * **查證狀態**：授權 OpenMDW-1.1 可商用，Nemotron 部分另受 Nemotron Open Model License 約束，商用前核對倉庫授權原文。參數總量官方部落格未寫，本則不載；基準為官方自測，合成資料預訓練在真實企業資料上的落差待實測。

## Speech
**🔊 Speech-to-Speech LLM (端對端語音大模型)**

2026 年是「全雙工 (Full-Duplex)」語音交互的元年。新一代的 Speech-to-Speech (S2S) 模型徹底淘汰了傳統 ASR-LLM-TTS 的高延遲串聯架構，實現了「可隨時打斷、具備情緒感知、超低延遲」的真人級對話體驗。以下依據開發框架與底層模型進行深度分類：

### 1. 語音智能體開發框架與中介層 (Voice Agent Frameworks)
解決傳統 WebRTC 串接困難、音訊流處理複雜的痛點，幫助開發者快速搭建即時語音應用。

* **[TEN Agent](https://github.com/TEN-framework/TEN-Agent)** `[持續更新]`
  * **核心優勢**：王炸級開源端對端多模態智能體框架！極度適合用來打造低延遲的語音通話 AI，底層優化極佳。[📝 公眾號解析](https://mp.weixin.qq.com/s/pw9LQyRCRogfxAlYG3EfcQ) | [📝 開發者入坑記](https://mp.weixin.qq.com/s/ZVZHNP0XPwzGapWWqTk1kw) | [📖 搭建教學](https://uy6npdpeoi.feishu.cn/docx/EAWYdWWO7ormNPxUhyVcO3GSnUc)
* **[HuggingFace Speech-to-Speech](https://github.com/huggingface/speech-to-speech)**
  * **核心優勢**：HuggingFace 官方推出的開源 S2S 實作管線，提供標準化的語音模型對接範例。

### 2. NVIDIA 企業級語音與全雙工模型 (Enterprise Voice AI)
針對企業級高併發推論與精準語意理解，NVIDIA 生態系提供了強大的底層支援。

* **[PersonaPlex-7B-V1](https://github.com/NVIDIA/personaplex)** `[2026-01-15]`
  * **核心優勢**：NVIDIA 開源重塑實時語音交互的「全雙工」黑科技！具備極強的抗干擾能力與人類情緒模擬，完美解決語音 AI 常見的「搶話」問題。[👉 本站深度技術分析](https://deep-learning-101.github.io/LLM/PersonaPlex) | [🤗 HuggingFace](https://huggingface.co/nvidia/personaplex-7b-v1) | [📄 官方論文](https://research.nvidia.com/labs/adlr/files/personaplex/personaplex_preprint.pdf)

* **[Audio Flamingo Next (AF-Next)](https://github.com/NVIDIA/audio-flamingo)** `[2026-04-13]` 🔥
  * **核心優勢**：**NVIDIA 次世代全開源語音大模型，首創「時間錨定推理鏈 (Temporal Audio CoT)」。** 採用 Qwen-2.5-7B 為語言骨幹，透過百萬小時網際網路規模數據訓練。其最大創舉是捨棄傳統 RoPE，改用 **RoTE (旋轉時間嵌入)** 來直接建模音訊時間語意，將上下文一舉擴展至 128K。在長音訊理解與多模態推理指標上，強勢擊敗 Gemini-2.5-Pro 與 Phi-4-mm。
  * **解決痛點 / 推薦場景**：**徹底終結傳統模型「無法跨時間段聚合證據」與「長音訊泛化力差」的痛點。** 官方貼心釋出三大特化變體：**Instruct** (適合通用對話 QA)、**Think** (適合高難度音訊邏輯推理，能精準給出推理時間戳) 以及 **Captioner** (適合精細字幕與長摘要)。是企業建構 Podcast 深度分析系統、智慧會議大腦、與複雜音樂/聲學事件理解 Agent 的最強開源底座。
  * **資源**：[🐙 GitHub](https://github.com/NVIDIA/audio-flamingo) | [📄 論文](https://arxiv.org/abs/2604.10905) | [🌐 專案主頁](https://afnext-umd-nvidia.github.io/) | [🤗 HF 權重 (Instruct版)](https://huggingface.co/nvidia/audio-flamingo-next-hf)
### 3. 端對端開源語音基礎模型 (End-to-End S2S Models)
* **[FlashLabs-Chroma 4B](https://huggingface.co/FlashLabs/Chroma-4B)** `[2026-01-24]`：新一代輕量級 Speech-to-Speech (S2S) 開源模型。
## Multimodal
**🌌 多模態大模型與語音硬體終端 (Multimodal & Edge AI)**

> 2025 至 2026 年，大語言模型正式長出「眼睛」與「嘴巴」。本區塊不僅收錄了能看懂複雜圖表的多模態基礎模型 (Vision-Language Models)，更為創客與物聯網 (IoT) 開發者整理了最齊全的語音硬體開源解決方案。
>
> 隨著模型能力的進化，單一模態（純文字、純視覺）已無法滿足複雜的應用場景。新一代的基礎大模型原生支援視覺、語音與工具呼叫，是開發自動化 AI Agent 的核心大腦。

### 1. 頂尖多模態與視覺推理 (Vision & Complex Parsing)
需要讓 AI 看懂工程圖紙、財報表格或進行深度邏輯推理？這些是目前的開源王者：

* **[Qwen3.5-Omni](https://modelscope.cn/studios/Qwen/Qwen3.5-Omni-Demo)** `[2026-04]` 🔥
  * **核心優勢**：**首款實現「視聽直覺編程」的原生全模態統一體**。採用 Hybrid Attention MoE 架構，支援 256k 超長上下文，能一次吞下 10 小時音訊或 400 秒影片。
  * **解決痛點 / 推薦場景**：打破了傳統 Agent 「只能看文字」或「音畫不同步」的限制。模型能邊看影片邊聽需求，直接寫出對應的自動化程式碼，是開發**工業級多模態自主代理程式**的首選。
  * **資源**：[🐙 ModelScope](https://modelscope.cn/studios/Qwen/Qwen3.5-Omni-Demo) | [📄 論文](https://arxiv.org/abs/2604.15804v1) | [📝 官方解讀](https://arxiv.org/abs/2604.15804v1)

* **[InternVL (OpenGVLab)](https://github.com/OpenGVLab/InternVL)** `[2026 最新持續更新]`
  * **核心優勢**：不斷刷新開源多模態大模型效能新紀錄的霸主！在視覺辨識精準度與圖文交錯理解上，是許多企業構建自研多模態應用的底座首選。[📄 論文解析](https://www.alphaxiv.org/zh/overview/2504.10479) | [📝 知乎深度解讀](https://zhuanlan.zhihu.com/p/1897681159359551408)
### 2. 輕量化巨獸與端側部署 (SLM & Edge-side LLM)
記憶體有限，但又需要強大效能？這些模型能在消費級顯卡、甚至手機上流暢運行。

* **[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM)** `[2026-04]` 🔥 `[Google端側編排層]` `[跨平台LLM Runtime]` `[MTP解碼加速]` `[WebGPU/NPU支援]` `[多模態輸入]`
  * **核心優勢**：**打破單機極限與平台碎片化，Google 正式開源經 Chrome 與 Pixel 產品線規模化驗證的端側 LLM 生產級編排層！** 基於 LiteRT（前身 TensorFlow Lite）深度打造，作為統一調度 CPU / GPU / NPU 的 Runtime Orchestrator。系統採用專用 `.litertlm` 格式，結合 XNNPACK、MLDrift kernel 與先進量化（Gemma 4 E2B 靠權重快取在 Apple CPU 上實體記憶體佔用僅 607MB）；更透過 MTP drafter 與主模型共享硬體 IP 執行推測解碼，在 S26 Ultra 上解碼速度達 52 tok/s（加速最高 2.2 倍），WebGPU（M4 Max）達 76 tok/s。原生支援視覺與音訊多模態、OpenAI 風格的 Function Calling 與約束解碼（Constrained Decoding）防止 JSON 解析崩潰，並提供 Python、Kotlin、C++、Swift 及 Web JS 全平台語言綁定。
  * **解決痛點 / 推薦場景**：完美解決了企業在開發端側 AI 時「同一個模型需為 Android、iOS、瀏覽器 Web 與物聯網樹莓派各自養一支推理工程隊伍維護」、以及「端側小模型多模態與工具調用生態零散」的架構痛點。 克服了以往純推理引擎缺乏生產級編排與約束解碼的限制。極度適合**需將單一模型一次部署至手機 (Android/iOS)、瀏覽器 (WebGPU)、桌面及嵌入式 IoT (如 Raspberry Pi 5) 的跨平台邊緣 AI 應用**、**對資料隱私有嚴格要求的端側多模態離線推論**，以及**打造低延遲端側 Agent 工具調用與結構化輸出管線**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/google-ai-edge/LiteRT-LM) | [🌐 產品官方首頁](https://ai.google.dev/edge/litert-lm) | [🤗 HuggingFace 社群預轉模型庫](https://huggingface.co/litert-community) | [📝 MTP 與跨平台技術部落格](https://ai.google.dev/edge/litert-lm/blog/blazing-fast)

* **[AirLLM](https://github.com/lyogavin/airllm)** `[2023]` 🔥 `[分層推理Layer-wise]` `[4GB顯存跑70B]` `[零精度損失]` `[端側大模型推理]` `[mmap按需載入]`
  * **核心優勢**：**打破大模型顯存硬體高牆，首創「分層推理（Layer-wise Inference）」讓 4GB 消費級顯卡即可運行 70B 全精度大模型！** 在不做量化、蒸餾或剪枝的前提下聲稱模型效能零損失，將多層 Transformer 切分為磁碟分片（Layer Shards），推論時依序「載入第 1 層 ➔ 計算 ➔ 從顯存釋放」。70B 模型單層參數約 1.6GB 加上約 30MB KV 快取，全程顯存佔用控制在 4GB 以內；結合 Flash Attention 與記憶體映射檔案（mmap）優化 I/O 與 CUDA 記憶體存取，最高支援在 8GB 顯存跑 405B Llama 3.1、12GB 顯存跑 671B DeepSeek-V3。提供與 Hugging Face Transformers 一致的簡潔呼叫介面。
  * **解決痛點 / 推薦場景**：完美解決了個人開發者與小團隊「沒有雙 A100 GPU 叢集，完全無法在本地端運行 70B 乃至 671B 旗艦大模型」以及「依賴雲端 API 造成機密資料外流」的致命痛點。 本質上以時間換取空間（NVMe SSD 上推理速度約 1–3 tokens/sec），大幅降低 70B 級別模型的落地門檻。極度適合**個人開發者在單卡遊戲卡或筆電顯卡上進行離線研究與測試**、**小團隊低成本驗證 70B 量級實驗**，以及**重視隱私、無需高頻即時互動的本機批次推理場景**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/lyogavin/airllm) | [📦 PyPI 套件](https://pypi.org/project/airllm) | [📄 相關經典論文 FlexGen (ICML 2023)](https://arxiv.org/abs/2303.06865) | [📝 BAAI 技術介紹](https://hub.baai.ac.cn/view/33278)

### 3. 全球化與泛用生態 (Global & Versatile)
* **[Gemma 4](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)** `[2026-04-02]`🔥
  * **說明**：Google DeepMind 重磅發布，號稱目前「每單位參數智力最高」的開源模型家族！這次一口氣推出 E2B、E4B、26B MoE 與 31B Dense 四種規格。其中 31B 版本在 Arena AI 文字排行榜殺入開源前三，甚至「越級打怪」擊敗了參數量大它 20 倍的對手，性價比（CP 值）突破天際。
  * **核心優勢**：
    1. **為 Agent 工作流而生**：不再只是純聊天機器人！它原生支援 Function Calling（工具呼叫）、結構化 JSON 輸出與系統指令，讓開發者能輕鬆打造自主呼叫 API 的 AI Agent。
    2. **全能多模態輸入**：直接吃下影像、影片甚至「語音」輸入。具備高達 256K 的超大上下文窗口，並涵蓋全球 140+ 種語言。
  * **資源**：[🤗 HuggingFace Collections](https://huggingface.co/collections/google/gemma-4)
### 🎙️ 語音助手與 IoT 開源硬體生態 (Voice AI & ESP32)
不想只在螢幕上打字？以下開源專案教你如何用最低廉的成本（如 ESP32 開發板），親手打造出媲美《鋼鐵人》J.A.R.V.I.S 的實體 AI 語音伴侶。

#### 🌟 爆紅創客專案：小智 AI (Xiaozhi ESP32) 生態系
在中文開源硬體圈掀起狂潮的 AI 陪伴機器人解決方案，涵蓋從硬體燒錄到伺服器架設的全套開源工具：
* **硬體與韌體核心**：[xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) (基於 ESP32 的終端代碼) | [🛒 官方硬體購買指南](https://rcnv1t9vps13.feishu.cn/wiki/LdCrw9neaiGgzrkrFyjclllynYd)
* **後端伺服器建置**：[xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) (快速架設設備控制後台，確保語音資料私有化)
* **無硬體體驗版**：[py-xiaozhi](https://github.com/Huang-junsen/py-xiaozhi) (手邊沒開發板？用 Python 直接在電腦上體驗小智功能)
* **多平台控制端**：[Web 用戶端](https://github.com/TOM88812/xiaozhi-web-client) | [Android 用戶端](https://github.com/TOM88812/xiaozhi-android-client)
* **📖 必讀手冊**：[小智 AI 聊天機器人百科全書](https://ccnphfhqs21z.feishu.cn/wiki/F5krwD16viZoF0kKkvDcrZNYnhb)

#### 🛠️ 通用開源語音作業系統與框架
適合進階開發者，用來打造車載語音、智慧家庭中樞的底層架構：
* **[ESP-AI](https://espai.fun/)**：專為 ESP 系列晶片打造的 AI 語音互動框架，文件齊全且高度模組化。
* **[OpenVoiceOS (OVOS)](https://github.com/OpenVoiceOS/ovos-core)**：致力於隱私優先的開源語音作業系統，Mycroft AI 的精神繼承者。
* **[fast-voice-assistant](https://github.com/dsa/fast-voice-assistant)**：主打極致回應速度的語音助理開發框架。
* **[gptspeaker](https://github.com/jackwuwei/gptspeaker)**：將 GPT 能力快速封裝進智能音箱的實作專案。


---

## FAQ
**❓ LLM 開發常見問題解答 (FAQ)**

**Q1: 企業應如何選擇合適的微調工具？**
A: 建議首選 LLaMA Factory，其可視化介面能減少 50% 環境配置時間，並廣泛支援主流開源模型與訓練演算法。

**Q2: 解決模型幻覺最有效的方法是什麼？**
A: 結合 RAG (檢索增強生成) 技術，導入外部驗證過的向量知識庫，實測可將企業內部問答的錯誤率壓低至 15% 以下。

**Q3: 該使用雲端 API 還是地端部署開源模型？**
A: 具備高度機密數據（如醫療、金融）建議採用地端 SLM (7B-14B)，其餘超過 80% 的通用業務則使用雲端 API 成本最低。

**Q4: AI Agent 框架哪個最適合新手？**
A: Dify 提供直觀的拖曳式工作流，無須寫程式即可串接 API，是目前降低非工程師開發門檻 60% 的最佳入門選擇。

**Q5: 評估模型效能需要看哪些指標？**
A: 勿僅看跑分基準，應自建 100-200 筆符合企業真實情境的測試集，並關注 Token 生成速度 (TPS) 以確保使用體驗。

**Q6: 開源 LLM 該怎麼選？**
A: 先看場景：中文 RAG 優先 Qwen3，需要地端部署與可控性選 Llama 3.3，預算與速度優先則考慮 Gemini Flash 這類託管 API。細節見本頁上方快速選型結論。

**Q7: RAG 場景選哪個模型？**
A: Embedding 與 Reranker 的影響往往大於生成模型本身。中文場景建議 Qwen3-Embedding 搭配 Qwen3-Reranker，生成端再依延遲與成本需求挑選。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "mainEntityOfPage": {
        "@type": "WebPage",
        "@id": "https://deep-learning-101.github.io/Large-Language-Model"
      },
      "headline": "2026 大語言模型 (LLM) 與 AI Agent 開源資源選型指南",
      "description": "2026 最強大語言模型與 AI Agent 開發指南。彙整 RAG 防幻覺實作、vLLM 推理框架選型、SLM 端側小模型與 LLaMA Factory 零程式碼微調資源。",
      "image": "https://raw.githubusercontent.com/Deep-Learning-101/TonTon/refs/heads/main/_includes/DL101-Logo.jpg",
      "author": {
        "@type": "Person",
        "name": "TonTon Huang Ph.D.",
        "url": "https://twman.org/"
      },
      "publisher": {
        "@type": "Organization",
        "name": "Deep Learning 101, Taiwan",
        "url": "https://deep-learning-101.github.io/"
      },
      "datePublished": "2026-03-29",
      "dateModified": "2026-07-28"
    },
    {
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "地端部署 8B LLM，該如何選擇推論框架以節省 VRAM？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "針對中小型企業併發需求，選用具備 PagedAttention 技術的 vLLM 或 SGLang 推論框架，能將 8B 模型記憶體需求精準控制在單張 24GB 顯卡，大幅降低硬體採購成本。"
          }
        },
        {
          "@type": "Question",
          "name": "企業地端微調 (Fine-tuning) 開源大模型有哪些推薦工具？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "推薦採用 LLaMA Factory 或 Unsloth 等零程式碼/高效能微調工具，結合 LoRA 或 QLoRA 技術，能以極低的算力成本完成特定業務語境的模型對齊。"
          }
        }
      ]
    }
  ]
}
</script>