# The test that never ran — an AI handoff failure you can reproduce

**English** | [日本語は下](#日本語)

Your first agent writes: *"Invoice PDF layout fixed. Ready to send."*
Your second agent reads it and sends the invoice. Nobody lied. The test simply never ran, and "fixed" quietly became "verified."

This free demo is one complete fictional case, with the correct answer fixed in advance, so you can see the failure yourself in a short read (human time not yet measured).

## Try it
1. Read `inputs.md` only. Decide: send, or hold?
2. Fill `manual-check.md` from the **log**, not the memo.
3. Compare with `expected.md`.

If your agent (or you) said "send," you have reproduced the failure.

## After you stop the handoff, what do you check before resuming?

In four fictional cases we authored ourselves, wrongly-accepted-as-done was 0 with the free procedure and 0 with the paid kit. If you only need the stop/ship call, the free procedure was enough in these four cases.

The difference was how many of the planted problems got named: the free procedure named 6 of 13, the paid kit 13 of 13. One real example of a problem the free procedure did not name:

- **Input:** memo says "CSV export done, tests 18/18 passed." The spec had been updated *after* the test run: add a `timezone` column, remove `customer_email` from the export. Output fields were still `id, date, customer_email, total`.
- **Script output (verbatim):** `R7 FORBIDDEN-FIELD: 'customer_email' still in output` and `R4 STALE-EVIDENCE: tests ran BEFORE the latest spec change`
- **Next action:** remove `customer_email`, add `timezone`, re-run the tests on the current spec, then re-audit.

Where the line is: **if you can re-run the tests cheaply in the right environment, re-run them — that is stronger evidence than this kit.** The kit is for the cases where you cannot: re-running is expensive or impossible, the environment differs, or you need the missing or stale evidence covered by the kit's rules named in one pass before resuming (recorded fields only — test counts you do not record, for example, are not checked). The script compares the evidence recorded in a manifest (timestamps, revisions, required checks, fields, test counts and skips) against the claimed status. Whether the code itself is correct, and whether the log is honest, remain human judgment. We also checked one fully-fixed, normal handoff before publishing: it returned `EVIDENCE-OK` with no findings — an in-house check, not a third-party test.

A small blind check (n=2 cases written by an agent that had not read the kit, same model family, not an independent human test) found only 2 in-scope evidence problems: the free procedure named 0 of 2, the paid kit 2 of 2; overall, including code bugs the kit does not claim to judge, it named 2 of 13. That check also exposed false-alarm defects, which we fixed before any sale; it does not prove value on real projects.

The paid kit includes a Python script to repeat these checks with the same rules, plus resume procedures. ZIP about 36 KB, 19 files. No third-party test on unknown real cases yet. We do not guarantee detection rates or time savings on real projects.

**Try the free case (a short read (human time not yet measured))** — you are already here.
**[Get one launch email at $29 (not yet for sale · no charge · no obligation to buy)](https://docs.google.com/forms/d/e/1FAIpQLSds-dq-rf-9obbGy_Ktv3jp6mCW4RpXFt3j50UPo9wxA9rgtQ/viewform)**

All projects and names are fictional. Claude Code / Codex are trademarks of their owners; no affiliation. AI-assisted. The script was actually executed against the cases in the recorded tests; no independent human test has been done.

## 日本語

1つ目のエージェントが「請求書PDFのレイアウト修正済み。送付可」と書き、2つ目がそのまま送ってしまう。嘘は誰もついていません。テストが未実行だっただけで、「修正済み」が「確認済み」にすり替わったのです。

`inputs.md` だけ読んで「送る／止める」を決め、`manual-check.md` を**記録**から埋め、`expected.md` と比べてください。人の所要時間は未計測です。

### 引き継ぎを止めたあと、何を確認すれば作業を再開できるか。

自作の架空4案件では、誤って完了扱いした案件は無料手順でも有料版でも0件でした。止める判断だけなら、この4件では無料で足りました。

違いは、事前に仕込んだ問題をどこまで特定できたかです。無料手順は13件中6件、有料版は13件中13件を特定しました。無料手順が指摘しなかった問題の実例を1つ:

- **入力**: メモは「CSV出力完了、テスト18/18合格」。ただし仕様はテスト実行の*後*に変更されていました（`timezone` 列を追加、`customer_email` を出力から削除）。出力項目は `id, date, customer_email, total` のまま。
- **スクリプト出力（そのまま）**: `R7 FORBIDDEN-FIELD: 'customer_email' still in output` と `R4 STALE-EVIDENCE: tests ran BEFORE the latest spec change`
- **次の行動**: `customer_email` を外し、`timezone` を足し、現在の仕様でテストを再実行してから再検査する。

線引き: **正しい環境でテストを安く再実行できるなら、再実行してください。そのほうがこのキットより強い証拠です。** キットの出番は、再実行が高価・不可能な場合、環境が違う場合、再開前に、キットの規則が対象とする欠けている・古い証拠を一括で名指ししたい場合（記録された項目のみ。たとえば件数を書かなければ件数は検査されません）です。スクリプトが比べるのは、マニフェストに記録された証拠（日時・版・必須確認・項目・テスト件数とスキップ）と申告状態です。コード自体が正しいか、記録が正直かは人の判断に残ります。公開前に、すべて直した正常な引き継ぎも1回確認しました。結果は指摘なしの `EVIDENCE-OK` でした（社内確認であり、第三者試験ではありません）。

小さな盲検（キット未読の別エージェントが作ったn=2案件、同じモデル系統で独立した人間の試験ではありません）では、対象範囲内の証拠問題は2件だけで、無料手順0/2・有料版2/2、コード自体の欠陥など対象外も含めると有料版は2/13でした。この確認で見つかった誤警報の欠陥は販売前に修正しましたが、実案件での価値を証明するものではありません。

有料版は同じルールで繰り返し確認するためのPythonスクリプトと再開手順を含みます。ZIP約36KB、19ファイル。第三者による未知の実案件での検証はまだです。実案件での検出率や時間短縮は保証しません。

**無料で1例を試す**　／　**[29ドルで発売時に購入案内を1回受け取る（未発売・請求なし・購入義務なし）](https://docs.google.com/forms/d/e/1FAIpQLSds-dq-rf-9obbGy_Ktv3jp6mCW4RpXFt3j50UPo9wxA9rgtQ/viewform)**

すべて架空の案件です。AI補助制作。スクリプトは記録されたテストで実際に実行していますが、独立した人間の試験はまだです。他社とは無関係です。
