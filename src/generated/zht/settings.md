<!-- Written by `ye --docgen`. Do not edit: change the editor and regenerate. -->

### 版面

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] layout` | `"horizontal"` | **排版方向** — 横排還是豎排 (`horizontal` 横排, `vertical` 豎排) |
| `[editor] vertical_keys` | `"visual"` | **豎排的 hjkl** — 豎排時 hjkl 依照行文邏輯還是視覺方向 (`logical` 行文邏輯：h l 跨字、j k 跨行, `visual` 視覺方向：j k 下上、h l 左右) |
| `[editor] zong_length` | `0` | **每縱字數** — 豎排時每縱幾個字。散文讀起來舒服的上限約 32 字 (8–64; 0 = 與窗口等高) |
| `[editor] zong_gap` | `0` | **縱間距** — 縱與縱之間空幾個半角格。每一縱都留，與有無内容無關 (0–4) |
| `[editor] pages_vertical` | `1` | **豎排分頁** — 豎排頁面横向分成幾段，每段從右往左排 (1–4) |
| `[editor] pages_horizontal` | `1` | **横排分頁** — 横排分成幾欄並排，文字從左欄接到右欄 (1–4) |
| `[editor] indent` | `0` | **首行縮進** — 段首空幾格，中文慣例爲 2 (0–8; 0 = 不縮進) |
| `[editor] measure` | `0` | **正文寬度** — 正文在此處換行，右側是頁邊距 (0–400; 0 = 與窗口等寬) |
| `[editor] centre_measure` | `true` | **正文居中** — 定了正文寬度時，正文和行號立在窗口中間，左右邊距一樣寬；關掉就靠左 |
| `[editor] scrollbar` | `true` | **滚動條** — 每個窗口和預覽的右邊留一格，用一段底色標出這一頁在文件裏的位置；整個文件放得下時那一格空着。關掉就把那一格還給正文 |
| `[editor] heading_path` | `false` | **標題路徑** — 每個 Markdown、Typst 窗口頂上留一行，從最外一級起寫出光標所在的各級標題；點其中一級就跳到那個標題。預覽、禪模式和代碼文件没有這一行 |
| `[editor] hard_wrap` | `0` | **硬換行寬度** — :hard-wrap 不帶數字時用的寬度；改的是文件裏的換行，不是顯示 (1–400; 0 = 未設置) |
| `[editor] rulers` | `[]` | **列標尺** — 在這幾列各鋪一道底紋，如 80 100 (1–400) |
| `[editor] tint_past` | `0` | **超出變色** — 只作提示：超出此列的部分換底色，不換行 (0–400; 0 = 不變色) |
| `[editor] soft_wrap` | `true` | **自動換行** — 横排時長行自動換行；關閉則超出右邊界 |
| `[editor] hanging_punctuation` | `false` | **標點旁置** — 。，、？！：；「」 懸掛在頁邊，不佔正文的格 |
| `[editor] margin` | `"dense"` | **夾行** — 何時顯示夾行(注音、着重號、平仄等) (`never` 從不, `dense` 擠的時候, `loose` 松的時候, `always` 總是) |
| `[editor] tatechuyoko` | `0` | **縱中横** — 豎排時一格内横排幾個半角字符，年份、頁碼就不會一位佔一行 (2–8; 0 = 關) |
| `[editor] paper_ticks` | `0` | **稿紙刻度** — 豎排時每隔幾個字在頁邊畫一個淡刻度，像稿紙一樣 (0–64; 0 = 關) |
| `[editor] ambiguous_width` | `"auto"` | **歧義寬度** — 東亞歧義寬度字符佔一格還是兩格。顯示錯位時改這裏 (`auto` 問終端, `wide` 兩格, `narrow` 一格) |

### 標記

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] line_numbers` | `"absolute"` | **行號** — 左側顯示行號。相對行號顯示與光標相隔幾行，方便跳行 (`absolute` 絶對, `relative` 相對, `none` 不畫) |
| `[editor] line_number_fill` | `false` | **行號底色** — 行號欄鋪滿淡底色，而不是隻顯示數字 |
| `[editor] diff_gutter` | `true` | **改動條** — 在行號旁用底色標出與 git 不同的行(不在 git 中則對比已保存的文件) |
| `[editor] diff_fold` | `false` | **對照時摺疊未改動的行** — 左右對照時，把未改動的長段各折成一行，只留改動前後各三行(:diff-fold) |
| `[editor] end_of_line_diagnostics` | `"off"` | **行末診斷** — 在行末顯示語言服務器的診斷：關閉、基本(錯誤和警告)或完整(所有級别) (`off` 關閉, `basic` 基本：錯誤和警告, `full` 完整：所有級别(錯誤、警告、説明、建議)) |
| `[editor] yank_flash` | `false` | **複製高亮** — 複製後，被複制的範圍閃一下 |
| `[editor] selection_highlight` | `false` | **選區高亮** — 有選區時，屏幕上同樣的文字都標出淡底色；多個選區時按主選區 |
| `[editor] selection_highlight_case` | `"respect"` | **選區高亮的大小寫** — 選區高亮比較拉丁字母時是否區分大小寫 (`respect` 區分, `ignore` 不區分, `by_place` 代碼裏區分，正文和註釋裏不區分) |
| `[editor] selection_highlight_glyphs` | `false` | **選區高亮匹配繁簡** — 選區高亮把繁體字和簡體字當作同一個字（選「書」也標出「书」），與搜索面板的開關無關 |
| `[editor] indent_guides` | `false` | **縮進參考線** — 在代碼行首每級縮進畫一條豎線，同 helix；僅用於代碼文件 |
| `[editor] indent_guides_character` | `"│"` | **參考線字符** — 畫參考線用的字符，要佔一格 |
| `[editor] indent_guides_skip_levels` | `0` | **跳過外層** — 最外幾級縮進不畫參考線 (0–8) |
| `[editor] indent_guides_scope` | `true` | **突出當前塊** — 光標所在塊的參考線加深 |
| `[editor] word_level` | `"balanced"` | **分詞鬆緊** — 把幾個字合成一個詞的傾向。嚴格：只認没有爭議的；寬鬆：詞典裏有就算 (`strict` 嚴格, `balanced` 適中, `full` 寬鬆) |
| `[editor] word_mark` | `"color"` | **分詞標記** — 分詞標記的顯示方式 (`off` 不畫, `color` 不同顔色, `ink` 不同明度, `tint` 不同底色, `line` 下劃線) |
| `[editor] code_highlight` | `true` | **代碼高亮** — 代碼塊按其語言高亮；關閉則整塊爲紫色 |
| `[editor] show_line_breaks` | `false` | **顯示換行符** — 在每個以換行結束的行尾畫一個淡色 ␊，開着自動折行時能分清真換行和折出來的行 |
| `[editor] show_ruby` | `false` | **顯示注音** — 在字旁顯示注音。默認關閉，按文件原樣顯示 |
| `[editor] indent_hint` | `"none"` | **段首記號** — 豎排時在段首畫記號，便於在長文中找到分段 (`none` 不畫, `symbol` 畫符號, `color` 換顔色) |
| `[editor] indent_symbol` | `"↵"` | **段首符號** — 段首記號用的字符，僅在段首記號爲「畫符號」時生效 |
| `[editor] table_rules` | `"line dash"` | **表格豎線** — 表格豎線的樣式 (`line dash` 實線加虚線, `line` 實線, `line double` 實線加雙線, `color` 用顔色區分, `off` 不畫) |
| `[editor] table_cell` | `"wash"` | **當前格** — 表格與設置頁裏光標所在那一格：淡底加兩條金線，或整格金底 (`wash` 淡底金線, `fill` 金底) |
| `[editor] table_row_lines` | `0` | **行高上限** — 表格窗口視圖裏一行最多佔幾行，超出的截掉、末行以 … 結尾；光標所在那一行照常整行展開 (1–99; 0 = 不設上限) |
| `[editor] unicode_alarm` | `true` | **可疑字符** — 零寬字符、雙向控制符後面那一格和非普通空格鋪上琥珀底色 |
| `[editor] whitespace` | `"off"` | **空白字符標記** — 在空格和製表符的格子裏畫一個淡色記號；“邊界”不標詞與詞之間的單個空格 (`off` 關閉, `boundary` 邊界：行首行尾、製表符、連着的空格, `selection` 選區内, `trailing` 行尾, `all` 全部) |
| `[editor] whitespace_space_character` | `"⋅"` | **空格記號** — 標空格用的字符，要佔一格 |
| `[editor] whitespace_tab_character` | `"⇥"` | **製表符記號** — 標製表符用的字符，畫在它的第一格，要佔一格 |
| `[editor] maths_preview` | `true` | **公式預覽** — 光標在公式中時，在下方浮窗顯示排版結果；需要 Ghostty 或 kitty，Typst 公式還需要 typst 命令 |
| `[editor] maths_in_place` | `true` | **公式原位顯示** — :render full 時，獨佔幾行的行間公式在原處顯示排版結果，光標進入時顯示源碼；需要 Ghostty 或 kitty |
| `[editor] heading_folds` | `true` | **按標題摺疊** — 開：Markdown 和 Typst 每個標題下的一節可以摺疊，初始全部展開。關：同 vim，只有 zf 建的摺疊。 |

