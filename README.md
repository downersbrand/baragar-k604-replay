# Baragar: K604 GPU 一例追試用入力

対象: minus_U151_K604（750×602）。入力は 266 ファイル、88,763,028 バイト。元の封印を編集せず、258 行すべての manifest、当該ケースの整数証明書、BTCA2 4段（151/302/453/604）だけを収録。外部原稿・旧 ZIP は含まない。SHA-256 一覧は LOCAL_INPUT_MANIFEST.json。

原版の inventory()、5 個の符号付き参照値、4 段の BTCA2 ヘッダーと SHA-256 をこのフォルダーで検査済み。GPU/CRT はこの切り出しではまだ実行していない。

[固定版のGPUコードと依存環境](https://github.com/downersbrand/baragar-conjecture/tree/8881cdb4ef76835f36d56f0dd6dfb9d79d2958d0/gpu)を使用し、コマンドはコード側のルートで実行する。出力先は入力フォルダーとは別の新規フォルダーを指定する。

**Windows での取得:** `gpu/production` のファイルは改行も含めてハッシュを照合します。固定コミットのファイルは GitHub の Raw から元のバイトのまま取得するか、新規チェックアウトの前に、その作業コピーだけ `core.autocrlf=false` に設定してください。LF が CRLF に変換されると GPU 実行前に `candidate source binding` で停止します。その場合は固定コミットから元のファイルを取り直し、`SOURCE_MANIFEST.json` は変更しないでください。

    python gpu/gpu_replay.py full --seal "<このフォルダー>/seal" --atoms "<このフォルダー>/atoms" --id minus_U151_K604 --out "<新規の出力先>"

保存済み原子からの行列組み立てとGPU剰余・CPUでの厳密CRTを追試する。原子の生成、全235型の再計算、Lean認証は対象外。従来の RTX 5070 の記録は 27,121 法・5 行列式一致・CPU 行列フォールバック 0 件。これは今回の実行結果ではない。

研究・データ: Kokoromil。論文、他者の原稿、旧アーカイブはこのリポジトリに同梱していません。
