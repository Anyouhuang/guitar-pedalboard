# Guitar Pedalboard：電吉他綜合效果器

在瀏覽器裡就能用的電吉他綜合效果器，介面和訊號鏈仿 Line 6 POD HD500X。電腦、手機都能用，不需要安裝。

### ▶ 立即使用：**https://anyouhuang.github.io/guitar-pedalboard/**
### ⬇ Windows 版（獨立程式 + VST3 外掛）：[到 Releases 下載](https://github.com/Anyouhuang/guitar-pedalboard/releases/latest)

![網頁版畫面](images/web.png)

## 特色

- **HD500X 式訊號鏈**：8 個效果格 + 1 個 AMP / CAB 方塊，順序可以自由拖曳調整。
- **119 種效果**：Dynamics、Distortion、Modulation、Filter / Synth、Pitch、Preamp + EQ、Delay、Reverb、Wah、Volume / Pan。
- **木吉他模擬（Acoustic Sim）**：把電吉他變成接近木吉他的聲音，有 Standard、Jumbo、Enhanced、Piezo 四種。
- **AMP / CAB**：50 種音箱頭、22 種音箱、14 種麥克風；選音箱頭時會自動換成它通常搭配的音箱。
- **調音器**：常駐在畫面上方，點一下可以開 / 關。
- **6 段 EQ** 加即時頻譜，可以直接在圖上拖曳調整。
- **雜訊處理**：Hum 濾掉電源哼聲（50 / 60 Hz），Denoise 在不彈的時候壓低嘶聲。
- **TAP 拍速**：延遲時間可以跟著拍子走。
- **16 組 Preset**（兩排）：把整塊板子存成一組，點一下就整組切換，彈奏中也可以換；附 Clean、Crunch、Lead、Ambient、Acoustic 五組範例。
- **敬拜常用的音色**：Preset 第二排有六組（W. Clean、W. Delay、W. Edge、W. Drive、W. Lead、W. Swell），delay 跟著 TAP 的速度。
- **沒有吉他也能玩**：內建吉他樂句、載入自己的音檔、撥空弦、刷和弦。
- **設定會自動記住**：下次打開會回到上次的狀態。

## 快速開始

1. 打開 https://anyouhuang.github.io/guitar-pedalboard/ ，按畫面上方的 **POWER**。
2. **沒有吉他**：INPUT 選 **DEMO RIFF**，就會播放內建的吉他樂句，可以直接試各種效果。
3. **接吉他**：吉他接 USB 錄音介面，INPUT 選 **LIVE INPUT**，瀏覽器詢問時按「允許」使用麥克風。

> ⚠️ 接吉他時請戴耳機，不要用筆電內建麥克風加喇叭，否則會產生回授尖叫。

## 接吉他

- **需要錄音介面**（有 Hi-Z / Instrument 輸入的 USB 介面）。手機可以用 USB-C 錄音介面；iPhone 用 Lightning 或 USB-C 的介面。
- **瀏覽器**：新版的 Chrome、Edge、Safari、Firefox 都可以。
- **一定要用上面的 https 網址開**：瀏覽器只允許 HTTPS 網頁使用麥克風。
- **如果不小心按了「不允許」麥克風**：
  - iPhone Safari：網址列左邊「大小」→「網站設定」→「麥克風」→「允許」。
  - 電腦版 Chrome / Edge：網址列左邊的圖示 →「麥克風」→「允許」，然後重新整理頁面。
- **選擇裝置**：頁面下方「音訊狀態」底下有 **輸入裝置** 和 **輸出裝置** 兩個選單。輸入裝置選吉他接的那個錄音介面；輸出裝置選聲音要從哪裡出來（耳機孔、錄音介面）。
  - 瀏覽器要先得到麥克風權限才會列出裝置的名稱：按旁邊的「列出裝置」並選擇允許，或直接選 LIVE INPUT。
  - 播放中切換會馬上換過去；選擇會記住；裝置拔掉時會自動改回系統預設。
  - **輸出裝置目前要 Chrome 或 Edge 才能選**；不支援的瀏覽器會把這個選單停用，聲音從系統目前的輸出裝置出來。
  - 只有 ASIO 驅動、Windows 音效設定裡看不到的介面，瀏覽器也看不到。
