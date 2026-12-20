# 白銀之城 — 鏡頭虛化修正（macOS / PlayCover）

[English](README.md) | 繁體中文

<!-- PUBLIC-SCOPE:START -->
## Public compatibility scope

This block is mirrored to the public compatibility page. Keep it factual and free of implementation details.

- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS game through PlayCover.
- Game: Silver Palace, international client version `1.0.2`.
- Verified: in the observed scenes, other characters and all NPCs no longer fade out or turn translucent when the camera moves close; they stay fully opaque. The player character is not affected because it does not fade in this game.
- Not verified or not covered: all skill sequences, all boss encounters, all UI scenes, objects and scenery, and client versions other than `1.0.2`.
- Scope of change: local visual presentation only. No game binary, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->

<a id="繁體中文"></a>

## 繁體中文

這是透過 PlayCover 在 macOS 上執行《白銀之城》的鏡頭呈現修正。在本遊戲中，你操控的角色本身並不會淡出——但**其他角色與所有 NPC 會**在鏡頭貼近時淡出。本修正讓這些角色保持可見，不再淡出或變成半透明。

它只改變本機的視覺呈現——不修改遊戲主程式、帳號或任何線上資料，也不包含任何自動安裝程式。請自行備份並依照下方步驟手動放置檔案。

![遊戲內示意圖](assets/preview.jpg)

### 相容性

| 項目 | 內容 |
| --- | --- |
| 執行環境 | macOS + PlayCover（Apple Silicon / arm64） |
| 遊戲版本 | 白銀之城，國際版（iOS）`1.0.2` |
| Bundle ID | `com.elementagames.silverpalace.apple` |
| 目前版本 | `GLOBAL-SilverPalace-1.0.2-r1-mac-playcover` |

本修正綁定 `1.0.2` 版本。若遊戲更新改變了相關資源，修正將停止作用，必須針對新版本重新製作。請勿混用不同版本的檔案。

### 適用範圍

已驗證可用：

- 在觀察過的場景中，其他角色與所有 NPC 在鏡頭貼近時不再淡出或變成半透明；
- 套用修正後遊戲能正常啟動並執行。

未逐一驗證或不在範圍內：

- 所有技能演出、所有首領戰、所有 UI 畫面；
- 物體與場景；
- 其他遊戲版本。

**關於玩家角色：** 你操控的角色在本遊戲中不會淡出，因此沒有需要修正的地方。本補丁針對的是會淡出的其他角色與 NPC。

### 套件內容

單一 ZIP。解壓到**不含空白字元或非 ASCII 字元**的路徑，例如 `~/silver-palace-patch/`：

```text
README.md            # 本檔案（英文）
README_ZH-TW.md      # 繁中使用手冊
pakchunk0-antifade-mac_P.pak   # 視覺修正檔
restore.sh           # 一鍵還原腳本
```

| 檔案 | 用途 |
| --- | --- |
| `pakchunk0-antifade-mac_P.pak` | 視覺修正檔，放進遊戲資源目錄 |
| `restore.sh` | 移除修正並確認原始檔案完整 |

### 路徑說明

下列路徑中的 `/Users/<username>/` 表示目前 macOS 登入使用者的家目錄；`<username>` 是佔位符，請替換為你實際的本機使用者名稱。本文件不包含任何特定帳號或機器名稱。

```text
遊戲資源目錄：
/Users/<username>/Library/Containers/io.playcover.PlayCover/Applications/com.elementagames.silverpalace.apple.app/cookeddata/silverpalace/content/paks/
```

### 安裝

1. 完全退出《白銀之城》與 PlayCover（確認遊戲行程未執行）。
2. 下載修正 ZIP 並解壓，例如解壓到 `~/silver-palace-patch/`。
3. 備份遊戲資源目錄目前的內容（本套件亦附帶原始檔案的備份）。
4. 將 `pakchunk0-antifade-mac_P.pak` 複製到 **遊戲資源目錄**：
   `.../com.elementagames.silverpalace.apple.app/cookeddata/silverpalace/content/paks/`
   > 這是一個新檔案，不會覆蓋任何現有檔案，也不會更動遊戲的熱更新資源。
5. **從 PlayCover 圖形介面點擊遊戲圖示**啟動遊戲。
6. 靠近一位 NPC 或其他角色並將鏡頭貼近，確認淡出效果已消失。

若你的目錄結構與上述不符，或遊戲版本不是 `1.0.2`，請勿繼續。

### 移除

1. 完全退出遊戲與 PlayCover。
2. 執行附帶的還原腳本：
   ```bash
   zsh ~/silver-palace-patch/restore.sh
   ```
   或手動從遊戲資源目錄刪除 `pakchunk0-antifade-mac_P.pak`。
3. 重新啟動遊戲即可回復原始行為。

本修正從不修改遊戲主程式或熱更新資源——移除檔案即回到未修補狀態。

### 完整性檢查

下載 ZIP 目前的 SHA-256 公佈於官方 manifest 與 Release 說明中。放置檔案前，請先以公佈值驗證 ZIP。

- 官方 manifest：https://download.nocharacterfade.top/manifest.json
- 官方網站：https://nocharacterfade.top/

### 注意事項

- 本修正僅適用於上述版本組合。會改變相關資源的更新會使其失效，需要重新製作。
- 若遇到渲染異常、崩潰或角色顯示問題，請先移除修正以確認是否為修正造成。
- 使用第三方修正可能違反遊戲服務條款，請自行評估帳號風險。
- 使用者目錄使用 `<username>` 佔位符——不包含任何特定帳號或機器名稱。本修正不提供自動執行程式，也從不修改遊戲主程式。

### 連結

- 官方網站：https://nocharacterfade.top/
