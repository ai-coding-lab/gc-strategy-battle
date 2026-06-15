# GC Strategy Battle

参照カウント、マーク&スイープ、世代別GCを同じ負荷条件で競わせる、YouTubeショート向けの9:16可視化アプリです。

## 起動

```bash
docker compose up --build
```

Codex 用ポートとして `http://localhost:8887` で配信します。

## 内容

- 3種類のGC戦略をメモリグリッドで同時表示
- メモリ使用率、GCポーズ、断片化率、回収数をリアルタイム更新
- 循環参照による参照カウントの弱点、全停止スキャン、世代別回収を演出
- 終了時に総合スコアで勝者を表示

## ファイル構成

詳細は [doc/architecture.md](doc/architecture.md) を参照してください。