- **延遲**：頁面最下方的「音訊狀態」會顯示瀏覽器回報的輸出、輸入延遲。**延遲模式**預設是「低延遲」（向瀏覽器要求裝置最小的緩衝）；聲音斷斷續續時改成「穩定」。
- **請用有線耳機**：藍牙耳機會多 100 ms 以上，無法即時彈奏。
- 瀏覽器在 Windows 上只能和其他程式共用音效裝置，延遲有下限；要更低的延遲請用下面的 Windows 版。
- **iPhone / iPad**：側邊的靜音開關會把網頁聲音關掉，請先打開。
- **斷音**：效果開得很多時，較舊的手機可能會斷音，請減少同時開啟的效果。

## 操作方式

| 操作 | 方法 |
|---|---|
| 編輯效果 | 點一下訊號鏈上的方塊，下方會出現它的旋鈕，可以換「效果類型」和「型號」 |
| 開 / 關效果 | 點兩下方塊，或按編輯區右邊的腳踏開關 |
| 換位置 | 用滑鼠拖曳方塊，或按 `‹ MOVE` / `MOVE ›`（手機用按鈕） |
| 放入效果 | 空的格子選一個「效果類型」；`CLEAR` 清空 |
| 旋鈕 | 上下拖曳調整，按住 Shift 微調；點兩下回到預設值；點一下後也可以用滑鼠滾輪或方向鍵 |
| EQ | 拖曳圖上的彩色圓點（左右 = 頻率、上下 = 增益），游標在圓點上時滾輪調 Q，點兩下圓點重設，`FLAT` 全部歸零 |
| TAP | 跟著拍子在 TAP 上點 3–4 下；延遲的 Note 選了音符值（例如 1/4、1/8.）後，延遲時間會跟著這個速度 |
| 調音器 | 點一下開 / 關 |
| Preset（INPUT 下面兩排） | 點一組就整塊板子換過去；`SAVE` 存進目前這一組，`SAVE AS` 再點另一格存到別組，點空的格子（+）直接存進去，`RENAME` 改名字 |
| NOISE（EQ 左下） | Hum 選 60 Hz（台灣、美洲）或 50 Hz（歐洲、中國）；Denoise 往右拉越強，30–50% 通常就夠 |

### Preset

- 一組包含 8 個效果格、AMP / CAB、排列順序和 EQ；INPUT / MASTER 音量、MUTE、調音器、Hum / Denoise 不會跟著變。
- TAP 速度是整台通用的：切換 Preset 時速度不變。
- 改過但還沒存的那一組會變成黃色並出現 `*`；這時切到別組，改動不會保留。再點一次目前這一組可以回到儲存時的設定。
- 第 1 組是你原本的設定，第 2–6 組是一般的範例，第二排的第 9–14 組是敬拜常用的音色，其餘是空的。之前存過 Preset 的人，原本的 8 組留在第一排不變，敬拜那六組會出現在新的第二排。
- 網頁版的 Preset 存在瀏覽器裡（換瀏覽器或清除網站資料就會不見）；Windows 版存在程式設定或 DAW 專案裡。兩邊不會同步。

### 敬拜常用的音色（Preset 第二排）

