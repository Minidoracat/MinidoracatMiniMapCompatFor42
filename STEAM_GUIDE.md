<!-- 指南網址：https://steamcommunity.com/sharedfiles/filedetails/?id=3817848780 -->
<!-- Steam 指南稿源（繁中）：MOD 的完整說明以本指南為準，簡介只放摘要；許願留在原說明串。格式與同步方式見 pz-family-docs/release.md「完整說明：Steam 指南」 -->
<!-- 標題：📖 小地圖 - MOD 相容包 完整說明：支援的 MOD、多人注意與常見問題 -->
<!-- 摘要：Minidoracat 小地圖 MOD 相容包的圖文說明：支援哪些第三方 MOD、狗、狼、貓與馬在地圖上的實際行為、Bandits 與 Project A-Life 的 NPC 換色、Dynamic Outposts 前哨站與 Random Airdrops 空投的地圖標記、多人注意事項、常見問題、原作者與素材邊界，以及支援新 MOD 的評估原則。 -->
=== 🚀 快速上手
[b]English version:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3817848926]MiniMap - MOD Compatibility Guide[/url]

MOD 本體（Steam Workshop）：
https://steamcommunity.com/sharedfiles/filedetails/?id=3765182411
[olist]
[*] [b]訂閱並啟用[/b]：[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3763913359]Minidoracat MiniMap[/url]（主 MOD）、本相容包，以及要支援的第三方 MOD。多人時伺服器三者都要啟用。
[*] [b]開啟動物圖標[/b]：在主 MOD 的動物圖標設定中開啟（預設是關閉的）。
[*] [b]個別開關[/b]：物種篩選會出現「狗（附近已載入）」「馬（附近已載入）」「狼（附近已載入）」「貓（附近已載入）」。
[*] [b]NPC 換色[/b]：開啟主 MOD 的「在小地圖顯示殭屍點位」（預設關），Bandits 與 Project A-Life 的 NPC 就會在殭屍點位裡用自己的顏色。
[*] [b]前哨站與空投[/b]：不用設定，啟用 Dynamic Outposts 或 Random Airdrops HF 後就會畫在小地圖。
[/olist]
[list]
[*] [b]遊戲版本[/b]：跟隨主 MOD（目前需 Build 42.21.0 以上）。
[*] [b]模式[/b]：單機與多人都能用（Random Airdrops HF 的多人要 1.2.0 以上）。
[/list]
=== 🧰 目前支援
[table]
[tr][th]第三方 MOD[/th][th]Mod ID[/th][th]地圖上的效果[/th][th]圖標或顏色[/th][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url][/td][td]CompanionDogs[/td][td]物種篩選加入 dog、wolf[/td][td]狗：原版爪印符號、本包彩色狗圖；狼：本包狼頭符號、彩色狼圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url][/td][td]CompanionCat[/td][td]物種篩選加入 cat（需 Companion Dogs 0.7.0+）[/td][td]本包貓符號、彩色貓圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url][/td][td]Horse[/td][td]物種篩選加入 horse[/td][td]本包馬頭符號、彩色馬圖[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url][/td][td]Bandits2[/td][td]殭屍點位裡的 NPC 換色[/td][td]預設天藍[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url][/td][td]ProjectALifeNPCs[/td][td]殭屍點位裡的 NPC 換色[/td][td]預設綠（只啟用它時是天藍）[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url][/td][td]claimableoutposts_dynamic_hordes[/td][td]看得到的前哨站與感染點畫在小地圖[/td][td]物資類型圖示，米色／綠／紅底；感染點紅框骷髏[/td][/tr]
[tr][td][url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url][/td][td]RandomAirdropsHF[/td][td]空投落點畫在小地圖與世界地圖[/td][td]本包黃框空投圖示[/td][/tr]
[/table]
[h3]沒裝對應 MOD 時[/h3]
[list]
[*] [b]安靜不作用[/b]：沒啟用其中某個 MOD 時，對應的部分不新增選項，也不產生錯誤。
[*] [b]只裝一個[/b]：也沒問題。
[/list]
[h3]原作者與素材邊界[/h3]
[list]
[*] [b]原作者[/b]：Companion Dogs、CD: Cats、[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod[/url]、Bandits、Project A-Life、Dynamic Outposts 與 Random Airdrops HF 分屬各自的原作者（團隊）。
[*] [b]必須搭配原始 MOD[/b]：本包不複製或重包第三方 MOD 的程式、模型、貼圖或音效。
[*] [b]自製素材[/b]：狗、馬、狼與貓的彩圖，馬頭、狼頭與貓符號，空投與感染點圖示都是本相容包自行製作的；前哨站圖示借用主 MOD 的資源點圖示。NPC 換色不用任何圖片。
[/list]
=== 🧰 Companion Dogs
{{img:01-symbol-zh.jpg}}
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3740052292]Companion Dogs [ALPHA][/url]（Mod ID：[b]CompanionDogs[/b]）
[list]
[*] [b]物種篩選[/b]：啟用後，「狗（附近已載入）」會出現在主 MOD 的動物物種篩選。
[*] [b]圖標[/b]：開啟主 MOD 的動物圖標後，附近已載入、屬於 [b]dog[/b] 群組的狗依你選的圖標風格顯示：符號風格用原版爪印，彩圖風格用本包自製的彩色狗圖。
[*] [b]本包加上的[/b]：主 MOD 原本就會用爪印顯示不認得的動物群組；本包加上確認過的「狗」名稱和獨立的篩選開關。
[*] [b]不接管 marker[/b]：Companion Dogs 自己的 active／passive companion marker 照常運作。
[*] [b]預設不多畫一層[/b]：主 MOD 的動物圖標預設關閉，所以預設不會多畫泛用狗圖標。
[*] [b]只想保留 Companion Dogs 的 marker[/b]：在主 MOD「動物圖標」物種篩選取消「狗」。
[*] [b]不隱藏整個群組[/b]：[b]dog[/b] 群組可能同時包含同伴狗與流浪狗，要不要顯示由你在篩選中決定。
[*] [b]狼[/b]：Companion Dogs 0.9.0 起有會攻擊玩家的狼（沙盒「Aggressive animals」開啟時狼群出現在森林）。附近已載入、屬於 [b]wolf[/b] 群組的狼會出現在獨立的「狼（附近已載入）」篩選項，符號風格用本包自製的狼頭符號，彩圖風格用本包自製的彩色狼圖；不想看可個別取消「狼」。Companion Dogs 舊版沒有狼時，篩選仍會多一格「狼」，但不會有東西。
[*] [b]貓（CD: Cats）[/b]：搭配 addon [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791294616]CD: Cats[/url]（Mod ID：[b]CompanionCat[/b]，需 Companion Dogs 0.7.0 以上；11 種毛色，流浪貓出現在住家、商店與寵物店，沙盒有 [b]CatSpawnMultiplier[/b]）時，附近已載入、屬於 [b]cat[/b] 群組的貓會出現在獨立的「貓（附近已載入）」篩選項，符號風格用本包自製的貓符號，彩圖風格用本包自製的彩色貓圖；不想看可個別取消「貓」。未啟用 CD: Cats 時不會出現這格，Companion Dogs 原本的爪印 marker 也照常運作。
[/list]
=== 🧰 Horse Mod
{{img:02-item-zh.jpg}}
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3661336777]Horse Mod [B42.14+/MP SOON][/url]（Mod ID：[b]Horse[/b]）
[list]
[*] [b]物種篩選[/b]：啟用後，「馬（附近已載入）」會出現在物種篩選。
[*] [b]圖標[/b]：附近已載入、屬於 [b]horse[/b] 群組的馬，符號風格用本包自製的馬頭符號，彩圖風格用本包自製的彩色馬圖。
[*] [b]只顯示附近[/b]：只顯示你這邊已載入的附近馬匹，不提供全地圖追蹤。
[*] [b]只負責顯示[/b]：不修改馬的生成、AI、裝備或騎乘。
[/list]
=== 🧰 Bandits 與 Project A-Life
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3268487204][B42] Bandits NPC[/url]（Mod ID：[b]Bandits2[/b]）、[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183]Project A-Life [ALIFE NPCS][/url]（Mod ID：[b]ProjectALifeNPCs[/b]）
[list]
[*] [b]原本的樣子[/b]：這兩個 MOD 的 NPC 在遊戲裡是殭屍，主 MOD 的殭屍點位本來就會把它們畫成和殭屍一樣的橘點。
[*] [b]本包加上的[/b]：告訴主 MOD 怎麼認出這兩個 MOD 的 NPC。認得的 NPC 改用該 MOD 的顏色，畫在殭屍點上面，小地圖和世界地圖都一樣。
[*] [b]要開的設定[/b]：主 MOD 的「在小地圖顯示殭屍點位」（預設關）。地圖顯示設定的「殭屍」分類有「NPC 用另一種顏色」（預設開），每個 NPC MOD 一列「點顏色」可以改顏色；那個分類的說明行會寫出目前認得哪些 NPC MOD。
[*] [b]範圍不變[/b]：顯示距離、上限、掃描間隔都和殭屍點相同，看得到的範圍不會變大。
[*] [b]需要主 MOD 新版[/b]：主 MOD 要是支援 NPC 換色的版本；太舊時 NPC 照殭屍色顯示，動物篩選的支援照常。
[*] [b]不做[/b]：Bandits 的據點、全地圖遊蕩隊、敵友分色。本包不讀這兩個 MOD 的私有資料，也不呼叫它們的程式。
[/list]
=== 🧰 Dynamic Outposts
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3791152383]Dynamic Outposts[/url]（Mod ID：[b]claimableoutposts_dynamic_hordes[/b]）
[list]
[*] [b]原本的樣子[/b]：前哨站與感染區只畫在世界地圖，小地圖上沒有。
[*] [b]本包加上的[/b]：照它自己的規則，把你看得到的前哨站畫在小地圖：走近發現過的、伺服器設定全部顯示時的全部，以及你有權限的已佔領前哨站。
[*] [b]圖示[/b]：依物資類型借用主 MOD 的資源點圖示；底色比照它的世界地圖，一般米色、已佔領綠、強盜佔據紅。作用中的感染點畫成紅框骷髏。
[*] [b]只畫小地圖[/b]：世界地圖維持 Dynamic Outposts 自己的圖示。它的選項「Show outpost map icons」關掉時，小地圖也不畫。
[*] [b]大小[/b]：跟主 MOD 的「標記大小（家、收藏、導航、搜尋）」設定。
[/list]
=== 🧰 Random Airdrops HF
[url=https://steamcommunity.com/sharedfiles/filedetails/?id=3789197845]Random Airdrops HF[/url]（Mod ID：[b]RandomAirdropsHF[/b]）
[list]
[*] [b]原本的樣子[/b]：無線電只報地名，落點要自己在地圖上標。
[*] [b]本包加上的[/b]：飛機投下空投後，落點在小地圖與世界地圖畫成黃框空投圖示，旁邊寫「空投」。
[*] [b]單機[/b]：空投被它移除後，標記跟著消失。讀檔前投下的空投，讀檔後不再畫，因為落點只在投下那一刻取得；它預設讀檔時會清掉舊空投，通常沒差。
[*] [b]多人[/b]：要 Random Airdrops HF 1.2.0 以上。伺服器移除空投時不會通知你，本包照它的沙盒「Airdrop Removal Time」（預設 24 小時）估算，投下後第「設定值＋1」個遊戲內整點標記消失；「Disable Despawn」開著時一直畫。到期時落點附近有玩家（那一帶還載入著），它會延到之後的整點才移除，標記可能比箱子先消失。
[*] [b]多人只畫在線時投下的[/b]：重新連線或伺服器重啟後，之前投下的空投不再畫。
[/list]
[h3]這兩個 MOD 怎麼支援[/h3]
[list]
[*] [b]讀它們的內部資料[/b]：這兩個 MOD 沒有給其他 MOD 用的介面，本包直接讀它們的內部資料；Random Airdrops 還要記下飛機投下的位置，多人時再讀它的沙盒設定算消失時間，它自己的動作照原樣進行。
[*] [b]它們更新時[/b]：本包每天自動比對這兩個 MOD 在 Steam 上的版本。對不上時本包不畫、只在遊戲紀錄檔留一行，不會讓遊戲出錯，我們再視情況跟著修。
[/list]
=== ⚠️ 多人注意
[list]
[*] [b]伺服器要啟用三者[/b]：主 MOD、第三方 MOD 與本相容包。
[*] [b]NPC 換色可由伺服器關閉[/b]：沙盒選項「允許 NPC 點位換色」（預設開）關閉時，所有玩家的 NPC 照殭屍色顯示。
[*] [b]Dynamic Outposts[/b]：多人可用，用的是伺服器送給你的前哨站資料。
[*] [b]Random Airdrops HF[/b]：1.2.0 起支援多人。只畫你在線時投下的空投，消失時間照它的「Airdrop Removal Time」估算。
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
[*] [b]沒有公開介面也能支援[/b]：本包可以讀它的內部資料，並每天自動比對上游版本；對不上時先不畫。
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
[*] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3809297109]全系列收藏[/url]
[/list]
[/list]