### 預覽

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] preview_fit` | `"width"` | **頁面窗口大小** — 頁面窗口中頁面的大小：頁寬適應窗口並隨光標滚動，或整頁放進窗口 (`width` 頁寬, `page` 整頁) |
| `[editor] preview_theme` | `false` | **頁面窗口用主題配色** — 預覽頁面的紙用背景色、黑字用文字色，深色主題下也一樣；關閉則按印刷原樣 |
| `[editor] preview_vertical` | `true` | **預覽跟着豎排** — 文字窗口豎排時，Markdown 預覽也從右往左豎排，拉丁字母和數字按導出的設置 |
| `[editor] preview_font_family` | `""` | **預覽字體** — Markdown 預覽與 :export-as-preview 用的字體，寫法同導出字體；留空則跟着導出字體 |

### 界面

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] language` | `"auto"` | **界面語言** — 編輯器界面顯示語言 (`auto` 跟隨系統, `zht` 繁體, `zhs` 簡體, `en` English) |
| `[editor] scrolloff` | `5` | **光標邊距** — 光標與邊緣之間至少保留幾行(豎排爲幾縱) (0–20) |
| `[editor] wheel_step` | `3` | **滚輪步長** — 滚輪每格滚動的行數，1 即終端默認 (1–10) |
| `[editor] mouse` | `true` | **鼠標** — 開：點擊、拖選、滚輪歸 yumete。關：鼠標留給終端，可直接用終端自己的選擇 |
| `[editor] picker_browse` | `false` | **選擇器按鍵瀏覽** — 開：選擇器停在列表上，j k 移動，/ 打開篩選行，h l 進出文件夾，Esc 或 q 關閉。關：一打字就篩選列表 |
| `[editor] mouse_hover` | `true` | **鼠標懸停** — 指針停在狀態欄、被截斷的邊欄行、診斷標記或滚動條標記上，浮出那一格放不下的信息；不浮在正文上 |
| `[editor] mouse_hover_text` | `false` | **正文懸停** — 指針停在正文的一個詞上，浮出 空格 k 在那裏會顯示的内容；需同時打開鼠標與鼠標懸停 |
| `[editor] mouse_hover_delay` | `500` | **懸停延遲** — 指針停住多少毫秒後浮出 (0–5000) |
| `[editor] tabs` | `"auto"` | **標籤欄** — 頂部列出已打開文件的横條 (`auto` 兩個及以上時顯示, `always` 總是顯示, `never` 不顯示) |
| `[editor] icons` | `"none"` | **文件圖標** — 在選擇器、側欄和標籤欄的文件名前標出文件類型 (`none` 不顯示, `ascii` 兩個字母, `nerd` Nerd 字體圖標) |
| `[editor] command_line` | `true` | **命令行** — 狀態欄下方加一行，用於輸入命令、顯示消息和按鍵提示 |
| `[editor] status_count` | `"text"` | **狀態欄字數** — 在狀態欄顯示全文字數，有選區時也顯示選區字數 (`text` 文本文件, `all` 所有文件, `off` 關) |
| `[editor] inactive_status` | `"line"` | **非焦點窗口的狀態欄** — 没有焦點的窗口：整條變淡的狀態欄，或一條只寫文件名的細線 (`line` 變淡的整條, `rule` 細線) |
| `[editor] hud` | `"full"` | **光標提示** — 光標旁顯示已輸入的按鍵。關：只在狀態行右端顯示；膠囊：在空白處，不遮擋文字；面板：固定在光標下方，會遮擋正文。:view-hud 只改本次 (`off` 關, `basic` 膠囊, `full` 面板) |
| `[editor] key_menu_delay` | `500` | **按鍵菜單等待** — 按下空格、g、z 等組鍵後，等多少毫秒再顯示列出後續按鍵的菜單。打得快就看不到，停下來纔出現；出現過一次，同一串的下一級立即出現 (0–5000; 0 = 立即; -1 = 不顯示) |
| `[editor] char_info` | `true` | **字符信息** — 在狀態欄右端顯示光標處字符的 Unicode 碼位 |
| `[editor] signature` | `true` | **右下角署名** — 命令行爲空時，右端淡色顯示 yumete |
| `[editor] sidebar_buttons` | `true` | **側欄開關** — 標籤欄兩端各有一個色塊，點擊可開關該側的側欄 |
| `[panel] rounded` | `true` | **面板圓角** — 面板的四個角是圓的還是方的 |

