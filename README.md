# 高壓電盤互動式設備認識與異常診斷

## 功能
- 可點選單線概念圖上的 VCB、CT、PT/VT、保護電驛、控制電源等元件查看用途與注意事項。
- 可選擇 9 類異常，依「是／否」逐步查看初步判斷與通報方向。
- 納入 VCB、三相保護電驛、CT、PT/VT、DS、LA、電纜終端、跳脫/閉鎖迴路、DC控制電源、電表與監控。
- 補充母線、接地開關、86閉鎖繼電器、盤內加熱除濕、局放/溫度監測、控制用保險絲與MCB、防跳及輔助接點。
- 純 HTML/CSS/JavaScript，無外部套件，可部署 GitHub Pages。

## GitHub Pages 部署
1. 建立 GitHub repository，例如 `hv-switchgear-guide`。
2. 上傳 `index.html` 與 `README.md` 至 repository 根目錄。
3. 開啟 **Settings → Pages**。
4. **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/(root)`，按 Save。
6. 部署完成後，網址通常為 `https://你的GitHub帳號.github.io/hv-switchgear-guide/`。

## 重要安全聲明
本專案僅供設備認識、教育訓練及故障資訊整理，不是高壓設備操作票、施工圖或保護整定依據。高壓設備操作、隔離、驗電、接地、試驗、檢修及復電，必須由具資格且經授權人員依現場核准程序執行。不得依本網頁進行帶電開盤、短接保護、解除連鎖、強制合閘、任意修改保護整定或反覆復歸跳脫。保護功能代碼與設備配置依電驛型號、系統設計及核准圖說為準。CT二次側在一次側有電流時不得開路；PT/VT二次迴路不可任意變更。
