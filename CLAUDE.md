# LipSync English

VisionAgentsを活用した**リップシンク発音矯正アプリ**。

カメラで口の形をリアルタイム検出し、ネイティブの口形と比較して発音を矯正する。

## ドキュメント

| ドキュメント | 場所 |
|-------------|------|
| **企画書（司令塔）** | Obsidian: `Daily/2026-01-06/Projects/lip-sync-english.md` |
| VisionAgentsレポート | Obsidian: `Daily/2025-12-22/Knowledge/Reports/VisionAgents.md` |

> **重要**: 企画・設計の詳細はObsidianを参照。このファイルは実装時のクイックリファレンス。

---

## コンセプト

**「音だけじゃ直らない。あなたの"口"を見せてください」**

### 検出する口の形

| 特徴 | 音素例 | 検出方法 |
|------|--------|----------|
| 唇の丸め | /uː/ /iː/ | 唇の横幅/縦幅比率 |
| 上歯-下唇接触 | /f/ /v/ | 歯の露出+唇位置 |
| 舌先の露出 | /θ/ /ð/ | 口腔内セグメンテーション |
| 顎の開き | /æ/ /ɑː/ | 顔下部の距離 |

---

## 技術スタック（予定）

| レイヤー | 技術 |
|----------|------|
| フレームワーク | VisionAgents (Python) |
| 顔検出 | YOLO / MediaPipe Face Mesh |
| 音声認識 | Deepgram STT |
| LLM | GPT-4o (アドバイス生成) |
| フロントエンド | TBD (Web/Mobile) |

---

## 現在のフェーズ

### Phase 1: 技術検証 ← **現在地**

| # | 検証項目 | 優先度 | 状態 |
|---|----------|:------:|:----:|
| 1 | 唇の丸め検出精度 | ★★★ | 未着手 |
| 2 | 上歯-下唇接触検出 | ★★★ | 未着手 |
| 3 | 舌先検出精度 | ★★☆ | 未着手 |

### Phase 2: ワイヤーフレーム設計
- 音素マップUI
- 診断画面
- 練習画面

### Phase 3: MVPスコープ決定
- 候補: /f/ /v/ /θ/ /ð/ + /uː/ /iː/

---

## ディレクトリ構成（予定）

```
lip-sync-english/
├── CLAUDE.md          # このファイル
├── README.md          # 公開用README
├── experiments/       # 技術検証スクリプト
│   ├── lip_detection.py
│   ├── tooth_lip_contact.py
│   └── tongue_detection.py
├── src/               # 本体
│   ├── detectors/     # 口形検出モジュール
│   ├── phonemes/      # 音素定義
│   └── app.py
└── tests/
```

---

## 開発コマンド

```bash
# 環境セットアップ
uv venv && source .venv/bin/activate
uv add vision-agents mediapipe opencv-python

# 技術検証
uv run python experiments/lip_detection.py

# MCP連携
ln -sf ~/.mcp.json .mcp.json
```

---

## 関連リンク

- [VisionAgents GitHub](https://github.com/GetStream/Vision-Agents)
- [VisionAgents Docs](https://visionagents.ai)
- [MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh.html)