### 配色

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[theme] name` | `"ink"` | **主題** — 用哪一套主題。内置十個，寫名字即可(「墨香」與 moxiang 相同) (`ink` 墨香：黑、白金、金、紅四色墨，其餘色階自動推算, `one-dark` One Dark：VS Code 中最常見的配色，只有深色, `github` GitHub：GitHub 網站與 VS Code 中的配色，深淺都有, `monokai` Monokai：Sublime Text 的經典配色，只有深色, `dracula` Dracula：紫調的暗色配色，只有深色, `tokyo-night` Tokyo Night：柔和的藍紫調，深淺都有, `catppuccin` Catppuccin：粉彩色，深色 Mocha，淺色 Latte, `gruvbox` Gruvbox：暖棕底的復古配色，深淺都有, `bw` 黑白：只用黑、白、灰，以輕重區分, `morandi` 莫蘭迪：灰調的柔和配色，深淺都有) |
| `[theme] mode` | `"auto"` | **深色/淺色** — 用深色還是淺色主題；「問終端」按終端背景色決定 (`auto` 問終端, `dark` 深色, `light` 淺色) |
| `[theme] ground` | `"paint"` | **背景** — 背景由編輯器繪製，還是使用終端背景(終端設爲透明時選後者) (`paint` 編輯器繪製, `terminal` 終端背景) |
| `[theme] status_bar` | `"sunken"` | **狀態欄底色** — 底部兩行呈凹陷還是凸起 (`sunken` 凹陷, `raised` 凸起) |
| `[theme] fill` | `false` | **代碼底色** — 代碼塊和引用是否加淡底色 |
| `[theme] inactive` | `100` | **非活動窗口淡化** — 非活動窗口的不透明度(百分比)：100 即不變淡，同 vim 和 helix (50–100) |
| `[theme] focus` | `50` | **焦點模式淡化** — 焦點模式下其他段落的不透明度(百分比) (10–100) |

### 輸入法

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[ime] scheme` | `"pinyin"` | **輸入方案** — 用哪套輸入方案。拼音、靈明、星陳爲内置，其他方案需安裝 (`lingming` 靈明, `xingchen` 星陳, `qingyun` 卿雲, `riyue` 日月, `pinyin` 宇浩拼音) |
| `[ime] commit` | `"default"` | **上屏方式** — 編碼打完後何時上屏：等下一鍵、只剩一個候選時，或整句 (`default` 方案默認, `delayed` 延遲(頂字), `unique` 唯一, `fluency` 整句) |
| `[ime] charset` | `"all"` | **字集過濾** — 候選中只保留哪個字集的漢字 (`all` 全部漢字, `common` 僅常用漢字, `tonggui` 僅簡化漢字, `harmonic` 僅傳統漢字) |
| `[ime] charset_sort` | `"common"` | **字集排序** — 哪個字集的字在候選中靠前，對整句方案無效 (`original` 原始順序, `common` 常用字優先, `tonggui` 簡化字優先, `harmonic` 傳統字優先) |
| `[ime] single_char` | `"both"` | **單字派（逐字）** — 延遲上屏與唯一上屏時，候選中出不出詞 (`both` 字詞同出, `primary` 主單副詞, `strict` 嚴格單字) |
| `[ime] sentence_single_char` | `"strict"` | **單字派（整句）** — 整句上屏時，候選中出不出詞 (`both` 字詞同出, `primary` 主單副詞, `strict` 嚴格單字) |
| `[ime] start` | `false` | **啓動時打開輸入法** — 默認關閉：要打中文時用 :yume 或 空格 z z 打開。開：啓動就是中文，適合主要寫中文的人。 |
| `[ime] learn` | `false` | **記住在 yumete 裏學到的** — 默認關閉：只讀宇夢 App 的詞庫、調頻、固頂，學到的不寫盤。打開後另存一份在 yumete 自己的文件夾，不碰 App 的文件；:yume-words 查看和删除 |
| `[ime] system` | `"auto"` | **Normal 模式下讓開系統宇夢輸入法** — Normal 模式下請系統宇夢輸入法讓開，以免按鍵被它攔截 (`auto` 自動, `keep` 不處理) |
| `[ime] others` | `"off"` | **Normal 模式下讓開其他輸入法** — Normal 模式下把鼠須管、搜狗等切到英文；macOS 上切回時約三次失敗一次 (`off` 不動, `aside` 切到英文, `aside-and-back` 切到英文再切回) |
| `[panel] display` | `"box"` | **候選位置** — 打字時候選顯示在哪：光標旁的候選框、窗口底行，還是光標下一行 (`box` 候選框, `bottom` 底行, `inline` 光標下一行) |
| `[panel] inline_preedit` | `"off"` | **未上屏内容** — 未上屏的内容顯示在候選欄裏還是正文裏；在正文裏時顯示編碼還是首選 (`off` 候選欄裏, `composition` 正文裏寫編碼, `preview` 正文裏寫首選) |
| `[panel] page_size` | `6` | **每頁候選數** — 候選框每頁顯示幾個候選 (1–9) |
| `[panel] markers` | `"１２３４５６７８９"` | **候選序號** — 候選前九個序號用什麽字符 |
| `[ime] annotation` | `"off"` | **候選註解** — 候選旁顯示的註解：關閉或某個註解模式；打字時按 / 切換 (`off` 關, `multi` 多重, `double` 二重) |
| `[ime] annotation_modes` | `{}` | **註解模式** — 每個模式顯示哪些欄。新增模式請在配置中寫 [ime.annotation_modes.名字] |

