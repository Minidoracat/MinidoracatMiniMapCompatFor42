# Changelog

## [42.23.0-0.7.1] - 2026-12-15

### 變更

- **支援 Project Zomboid 42.23.0**：這版起需要遊戲 42.23.0（主 MOD 的 42.23.0 版也一樣），還在 42.22.2 的玩家與伺服器請先更新遊戲。
  - 狗、狼、貓、馬的物種篩選，Bandits 與 Project A-Life 的 NPC 換色，前哨站與空投標記都照舊，不必改設定。
  - 本包不存任何資料，升級不用搬檔。

> 技術要點：`versionMin` 42.19.0 → 42.23.0：主 MOD 42.23.0-0.63.0 與它依賴的 UI 框架都要 42.23.0，本包經 `require=` 本來就跟著。42.22.2→42.23.0 反編譯比對本包呼叫的引擎 API（`getActivatedMods`、`getTexture`、`getText`、`getTimestampMs`、`getSpecificPlayer`、`getPlayer`、`isClient`、`GameTime.getWorldAgeHours`、`ModData.get`、`OnGameStart`）沒有改；`require=` 仍先載主 MOD（`loadModAndRequired` 只改成以解析後的 id 記載入序）。主 MOD 的 `registerAnimalGroup`／`registerNpcTag`／`registerMarkerProvider` 未改；本包沒有 `compat-4222` 舊引擎分支、也不讀寫檔案。

## [42.22.2-0.7.0] - 2026-12-05

### 新增

- **支援 CD: Cats 的貓**：啟用 Companion Dogs 的 addon「CD: Cats」時，動物物種篩選多一格「貓（附近已載入）」，可以單獨開關；符號風格用貓符號，彩圖風格用彩色貓圖。
  - 之前貓和不認得的動物一樣只畫成腳印，篩選清單裡也沒有它、關不掉。
  - 和狗、狼一樣，要先開主 MOD 的動物圖標，而且只顯示附近已載入的貓。CD: Cats 本身需要 Companion Dogs 0.7.0 以上。
  - 沒啟用 CD: Cats 時不新增選項；Companion Dogs 自己的爪印標記照常顯示。

> 技術要點：`registerAnimalGroup` 多登記 group `cat`（Mod ID `CompanionCat`），符號 `media/ui/MinidoracatMiniMapCompat/map_cat.png`、彩圖 `media/textures/Item_MinidoracatMiniMapCompat_Cat.png`，兩張都是本包自製。登記順序是狗、狼、貓、馬。

## [42.22.2-0.6.0] - 2026-12-01

### 新增

- **Random Airdrops HF 的空投標記支援多人**：Random Airdrops HF 1.2.0 起支援多人，本包跟著支援。你在線時投下的空投，落點在小地圖與世界地圖畫成黃框空投圖示並寫「空投」，和單機一樣；單機行為不變。
  - 伺服器移除空投時不會通知客戶端，所以標記照它的沙盒「Airdrop Removal Time」（預設 24 小時）估算，投下後第「設定值＋1」個遊戲內整點消失；「Disable Despawn」開著時一直顯示。
  - 你上線前投下的空投不會顯示，重新連線或伺服器重啟後也不再顯示之前的空投。
  - 到期時落點附近有玩家（那一帶還載入著），它會延到之後的整點才移除，標記可能比箱子先消失。

> 技術要點：多人客戶端（`isClient()`）照舊經包住的 `RandomAirdrops.FlyOver` 取得伺服器廣播的座標（Random Airdrops HF 1.2.0 改由 `sendServerCommand("RandomAirdropsHF", "FlyOver", …)` 通知客戶端），到期時間記成 `floor(getWorldAgeHours() + 0.05) + AirdropRemovalTimer + 1`；客戶端的 `SpawnedAirdrops` 沒人維護，多人時不讀。不新增伺服器端程式或網路指令。

## [42.22.2-0.5.0] - 2026-11-15

### 新增

- **支援 Companion Dogs 的狼**：Companion Dogs 0.9.0 加入會攻擊玩家的狼。啟用 Companion Dogs 時，動物物種篩選多一格「狼（附近已載入）」，可以單獨開關；符號風格用狼頭符號，彩圖風格用彩色狼圖。之前狼和不認得的動物一樣只畫成腳印，也關不掉。和狗一樣，要先開主 MOD 的動物圖標，而且只顯示附近已載入的狼。Companion Dogs 還沒更新到 0.9.0 時，篩選會多這一格但沒有狼可顯示。

### 變更

- **遊戲內 MOD 清單的封面換成實機畫面**：小地圖上有狗和馬的特寫，和 Workshop 頁面的封面一致。

> 技術要點：`registerAnimalGroup` 多登記 group `wolf`（Mod ID 仍是 `CompanionDogs`），符號 `media/ui/MinidoracatMiniMapCompat/map_wolf.png`、彩圖 `media/textures/Item_MinidoracatMiniMapCompat_Wolf.png`，兩張都是本包自製。登記順序是狗、狼、馬。

## [42.21.0-0.4.0] - 2026-11-08

### 新增

