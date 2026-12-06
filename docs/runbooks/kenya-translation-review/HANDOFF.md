# ケニア 14言語翻訳検査 引き継ぎ（2026-12-06 06:20 UTC 停止時点）

Yuki の指示でアフリカベラは一時停止（ラタムベラを優先）。再開の連絡があるまで再開しない。
ブランチ: `claude/kenya-translation-review`（main 取り込み済み、すべて push 済み）。元のコデックス draft PR: #21。
国は hidden のまま。全ガイドの status はまだ `translated`（reviewed にはしていない）。

## この回にやったこと
1. 機械チェック: translation_check 0 ERROR、translation_qa short 0（register / other-language は既知の誤検出のみ）。
2. 抜き取り（乱数 82606、`tools/translation_sample.py kenya LANG 150 82606`、14言語とも別の検査役）:
   全14言語合格（基準: 150文中の誤り5文以下、予約に関わる誤り1以下）。

   | 言語 | 誤り/150 | 予約に関わる | 判定 | 横断修正 | 型の掃除で修正（うち予約） |
   |---|---:|---:|---|---:|---|
   | de | 2 | 0 | 合格 | 8 | 10 (2) |
   | fr | 1 | 1 | 合格 | 7 | 13 (10) |
   | it | 2 | 0 | 合格 | 2 | 23 (20) |
   | es | 0 | 0 | 合格 | 4 | 8 (2) |
   | sv | 4 | 0 | 合格 | 6 | 8 (3) |
   | nl | 2 | 1 | 合格 | 3 | 8 (2) |
   | da | 3 | 0 | 合格 | 10 | 6 (3) |
   | no | 2 | 1 | 合格 | 4 | 10 (1) |
   | fi | 1 | 1 | 合格 | 5 | 7 (2) |
   | pl | 2 | 1 | 合格 | 6 | 6 (0) |
   | pt | 0 | 0 | 合格 | 7 | 23 (18) |
   | cs | 3 | 0 | 合格 | 2 | 1 (1)＋前任の修正 |
   | hu | 2 | 0 | 合格 | 4 | 4 (2) |
   | ro | 2 | 0 | 合格 | 1 | 21 (19) |

3. 横断確認: 抜き取りで誤りが出た英語文24件を全14言語で読み直し、計約70か所修正。
4. 型の掃除: 複数言語に出た誤りの型を含む英語文178件×14言語を読み直して修正。
   型: "leased from Maasai landowners" の貸し借りの向き / "Beyond Ol Pejeta"（＝オルペジェタを除いて）を「外側」と訳す /
   "either"（どちらか一方）を「両方」/ "each way"・空港や滑走路の送迎に向きを足す・落とす / "booked for those months" /
   "reserve fee"（入場料）を予約手数料と訳す（cs, pt）/ "reserve fund"（積立金）を保護区の基金と訳す（de, pl）。
   全結果（行ごとの修正前後）: `docs/runbooks/kenya-translation-review/results-2026-12-06.json`。

## 残り（再開時）
1. de の取り残し1件: `content/kenya/de/where-to-stay-kenya.json` `sources[14].supports` の "Reservatsfonds" → "Rücklagenfonds"。
2. it / pt / ro は型の掃除で予約に関わる修正が約20件ずつ出たため、新しい乱数でもう1回150文を抜き取り（検査役は別、
   基準同じ）してから reviewed にするのが安全。
3. `python3 tools/translation_check.py kenya`（全言語 0 ERROR を確認）、ウォッチリスト
   `docs/editions/kenya-translation-watchlist.md` 作成（上の型）と `docs/editions/kenya.md` に結果表を記入。
4. 14言語 `--mark reviewed`（スキル africavela-review-translation 4 の手順。published にはしない）。
5. ビルド・validate（`--origin https://africavela.com`）、PR（#21 の内容を含む）を draft で作成→ready→CI 通過でマージ、#21 を「置き換え済み」で閉じる。
6. 日本語で報告。

## 2026-12-06 12:10 UTC 更新（再び一時停止、Yuki の指示）
済み: de の出典注、it/pt/ro の再抽出（乱数 91206: it 0、pt 4（予約1）、ro 0 で合格）、pt の誤り4文の全言語横断（11か所）、
cs/hu の「4人予約で催行」、hu のチェッカーエラー。translation_check は全14言語 0 ERROR。
ウォッチリスト `docs/editions/kenya-translation-watchlist.md` と編集ログ（Stage: translation-reviewed）を記入。
14言語すべて `--mark reviewed` 済み。

残り: ビルド・validate（`--origin https://africavela.com`）、単体テスト、PR（#21 の内容を含む）を draft で作成→ready→CI 通過でマージ、
編集ログにマージコミットを記入、#21 を「置き換え済み」で閉じる、日本語で報告。国は hidden のまま。