### 編輯

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] word_completion` | `7` | **詞語補全** — 輸入幾個西文字母后列出已打開文件中出現過的詞，漢字爲一半(向上取整)。C-n 隨時列出 (0–20; 0 = 關) |
| `[editor] completion_page_size` | `6` | **補全每頁條數** — 單詞、代碼和終端命令的補全列表一次顯示幾條 (1–20) |
| `[editor] signature_help_docs` | `true` | **簽名提示帶説明** — 插入模式下函數簽名底下顯示正在填的參數的説明與函數説明的第一段；關掉只顯示簽名 |
| `[editor] auto_pairs` | `"basic"` | **自動配對** — 輸入左括號或引號時自動補上右半邊；再輸入右半邊會跳過。僅括號：() [] {}；基本：再加三種英文引號；完整：所有成對符號 (`off` 關, `minimal` 僅括號, `basic` 基本, `full` 完整) |
| `[editor] undo_steps` | `"insert"` | **撤銷步長** — 一次插入：一次 u 撤回整段輸入，同 vim、helix。一句：每到句末（。！？，或 . ! ? 後接空格、換行）分一步 (`insert` 一次插入, `sentence` 一句) |
| `[editor] indent_width` | `4` | **縮進寬度** — `>`/`<` 增減的列數，也是 Tab 輸入的空格數；文件自己看得出縮進單位時，用文件的 (1–16) |
| `[editor] tab_width` | `8` | **製表符寬度** — 製表符對齊到此數的倍數，碼表靠它對齊 (1–16) |
| `[editor] tab_inserts` | `"spaces"` | **Tab 插入内容** — 插入模式下按 Tab 插入的内容；Shift-Tab 插入另一種 (`spaces` 空格, `tab` 製表符) |
| `[editor] smart_case` | `true` | **智能大小寫** — 搜索詞全小寫時不區分大小寫，含大寫字母時區分 |
| `[editor] fuzzy_search` | `false` | **默認模糊搜索** — 搜索面板的「模糊」開關默認是否打開 |
| `[editor] block_comment_lines` | `true` | **塊註釋標記各佔一行** — 開：在 Markdown、Typst、HTML 中用 空格 C 註釋多行時，<!-- 和 --> 各佔一行。關：同 helix，標記放在首行開頭和末行結尾。 |
| `[ghost_text] on` | `false` | **續寫** — 插入模式停頓時，本地模型猜的下文以灰字顯示在光標後；Tab 接受 |
| `[ghost_text] server` | `"llama"` | **續寫服務** — 回答續寫的程序：llama.cpp 的 llama-server，或 Ollama (`llama` llama-server, `ollama` Ollama) |
| `[ghost_text] endpoint` | `"http://127.0.0.1:8080"` | **續寫模型地址** — 續寫服務（llama-server 或 Ollama）的地址，只認 http://主機:端口 |
| `[ghost_text] model` | `""` | **續寫模型名** — Ollama 裏的模型名，如 ollama list 所列；llama-server 不看這一項 |
| `[ghost_text] pause` | `500` | **續寫停頓** — 停下多少毫秒後問模型 (100–5000) |
| `[ghost_text] infill` | `false` | **續寫看後文** — 光標後的文字也發給模型，讓它填中間；要用爲填中間訓練過的模型 |

### 文件

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[editor] reload_auto` | `true` | **自動重載** — 文件被外部修改時自動重新加載 |
| `[editor] autosave` | `true` | **自動備份** — 未保存時在數據目録保留副本，崩潰後可恢復 |
| `[editor] session` | `false` | **恢復會話** — 不帶文件名啓動時：打開空白文檔，還是恢復上次的文件繼續寫，同 `ye -r`（`--resume`） |
| `[editor] remember` | `true` | **記住打開過的文件和位置** — 關閉後不再記録或讀取：各文件上次的位置、最近的文件和項目、上次的會話 |
| `[editor] history` | `true` | **保存時留下歷史版本** — 每次保存在書的 .yumete/history/ 裏留一份（書外的文件留在數據目録裏）：當天的全留，七天内每小時一份，六十天内每天一份，起了名字的一直留。--private 或不記住打開過的文件時不留 |
| `[editor] insert_final_newline` | `true` | **文末添加換行符** — 保存時在文末補上缺少的換行符，使用該文件自己的行尾(CRLF 文件補 CRLF)。空文件不補 |
| `[editor] modeline` | `true` | **讀 vim 的 modeline** — 文件首尾五行内的 vim: set ft=… ts=…: 可設置文件類型、縮進和硬換行寬度 |
| `[editor] editorconfig` | `true` | **讀 .editorconfig** — 文件所在及以上各文件夾的 .editorconfig 可設置縮進、硬換行寬度和文件末尾換行；新文件還取換行符和編碼 |

