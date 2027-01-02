# 加拿大與澳洲英文音檔

## 在 GitHub Pages 上使用

把 `index.html` 和整個 `audio/` 資料夾放在同一層，保留檔名大小寫。透過 GitHub Pages 網址開啟網頁，點選「加拿大」或「澳洲」，再按「念單字」或「念例句」。看到「多倫多・本站合成語音」或「雪梨・本站合成語音」就表示網頁選用了本站音檔。

若直接雙擊 `index.html`，瀏覽器開啟的是本機檔案，網頁會使用備用語音。可在專案目錄執行 `python -m http.server 8000 --bind 127.0.0.1`，開啟 `http://127.0.0.1:8000/` 測試完整功能。

## 音檔和索引

每種口音有 30 章和 1 份慣用語音檔。兩種口音各有 1,345 段單字或慣用語，以及 1,225 段例句。多個例句按卡片順序合在同一段。音檔由 Piper 在本機合成，編碼為 22,050 Hz、單聲道、64 kbps MP3。

- `en-CA/` 採用 VCTK 的 p303，加拿大多倫多。
- `en-AU/` 採用 VCTK 的 p326，澳洲雪梨。
- `index.json` 以網頁朗讀的英文原文為鍵。`day` 對應檔名，每個地區的兩個數字是片段的起始和結束位元組位置，包含起點、不含終點。

網頁會按需載入整章，並在記憶體中保留每種口音最近使用的一章。若編輯英文原文，需要同步更新對應的音檔和索引。請勿單獨重新壓縮整章音檔，否則片段位置會改變。缺少音檔或無法解碼時，網頁會嘗試瀏覽器語音和 Google 朗讀，畫面會顯示採用的來源。

## 語音來源

採用 [Piper 的 VCTK medium 多說話者模型](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_GB/vctk/medium)。模型整體標為 en_GB，內含多地說話者。地區依 [VCTK 說話者資料表](https://huggingface.co/NeuML/vctk-vits-onnx) 的 ref 欄核對，合成時透過 Piper 設定檔的 `speaker_id_map` 選取對應聲音。合成語音共用英文發音處理程序，個別字的重音和母音可能與當地真人發音有出入。

模型的訓練資料為 Christophe Veaux、Junichi Yamagishi、Kirsten MacDonald 的 [CSTR VCTK Corpus 0.92](https://datashare.ed.ac.uk/handle/10283/3443)，採用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。本資料夾收錄依網站教材重新合成、編碼及分章的音訊。
