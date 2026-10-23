# TriadBuddy (TW)

FFXIV 幻卡（Triple Triad）NPC 對局解題插件 **TriadBuddy** 的台服（繁中）Dalamud API13 移植版。

- 原版：https://github.com/MgAl2O4/FFTriadBuddyDalamud （作者 MgAl2O4）
- 台服修改來源：https://github.com/cycleapple/FFTriadBuddyDalamud 的 `api13-tw` 分支
- 本 repo 分支：`tw-api13`

## 基於版本

| 項目 | 值 |
|---|---|
| 上游 commit | `acb68f2db8037b797a6254a0c4a8d1fbe1dce376`（2025-08-10，api13 / 7.3 之後的 "Remove % replacement"） |
| cycleapple `api13-tw` | `9dbf1329afb4c79f362ed141dd684a47d002e996` |
| 子模組 `triad-shared` | `85c2c4476a30f316bfb1ba5c0343cba5b584e371` |
| Dalamud API | 13（`Dalamud.NET.Sdk/13.0.0`） |
| 插件版本 | 1.13.0.2 |

## 修改內容

程式碼與原版相同，沒有任何邏輯修改。

- 由 cycleapple 完成：`assets/loc/zh.json` 改為繁體中文翻譯、版本號改為 1.13.0.2、新增 `SOURCE_AUDIT.md`
- 本 repo：插件名稱改為 `TriadBuddy (TW)`、`RepoUrl` 指向本 repo、新增本說明
- `InternalName` 維持 `TriadBuddy`，原有設定不會遺失

## 台服已確認功能

在台服遊戲內測試正常：

- 對局中提示下一步、開局前評估所有牌組
- 牌組最佳化器
- 幻卡收藏視窗的卡片 / NPC 詳細資訊與篩選
- 牌組編輯畫面的提示
- 繁體中文介面

## 注意事項

- 僅支援 NPC 對局，不支援 PvP / 大賽（原版設計如此）。
- 部分功能依賴記憶體特徵碼；若日後台服改版導致失效，`/xllog` 會出現 `oh noes!`，該功能會停用但插件不會崩潰。

## 編譯方式

```bat
git clone --recurse-submodules -b tw-api13 https://github.com/pipipi314159/FFTriadBuddyDalamud.git
cd FFTriadBuddyDalamud
set DALAMUD_HOME=<你的台服 Dalamud Injector 資料夾>
dotnet build TriadBuddy.csproj -c Release
```

輸出：`bin\Release\TriadBuddy.dll`。在 `/xlsettings` → 實驗性功能 → 開發插件位置加入此 DLL 路徑即可載入。

## 授權與回報

- 原作者：MgAl2O4，MIT License（見 `LICENSE`）。
- 台服版問題請回報到本 repo，**不要**回報給原作者。

---

# 原版說明（English）

# Triad Buddy
Dalamud plugin for Triple Triad solver, NPC matches only.  
Requires custom game launcher that supports modding framework. Please see https://github.com/goatcorp/FFXIVQuickLauncher for details.  

Pretty pictures / feature list:
1. Highlight next move (not available in PvP!)  
![Game overlay](/assets/image1.png)  
2. Optimize deck for NPC before match  
![Deck optimizer](/assets/image2.png)  
3. Find missing cards more easily  
![Collection details](/assets/image3.png)  

Standalone tool can be found here: https://github.com/MgAl2O4/FFTriadBuddy

## PvP / Tournament support

Solver is based around known NPC decks. Tournaments break that rule and allow much wider selection of cards, making all predictions garbage.  
Yes, you can copy project and turn off PvP check - license allows to modify code as much as you like. However, solver will not magically start planning for unexpected cards and you may as well place stuff on board randomly. If you wish to have true PvP support, please be ready to redo entire solver as well. You have been warned :)


## Translation

You can help with translation here: https://crowdin.com/project/fftriadbuddy. Project files:  
* plugin.json = localization file for this plugin
* strings.resx = standalone tool


Contact: MgAl2O4@protonmail.com
