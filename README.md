# not-you
Red-team roles for whoever built it. The reviewer is not you.

## 安裝

在 Claude Code 中加入本 marketplace：

```
/plugin marketplace add kent010341/not-you
```

再安裝需要的 plugin：

```
/plugin install usability-review@not-you
```

## 目錄結構

```
.claude-plugin/marketplace.json        # marketplace 清單
plugins/<plugin>/.claude-plugin/plugin.json
plugins/<plugin>/skills/<skill>/SKILL.md
```

## Plugins

| Plugin | 說明 |
| --- | --- |
| usability-review | 可用性紅隊審查：以一般使用者的經驗直覺測試介面，找出需要停下來思考的可用性風險 |

## Skills

呼叫格式為 `/<plugin>:<skill>`。

| Skill | 用途 | 範例 |
| --- | --- | --- |
| `usability-review:hallway-test` | 扮演一般使用者測試介面：用過去經驗預測介面行為，指出遲疑點、風險等級與介面層的改善方向。截圖或 UI 描述直接分析；網址或本機 app 直接用瀏覽器（claude-in-chrome）實際操作。可手動呼叫；模型改完 UI 後也會自行呼叫，交給不帶開發脈絡的 subagent 測試，再依結果修正並重測（最多 3 輪） | `/usability-review:hallway-test <截圖或 UI 描述>`<br>`/usability-review:hallway-test https://example.com 想註冊帳號`<br>`/usability-review:hallway-test http://localhost:4200` |
