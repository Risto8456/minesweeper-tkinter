# 踩地雷 Minesweeper

> Python Tkinter Minesweeper Game using Specification Driven Development

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green)
![pytest](https://img.shields.io/badge/Tests-pytest-orange)

## 簡介

以 Python 3.12 + Tkinter 製作的桌面踩地雷遊戲，具備：

- ❤️ HP 系統（踩雷不即死，扣血制）
- 🔧 道具系統（探測雷達、遠端引爆）
- 💾 存檔／讀檔（JSON 單一存檔）
- ▶️ 回放系統（操作記錄重現）
- 🏆 排行榜（SQLite，各難度前 10 名）
- 🔊 音效（pygame.mixer，可優雅降級）
- 🌙 深色／淺色主題切換

採用 **Specification Driven Development**：每個功能對應一個 GitHub Issue，完成後等待人工確認再繼續。

---

## 快速開始

```bash
# 安裝依賴
pip install pygame pytest

# 啟動遊戲
python main.py

# 執行測試
python -m pytest tests/ -v
```

> 詳細安裝說明見 `specs/001-tkinter-minesweeper/quickstart.md`

---

## 專案架構

```
minesweeper-tkinter/
├── main.py                  # 應用入口（≤30 行）
├── core/                    # 純遊戲邏輯（無 UI 依賴）
│   ├── board.py
│   ├── cell.py
│   ├── flood_fill.py
│   ├── mine_generator.py
│   └── win_checker.py
├── systems/                 # 輔助子系統
│   ├── audio_system.py
│   ├── database_system.py
│   ├── item_system.py
│   ├── replay_system.py
│   ├── save_system.py
│   └── theme_system.py
├── ui/                      # Tkinter 介面
│   ├── main_menu.py
│   ├── game_window.py
│   ├── leaderboard_window.py
│   ├── replay_window.py
│   └── widgets/
│       ├── board_canvas.py
│       └── status_bar.py
├── data/                    # 資料模型與常數
│   ├── constants.py
│   └── game_state.py
├── assets/                  # 圖片與音效資源
│   ├── images/
│   └── sounds/
└── tests/                   # pytest 單元測試
```

---

## 開發進度

| Phase | 內容 | Issues | 狀態 |
|-------|------|--------|------|
| Phase 1 | 初始化與資料模型 | #1–#2 | ⬜ |
| Phase 2 | 核心遊戲邏輯 | #3–#6 | ⬜ |
| Phase 3 | 基礎 UI / MVP | #7–#10 | ⬜ |
| Phase 4 | 延伸功能 | #11–#17 | ⬜ |
| Phase 5 | 進階系統與 QA | #18–#21 | ⬜ |

> MVP 完成點：**Issue #10**（GameWindow）完成後即可完整遊玩一局。

---

## 技術棧

| 用途 | 技術 |
|------|------|
| GUI 框架 | Tkinter + ttk（Canvas 渲染，非 Button 網格）|
| 音效 | pygame.mixer |
| 排行榜儲存 | sqlite3（標準函式庫）|
| 存檔格式 | JSON |
| 測試框架 | pytest |
| Python 版本 | 3.12 |

---

## 硬性限制（Constitution）

- 禁止 `threading` 更新 UI（使用 `Tkinter.after()`）
- 禁止遞迴 Flood Fill（使用 BFS `collections.deque`）
- 地圖最大 30×30
- 所有 UI 文字使用正體中文
- `core/` 禁止匯入 Tkinter
- `main.py` ≤ 30 行
- 每個 Issue 完成後必須停止並等待人工確認

---

## License

MIT
