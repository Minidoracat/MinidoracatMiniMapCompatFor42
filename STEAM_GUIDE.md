<!-- 指南網址：https://steamcommunity.com/sharedfiles/filedetails/?id=3817848780 -->
<!-- Steam 指南稿源（繁中）：MOD 的完整說明以本指南為準，簡介只放摘要；許願留在原說明串。格式與同步方式見 pz-family-docs/release.md「完整說明：Steam 指南」 -->
<!-- 標題：📖 小地圖 - MOD 相容包 完整說明：支援的 MOD、多人注意與常見問題 -->
<!-- 摘要：Minidoracat 小地圖 MOD 相容包的圖文說明：支援哪些第三方 MOD、狗、狼、貓與馬在地圖上的實際行為、Bandits 與 Project A-Life 的 NPC 換色、Dynamic Outposts 前哨站與 Random Airdrops 空投的地圖標記、多人注意事項、常見問題，以及支援新 MOD 的評估原則。 -->
=== 🚀 快速上手
[b]English version:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3817848926]MiniMap - MOD Compatibility Guide[/url]

MOD 本體（Steam Workshop）：
https://steamcommunity.com/sharedfiles/filedetails/?id=3765182411
[olist]
[*] [b]訂閱並啟用[/b]：[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3763913359]Minidoracat MiniMap[/url]（主 MOD）與它的前置 [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789836701]Minidoracat UI Library[/url]、本相容包，以及要顯示的第三方 MOD 和它的前置。多人時全部由伺服器啟用。
[*] [b]開啟動物圖標[/b]：小地圖的齒輪 →「地圖顯示設定」→「動物」→ 打開右上角的開關（預設是關閉的）。打開後只畫在小地圖；要世界地圖也看得到，在「野生動物」「畜養動物」那兩列再選「世界地圖」。
[*] [b]個別開關[/b]：同一頁的物種篩選會出現「狗（附近已載入）」「馬（附近已載入）」「狼（附近已載入）」「貓（附近已載入）」。
[*] [b]NPC 換色[/b]：同一個視窗 →「殭屍」→ 打開右上角的開關（預設關；ESC 選項裡叫「在小地圖顯示殭屍點位」）。
[*] [b]前哨站與空投[/b]：不用設定，啟用 Dynamic Outposts 或 Random Airdrops HF 後就會畫在小地圖，空投也畫在世界地圖。
[/olist]
{{img:01-animals-zh.jpg}}
[i]「動物」分類：右上角是開關，中間選物種，下面換圖標風格、顯示動物名稱。[/i]
[list]
[*] [b]遊戲版本[/b]：需 Build 42.23.0 以上（與主 MOD 相同）。
[*] [b]模式[/b]：單機與多人都能用（Random Airdrops HF 的多人要 1.2.0 以上）。
[/list]
=== 🧰 目前支援
[table]
[tr][th]第三方 MOD[/th][th]Mod ID[/th][th]地圖上的效果[/th][th]圖標或顏色[/th][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url][/td][td]CompanionDogs[/td][td]物種篩選加入 dog、wolf[/td][td]狗：爪印符號、彩色狗圖；狼：狼頭符號、彩色狼圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url][/td][td]CompanionCat[/td][td]物種篩選加入 cat（需 Companion Dogs 0.7.0+）[/td][td]貓符號、彩色貓圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url][/td][td]Horse[/td][td]物種篩選加入 horse[/td][td]馬頭符號、彩色馬圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url][/td][td]Bandits2[/td][td]殭屍點位裡的 NPC 換色[/td][td]預設天藍[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url][/td][td]ProjectALifeNPCs[/td][td]殭屍點位裡的 NPC 換色[/td][td]預設綠（只啟用它時是天藍）[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url][/td][td]claimableoutposts_dynamic_hordes[/td][td]看得到的前哨站與感染點畫在小地圖[/td][td]物資類型圖示，米色／綠／紅底；感染點紅框骷髏[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url][/td][td]RandomAirdropsHF[/td][td]空投落點畫在小地圖與世界地圖[/td][td]黃框空投圖示[/td][/tr]
[/table]
[h3]沒裝對應 MOD 時[/h3]
[list]
[*] [b]安靜不作用[/b]：沒啟用其中某個 MOD 時，對應的部分不新增選項，也不產生錯誤。
[*] [b]只想要其中一種[/b]：只裝那個 MOD 和它的前置就好，例如 CD: Cats 要先有 Companion Dogs。
[*] [b]必須搭配原始 MOD[/b]：本包不含這些 MOD 的內容，要另外訂閱。
[/list]
=== 🧰 Companion Dogs
{{img:dogs.gif}}
[i]狗在附近走動，小地圖上的爪印跟著移動。[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url]（Mod ID：[b]CompanionDogs[/b]）
[list]
[*] [b]篩選[/b]：「狗（附近已載入）」同時管同伴狗與流浪狗。
[*] [b]換成彩圖[/b]：「動物」分類 →「動物圖標風格」→「彩色物品圖」。
[*] [b]顯示名稱[/b]：同一頁打開「顯示動物名稱」。
[*] [b]不接管 marker[/b]：Companion Dogs 自己的 active／passive companion marker 照常運作。
[/list]
{{img:roam.gif}}
[i]彩色物品圖加上動物名稱：哪隻狗、哪匹馬在哪裡，一眼就看得出來。[/i]
[h3]狼[/h3]
[list]
[*] [b]需要[/b]：Companion Dogs 0.9.0 以上；沙盒「Aggressive animals」開啟時，狼群出現在森林，會攻擊玩家。
[*] [b]篩選[/b]：獨立的「狼（附近已載入）」，可個別取消。
[*] [b]舊版 Companion Dogs[/b]：沒有狼，篩選仍會多一格「狼」，但不會有東西。
[/list]
[h3]貓（CD: Cats）[/h3]
[list]
[*] [b]需要[/b]：addon [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url]（Mod ID：[b]CompanionCat[/b]）與 Companion Dogs 0.7.0 以上。
[*] [b]在哪裡[/b]：流浪貓出現在住家、商店與寵物店，有 11 種毛色；數量看沙盒 [b]CatSpawnMultiplier[/b]。
[*] [b]篩選[/b]：獨立的「貓（附近已載入）」，可個別取消；未啟用 CD: Cats 時不會出現這格。
[/list]
=== 🧰 Horse Mod
{{img:horses.gif}}
[i]馬在附近走動，小地圖上的馬頭跟著移動。[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url]（Mod ID：[b]Horse[/b]）
[list]
[*] [b]篩選[/b]：「馬（附近已載入）」；彩圖與名稱的開法和狗相同。
[*] [b]只顯示附近[/b]：只顯示你這邊已載入的附近馬匹，不提供全地圖追蹤。
[*] [b]只負責顯示[/b]：不修改馬的生成、AI、裝備或騎乘。
[/list]
=== 🧰 Bandits 與 Project A-Life
{{img:npc-colors.gif}}
[i]用測試 NPC 示範換色：原本全是橘點，開啟後兩組 NPC 變成天藍和綠色，殭屍還是橘點。[/i]
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url]（Mod ID：[b]Bandits2[/b]）、[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url]（Mod ID：[b]ProjectALifeNPCs[/b]）
[list]
[*] [b]要開的設定[/b]：「地圖顯示設定」→「殭屍」→ 打開右上角的開關（預設關）；同一頁的「NPC 用另一種顏色」預設是開的。
[*] [b]畫在哪裡[/b]：殭屍點上面。打開後只畫在小地圖；要世界地圖也看得到，在「顯示在」再選「世界地圖」。
[*] [b]改顏色[/b]：同一頁每個 NPC MOD 有一列「點顏色」；說明行會寫出目前認得哪些 NPC MOD。
[*] [b]範圍不變[/b]：顯示距離、上限、掃描間隔都和殭屍點相同，看得到的範圍不會變大。
[*] [b]需要主 MOD 新版[/b]：主 MOD 要是支援 NPC 換色的版本；太舊時 NPC 照殭屍色顯示，動物篩選的支援照常。
[*] [b]不做[/b]：Bandits 的據點、全地圖遊蕩隊、敵友分色。
[/list]
=== 🧰 Dynamic Outposts
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url]（Mod ID：[b]claimableoutposts_dynamic_hordes[/b]）
[list]
[*] [b]小地圖上會畫的[/b]：走近發現過的前哨站、伺服器設定全部顯示時的全部，以及你有權限的已佔領前哨站。
[*] [b]圖示[/b]：依物資類型。底色比照它的世界地圖，一般米色、已佔領綠、強盜佔據紅。作用中的感染點畫成紅框骷髏。
[*] [b]只畫小地圖[/b]：世界地圖維持 Dynamic Outposts 自己的圖示。它的選項「Show outpost map icons」關掉時，小地圖也不畫。
[*] [b]大小[/b]：跟主 MOD 的「標記大小（家、收藏、導航、搜尋）」設定。
[/list]
=== 🧰 Random Airdrops HF
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url]（Mod ID：[b]RandomAirdropsHF[/b]）
{{img:airdrop-zh.gif}}
[i]空投一投下，落點就出現在小地圖上。圖中是單機；多人要 Random Airdrops HF 1.2.0 以上。[/i]
[list]
[*] [b]標出落點[/b]：無線電只報地名；飛機投下空投後，小地圖與世界地圖都會標出落點。
[*] [b]單機[/b]：空投被移除後，標記跟著消失。讀檔前投下的空投，讀檔後不再畫；它預設讀檔時會清掉舊空投，通常沒差。
[*] [b]多人[/b]：要 Random Airdrops HF 1.2.0 以上，而且只畫你在線時投下的；重新連線或伺服器重啟後，之前投下的不再畫。
[*] [b]多人何時消失[/b]：照它的沙盒「Airdrop Removal Time」（預設 24 小時）估算，投下後第「設定值＋1」個遊戲內整點消失；「Disable Despawn」開著時一直畫。
[*] [b]標記可能比箱子先消失[/b]：到期時落點附近有玩家，箱子會延到之後的整點才移除。
[/list]
[h3]Dynamic Outposts 或 Random Airdrops HF 更新後[/h3]
[list]
[*] 我們每天自動檢查這兩個 MOD 有沒有更新。它們更新後，標記如果不見或位置不對，請回報。
[/list]
=== ⚠️ 多人注意
[list]
[*] [b]伺服器要全部啟用[/b]：主 MOD 與它的前置 UI Library、本相容包、第三方 MOD 和它的前置。
[*] [b]NPC 換色可由伺服器關閉[/b]：沙盒選項「允許 NPC 點位換色」（預設開）關閉時，NPC 和殭屍同色；開著戰術檢視的管理員不受限。
[*] [b]Dynamic Outposts[/b]：多人可用，用的是伺服器送給你的前哨站資料。
[*] [b]Random Airdrops HF[/b]：1.2.0 起支援多人，只畫你在線時投下的空投。
[*] [b]Horse Mod 的多人限制[/b]：相容包本身可用於多人，但 Horse Mod 目前在 Workshop 標示 [b]MP SOON[/b]，其說明也寫明騎乘尚未支援多人。
[*] [b]不繞過上游限制[/b]：本相容功能不會改變或繞過 Horse Mod 的多人限制。
[/list]
=== ❓ 常見問題
[h3]裝了相容包，地圖上卻沒看到狗、馬、狼或貓？[/h3]
[list]
[*] 先確認主 MOD 的動物圖標有開啟（預設關閉）。
[*] 確認物種篩選中「狗」「馬」「狼」「貓」沒有被取消。
[*] 狼要 Companion Dogs 0.9.0 以上，且沙盒「Aggressive animals」開啟才會出現在森林。
[*] 貓需要啟用 addon CD: Cats（且 Companion Dogs 0.7.0 以上）；流浪貓出現在住家、商店與寵物店。
[*] 只會顯示你附近已載入的動物。
[/list]
[h3]篩選裡沒有「狗」「馬」「狼」或「貓」選項？[/h3]
[list]
[*] 對應的第三方 MOD 沒有啟用。
[*] 多人時要由伺服器啟用。
[/list]
[h3]Bandits 或 Project A-Life 的 NPC 沒有換顏色？[/h3]
[list]
[*] 先確認主 MOD 的「在小地圖顯示殭屍點位」有開（預設關）。
[*] 打開地圖顯示設定的「殭屍」分類：說明行沒列出這個 MOD，就是本包或那個 MOD 沒啟用，或主 MOD 版本太舊。
[*] 確認「NPC 用另一種顏色」有勾；多人時也可能是伺服器關了「允許 NPC 點位換色」。
[/list]
[h3]只想用 Companion Dogs 自己的 marker？[/h3]
[list]
[*] 在主 MOD「動物圖標」物種篩選取消「狗」。
[*] Companion Dogs 的 marker 不受影響。
[/list]
[h3]Dynamic Outposts 的前哨站沒出現在小地圖？[/h3]
[list]
[*] 只畫你看得到的前哨站：世界地圖上沒有的，小地圖也不畫，先走近發現它。
[*] 確認 Dynamic Outposts 的選項「Show outpost map icons」有開。
[*] 遊戲紀錄檔有 [MinidoracatMiniMapCompat] 開頭的訊息時，可能是 Dynamic Outposts 更新後對不上，請回報。
[/list]
[h3]沒看到空投標記？[/h3]
[list]
[*] 要等飛機投下後才出現。
[*] 單機：讀檔前投下的空投，讀檔後不畫。
[*] 多人：Random Airdrops HF 要 1.2.0 以上；你上線前投下的空投不畫。
[/list]
=== 💬 想支援其他 MOD
想支援其他 MOD，請到原串照格式許願：[url=https://steamcommunity.com/workshop/filedetails/discussion/3765182411/586187095760055679/]相容包說明＆支援許願[/url]
[h3]評估原則[/h3]
[list]
[*] [b]原版資料優先[/b]：優先使用遊戲已同步、可安全辨識的原版物件資料。
[*] [b]不複製素材[/b]：不複製或重包第三方 MOD 的程式、模型、貼圖、音效。
[*] [b]只讀不改[/b]：只讀那個 MOD 的資料，不改它的資料，也不繞過它的權限與多人同步。
[*] [b]沒有公開介面也能支援[/b]：本包可以讀那個 MOD 的內部資料來畫標記。
[*] [b]優先度[/b]：同一 MOD 的需求越多，研究優先度越高，但不保證一定可行。
[/list]
=== 💬 回報方式
[list]
[*] [b][url=https://github.com/Minidoracat/MinidoracatMiniMapCompatFor42/issues]GitHub Issues[/url][/b]：Bug 回報請附上
[list]
[*] 啟用的 MOD 清單
[*] 單機或多人
[*] 重現步驟
[/list]
[*] [b][url=https://discord.gg/Gur2V67]Discord 社群[/url][/b]：交流
[*] [b]相關 MOD[/b]：
[list]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3763913359]Minidoracat MiniMap[/url]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789836701]Minidoracat UI Library[/url]
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3809297109]全系列收藏[/url]
[/list]
[/list]
