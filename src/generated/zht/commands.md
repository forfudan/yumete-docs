<!-- Written by `ye --docgen`. Do not edit: change the editor and regenerate. -->

| 命令 | 參數 | 作用 |
| --- | --- | --- |
| `:cd` `:change-current-directory` | `<路徑>` | 切換工作目録 |
| `:pwd` `:show-directory` |  | 顯示工作目録 |
| `:vsplit` `:vs` | `<路徑>` | 在旁邊分出窗口（同 C-w v）；可帶文件名 |
| `:hsplit` `:hs` `:split` | `<路徑>` | 在下方分出窗口（同 C-w s）；可帶文件名 |
| `:vsplit-new` `:vnew` `:vne` |  | 在旁邊打開空白窗口（同 C-w n v） |
| `:hsplit-new` `:hnew` |  | 在下方打開空白窗口（同 C-w n s） |
| `:open` `:o` `:e` `:ed` `:edi` `:edit` | `<路徑>` | 打開一個文件 |
| `:new` `:enew` `:ene` |  | 新建空緩衝區 |
| `:write` `:w` | `<路徑>` | 保存；帶路徑則另存副本，`:write-as` 會切換到新文件 |
| `:write-all` `:wa` |  | 保存所有改動過的文件 |
| `:write-as` | `<路徑>` | 另存爲新文件並切換過去(`:w <文件名>` 只保存副本，仍留在原文件) |
| `:file-rename` `:mv` | `<路徑>` | 給這個文件改名或挪到别處，接着編輯（相對路徑從文件所在的文件夾算起） |
| `:file-trash` | `<路徑>` | 把這個文件（或給的路徑）移進廢紙簍，不會永久删除 |
| `:file-new` | `<路徑>` | 新建一個空文件，以 / 結尾就是文件夾（相對路徑從工作目録算起） |
| `:write-buffer-close` `:wbc` | `<路徑>` | 保存這個文件，然後關閉它 |
| `:recover` |  | 詢問是否恢復未保存的内容 |
| `:history` | `<路徑>` | 這個文件的歷史版本：未保存的狀態、保存的版本、提交 |
| `:history-diff` | `<路徑>` | 這個文件的歷史版本：每一版與現在的差異 |
| `:history-changes` | `<路徑>` | 這個文件的歷史版本：每一版自己的改動 |
| `:history-label` | `<名字>` | 給這個文件最新的歷史版本起個名字 |
| `:encoding` | `utf-8｜gb18030｜big5｜shift-jis｜euc-jp｜euc-kr｜utf-16le｜utf-16be` | 文件保存時用的編碼：utf-8、gb18030、big5、shift-jis、euc-jp、euc-kr、utf-16le、utf-16be |
| `:reload` `:rl` |  | 重新載入文件；加 ! 放棄本地改動 |
| `:reload-all` `:rla` |  | 重新載入所有打開的文件；有未保存改動的不動，加 ! 一併放棄 |
| `:reload-config` `:config-reload` |  | 重新載入 config.toml，無需重啓 |
| `:config-open` |  | 打開全局 config.toml |
| `:log-open` |  | 打開 yumete 的日誌：崩潰、卡住和出錯都記在裏面 |
| `:config-open-workspace` |  | 打開本項目的 .yumete/config.toml |
| `:reload-auto` | `on｜off` | 文件在外部被修改時自動重新載入；有未保存的改動時只提醒 |
| `:readonly` `:ro` | `on｜off` | 只讀：禁止編輯此文件 |
| `:goto` | `<行號>` | 跳轉到某行(直接 `:42` 也行) |
| `:count` `:wc` |  | 字數統計；`progress` 看今天，`target` 設每日目標 |
| `:count-progress` |  | 寫作進度：今天寫了多少，離目標還有多少 |
| `:count-target` | `<字數>｜off` | 每日字數目標；`:count-target off` 取消 |
| `:check-usage` |  | 檢查用字：同一個詞有兩種寫法時(裏/裡、為/爲、自定義的人名)，列出較少的那種 |
| `:check-config` |  | 檢查配置：哪一行導致整個文件失效，哪些鍵無人讀取 |
| `:check-names` | `file｜book` | 檢查專名：百科詞條與 words.txt 裏的名字寫成了同音字、繁簡、異體或兼容字(醉翁亭寫成醉翁停)；加 book 查全書 |
| `:check-spelling` | `file｜book` | 檢查英文拼寫：列出内置英文詞典裏没有的詞，代碼、網址和全大寫縮寫不查；加 book 查全書 |
| `:check-typo` | `file｜book` | 檢查同音别字：詞表裏没有的兩到四個字，換一個同音字就是常用詞時列出(再接再勵→再接再厲)；的地得、在再不查；加 book 查全書 |
| `:diagnostics-all` |  | 列出語言服務器報告的所有問題，可用 gf 跳轉 |
| `:check-charset` |  | 檢查字集：列出不在通用規範/臺灣/香港/古籍字表中的字(多數字體缺這些字) |
| `:check-merge` |  | 列出這份文件裏的合併衝突 |
| `:check-punct` |  | 檢查標點：中文裏的半角逗號句號、`...`，以及未閉合的「」()《》 |
| `:convert` | `s｜t｜tw｜hk｜jp｜c｜g s｜t｜tw｜hk｜jp｜c｜g` | 簡繁轉換(用 opencc)；:convert 列出可用的轉換 |
| `:quit` `:q` |  | 關閉當前區域；若是最後一個窗口則退出編輯器(`quit!` 放棄改動) |
| `:quit-window` `:close` `:clos` `:clo` |  | 關閉當前區域，但不關閉最後一個窗口(vim 的 `:close`，簡寫 `:clo`) |
| `:quit-others` `:only` `:on` |  | 只保留當前窗口，關閉其他窗口和側欄(vim 的 `:only`，簡寫 `:on`) |
| `:window-width` | `<N｜+N｜-N>` | 此窗口的寬度(列數)；`40` 設爲 40 列，`+5`、`-5` 增減，不帶參數則顯示當前寬度 |
| `:window-height` `:resize` `:res` | `<N｜+N｜-N>` | 此窗口的高度(行數)；`12` 設爲 12 行，`+3`、`-3` 增減，不帶參數則顯示當前高度(vim 的 `:resize`，簡寫 `:res`) |
| `:window-equal` |  | 每一排、每一列窗口重新平分 |
| `:window-zoom` | `on｜off` | 放大此窗口：佔滿整個編輯區，其他窗口暫不顯示，佈局保留 |
| `:quit-all` `:qa` |  | 關閉所有文件並退出(簡寫 `:qa`) |
| `:quit-error` `:cquit` `:cq` | `<0–255>` | 退出並返回錯誤碼(默認 1)，讓調用的程序放棄，如 git 提交；未保存的改動全部直接丢棄 |
| `:write-quit` `:wq` | `<路徑>` | 保存並退出(簡寫 `:wq`；`:x` 只在有改動時保存) |
| `:write-quit-all` `:wqa` `:xa` |  | 保存所有改動過的文件並退出 |
| `:exit` `:x` `:xit` | `<路徑>` | 有改動纔保存，然後退出(簡寫 `:x`，也可用 `:xit`) |
| `:write-if-changed` `:update` `:up` |  | 有改動纔保存，不退出(簡寫 `:up`) |
| `:undo` `:u` |  | 撤銷上一次改動 |
| `:earlier` `:ear` | `<步數>｜<時間>` | 撤銷若干步，或回到多久以前(5m、1h) |
| `:later` `:lat` | `<步數>｜<時間>` | 重做若干步，或前進到多久以後 |
| `:redo` `:red` |  | 重做 |
| `:word` `:wd` |  | 分詞：詞表、標記、粒度 |
| `:word-mark` | `off｜color｜ink｜tint｜line｜顔色｜字色｜底色｜線` | 分詞標記 |
| `:wiki` | `<詞條名>` | 按名稱查詞條，拼錯或順序顛倒也能找到 |
| `:wiki-edit` |  | 打開本項目的 .yumete/wiki.md，不存在則新建 |
| `:wiki-global` |  | 打開全局 wiki.md(整個系列共用的設定) |
| `:keymap-yumete-flavor` | `off｜basic｜full` | Yumete 鍵位風味：在 helix/vim 鍵位上的少量改動；不帶參數顯示當前狀態 |
| `:links` | `list｜graph｜off` | 鏈接面板：哪些文件 [[鏈接]] 到這裏、這裏鏈接到哪裏；list 列表、graph 圖、off 關閉 |
| `:links-export` |  | 將項目鏈接圖導出爲 .yumete/graph.html 並在瀏覽器中打開 |
| `:links-reindex` |  | 重新讀取項目的 [[鏈接]] |
| `:wiki-mark` | `color｜line｜off` | 正文中詞條名的標記：金色、下劃線或不標 |
| `:wiki-where` |  | 百科來源：讀取了哪些文件、各有幾條、哪些無法標記 |
| `:wiki-reload` |  | 重新讀取百科及其引用的所有文件 |
| `:word-list` |  | 當前使用的詞表 |
| `:word-list-local` |  | 打開項目詞表 .yumete/words.txt(人名、地名) |
| `:word-list-global` |  | 打開全局詞表 segmentation.txt |
| `:word-list-reload` |  | 重新讀取項目詞表和全局詞表 |
| `:word-level` | `off｜strict｜balanced｜full` | 分詞粒度：多少個字算一個詞 |
| `:word-discover` |  | 挖掘本文的用户詞語：詞典裏没有的人名、地名 |
| `:word-discover-working` |  | 在工作目録中挖掘用户詞語 |
| `:word-discover-project` |  | 在項目中挖掘用户詞語 |
| `:word-habit` |  | 口頭禪：本文比一般文本多用的詞 |
| `:vertical` | `on｜off` | 豎排開關：on 豎排，off 横排，單用則切換 |
| `:vertical-keys` `:vk` | `logical｜visual｜邏輯｜視覺` | 豎排時 hjkl 按文字方向還是按屏幕方向移動 |
| `:theme` | `ink｜one-dark｜github｜monokai｜dracula｜tokyo-night｜catppuccin｜gruvbox｜bw｜morandi｜<主題名>` | 主題(深淺色用 :theme-mode) |
| `:theme-mode` | `system｜dark｜light` | 深色或淺色(system 跟隨終端) |
| `:language` `:lang` | `zht｜zhs｜en｜<語言>` | 界面語言：`zht` 繁體/`zhs` 简体/`en` English |
| `:version` `:ver` |  | 版本號，以及配置、數據、日誌的位置 |
| `:keymap` | `helix｜vim` | 鍵位預設：helix(默認)或 vim(支持 vim 的 x s dd ^ $ 等) |
| `:keymap-actions` |  | 列出所有可綁定的動作名 |
| `:info` |  | 文件信息：路徑、大小、行數字數、語言、關聯的語言服務器 |
| `:character-info` `:char` |  | 字符信息：光標處字符的碼位、名稱、UTF-8 字節、區塊，漢字另有拆分(同空格 n) |
| `:instant-info` | `character｜wiki｜record｜docs｜diagnostics｜change` | 信息欄隨光標顯示哪一種(record/diagnostics/character/wiki/docs；不寫則按文件類型) |
| `:rulers` | `<欄>…｜off` | 本次在指定列鋪豎線，蓋過設置：`:rulers 80 100 120`；不帶數字爲 80 和 100，`off` 關閉 |
| `:theme-fill` | `on｜off` | 代碼和引用是否加底色(默認不加) |
| `:shot` | `screen｜png｜html｜txt <路徑>` | 截圖：默認複製到剪貼板；png/html/txt 則保存到下載文件夾 |
| `:yume` | `on｜off` | 宇夢輸入引擎開關：on 打開、off 關閉 |
| `:yume-where` |  | 碼表和數據的查找位置及順序 |
| `:yume-words` |  | yumete 學到的詞、調頻、固頂：查看和删除 |
| `:yume-which` |  | 當前方案及碼表來源 |
| `:yume-scheme` `:yume-s` | `lingming｜xingchen｜qingyun｜riyue｜pinyin` | 開始輸入：載入方案(不寫名稱則用配置中的) |
| `:yume-annotation` | `off｜next｜multi｜double｜<模式名>` | 候選註解：關、下一個，或指定模式 |
| `:yume-commit` | `default｜delayed｜unique｜fluency｜auto` | 上屏方式：默認、延遲(頂字)、唯一、整句 |
| `:yume-charset` | `all｜common｜tonggui｜harmonic` | 字集過濾：全部、常用、簡化、傳統 |
| `:yume-single-char` | `both｜primary｜strict` | 單字派：字詞同出、主單副詞、嚴格單字，單用就輪換 |
| `:yume-charset-sort` | `original｜common｜tonggui｜harmonic` | 字集排序：原始、常用、簡化、傳統字優先 |
| `:yume-lanes` | `tonggui｜tongfan｜tai｜common｜harmonic｜guji｜gang｜default` | 整句字集軌：把一軌提到首軌，default 回到默認 |
| `:yume-panel` | `box｜bottom｜inline` | 候選位置：box 光標旁的框，bottom 窗口底行，inline 光標下一行 |
| `:yume-inline-preedit` | `off｜composition｜preview` | 編碼顯示位置：off 候選欄，composition 正文顯示編碼，preview 正文顯示首選 |
| `:yume-menu-size` | `<1–9>` | 每頁候選數(1–9，默認 6) |
| `:yume-autocompletion` | `on｜off` | 輸入預測：編碼未打完就給出候選 |
| `:yume-installed` |  | 改用系統安裝的碼表(與 builtin 相對) |
| `:yume-builtin` |  | 改用内置碼表，忽略已安裝的 |
| `:yume-table` | `<路徑>` | 用你自己的碼表(Rime 的 .dict.yaml 也行) |
| `:settings-buffer` `:setlocal` `:setl` | `<選項>` | 只設當前緩衝區的 ft、ts、sw、et、tw；不帶參數則顯示它們的值 |
| `:syntax` `:syn` `:setf` `:setfiletype` `:set-language` | `markdown｜typst｜text｜python｜javascript｜json｜yaml｜toml｜html｜css｜ada｜c｜gas｜go｜java｜nasm｜pascal｜r｜rust｜<語法>` | 文件的標記語言(不帶參數顯示當前值) |
| `:pipe` | `<命令>` | 將選區傳給終端命令，用輸出替換選區 |
| `:run-shell-in-buffer` `:sh` `:run-shell-command` | `<命令>` | 運行命令，輸出放進一個緩衝區 |
| `:!command` |  | 在終端裏直接運行命令並查看輸出 |
| `:which-wrap` | `<字母>` | 哪些鍵可以跨越行尾(vim 鍵位)。只能是 b h l < > ~ |
| `:line-numbers` `:ln` | `absolute｜relative｜none` | 行號：absolute 絶對、relative 相對光標、none 不顯示；不帶參數顯示當前模式 |
| `:view-wrap` | `on｜off` | 自動換行開關；寬度用 `:view-wrap-width` 設 |
| `:view-wrap-width` | `0｜<幾欄>` | 正文寬度(列數)；`:view-wrap-width 50` 設寬度，`0` 跟隨窗口 |
| `:view-centre` | `on｜off` | 正文居中：定了正文寬度時，正文立在窗口中間，左右留出一樣寬的邊 |
| `:view-zen` | `on｜off` | 禪模式：不顯示狀態欄、標籤欄、側欄和行號，正文居中 |
| `:view-scrollbar` | `on｜off` | 滚動條：每個窗口右邊留一格，標出這一頁在文件裏的位置 |
| `:view-heading-path` | `on｜off` | 標題路徑：每個 Markdown、Typst 窗口頂上留一行，寫出光標所在的各級標題 |
| `:view-scrollbar-marks` | `search｜listing｜selections｜changes｜problems on｜off` | 滚動條標記：在滚動條上標出搜索命中、清單各行、改動或報錯所在的行 |
| `:view-wrap-height` | `0｜<幾字>` | 豎排每列字數；`:view-wrap-height 30` 設長度，`0` 跟隨窗口 |
| `:view-margin` | `never｜dense｜loose｜always` | 頁邊：是否爲注音、懸掛標點、着重號、平仄留出位置 |
| `:view-pages-horizontal` | `<1–4>` | 分欄：横排時分成多欄並排，文字從左欄接到右欄 |
| `:view-pages-vertical` | `<1–4>` | 段組：把豎排的頁面横着分成幾條，右上讀到左上，再右下讀到左下 |
| `:view-sentence` | `on｜off` | 一句一縱：豎排時每句另起一縱，只改顯示，不改文件 |
| `:view-hanging` | `on｜off` | 標點懸掛：句讀掛在頁邊 |
| `:view-numbers-fill` | `on｜off` | 行號欄是否加底色(默認不加，横排豎排一樣) |
| `:view-diagnostics` | `off｜basic｜full` | 行末診斷：off、basic 或 full |
| `:view-diff` | `on｜off` | 改動條：行號旁用底色標出與 git 版本不同的行 |
| `:view-blame` | `on｜off` | 行末提交信息：光標所在行的末尾顯示最後提交它的作者、時間和説明 |
| `:ghost-text` | `on｜off` | 續寫：插入模式停頓時，本地模型猜的下文以灰字顯示在光標後 |
| `:view-typewriter` | `on｜off` | 打字機模式：光標所在行始終居中 |
| `:view-focus` | `on｜off` | 專注：正在寫的段落保持清晰，其餘變淡 |
| `:view-meter` | `on｜off` | 平仄：字旁標平仄，句末標韻腳(今音，入派三聲) |
| `:view-punct` | `on｜off` | 標點提示：在半角標點和 ... 旁顯示應使用的全角標點 |
| `:view-code` | `on｜off` | 代碼着色：代碼塊按其語言着色 |
| `:view-line-breaks` | `on｜off` | 換行符：在每個以換行結束的行尾畫一個淡色 ␊ |
| `:view-long-line` | `off｜<幾字>` | 行長超過此字數時停止着色 |
| `:view-hud` | `off｜basic｜full` | 光標提示：不顯示、膠囊、面板 |
| `:preview` | `on｜off` | 打開或關閉排版後的頁面：先在旁邊開頁面窗口，開不了就用瀏覽器 |
| `:preview-window` | `on｜off` | 在旁邊的窗口中顯示排好的頁面，跟隨光標(需要 tinymist，以及 Ghostty 或 kitty) |
| `:preview-browser` | `on｜off` | 交給排版器排版，在瀏覽器中查看 |
| `:preview-lock` | `on｜off` | 把這份文稿的預覽鎖定在它上面，不再跟隨焦點；關閉則恢復跟隨 |
| `:preview-fit` | `width｜page` | 頁面窗口中頁面的大小：頁寬或整頁 |
| `:preview-theme` | `on｜off` | 用主題配色顯示預覽頁面：紙爲背景色，黑字爲文字色；關閉則按印刷原樣 |
| `:preview-vertical` | `on｜off` | 文字窗口豎排時，Markdown 預覽也豎排：從右往左一列一列，像豎排導出那樣 |
| `:redraw` `:preview-redraw` |  | 清屏並重畫整個終端：所有窗口，以及按窗口現在的大小重畫預覽 |
| `:render` | `off｜basic｜full` | 渲染程度：源碼、着色、所見即所得 |
| `:indent` | `off｜basic｜full｜<幾格，至多 8>` | 首行縮進：`off`/`basic`(保留段間空行)/`full`(隱藏段間空行)，或格數 |
| `:indent-tab` | `spaces｜tab` | Tab 鍵輸入空格還是製表符(Shift-Tab 輸入另一種) |
| `:indent-width` | `<幾格，1–16>` | 縮進寬度：Tab 輸入的空格數，> 和 < 移動的格數 |
| `:hard-wrap` | `<幾欄>` | 按寬度重新硬換行(選區或光標所在段)，不改内容；0 把每段合成一行；不帶數字按 hard_wrap 設置 |
| `:normal` `:norm` | `<按鍵>` | 把按鍵當作在普通模式裏打的來執行；帶範圍時從每一行行首執行一遍，! 不用自己綁定的鍵 |
| `:align` | `<符號>` | 按某個符號對齊選中的行，默認爲 = |
| `:trim` |  | 删去每行行末的空格和製表符；Markdown 文件裏兩個以上的空格留兩個(硬換行)，代碼塊不動 |
| `:template` | `<模板名>` | 在光標處插入一個模板，替換選中的文字；不帶名字時打開模板列表 |
| `:sort` | `-r｜-i｜n｜u …` | 排序：多個選區排各選區的内容，否則排選中的行，無選區排全文；按碼位，-r 倒序，-i 不分大小寫，n 按數值，u 去重 |
| `:sort-sections` | `-k pinyin｜unicode｜number  -l 2-3  -r  --under` | 按標題給同級章節排序，每節帶着正文和子節走；-k 排法(pinyin 默認、unicode、number)，-l 只排哪幾級，-r 倒序，--under 只排光標所在那一節的子節 |
| `:split-join` |  | 把光標所在括號裏的各項拆成每行一項，或合併回一行 |
| `:reflow` | `<幾欄>` | 按寬度重排選區(默認 80 列) |
| `:auto-pairs` | `off｜minimal｜basic｜full` | 自動補上右括號：關/僅括號/基本/完整；不帶參數顯示當前檔位 |
| `:indent-hint` | `none｜color｜symbol` | 縮進的兩格顯示什麽 |
| `:table` `:ta` `:tab` | `<行>x<欄>` | 插入空表：`:table 3 4` 爲三行四列，首行爲表頭；只能在空行使用 |
| `:table-render` | `off｜basic｜window` | 表格顯示：源碼、基本、全窗；不帶參數顯示當前模式 |
| `:table-check` |  | 檢查整張表：行名重複、列數不對、引號没有閉合 |
| `:table-rules` | `off｜color｜line｜<樣式> solid｜dash｜double` | 列線：列與列之間的分隔方式 |
| `:table-sort` | `<欄> a｜d …` | 按列排序：`sort 1 a 2 d` 先按第一列升序，再按第二列降序 |
| `:replace` `:r` | `<路徑>` | 搜索與替換 |
| `:replace-buffers` `:rb` |  | 在所有打開的文件中替換 |
| `:replace-working` `:rw` |  | 在工作目録中替換 |
| `:replace-project` `:rp` |  | 在項目中替換 |
| `:pipe-before` `:insert-output` | `<命令>` | 運行終端命令，把輸出插在選區之前 |
| `:pipe-after` `:append-output` | `<命令>` | 運行終端命令，把輸出插在選區之後 |
| `:read` | `<路徑>` | 將文件内容或終端命令(`!cmd`)的輸出插到光標所在行下方 |
| `:put` `:pu` | `<寄存器>` | 把寄存器的内容整行放到光標所在行下方，:put! 放到上方 |
| `:delete` `:d` `:de` `:del` | `<寄存器> <行數>` | 删除光標所在行或範圍裏的行，存進寄存器；可帶行數 |
| `:yank` `:y` `:ya` | `<寄存器> <行數>` | 複製光標所在行或範圍裏的行，存進寄存器；可帶行數 |
| `:view-fold` |  | 把選中的行做成摺疊 |
| `:keep-pipe` | `<命令>` | 只保留終端命令執行成功的選區 |
| `:git-lazygit` `:lazygit` `:lg` |  | 在 lazygit 裏看改動、暫存、提交，按 q 回來 |
| `:files-yazi` `:yazi` |  | 在 yazi 裏瀏覽文件，Enter 把選中的文件在這裏打開 |
| `:decimo` `:dm` | `<表達式>` | 用 decimo 計算表達式，結果放在光標處 |
| `:decimo-replace` | `<選項>` | 用 decimo 計算選中的文字，結果替換它 |
| `:decimo-append` | `<選項>` | 用 decimo 計算選中的文字，在它後面寫上「= 結果」 |
| `:pipe-to` | `<命令>` | 把選區交給終端命令，不收回輸出 |
| `:manual` |  | 在瀏覽器裏打開用户手册 |
| `:yuhao` |  | 打開宇浩輸入法官網 |
| `:search` `:s` `:grep` | `<路徑>` | 打開搜索面板：可跨文件，選項更多 |
| `:search-buffers` `:sb` |  | 在所有打開的文件中搜索 |
| `:search-working` `:sw` |  | 在工作目録中搜索 |
| `:search-project` `:sp` |  | 在項目中搜索 |
| `:sidebar-explorer` | `on｜off` | 打開或關閉左側欄的文件樹，打開時光標移過去 |
| `:sidebar-buffers` | `on｜off` | 打開或關閉左側欄的緩衝區列表，打開時光標移過去 |
| `:sidebar-outline` `:outline` `:out` `:ou` | `on｜off` | 打開或關閉左側欄的大綱，打開時光標移過去 |
| `:sidebar-outline-level` | `<級>` | 側欄大綱只列到第幾級；`0` 關閉；不帶參數報告狀態 |
| `:sidebar-search` | `on｜off` | 打開或關閉左側欄的搜索，打開時光標移過去 |
| `:sidebar-links` | `on｜off` | 打開或關閉左側欄的鏈接，打開時光標移過去 |
| `:sidebar-info` | `on｜off` | 打開或關閉右側欄的信息面板，光標留在正文 |
| `:table-detail` | `on｜off` | 記録面板：顯示或隱藏 |
| `:table-numbers` | `on｜off` | 列號行：␣t3/、␣t20,20g 用的就是它 |
| `:table-header` | `on｜off` | 首行是表頭還是數據 |
| `:table-schema` | `write` | 顯示錶格結構；write 寫入同目録的 datapackage.json |
| `:table-delimiter` | `<分隔符>` | 按此分隔符把文件讀成表格並記住；文檔裏只讀光標所在的那段；auto 忘掉(tab、space、comma、semicolon 或該字符) |
| `:table-hide` | `<欄號>` | 隱藏第 N 列(只是不顯示，照常讀寫)，並記住 |
| `:table-show` | `<欄號>` | 重新顯示被隱藏的第 N 列 |
| `:table-jump` | `<行名>` | 跳到表格中該名稱所在的行(`:table-jump 木`) |
| `:table-find` | `row｜column｜<字符串> <字符串>` | 查找：`row` 按行(同 `/`)，`column` 按列(同表格裏的 t/ t?) |
| `:paste-table` | `<格式> [<格式>]` | 將剪貼板中的表格粘貼爲目標格式；兩個參數時第一個爲源格式 |
| `:convert-table` | `<格式> [<格式>]` | 轉爲目標格式(csv、tsv、pipe)；兩個參數時第一個爲源格式 |
| `:wheel` | `<幾行，1–10>` | 滚輪每格滚動的行數；`:wheel 1` 爲終端默認 |
| `:clipboard` `:reg` |  | 粘貼菜單：從剪貼板和複製過的内容裏選一項粘貼(也可先按 ␣ 再按雙引號) |
| `:clipboard-yank` `:clipboard-yank-join` |  | 複製選區到系統剪貼板 |
| `:clipboard-paste` `:clipboard-paste-after` |  | 從系統剪貼板粘貼 |
| `:buffer` |  | 打開的文件：列出、切換、關閉 |
| `:buffer-next` `:bn` `:bnext` |  | 下一個 |
| `:buffer-previous` `:bp` `:bprev` |  | 上一個 |
| `:buffer-close` `:bc` `:bclose` `:bd` `:bdelete` `:bw` `:bwipeout` |  | 關閉這個文件(`buffer-close!` 放棄改動) |
| `:buffer-close-others` `:bco` `:bcloseother` |  | 關閉其他文件，有未保存改動的留下(`buffer-close-others!` 放棄改動) |
| `:buffer-close-all` `:bca` `:bcloseall` |  | 關閉所有文件，有未保存改動的留下(`buffer-close-all!` 放棄改動) |
| `:format` `:fmt` |  | 按配置格式化此文件([language.markdown] format = …) |
| `:run` | `<名字>` | 運行配置中爲該語言定義的命令 |
| `:run-in-terminal` | `<命令>` | 把終端交給一個程序，它結束後回到編輯器 |
| `:markdown-footnote` |  | 腳註：自動編號並創建註釋 |
| `:markdown-footnote-inline` |  | 行内注 ^[…]，不放到文末 |
| `:settings` `:set` `:se` `:set-option` | `<設置項>` | 設置頁：每項附有説明，改了就寫入並生效，u 撤銷；跟 vim 的 ft=python ts=2 則只設當前文件 |
| `:genda` |  | 跟打：把選區（没有選區則整個文件）分段來打，記速度、擊鍵、碼長、鍵準 |
| `:genda-next` |  | 跟打：下一段 |
| `:genda-previous` |  | 跟打：上一段 |
| `:genda-retry` |  | 跟打：重打這一段 |
| `:genda-shuffle` |  | 跟打：打亂文章的字序，再按一次恢復 |
| `:genda-copy` |  | 跟打：把最近一段（或歷史裏選中的那條）成績複製到剪貼板 |
| `:genda-copy-history` |  | 跟打：把全部歷史成績複製成表格（TSV，帶表頭） |
| `:genda-history` |  | 跟打：查看歷史成績，再按一次回到跟打 |
| `:genda-length` | `10｜15｜25｜50｜100｜200｜500｜all｜<字數>` | 跟打：每段多少字，all 爲全文 |
| `:genda-whole` | `on｜off` | 跟打：整篇文章作爲一段，on/off，不帶參數則切換；關掉回到原來的段長 |
| `:genda-top` `:gt` | `<字數>` | 跟打：當前文件裏最常用的 N 個漢字（默認 500） |
| `:genda-top-buffers` `:gtb` | `<字數>` | 跟打：所有打開的文件裏最常用的 N 個漢字 |
| `:genda-top-working` `:gtw` | `<字數>` | 跟打：工作目録下文本文件裏最常用的 N 個漢字 |
| `:genda-top-project` `:gtp` | `<字數>` | 跟打：項目裏最常用的 N 個漢字 |
| `:genda-top-chars` `:gtc` | `<N>｜<M-N>` | 跟打：宇浩字頻裏的常用單字，N 取第 1 到第 N 個，M-N 取第 M 到第 N 個（默認 1-500） |
| `:genda-hint` | `on｜off` | 跟打：在文章框下邊顯示下一個字的編碼（取自當前宇浩方案），on/off，不帶參數則切換 |
| `:genda-auto` | `on｜off` | 跟打：打完一段自動換到下一段，on/off，不帶參數則切換 |
| `:genda-goal` | `off` | 跟打：説出達標條件；off 全部取消 |
| `:genda-goal-speed` | `off｜<字/分>` | 跟打：達標條件，速度（錯一罰五之後）至少多少字每分；off 或 0 取消 |
| `:genda-goal-kps` | `off｜<鍵/秒>` | 跟打：達標條件，擊鍵至少每秒多少鍵；off 或 0 取消 |
| `:genda-goal-accuracy` | `off｜<%>` | 跟打：達標條件，鍵準至少百分之多少；off 或 0 取消 |
| `:genda-goal-clean` | `on｜off` | 跟打：達標條件，一個錯字都没有；on/off，不帶參數則切換 |
| `:genda-retry-wrong` |  | 跟打：把上一段打錯過的字（改對了的也算）拿來單打一段 |
| `:genda-retry-slow` |  | 跟打：把上一段最慢的十個字拿來單打一段 |
| `:resume` |  | 恢復上次會話：打開這個目録上次開着的文件(不關閉現有的) |
| `:recent-files` |  | 最近打開的文件(本項目) |
| `:recent-files-global` |  | 最近打開的文件(所有項目) |
| `:git-changed` `:changed-files` | `<提交>` | 自某提交以來改動過的文件：不給提交時先列出本分支的提交來挑；給出提交則列出自該提交以來改動的全部文件，打開時與該版本左右對照 |
| `:recent-projects` |  | 最近打開的項目 |
| `:tutor` |  | 教程：把課文複製成你自己的文件，邊改邊學 |
| `:heading-numbering` |  | 按文件裏寫的 heading-numbering 列表給 Markdown 標題編號或更新編號 |
| `:heading-numbering-off` |  | 按 heading-numbering 列表去掉 Markdown 標題的編號 |
| `:heading-level-up` |  | 標題升一級（少一個 # 或 =），子標題跟着升；有選區時選區裏的每個標題各升一級 |
| `:heading-level-down` |  | 標題降一級（多一個 # 或 =），子標題跟着降；有選區時選區裏的每個標題各降一級 |
| `:heading-level` | `<級>` | 把光標所在的標題改成第 N 級（1 到 6），子標題跟着升降同樣的級數 |
| `:help` `:h` | `chinese｜vertical｜table｜commands｜<題目>` | 以可搜索的文件打開按鍵與命令列表 |
| `:export` `:ex` | `html｜typst｜epub｜docx｜csv｜tsv vertical｜horizontal｜hanging｜no-hanging｜ruby-html｜no-ruby-html｜ruby-typst｜no-ruby-typst｜ruby-markdown｜no-ruby-markdown｜turn｜jlreq｜page=｜font=｜<路徑>` | 導出爲 html、typst、epub 或 docx |
| `:export-as-preview` | `html｜pdf｜<路徑>` | 照預覽的樣子導出：Markdown 爲 html 或 pdf，Typst 爲 pdf |
| `:diff` | `<路徑>` | 左右兩欄對照：與已保存的文件或另一個文件並排比較；再輸一次關閉 |
| `:diff-report` | `<路徑>` | 查看改動：按詞比較，而非按行 |
| `:diff-mark` `:select-for-compare` |  | 標記當前文件，再到另一個文件用 :diff-marked 對照 |
| `:diff-marked` `:compare-with-selected` |  | 左欄放標記的文件，右欄放當前文件，並排對照 |
| `:diff-get` |  | 對照中：把另一欄的這一處改動取過來（vim 的 do） |
| `:diff-put` |  | 對照中：把這一欄的這一處改動送到另一欄（vim 的 dp） |
| `:diff-fold` | `on｜off` | 對照中：把未改動的長段各折成一行；再輸一次展開 |
| `:diff-swap` |  | 對照中：左右兩欄互換 |
| `:diff-align` | `off` | 對照中：把光標所在行對齊到另一欄的一行；選區兩端都設；off 全部清掉 |
| `:lsp-rename` | `<新名字>` | 通過語言服務器重命名光標下的符號(各處一起改) |
| `:lsp-restart` |  | 重啓當前文件的語言服務器 |
| `:lsp-stop` |  | 停止當前文件的語言服務器，直到 :lsp-restart |
| `:workspace-trust` |  | 信任當前項目文件夾自帶的程序(.venv、.pixi 裏的語言服務器) |
| `:workspace-untrust` |  | 撤回對當前項目文件夾的信任或「别再問」，下次重新問 |
| `:workspace-exclude` |  | 不信任當前項目文件夾自帶的程序，以後也不再問 |
| `:lsp-info` |  | 列出這次運行的語言服務器及其狀態 |
| `:git-show` | `<提交>` | 在另一個窗口以只讀方式打開已提交的版本 |
| `:git-diff` `:gd` | `<提交>` | 左右兩欄對照 git 中的版本，默認 HEAD；再輸一次關閉 |
| `:git-diff-report` | `<提交>` | 與 git 中的版本逐詞比較，默認比 HEAD |
| `:ruby` |  | 編輯此處注音 |
| `:ruby-render` | `off｜basic｜full` | 注音顯示：源碼、着色、夾行；不帶參數顯示當前模式 |
| `:ruby-auto` |  | 按詞自動注音(選區或整個文件) |
| `:ruby-auto-rare` |  | 只注陸、臺、港常用字表都没有的字 |
| `:ruby-html` | `on｜off` | 識别 `<ruby>` |
| `:ruby-typst` | `on｜off` | 識别 `#ruby(…)` |
| `:ruby-markdown` | `on｜off` | 識别 `{這些\|zhèxiē}` |
| `:ruby-format` | `html｜typst｜markdown` | 把注音改寫成另一種寫法 |
| `:s/pat/rep/` |  | 替換：默認在選區内；`%s` 全文、`1,40s` 指定範圍；標誌 g i f c n t y j；分隔符可換 |
