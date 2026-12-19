# Baragar: K604 GPU 一例追試用入力

対象: minus_U151_K604（750×602）。入力は 266 ファイル、88,763,028 バイト。元の封印を編集せず、258 行すべての manifest、当該ケースの整数証明書、BTCA2 4段（151/302/453/604）だけを収録。外部原稿・旧 ZIP は含まない。SHA-256 一覧は LOCAL_INPUT_MANIFEST.json。

原版の inventory()、5 個の符号付き参照値、4 段の BTCA2 ヘッダーと SHA-256 をこのフォルダーで検査済み。GPU/CRT はこの切り出しではまだ実行していない。

[固定版のGPUコードと依存環境](https://github.com/downersbrand/baragar-conjecture/tree/8881cdb4ef76835f36d56f0dd6dfb9d79d2958d0/gpu)を使用し、コマンドはコード側のルートで実行する。出力先は入力フォルダーとは別の新規フォルダーを指定する。 K604の実行中は途中保存されません。中断した場合は、新規の出力先を指定して最初から実行してください。CUDA環境が未確認なら、先に固定版の小型スモークテストで動作を確認してください。

固定版のGPU README §3 は複数の型を対象にした一般手順です。下の `--id minus_U151_K604` で1件だけ追試する場合は、このリポジトリの `seal/` と `atoms/` で足ります。177.8 GB の元アーカイブは不要です。

**Windows での取得:** `gpu/production` のファイルは改行も含めてハッシュを照合します。固定コミットのファイルは GitHub の Raw から元のバイトのまま取得するか、新規チェックアウトの前に、その作業コピーだけ `core.autocrlf=false` に設定してください。LF が CRLF に変換されると GPU 実行前に `candidate source binding` で停止します。その場合は固定コミットから元のファイルを取り直し、`SOURCE_MANIFEST.json` は変更しないでください。

```sh
python gpu/gpu_replay.py full --seal "<このフォルダー>/seal" --atoms "<このフォルダー>/atoms" --id minus_U151_K604 --out "<新規の出力先>"
```

保存済み原子からの行列組み立てとGPU剰余・CPUでの厳密CRTを追試する。原子の生成、全235型の再計算、Lean認証は対象外。[従来の RTX 5070 の記録](https://github.com/downersbrand/baragar-conjecture/blob/8881cdb4ef76835f36d56f0dd6dfb9d79d2958d0/gpu/TEST_RESULTS.json)は 27,121 法・5 行列式一致・CPU 行列フォールバック 0 件。この切り出しでの実行結果ではありません。

新しい追試では、出力の `verified_moduli`、`signed_equal`、`reconstructed_integers_sha256`、`fallback_primes` を照合・記録してください。ランナーは例外時にCPUでの剰余行列式計算を許し、その件数を `fallback_primes` に記録します。通常のCPUによるCRT復元とは別です。結果を共有するときは、ローカルパスが入る生の出力ではなく、検証値だけの要約を使ってください。

研究・データ: Kokoromil。論文、他者の原稿、旧アーカイブはこのリポジトリに同梱していません。
