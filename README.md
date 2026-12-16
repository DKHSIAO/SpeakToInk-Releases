## SpeakToInk 0.4.2 · 公開測試版

[下載 Mac（Apple Silicon）](https://github.com/DKHSIAO/SpeakToInk-Releases/releases/download/v0.4.2/SpeakToInk-0.4.2-Mac-arm64.dmg)　｜　[下載 Windows x64](https://github.com/DKHSIAO/SpeakToInk-Releases/releases/download/v0.4.2/SpeakToInk-0.4.2-Windows-x64.exe)

首次使用需連網取得約 2.3 GB 的 Whisper Small 和 Qwen3 1.7B 模型。預留 7 GB 空間。不需要另購 AI 訂閱或輸入 API 金鑰。安裝後可離線辨識中文及整理文字。

### 安裝與使用
- Mac 測試環境為 Apple Silicon、macOS 26。拖曳 App 到「應用程式」，啟動後到「離線使用與更新」下載模型。到「快捷鍵與設定」檢查輸入監控和輔助使用。第一次錄音需允許麥克風。僅本機臨時簽署，未經 Apple 公證。
- Windows 10／11 x64 安裝期間會從 GitHub、Python 套件站及 Hugging Face 下載執行環境和模型。需要 Microsoft Visual C++ 2015–2022 x64 執行階段。本版尚未在 Windows 實機驗證，未簽章。
- 安全機制可能阻擋測試版。請勿關閉系統安全防護。升級前請先儲存個人字典並退出舊版。
- 在空白文件按 F8，說完再按 F8。Mac 可能需配合 fn。可改為右側 Option 或其他設定。請避免與其他工具重複綁定。
- 自動貼上會覆寫剪貼簿。錄音及整理期間請留在原欄位，請勿在密碼欄或終端機使用。送出前請核對文字。歷史紀錄只留在本次工作階段。

### 程式內更新
0.4.1 和更早版本請先手動安裝本版。從 0.4.2 開始，有新版時按「立即更新」，程式會直接下載、驗證簽章和檔案、安裝並重新開啟。更新不需開啟瀏覽器。若要保留個人字典，更新前請另存。未儲存的工作內容和暫存歷史會隨著程式結束清空。

請將 Mac 版放在有寫入權限的「應用程式」資料夾，勿直接在 DMG 內使用。Windows 版若日後需更換執行環境，須使用完整安裝程式。這次更新不需重新下載已驗證的 AI 模型。

「離線使用與更新」可手動檢查或關閉通知。開啟時會在啟動及使用中每四小時檢查版本，不會把語音、字典或歷史傳給更新服務。
