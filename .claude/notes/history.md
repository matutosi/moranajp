# 進捗の履歴

## 2026-12-22 (まとめる前の「次にやること」)

## TODO / 今後の候補

- [x] **CRAN へ再投稿し，受理された**(2026-08-05)．
  - [x] `v0.9.8` タグ / GitHub Release を作成
  - [x] develop を 0.9.8.9000 に戻す
  - [x] textmining の `.claude/CLAUDE.md` の TODO を done.md へ移す
- [x] **`dic = "ipadic"` に対応した**(2026-08-19)．`cols_chamame()` を辞書別にした．
- [x] **`R/make_group.R` の `@example` の typo を直した**(2026-08-19)．
- [ ] sujimichi の Sudachi 用に，make_cmd() の bin_dir とパスの組み立て・出力の iconv = "CP932_UTF-8" を直す (sujimichi の TODO 参照)
- [ ] IPAdic は `読み` `発音` `活用型` `活用形` も返すが，いまは捨てている．
  MeCab の出力(`out_cols_mecab()` の10列)に寄せるなら，
  `out_cols_chamame()` を辞書別にする必要がある(後段の列名も変わる)．