- **支援 Bandits 與 Project A-Life 的 NPC 換色**（玩家建議）：這兩個 MOD 的 NPC 在小地圖和世界地圖上原本和殭屍一樣是橘點，現在改用各自的顏色（預設 Bandits 天藍、Project A-Life 綠；只啟用其中一個時它是天藍），畫在殭屍點上面。要開主 MOD 的「在小地圖顯示殭屍點位」才看得到；顏色在地圖顯示設定的「殭屍」分類逐一調整。需要主 MOD 支援 NPC 換色的新版，請兩個 MOD 都更新後重開遊戲。主 MOD 太舊時 NPC 照殭屍色顯示，狗與馬的支援照常。沒啟用 Bandits 或 Project A-Life 時不會有任何變化。
- **支援 Dynamic Outposts 的前哨站與感染點**（玩家建議）：你在世界地圖上看得到的前哨站（走近發現過、伺服器設定全部顯示，或你有權限的已佔領前哨站）現在也畫在小地圖，圖示依物資類型，底色和它的世界地圖一樣（一般米色、已佔領綠、強盜佔據紅）；作用中的感染點畫成紅框骷髏。世界地圖照舊用 Dynamic Outposts 自己的圖示；它的選項「Show outpost map icons」關掉時，小地圖也不畫。單機與多人都可用。
- **支援 Random Airdrops HF 的空投**（玩家建議）：飛機投下空投後，落點在小地圖與世界地圖畫成黃框空投圖示並寫「空投」，空投被移除後標記跟著消失。只在單機有效（這個 MOD 本身不支援多人）；讀檔前投下的空投，讀檔後不再顯示。

> 技術要點：本包在檔案載入時向主 MOD 的 `registerNpcTag`（`npcApiVersion` 1 以上）登記兩個 tag，依序 `bandits`（變數 `Bandit`，Mod ID `Bandits2`）、`alife`（變數 `ALifeActor`，Mod ID `ProjectALifeNPCs`），只登記動畫變數名稱。前哨站與空投經主 MOD 的 `registerMarkerProvider`（`markerApiVersion` 1 以上）畫：Dynamic Outposts（Mod ID `claimableoutposts_dynamic_hordes`）照它自己的顯示規則讀它在客戶端的前哨站資料；Random Airdrops HF（Mod ID `RandomAirdropsHF`）在進入遊戲時包住 `RandomAirdrops.FlyOver` 記下落點，原函式照原樣呼叫。這兩個讀的是對方的內部資料，依賴的名稱登記在 GitHub repo 的 `upstream.json`，每天比對 Steam 上游，對不上時本包不畫、只在遊戲紀錄檔留一行。所有支援的 MOD 都是選用依賴，不在 `require=`。

## [42.21.0-0.3.2] - 2026-10-27

### 修正

- **遊戲內 MOD 清單看不到本 MOD 的封面圖**：從 0.2.1 起，MOD 清單裡本 MOD 的封面一直是空白，遊戲紀錄檔還會多出一條錯誤訊息。現在 MOD 清單會正常顯示封面，錯誤訊息也不會再出現。相容功能沒有受影響，更新後不用做任何設定。

## [42.21.0-0.3.1] - 2026-10-11

### 變更

- 主 MOD（小地圖）版本太舊、缺少相容包需要的功能時，寫進遊戲紀錄檔的提示訊息改為英文。功能沒有變動。

## [42.21.0-0.3.0] - 2026-10-09

### 新增

- **介面新增 8 種語言**：韓文、俄文、西班牙文、葡萄牙文、土耳其文、法文、波蘭文、德文。遊戲語言選這些語言時，本 MOD 的介面、選項與提示會跟著顯示該語言（西班牙文同時用於阿根廷、智利、墨西哥，葡萄牙文同時用於葡萄牙）。翻譯有問題請回報。更新後重開遊戲生效。

## [42.21.0-0.2.1] - 2026-09-29

### 變更

- 對應遊戲 42.21.0：已確認相容包在 42.21.0 正常運作，功能沒有變動。
- 說明文字的遊戲版本需求改為「跟隨主 MOD」（目前需 Build 42.21.0 以上）；本包自身的最低版本沒有提高，
  實際能玩的最低版本由主 MOD 決定。

## [42.19.0-0.2.0] - 2026-07-15

### 新增

- 支援 Horse Mod（Workshop `3661336777`）：將 `horse` 群組加入主 MOD 動物物種篩選。
- 加入自製的馬符號、彩色馬圖與彩色狗圖；不包含任何第三方 MOD 素材。
- 本機掛載與 no-steam 伺服器 `Mods=` 流程加入 `Horse`，卸載時可選擇連同兩個上游 MOD 一併移除。

## [42.19.0-0.1.0] - 2026-07-15

### 新增

- 建立獨立的第三方 MOD 相容包專案，必要依賴為 `MinidoracatMiniMapFor42`。
- 首個 adapter 支援 Companion Dogs [ALPHA]（Workshop `3740052292`）：啟用時將 `dog`
  群組加入主 MOD 動物物種篩選，並使用遊戲原版爪印圖標。
- 四語物種標籤（繁中、簡中、英文、日文）。
- 加入 Lua 回歸測試、本機 Workshop／mods 掛載工具，以及 no-steam 伺服器 `Mods=` 管理。
- 卸載工具可選擇一併移除 `CompanionDogs` 的 mods 連結與伺服器 ID，預設仍只移除相容包。
