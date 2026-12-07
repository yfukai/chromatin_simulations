# 目的
単一の96ヌクレオソーム・クロマチン（96mer）について、残基レベル粗視化モデルでMDを行い、
合計100 µs規模のトラジェクトリを得たい。Bin Zhang研究室（MIT）の SMOG + 3SPN.2C 構成を、
OpenABC + OpenMM（GPU）で再現する。

# 準拠するモデル（パラメータは推測せず、論文・コードから取ること）
- タンパク質：1アミノ酸1ビーズのSMOG構造ベースモデル。ヒストンテールは天然コンタクトとdihedralを外した柔軟鎖
- DNA：3SPN.2C（1ヌクレオチド3サイト）
- 静電：Debye–Hückel、150 mM、300 K（陰イオン）
- 剛体：各ヌクレオソームのヒストンコア＋コアDNAの内側73 bp
- 参照論文：
  - Qiu et al., Biophys J 2026（bioRxiv 10.1101/2024.11.15.623891）：OpenABC/OpenMMでの実装
  - Liu, Lin & Zhang, NAR 2022（10.1093/nar/gkac725）：12merの設定。10 fs刻み、23,590ビーズ
  - Liu et al., PLoS Comput Biol 2023（10.1371/journal.pcbi.1011442）：OpenABC
- コード：https://github.com/ZhangGroup-MITChemistry/OpenABC（pip install openabc）
  使えそうなもの：SMOGParser、DNA3SPN2Parser（build_x3dna_template）、
  openabc.utils.chromatin_helper_functions（get_chromatin_rigid_bodies、
  remove_histone_tail_dihedrals、remove_histone_tail_native_pairs_and_exclusions）、CGModel.set_rigid_bodies
  SMOGと3SPN2を一つにまとめたモデルクラスはマニュアルに見当たらない。
  まずリポジトリの tutorials と examples を読み、クロマチンやヌクレオソームの例を探すこと。

# 系の仕様
- ヌクレオソーム：PDB 1KX5（または【指定のPDB】）
- DNA配列：【601配列の繰り返し / 指定配列】、リンカー長：【例 20 bp → NRL 167】
- 初期構造：【直線状に伸ばしたもの / 30 nmファイバー状のもの】
- リンカーヒストン：【なし / あり】
- 環境：【GPU型番・台数、CUDA、conda環境名】

# 進め方（各段階の終わりで結果を報告し、私の確認を待つこと）
1. 調査：OpenABCの関連コード・チュートリアル・論文のSIを読み、使う力場の項と
   パラメータを一覧にする（各値の出典つき）。分からない点は推測せず質問する。
2. 小さい系での検証：
   a. モノヌクレオソーム：剛体設定とDNAの巻き付きが安定しているかを見る
   b. 12mer：NAR 2022の条件（20 bpリンカー）に揃え、ビーズ数（約23,590）と
      沈降係数・回転半径などが論文とおおむね合うかを見る
3. 96merの構築：ビーズ数を報告し、エネルギー最小化と短い平衡化を行う。
   DNAの重なりや結合長の異常がないかを確認する。
4. ベンチマーク：GPU 1枚でのステップ/日と ns/日を測り（プラットフォームはCUDA、mixed精度）、
   10 fs刻みで100 µs（1e10ステップ）に何日かかるかを見積もる。
   現実的でなければ、代替案とその妥当性を提案する（時間刻み、カットオフ、レプリカを並列で走らせる等）。
   ここで必ず止まって報告する。
5. 本番：チェックポイントと再開機能を付け、トラジェクトリはDCDで保存する（間隔は相談して決める）。
   ジョブスクリプトは【SLURM / ローカル】用に書く。
6. 解析スクリプト：回転半径、ヌクレオソーム間の接触マップ、i→i+2 と i→i+1 の積層割合。

# 成果物
build_system.py、run_md.py（再開できること）、analyze.py、params_sources.md（パラメータの出典表）、README.md