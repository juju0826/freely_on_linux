# 更舒服地用 vim 寫部落格 | juju-vim v7

## 一、這個工具做了什麼？

juju-vim 是一個以 [UltiSnips](https://github.com/SirVer/ultisnips) 為基礎的小工具，主要提供以下功能。

- 輸入英文短碼，再按 Tab，自動展開 Markdown 或 Hugo shortcode。
- 按 Tab 跳到下一個待填欄位，按 Shift＋Tab 返回上一欄。
- 按 F8 開啟中文說明的選單，可用方向鍵及 Vim 傳統快捷鍵瀏覽，也能用中英文搜尋或直接輸入編號選取。
- 內建 28 種模板、44 個觸發詞（含全名及縮寫）。
- 使用獨立的 `juju-vim` 啟動指令，不必修改原本的 `~/.vimrc`，也不會修改 Hugo 專案、文章或主題。

模板涵蓋 Markdown、Hugo 內建 shortcode、Congo 主題 shortcode，以及我自己的網站常用語法。Vim 負責文字編輯，UltiSnips 負責展開與欄位跳轉，F8 則使用 Vim 原生彈出視窗顯示選單。

## 二、安裝環境

目前已在 Linux Mint 22.3 的 Vim 環境完成實際操作確認。其他 Linux 發行版可依下列條件安裝，再執行後面的終端機驗證。

| 項目 | 建議或必要條件 |
| --- | --- |
| 作業系統 | Linux，以下以 Linux Mint、Ubuntu、Debian 系列為例 |
| 編輯器 | 建議 Vim 9.x，必須具備 Python 3 支援（`+python3`），建議具備原生彈出視窗（`+popupwin`） |
| 工具 | Bash、Git、Python 3；首次安裝需要網路連線以下載 UltiSnips |
| 終端機 | 可顯示 UTF-8 繁體中文及接收方向鍵、功能鍵的終端機 |
| 網站 | 使用 Markdown 本身無須 Hugo；若要渲染 Hugo shortcode，網站必須具備對應的 Hugo、主題或自訂 shortcode |

本工具目前以 Linux 的終端機 Vim 為使用環境，macOS、Neovim、Windows 尚未經過這份安裝腳本的實機驗證。

## 三、安裝方式

### 1. 準備 Vim 與必要工具

Linux Mint、Ubuntu 或 Debian 可執行下列指令。如果已安裝符合條件的 Vim，就不必重新安裝。

```bash
sudo apt update
sudo apt install vim-nox git python3
```

確認 Vim 的版本與功能。

```bash
vim --version | head -n 3
vim --version | grep -E 'python3|popupwin'
git --version
python3 --version
```

請確認輸出中有 `+python3`。完整的彈出式選單建議也有 `+popupwin`。

### 2. 安裝 juju-vim

下載本分享包中的 `juju-vim-v7.sh`，放在下載目錄，或在解壓縮後進入該目錄。

```bash
cd ~/Downloads
bash juju-vim-v7.sh install
```

若已經使用 v2 至 v6，改用升級方式即可。

```bash
bash juju-vim-v7.sh upgrade
```

安裝腳本會下載 UltiSnips、建立獨立的啟動指令與模板目錄。升級會保留既有模板，並備份選單設定。執行腳本本身不用 `sudo`。

### 3. 驗證安裝

```bash
bash juju-vim-v7.sh verify
```

這個指令會在獨立的 Vim 終端機測試上下移動、數字選取、翻頁、搜尋及取消等八項操作。確認輸出皆為 PASS 即可。測試不會開啟原有文章，也不會修改網站。

### 4. 開始寫作

先開啟一個測試檔案。

```bash
~/.local/bin/juju-vim /tmp/juju-test.md
```

按 `i` 進入插入模式。在空白行輸入 `al`，按 Tab 展開提醒框。也可以直接按 F8 開啟模板選單。

往後寫文章時，將檔案路徑換成自己的 Markdown 檔案即可。

```bash
~/.local/bin/juju-vim article.md
```

若 `~/.local/bin` 已加入 PATH，可以直接執行 `juju-vim article.md`。

## 四、使用方式

### 短碼及欄位跳轉

以 Markdown 連結為例，輸入 `link` 後按 Tab，會展開下列格式，游標會在連結文字欄位。

```markdown
[]()
```

輸入文字、按 Tab，再輸入網址，最後按 Tab 離開模板，繼續寫文章。Shift＋Tab 可返回上一個待填欄位。

在使用 Congo 的網站中，輸入 `al` 後按 Tab，便會得到提醒框的語法。

```markdown
{{< alert >}}
請先備份資料，再開始操作。
{{< /alert >}}
```

在 Congo 預設設定下，提醒框會顯示驚嘆號圖示，文字則由作者自己填寫。

### F8 選單

在插入模式的空白行按 F8，可以看到全部模板。畫面採用 Vim 的彈出視窗，包含目前頁數、模板編號及中文功能說明。若已輸入英文前綴，則會依目前輸入情境篩選。

| 按鍵 | 功能 |
| --- | --- |
| ↑ ↓、`k` `j` | 上下移動，首尾循環 |
| ← →、`h` `l`、PageUp、PageDown | 前後翻頁 |
| `g`、`G` | 跳到第一項或最後一項 |
| `/` | 搜尋英文短碼或中文功能說明 |
| Enter | 插入目前選取的模板 |
| 數字＋Enter | 插入本頁指定編號的模板 |
| Backspace | 修正輸入的數字 |
| Esc、`q`、0＋Enter | 取消並返回文章 |

搜尋時輸入關鍵字後按 Enter 並選取模板，留空再按 Enter 就會清除搜尋條件。頁數和搜尋狀態會顯示於選單上方。

## 五、內建模板備忘錄

表中有斜線的短碼，代表兩種輸入方式都可以使用。

### Markdown 通用語法

| 短碼 | 功能 |
| --- | --- |
| `link` | 連結 |
| `img` | 圖片、替代文字及標題 |
| `bold` | 粗體 |
| `italic` | 斜體 |
| `quote` | 引用 |
| `code` | 程式碼區塊 |
| `table` | 兩欄表格 |
| `foot` | 註腳 |

### Hugo 及 Congo

| 短碼 | 功能 |
| --- | --- |
| `al` / `alert` | 提醒框 |
| `ld` / `lead` | 強調前言 |
| `bd` / `badge` | 徽章 |
| `btn` / `button` | 按鈕 |
| `fig` / `figure` | 圖片及圖說 |
| `ico` / `icon` | 圖示 |
| `mer` / `mermaid` | 流程圖等視覺化圖表 |
| `cht` / `chart` | 統計圖表 |
| `gst` / `gist` | GitHub Gist |
| `tex` / `katex` | 啟用數學公式 |
| `pro` / `profile` | 作者介紹 |
| `yt` / `youtube` | YouTube 影片 |
| `ref` | 站內文章連結 |
| `relref` | 站內相對網址 |

使用特定主題功能前，可先核對自己安裝的 Hugo 和主題版本是否支援相應語法。

### 本站的自訂 shortcode

以下是我在 jujublog.idv.tw 使用的自訂語法。安裝 juju-vim 可以插入這些文字模板，網站端仍須具備對應的 shortcode 實作才能顯示。

| 短碼 | 功能及填寫順序 |
| --- | --- |
| `rb` / `ruby` | 漢字標音，正文 → 讀音 |
| `ik` / `imgkit` | ImageKit 圖片，網址 → 替代文字 |
| `ikc` | ImageKit 圖片，網址 → 替代文字 → 圖說 |
| `au` / `audio_cdn` | 音檔播放器，直連音檔網址 → 標題 |
| `nv` / `nextcloud-video` | 影片，網址 → 標題 |
| `nvc` | 影片，網址 → 標題 → 說明 → 封面網址 |

例如漢字標音的寫法為：

```markdown
{{< ruby "臺灣" "Tâi-oân" >}}
```

上述自訂 shortcode 的 Hugo 網站端實作不在這份安裝包內。一般的 Markdown 和已受網站支援的 shortcode 可以直接使用。

## 六、自訂模板

模板本身是純文字，可以直接用 Vim 編輯。

```bash
vim ~/.local/share/juju-vim/snips/markdown.snippets
```

例如增加一個個人常用的問候語模板。

```snippets
snippet greet "問候語｜姓名 → 內容" w
$1，你好！
$2$0
endsnippet
```

其中 `greet` 是觸發詞，`$1` 和 `$2` 是依序填寫的位置，`$0` 是最後回到的位置。編輯完成後重新開啟 juju-vim，新增的模板也會顯示在 F8 選單。升級會保留這份模板檔。

## 七、安裝位置與適用限制

| 路徑 | 用途 |
| --- | --- |
| `~/.local/bin/juju-vim` | 獨立啟動指令 |
| `~/.local/share/juju-vim/start.vim` | 此工具專用的 Vim 設定 |
| `~/.local/share/juju-vim/ultisnips/` | UltiSnips 外掛 |
| `~/.local/share/juju-vim/snips/markdown.snippets` | Markdown 及 shortcode 模板 |
| `~/.local/share/juju-vim/juju-menu.py`、`juju-menu.vim` | F8 選單 |
| `~/.local/share/juju-vim/menu-backup.*/` | 升級前的選單與啟動設定備份 |

若只是想回到一般的寫作環境，直接用原本的 `vim` 開啟文章即可。

安裝腳本首次下載 UltiSnips 時，使用其 GitHub 預設分支，沒有固定特定提交。F8 選單目前透過該外掛的內部選取函式整合，未來若上游版本調整，選單可能需要重新適配。實際相容性請以 `verify` 和開啟 Markdown 測試檔案的結果為準。已自行設定 Vim 外掛或映射的使用者，也可以檢查 Tab 與 F8 是否衝突。

## 相關資料

- [Vim](https://www.vim.org/)
- [UltiSnips](https://github.com/SirVer/ultisnips)
- [Congo Shortcodes 官方文件](https://jpanther.github.io/congo/docs/shortcodes/)
- [Hugo Shortcodes 官方文件](https://gohugo.io/content-management/shortcodes/)