| Preset | 用在 | 訊號順序 |
|---|---|---|
| **W. Clean** | 主歌、安靜的段落 | Red Comp → Tube Drive（關著）→ Class A-30 TB 乾淨 → Tape Echo 附點八分（淡）→ Hall |
| **W. Delay** | 附點八分的節奏型（單音、分解和弦） | Red Comp → Class A-30 TB → Digital Delay 附點八分（Mix 45%）→ Plate |
| **W. Edge** | 一般節奏：音箱剛開始破（edge of breakup），彈輕是乾淨的、彈重有顆粒 | Red Comp（關著）→ Tube Drive（關著）→ Divide 9/15 → Analog W/Mod 附點八分 → Hall |
| **W. Drive** | 副歌、橋段的破音節奏 | Noise Gate → Tube Drive → Screamer（關著）→ Class A-30 TB → Digital Delay 四分音符（淡）→ Hall |
| **W. Lead** | 主奏、間奏的旋律 | Noise Gate → Tube Drive → Screamer → Divide 9/15 → Stereo Delay（左附點八分、右四分音符）→ Hall |
| **W. Swell** | 鋪底、前奏、禱告時的 pad | Red Comp → Class A-30 TB → Auto-Volume Echo（每個音淡入）→ Analog Chorus → Octo（帶高八度的殘響）；EQ 的 Low Cut 100 Hz |

- **先按 TAP**：這幾組的 delay 都設成音符值，時間跟著 TAP 的速度（TAP 是整台通用的，不存在 Preset 裡）。換歌時跟著拍子在 TAP 上點 3–4 下。
- **關著的破音是預備用的**：W. Clean、W. Edge 裡的 Tube Drive，W. Drive 裡的 Screamer 都已經調好但關著，需要再推一點時點兩下（或踩開關）打開就好。
- **W. Swell**：彈下去之後聲音會慢慢浮出來。Auto-Volume Echo 的 Swell 旋鈕是淡入的時間，音跟音之間要有一點空隙才會重新淡入。
- 六組的音量都調在和其他範例差不多的範圍（W. Clean、W. Swell 最小，W. Lead 最大，相差不到 4 dB）。
- 這些是用本程式現有的音箱和效果器調出來的近似音色，不是從任何網站、錄音或商品匯入的。

### 木吉他的聲音（Acoustic Sim）

最快的方法是點 Preset 的 **Acoustic**。自己加的話：空的格子「效果類型」選 Preamp+EQ，型號選 Acoustic Sim。

- **Type**：Standard（一般木吉他）、Jumbo（琴身大、低頻多）、Enhanced（撥弦更亮更突出）、Piezo（像木吉他直接插線）。
- **Body** 是琴身共鳴的份量，**Top** 是弦的亮度。
- 請把 AMP / CAB 方塊關掉：吉他音箱會把高頻濾掉，就不像木吉他了。通常用琴頸拾音器、音色旋鈕全開會比較像。
- 這是近似的模擬，不會和真的木吉他完全一樣。

### 沒有吉他時的測試聲音

| 按鈕 | 作用 |
|---|---|
| **DEMO RIFF** | 循環播放內建的吉他樂句（約 11 秒） |
| **AUDIO FILE / LOAD FILE…** | 循環播放你載入的音檔（WAV、MP3、FLAC、OGG、M4A、AIFF），建議用沒有效果的吉他 DI 乾聲 |
| **STOP / PLAY** | 停止 / 從頭播放 |
| **PLUCK E A D G B e** | 撥一根標準音高的空弦，可以試調音器 |
| **CHORD** | C、D、E、F、G、A、Am、Dm、Em 九個基本和弦 |
| **Arpeggio / Strum loop / Single** | 和弦的彈法：持續的分散和弦（八分音符）、每一拍往下刷一次、只刷一次；BPM 可以輸入 40–240 |

選 **LIVE INPUT** 時，INPUT 列只留下來源按鈕，PLUCK 和 CHORD 會收起來；選 DEMO RIFF 或 AUDIO FILE 就會再出現。

## 效果清單