### 導出

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[export] vertical` | `false` | **豎排導出** — HTML 與 EPUB 豎排，從右往左；與編輯區是否豎排無關 |
| `[export] vertical_latin` | `"turn"` | **豎排導出的西文** — 豎排的 HTML 與 EPUB 裏，半角字母與數字怎麽排；不影響終端裏的豎排 (`turn` 一律轉向, `jlreq` 照 JLREQ 與 clreq) |
| `[export] hanging` | `false` | **導出標點懸掛** — 句讀落在行末時掛到版心外 |
| `[export] page` | `"a5"` | **導出紙張** — 打印用的紙：a4 a5 a6 b5 b6 letter 16開 32開 大32開，或 130x184 這樣的毫米數 |
| `[export] font_family` | `'-apple-system, BlinkMacSystemFont, "Segoe WPC", "Segoe UI", system-ui, "Ubuntu", "Droid Sans", sans-serif'` | **導出字體** — HTML 與 EPUB 導出要的字體，寫法同 VS Code 的 markdown.preview.fontFamily |
| `[export] ruby_html` | `true` | **導出 HTML 注音** — 稿子裏的 `<ruby>` 注音導出爲注音 |
| `[export] ruby_typst` | `true` | **導出 Typst 注音** — 稿子裏的 `#ruby` 注音導出爲注音 |
| `[export] ruby_markdown` | `true` | **導出 Markdown 注音** — Markdown 稿子裏的 `{這些\|zhèxiē}` 導出爲注音 |

