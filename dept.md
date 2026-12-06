# dept: 1

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **1** = major 0 × 30 + minor 0 × 3 + patch 1 × 1
- 1 / 1 パッケージが遅れている、0.0 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | `zenn-cli` | 0.5.17 | 0.5.18 | 0 | 0 | 1 | 0.0 | prod |

---

[dept](https://github.com/shiroinock/dept) で作成