| 類別 | 型號 |
|---|---|
| Dynamics (9) | Noise Gate、Hard Gate、Tube Comp、Red Comp、Blue Comp、Blue Comp Treb、Vetta Comp、Vetta Juice、Boost Comp |
| Distortion (15) | Tube Drive、Screamer、Overdrive、Classic Dist、Heavy Dist、Color Drive、Buzz Saw、Facial Fuzz、Jumbo Fuzz、Fuzz Pi、Jet Fuzz、Line 6 Drive、Line 6 Distortion、Sub Octave Fuzz、Octave Fuzz |
| Modulation (26) | Chorus、Flanger、Classic Phaser、Tremolo、Pattern Tremolo、Panner、Bias Tremolo、Opto Tremolo、Script Phase、Panned Phaser、Barberpole Phaser、Dual Phaser、U-Vibe、Phaser、Pitch Vibrato、Dimension、Analog Chorus、Tri Chorus、Analog Flanger、Jet Flanger、AC Flanger、80A Flanger、Frequency Shifter、Ring Modulator、Rotary Drum、Rotary Drm/Hrn |
| Filter / Synth (16) | Voice Box、V-Tron、Q Filter、Seeker、Obi Wah、Tron Up、Tron Down、Throbber、Slow Filter、Spin Cycle、Comet Trails、Octisynth、Synth O Matic、Attack Synth、Synth String、Growler |
| Pitch (3) | Bass Octaver、Pitch Glide、Smart Harmony |
| Preamp + EQ (7) | Graphic EQ、Parametric EQ、Studio EQ、4 Band Shift EQ、Mid Focus EQ、Vintage Pre、Acoustic Sim（木吉他模擬，另外加的，不在 HD500X 清單裡） |
| Delay (20) | Analog Delay、Ping Pong、Dynamic Dly、Stereo Delay、Digital Delay、Dig Dly W/Mod、Reverse、Lo Res Delay、Tube Echo、Tube Echo Dry、Tape Echo、Tape Echo Dry、Sweep Echo、Sweep Echo Dry、Echo Platter、Echo Platter Dry、Analog W/Mod、Analog Echo、Auto-Volume Echo、Multi-Head |
| Reverb (13) | Room Reverb、Plate、Room、Chamber、Hall、Echo、Tile、Cave、Ducking、Octo、Spring、'63 Spring、Particle Verb |
| Wah (8) | Fassel、Conductor、Throaty、Colorful、Vetta Wah、Chrome、Chrome Custom、Weeper |
| Volume / Pan (2) | Volume Pedal、Pan |

**音箱頭（50）**：Blackface Double Normal / Vibrato、Hiway 100、Super O、Gibtone 185、Tweed B-Man Normal / Bright、Blackface 'Lux Normal / Vibrato、Divide 9/15、PhD Motorway、Class A-15、Class A-30 TB、Brit J-45 Normal / Bright、Plexi Lead 100 Normal / Bright、Brit P-75 Normal / Bright、Brit J-800、Bomber Uber、Treadplate、Angel F-Ball、Line 6 Elektrik、Solo 100 Clean / Crunch / OD、Line 6 Doom、Line 6 Epic、Flip Top、PV Panama、Mahadeva、Brit 2204、Line 6 Insane、Line 6 Big Bottom、Line 6 Variac'ed Plexi、Line 6 Purge、Line 6 Aggro、Line 6 Smash、Line 6 Octone、Jazz Rivet、Small Tweed、Mandarin 80、A30 Fawn Nrm / Brt、Black Panel Pete、Line 6 Acoustic、SVT Nrm / Brt、G Cougar 800

**音箱（22）**：212 Blackface Double、412 Hiway、6x9 Super O、112 Field Coil、410 Tweed、112 BF 'Lux、112 Celest 12-H、212 PhD Ported、112 Blue Bell、212 Silver Bell、412 Greenback 25、412 Blackback 30、412 Brit T-75、412 Uber、412 Tread V-30、412 XXL V-30、115 Flip Top、212 Jazz Rivet、108 Small Tweed、810 SV Beast、410 Rhino、412 Classic

**麥克風（14）**：57 On Xs、57 Off Xs、409 Dyn、421 Dyn、4038 Rbn、121 Rbn、67 Cond、87 Cond、12 Dyn、112 Dyn、20 Dyn、7 Dyn、40 Dyn、47 Cond

- 每個 Delay 型號的 Note 都可以跟 TAP 同步；Delay 和 Reverb 關掉後尾音會自然消失。
- Wah 和 Volume Pedal 沒有表情踏板，Position 是一般旋鈕。
- **沒有做的功能**：Vocoder、FX Loop、Looper、雙音箱頭並聯（Path A / B）、輸入阻抗設定、表情踏板。

