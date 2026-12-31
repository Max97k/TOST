[English](README.md) | 繁體中文

# TOST (Translategemma) - 離線桌面螢幕翻譯神器

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![授權：All Rights Reserved](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/作業系統-Windows%20%7C%20Linux-0078D6?logo=windows&logoColor=white)](https://github.com/Max97k/TOST)
[![AI Engine](https://img.shields.io/badge/模型核心-Google%20Gemma%20(Ollama)-4285F4?logo=google&logoColor=white)](https://ai.google.dev/gemma)
[![OCR Engine](https://img.shields.io/badge/OCR%20引擎-RapidOCR%20(ONNX)-green)](https://github.com/RapidAI/RapidOCR)

> **TOST** (**T**ranslate**G**emma **O**nline-free **S**creen **T**ranslator) 是一款專為隱私與生產力設計的零延遲離線桌面螢幕翻譯工具。只要在螢幕上框選任意區域，系統便會透過原生桌面通知即時呈現流暢準確的繁體中文翻譯，並自動寫入剪貼簿。全流程於本機端執行，零雲端 API 費用、無資料外洩風險、徹底杜絕數據遙測。

---

## 目錄

- [核心功能特色](#核心功能特色)
- [系統架構圖](#系統架構圖)
- [專案目錄結構](#專案目錄結構)
- [環境前置需求](#環境前置需求)
- [安裝與快速開始](#安裝與快速開始)
  - [方法 A：自動化批次腳本 (Windows / Linux)](#方法-a自動化批次腳本-windows--linux)
  - [方法 B：開發者手動部署 (原始碼模式)](#方法-b開發者手動部署-原始碼模式)
- [配置與參數說明](#配置與參數說明)
- [日常使用說明](#日常使用說明)
- [建置獨立執行檔 (PyInstaller)](#建置獨立執行檔-pyinstaller)
- [商標宣告與授權條款](#商標宣告與授權條款)
- [致謝與社群專案](#致謝與社群專案)

---

## 核心功能特色

- 🔒 **100% 離線實體隔離隱私**: 光學文字辨識 (OCR) 與大語言模型 (LLM) 推論完全在本機進行，絕無任何螢幕截圖或文字封包外傳雲端。
- ⚡ **極速輕量 OCR 引擎**: 整合 **RapidOCR** (基於 ONNX Runtime)，能在複雜桌面背景與雜亂字型中近乎瞬時定位並提取英文文本。
- 🤖 **語境精準翻譯**: 採用本地量化版 **Google Gemma** (透過 **Ollama** 執行)，產出地道自然且符合台灣語境的繁體中文，杜絕模型無謂寒暄與多餘說明。
- 🖥️ **跨平台原生系統通知**: 深度相容 Windows 10/11 行動作業中心通知 (`win11toast`) 與 Linux 桌面精靈 (`notify-send`)。
- 📋 **剪貼簿即時無感同步**: 辨識並翻譯完成後，文字自動載入系統剪貼簿，隨時隨地 `Ctrl + V` 即可貼上運用。
- 🎛️ **常駐系統匣背景守護**: 採用 `pystray` 常駐系統匣，搭配常態載入的遮罩引擎，連續截圖不延遲、不閃爍。
- ⌨️ **全域快捷熱鍵觸發**: 預設支援全域熱鍵 `Shift + Alt + Z`，在任何瀏覽器、文件閱讀器或遊戲介面中皆可隨按隨翻。

---

## 系統架構圖

```mermaid
flowchart TD
    User([全域熱鍵: Shift + Alt + Z]) --> Snipper[螢幕遮罩引擎 ScreenSnipper\nTkinter 全螢幕畫布]
    Snipper -->|使用者框選範圍| Cropper[座標矩陣裁切\nPillow]
    Cropper --> OCR[RapidOCR 離線辨識\nONNX Runtime 核心]
    OCR -->|提取原始純文字| PromptEngine[Prompt 清理與工程化\n零樣本繁體中文提示詞]
    PromptEngine --> OllamaClient[本機 Ollama 服務\n127.0.0.1:11434]
    OllamaClient --> GemmaModel[Google Gemma 4B GGUF\n量化模型 Q2_K/Q4_K]
    GemmaModel -->|繁體中文翻譯結果| ResponseHandler[回應處理與分發模組]
    ResponseHandler --> Clipboard[系統剪貼簿同步\npyperclip]
    ResponseHandler --> Notifier[桌面原生通知器\nwin11toast / notify-send]
    Clipboard --> Output([使用者即時閱讀通知並可貼上])
    Notifier --> Output
```

---

## 專案目錄結構

```text
TOST/
├── models/
│   ├── Modelfile             # Ollama 模型組態與 System Prompt 設定檔
│   └── (translategemma*.gguf)# 本機量化模型權重 (由使用者下載放置)
├── src/
│   ├── app.py                # 主程式進入點與系統匣常駐事件循環
│   ├── ocr_handler.py        # RapidOCR ONNX 封裝與文字清理格式化
│   ├── snipper.py            # 高效能 Tkinter 跨螢幕框選截圖畫布
│   └── utils.py              # 作業系統抽象層 (通知推播、高 DPI 座標對齊)
├── .gitignore                # Git 忽略清單 (虛擬環境、模型檔案、建置暫存)
├── AGENTS.md                 # AI 代理協作規範手冊
├── build.bat                 # Windows PyInstaller 一鍵打包腳本
├── build.sh                  # Linux PyInstaller 一鍵打包腳本
├── LICENSE                   # All Rights Reserved 授權條款
├── NOTICE                    # Google Gemma 規範遵循告示
├── README.md                 # 英文說明文件
├── README_zh.md              # 繁體中文說明文件
├── requirements.txt          # Python 依賴清單
├── run.bat                   # Windows 快速啟動腳本
├── run.sh                    # Linux 快速啟動腳本
├── setup.bat                 # Windows Ollama 模型註冊腳本
├── setup.sh                  # Linux Ollama 模型註冊腳本
└── THIRD_PARTY_NOTICES.md    # 第三方相依套件授權與聲明文件
```

---

## 環境前置需求

1. **Python**: 安裝 `3.10` 或更高版本，並確認已加入系統 `PATH` 環境變數。
2. **Ollama**: 請至 [ollama.com](https://ollama.com/) 下載並安裝本機端大語言模型執行環境。
3. **模型權重檔案**: 下載 Gemma GGUF 量化模型權重：
   - 推薦下載：[mradermacher/translategemma-4b-it-GGUF](https://huggingface.co/mradermacher/translategemma-4b-it-GGUF)（如 `translategemma-4b-it.Q2_K.gguf` 或 `Q4_K_M.gguf`）。
   - 將下載好的 `.gguf` 檔案放置於專案內的 `models/` 資料夾下。

---

## 安裝與快速開始

### 方法 A：自動化批次腳本 (Windows / Linux)

#### Windows 環境
```bat
:: 1. 將下載好的 GGUF 檔案放入 models/ 目錄
:: 2. 執行初始化腳本將模型匯入 Ollama
setup.bat

:: 3. 啟動翻譯程式
run.bat
```

#### Linux 環境
```bash
# 1. 賦予腳本執行權限
chmod +x *.sh

# 2. 將模型註冊至 Ollama
./setup.sh

# 3. 啟動翻譯程式
./run.sh
```

---

### 方法 B：開發者手動部署 (原始碼模式)

```bash
# 1. 複製儲存庫
git clone https://github.com/Max97k/TOST.git
cd TOST

# 2. 建立並啟動 Python 虛擬環境
# Windows:
python -m venv .venv
.venv\Scripts\activate

# Linux:
python3 -m venv .venv
source .venv/bin/activate

# 3. 安裝相依套件
pip install --upgrade pip
pip install -r requirements.txt

# 4. 註冊 Gemma 自訂模型至 Ollama
cd models
# 請確認 Modelfile 中的 FROM 路徑對應到您下載的 GGUF 檔名
ollama create translategemma -f Modelfile
cd ..

# 5. 啟動主程式
# Windows:
python src/app.py

# Linux:
python3 src/app.py
```

---

## 配置與參數說明

| 設定項目 | 預設值 | 來源檔案 / 位置 | 功能說明 |
|---|---|---|---|
| `MODEL_NAME` | `translategemma` | `src/app.py` | 向本機 Ollama 查詢與推論的模型名稱代碼。 |
| 全域熱鍵 | `Shift + Alt + Z` | `src/app.py` | 呼叫全螢幕半透明框選遮罩的快捷組合鍵。 |
| Ollama Host | `http://127.0.0.1:11434` | 環境變數 / 預設 | 本機 Ollama 守護程序監聽之位址（可自訂 `OLLAMA_HOST`）。 |
| 系統提示詞 | 嚴格繁中翻譯指令 | `models/Modelfile` | 規範模型僅輸出繁體中文譯文，嚴禁冗餘問候語。 |
| 通知持續時間 | 5 秒 | `src/utils.py` | 桌面橫幅快顯通知的駐留秒數。 |

---

## 日常使用說明

1. **背景常駐**: 啟動後，TOST 將自動縮小至桌面右下角工作列系統匣（System Tray）。
2. **觸發框選**: 在螢幕任何位置按下全域熱鍵 **`Shift + Alt + Z`**，螢幕將浮現半透明十字游標遮罩。
3. **滑鼠拖曳**: 按住滑鼠左鍵並拖曳出矩形選區，框選需翻譯的英文文字（PDF、網頁、論文、IDE 或遊戲介面皆可）。
4. **自動翻譯與反饋**:
   - 系統桌面通知會在右下角即時彈出繁體中文譯文。
   - 譯文內容已同步寫入系統剪貼簿。
5. **貼上運用**: 在您的筆記軟體或輸入框按下 `Ctrl + V` 即可直接貼上。
6. **結束離開**: 滑鼠右鍵點擊系統匣圖示，選擇 **Exit** 即可優雅關閉。

> *Linux 注意事項*: 在部分 Wayland 或 X11 桌面環境中，若因安全權限限制無法捕捉全域熱鍵，可隨時對系統匣圖示按右鍵，點選 **Snip** 觸發框選。

---

## 建置獨立執行檔 (PyInstaller)

若需在無 Python 環境的電腦上運行，可進行獨立可執行檔打包：

- **Windows**: 執行 `build.bat`（成果將產出於 `dist/Translategemma.exe`）。
- **Linux**: 執行 `./build.sh`（成果將產出於 `dist/Translategemma/Translategemma`）。

---

## 商標宣告與授權條款

### 程式碼授權
Copyright (c) 2026 Max97k. 保留所有權利 (**[All Rights Reserved](LICENSE)**)。

### 商標與模型規範遵循
- **Google®** 與 **Gemma™** 為 Google LLC 之商標。
- **Translategemma** 模型權重及其衍生權重受 **[Gemma 使用條款 (Gemma Terms of Use)](https://ai.google.dev/gemma/terms)** 規範約束。使用本應用程式與 Gemma 模型代表使用者已詳閱並同意遵守該條款。
- **Ollama™** 為 Ollama Inc. 之商標。
- **Windows®** 為 Microsoft Corporation 在美國及其他國家之註冊商標。
- **Linux®** 為 Linus Torvalds 在美國及其他國家之註冊商標。
- 其餘第三方函式庫與開源宣告請參閱 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## 致謝與社群專案

- [Google - Gemma](https://blog.google/innovation-and-ai/technology/developers-tools/translategemma/)：感謝 Google 開源強大的 Gemma 系列模型。
- [mradermacher](https://huggingface.co/mradermacher/translategemma-4b-it-GGUF)：感謝社群貢獻高效率的 GGUF 量化模型。
- [RapidAI / RapidOCR](https://github.com/RapidAI/RapidOCR)：感謝提供極速且高精度的 ONNX OCR 方案。