### 鍵位

| 設置 | 默認值 | 作用 |
| --- | --- | --- |
| `[keys] preset` | `"helix"` | **鍵位** — 鍵位沿用 helix 還是 vim (`helix` helix, `vim` vim) |
| `[keys] flavor` | `"basic"` | **Yumete 鍵位風味** — 在 helix/vim 鍵位之上的改動。基本：看得見的改動，如菜單、新鍵；完整：再加上改變熟悉鍵行爲的幾項，如 `d` `c` 只删不剪，剪切用 `A-d` `A-c`。`[keys.normal]` 優先於它 (`off` 關閉, `basic` 基本, `full` 完整) |
| `[keys] flavor_items` | `{}` | **風味各項** — 逐項開關 Yumete 風味。按 Enter 或空格進入 |
| `[keys] inherit` | `true` | **側欄與命令行沿用我的改鍵** — [keys.normal] 裏單鍵綁定的命令，側欄也有時在側欄生效；[keys.insert] 同理用於命令行與選擇器。[keys.sidebar] 與 [keys.prompt] 優先於它 |
| `[editor] language_key` | `"C-\\"` | **中英切換鍵** — 在無法識别單獨 Shift 的終端上，用此鍵切換中文/ABC |
| `[editor] which_wrap` | `"b"` | **哪些鍵跨行** — 哪些鍵可以跨越行尾(vim 鍵位)。只能是 b h l < > ~ |