## 關於聲音

型號名稱照 POD HD500X 的清單，方便對照。**聲音是依照每台原型機器的電路和一般已知特性自己寫的近似模型，不是 Line 6 的原始演算法，也沒有對照實機量測**。

Line 6、POD 以及各型號原型機器的名稱是各自所有者的商標，本專案與他們沒有任何關係。

## Windows 版

同一套音效也有 Windows 版（Windows 10 / 11，64 位元），包含獨立程式和 VST3 外掛，可以在 DAW 裡使用，也可以用 ASIO 達到較低的延遲。

**下載：[Releases](https://github.com/Anyouhuang/guitar-pedalboard/releases/latest)**

| 檔案 | 說明 |
|---|---|
| `GuitarPedalboard-版本-Setup.exe` | 安裝程式（建議）：開始功能表捷徑，可選擇同時安裝 VST3 外掛，可以解除安裝 |
| `GuitarPedalboard-版本-Windows-Portable.zip` | 免安裝版：解壓縮後直接執行；`Install-VST3.cmd` 可另外安裝外掛 |

- **第一次執行可能出現「Windows 已保護您的電腦」**：程式沒有付費的程式碼簽章，按「其他資訊」→「仍要執行」即可。
- 接吉他：Options → Audio/MIDI Settings 選 **ASIO**（延遲最低；沒有 ASIO 驅動可以選 Windows Audio (Exclusive Mode) 或 (Low Latency Mode)），Audio buffer size 設 64–256，只勾吉他的輸入聲道，並取消勾選 Mute audio input。
- **標題下方會顯示目前的延遲**（驅動、緩衝大小、來回延遲；綠燈 15 ms 以下），點它可以直接開啟音訊設定。
- 在 DAW 裡：重新掃描外掛，新增單聲道音軌、開啟錄音監聽，掛上 **Guitar Pedalboard**。

![Windows 版畫面](images/windows.png)

## 隱私

吉他的聲音只在你自己的瀏覽器裡處理，不會上傳到任何地方。設定只存在你的瀏覽器裡。

## 原始碼

| 位置 | 內容 |
|---|---|
| `Source/` | C++ 版（JUCE）：外掛 / 獨立程式、所有效果引擎（`Source/DSP/fx/`） |
| `web/src/` | 網頁版原始碼：C++ 音效逐行移植的 JavaScript、介面 |
| `Tests/` | 離線測試、各類效果的獨立測試 |
| `packaging/` | Windows 安裝檔與免安裝版的打包腳本 |
| `docs/` | HD500X 型號清單、效果引擎的介面規格 |
| `index.html`、`worklet.js` | 建置好的網頁版，由 GitHub Pages 提供上面的網址 |

自行編譯、測試、程式結構的完整說明見 **[GUIDE.md](GUIDE.md)**。簡單來說：Windows 版需要 Visual Studio 2022 和 [JUCE](https://github.com/juce-framework/JUCE) 9.0.3；網頁版只需要 Node.js（`node web/build.mjs`）。

網頁版的音效處理是 C++ 版逐行移植的 JavaScript。每次更新都會把同一段聲音分別跑過兩個版本做比對，確認每個效果的差異都在 -60 dB 以下。

## 授權

Copyright (C) 2026 Anyouhuang

自由軟體，以 **[GNU Affero General Public License 第 3 版（AGPLv3）](LICENSE)** 授權：可以自由使用、修改和散佈；散佈修改後的版本、或把修改後的版本放在網路上給別人使用時，也必須以同樣的授權公開原始碼。本程式不提供任何擔保。

使用的第三方元件：JUCE（AGPLv3）、Steinberg ASIO SDK（GPLv3，隨 JUCE 提供）、Steinberg VST3 SDK（MIT，隨 JUCE 提供）；網頁版的字型 Barlow、Barlow Condensed、IBM Plex Mono（SIL Open Font License）從 Google Fonts 載入。
