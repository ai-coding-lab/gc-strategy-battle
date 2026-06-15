# GC Strategy Battle Architecture

## ディレクトリ構成

```text
gc-strategy-battle/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── architecture.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| 種別 | ライブラリ | 用途 |
|---|---|---|
| Webサーバー | nginx:alpine | 静的ファイル配信 |
| フロントエンド | Vanilla JavaScript | シミュレーション制御、Canvas描画 |
| 描画 | HTML Canvas | メモリグリッド、推移チャート、粒子演出 |
| スタイル | CSS | 9:16レイアウト、ネオンUI、イントロ/勝者演出 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    Browser[Browser / Recorder] -->|HTTP :8887| Nginx[nginx container]
    Nginx --> Index[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Clock[requestAnimationFrame] --> Sim[Simulation Loop]
    Controls[Speed / Cycle Sliders] --> Sim
    Sim --> RC[Reference Count Model]
    Sim --> MS[Mark & Sweep Model]
    Sim --> GEN[Generational Model]
    RC --> Metrics[Metrics Aggregator]
    MS --> Metrics
    GEN --> Metrics
    Metrics --> HUD[HUD / Score Strip]
    Metrics --> Grid[Memory Grid Canvas]
    Metrics --> Chart[History Chart Canvas]
    Metrics --> Winner[Winner Overlay]
```
