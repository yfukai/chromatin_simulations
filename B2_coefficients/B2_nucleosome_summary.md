# ヌクレオソーム間引力の強さを第二ビリアル係数 B₂ で比べる：議論のまとめ

作成日：2026-12-07（講義準備の議論より）

---

## 1. 問題：ヌクレオソーム間引力の推定値が 1 桁ばらつく

ヌクレオソームどうしが最も深く引き合う配置（面どうしを重ねた配置）の引力の強さについて、文献の値は大きくばらついている。

| 出典 | 手法 | 値 | 備考 |
|---|---|---|---|
| Funke et al. 2016 | DNA折り紙 + Boltzmann反転 | −1.5〜−1.6 kcal/mol（約2.5〜2.7 kT） | 範囲は約6 nm。H4アセチル化で −0.6、テールなしで −0.4 kcal/mol |
| Cui & Bustamante 2000 | 光ピンセット（ファイバーの引っ張り） | 約2 kcal/mol | 全文未読 |
| Kruithof et al. 2009 | 磁気ピンセット | 13.2 ± 0.7 kT | ファイバー中の積み重なりのエネルギー |
| Moller et al. 2019 | 3SPN-AICG（Debye–Hückel近似のみ） | 15.0 kT | |
| 同上 | 対イオン凝縮を入れた場合 | **2.69 kT** | 著者自身が「Funke・Cuiと定量的に一致」と書いている。H4アセチル化では 1.70 kT |
| Lequieu et al. 2019（1CPN本文） | 3SPN-AICGの生の値 | 7.9 kcal/mol（約13 kT） | 1CPNのパラメータを決める際の参照値 |
| 同上（SIのTable S3） | **1CPNとして配布されている値** | **ε₀ = 1.163 kcal/mol（約1.95 kT）** | 下の 2. を参照 |
| Lin & Zhang 2024 | イオンを陽に扱う粗視化MD | 約9 kT | 全文未読。DNA折り紙による拘束を入れると見かけの値が下がる、とされる |

実験だけ見ても 1〜3 kT 程度とする陣営と 13 kT 程度とする陣営があり、シミュレーションでは静電相互作用の扱い方によって値が大きく変わる。

---

## 2. 1CPNは実際どの値を使っているか（本文とSIで確認）

- 1CPNは、上位モデルの3SPN-AICG（Debye–Hückel近似、溶媒は陰的、300 K、150 mMの1価塩）で計算したヌクレオソーム間ポテンシャルに合わせてパラメータを決めている（本文 Sec. III C）。
- 3SPN-AICGの最大引力は **7.9 kcal/mol（約13 kT）** だった。著者はこれを「Kruithofとは合うが、1〜3 kTとする他の実験（Cui、Chien & van der Heijden、Funke）とは合わない」と書き、引力の強さはまだ研究途上の問題だとしている（Sec. IV A）。
- そのため1CPNでは **ε₀,full を調整可能なパラメータ**とし、向きによる相対的な強さとヒストン修飾の効果だけを3SPN-AICGから受け継ぐ設計にした。
- **SIのTable S3では ε₀ = 1.163 kcal/mol（H4テールあり）、σ₀ = 55 Å**。Table S3の角度依存の係数から、向きごとの井戸の深さを計算した（300 K、kT = 0.596 kcal/mol）。

| 向き | 深さ / ε₀ | 深さ | 最小になる中心間距離 |
|---|---|---|---|
| B（面どうしを重ねる） | 1.00 | 1.163 kcal/mol = 1.95 kT | 6.3 nm |
| C（T字型） | 0.76 | 1.49 kT | 8.0 nm |
| A（横に並べる） | 0.39 | 0.76 kT | 11.3 nm |

- **結論：配布されている1CPNの引力は、Funke（約2.7 kT）と同じスケールの約2 kTである。** 3SPN-AICGの約1/7に下げた値になっている。
- なぜ1.163なのかは、本文にもSIにも書かれていない（Table S3の根拠は「Fig. 6」とあるだけ）。推測としては、文献96（同じグループのMoller 2019）でDebye–Hückel近似が引力を過大に見積もると示されていたこと、そして1.95 kTが実験値の範囲「1〜3 kT」のほぼ中央であること、の二つが理由として考えられる。
- **B₂の比較で重要な点**：1CPNのヌクレオソーム間ポテンシャルは150 mMで一度決めたもので、**塩濃度によって変わらない**。塩濃度で変わるのは、DNAどうしのDebye–Hückel反発とDNAの硬さだけである。それでも12個のヌクレオソームからなるファイバーの沈降係数の塩濃度依存は再現している（Fig. 12）。
- **SIの表の値で気になる点**
  - T字型の配置は、表の値から計算すると0.76になるが、Fig. 6では約0.5。
  - H4テールを除いた場合のパラメータ（ε₀ = 1.303 kcal/mol）では、重ねた配置が2.18 kTになり、テールありより深くなる。本文とFig. 6はテール除去で引力が弱まるとしているので、逆になる。
  - 角度依存の関数（S関数）の式は本文Table Iと照合済みなので、表の値か図のどちらかに不整合があると考えられる。H4テールを除いた場合を使うなら、配布されているLAMMPSのパラメータファイルで確かめる必要がある。

---

## 3. なぜ第二ビリアル係数 B₂ を物差しにするか

ポテンシャルの「深さ」は、定義（自由エネルギーかエネルギーか、標準状態をどう取るか、拘束があるか）によって値が変わる。これに対して、**向きで平均した第二ビリアル係数**は、溶液中での実測値と直接比べられる熱力学量である。

$$
B_2 = -2\pi \int_0^\infty r^2 \left[\left\langle e^{-U(r,\Omega)/k_BT}\right\rangle_\Omega - 1\right] dr
$$

- 剛体の場合の値を B₂^HS = (2π/3)σ³ とし、規格化した B₂* = B₂ / B₂^HS を使う。
- Vliegenthart–Lekkerkerker / Noro–Frenkel の経験則では、短距離で向きによらない引力の場合、気液の臨界点は **B₂* ≈ −1.5** 付近にある。ただし、向きによって引力の強さが大きく変わる粒子では、臨界点はもっと負の側にずれる。
- 引力が強い極限では B₂ ≈ −K（K は会合定数。1 M⁻¹ = 1.66 nm³）となり、**B₂ は引力の深さに対してほぼ指数関数的に変わる**。そのため、2〜3 kT と 10 kT 以上の違いは B₂ では桁違いの差になり、二つの陣営をはっきり区別できる。
- 実験側の換算：B₂ = A₂ M² / N_A。

---

## 4. 計算の方法

1. **ポテンシャル**：1CPNのZewdieポテンシャル（SIのTable S3、H4テールありのパラメータ）。向きによる形は固定し、全体の深さ ε₀ だけを 0〜16 kT の範囲で変えた。
2. **向きの平均**：r̂ を固定し、二つのヌクレオソームの法線方向をそれぞれ一様にランダムに選んだ 40,000 組について平均した。データを半分に分けて計算し直しても、値は 0.1% 以内で一致した。
3. **短距離の扱い**：r − σ(Ω) + σ₀ ≤ 0.5σ₀ の領域では e^{−βU} = 0 とした（実質的に剛体）。積分範囲は r = 20〜400 Å。
4. **モデル自身の剛体部分の B₂**：(2π/3)⟨σ(Ω)³⟩ = 1,397 nm³。
5. **実験データ**：Bertin et al. 2007（組換えヌクレオソーム、SAXS、5 °C）のFig. 9をPMC上の図から目で読み取った。換算には M = 202 kDa（145 bpのヌクレオソームとして私が見積もった値）を使い、1×10⁻⁸ mol L g⁻² ≈ 678 nm³ とした。論文に書かれた剛体球の値（3.8×10⁻⁸ mol L g⁻²）は約2,580 nm³ にあたる。

読み取った実験値（A₂、単位 10⁻⁸ mol L g⁻²）：

| 塩濃度 (mM) | テールあり | H3/H4テールなし |
|---|---|---|
| 10 | 47.7 ± 1 | 52.5 ± 1 |
| 25 | 18.8 ± 1.5 | 約19.5 ± 2 |
| 50 | 8.2 ± 4 | — |
| 100 | −5.3 ± 1 | 4.5 ± 3 |
| 150 | −5.5 ± 1 | 6.9 ± 2 |

→ テールありのヌクレオソームでは、100〜150 mMで **B₂ ≈ −3,600 nm³**（誤差込みで −2,900〜−4,400 nm³）。テールを除くと、どの塩濃度でも正のまま。論文自身も、テールありの場合は 50 mM 以上で 5〜10 kT・届く範囲 20 Å の引力項が必要だったと書いている（向きによらない引力を仮定したモデルでの値）。

---

## 5. 結果

図：`b2_nucleosome_comparison.png`（a：SAXSで測ったB₂の塩濃度依存、b：1CPNの形で ε₀ を変えたときのB₂）

| ε₀ | B₂ (nm³) | B₂*（モデル自身の剛体部分が基準） | 実測（約 −3,600）との比較 |
|---|---|---|---|
| 1.95 kT（1CPNの既定値） | −1,531 | −1.10 | 引力がやや弱すぎる |
| 2.69 kT（Funke・Moller補正後） | −3,315 | −2.37 | **ほぼ一致** |
| 9.0 kT（Lin 2024の値をこの形に当てはめた場合） | −1.85×10⁵ | −133 | 約50倍も負 |
| 13.3 kT（3SPN-AICG・Kruithof） | −4.05×10⁶ | −2,900 | 約1000倍も負 |

- 実測と一致する深さ：**ε₀ = 2.5〜3.0 kT**（実験の誤差範囲に対応）。
- ポテンシャルの斥力部分をテールなしヌクレオソームの実測B₂に合わせて強めた場合：**3.5〜3.9 kT**（図の破線）。
- まとめると、**SAXSのB₂と矛盾しない引力は ε₀ ≈ 2.5〜4 kT**。Funke 2016・Moller 2019（対イオン凝縮で補正）の約2.7 kTはこの範囲に入り、9〜13 kT は桁違いに合わない。
- モデル自身の剛体部分を基準にすると、B₂* = −1.5 になるのは ε₀ ≈ 2.2 kT。
- **以前の暗算の訂正**：最初は「B₂* = −1.5 を越えるには約7 kTが必要」と見積もっていた。実際の計算では、1CPNのポテンシャルは引力の働く向きの範囲が広く、約2.2 kTで越える。

---

## 6. 解釈（講義で使う場合）

- 「ヌクレオソーム間の引力は kT のオーダーで弱い」という見方は、DNA折り紙（Funke）、溶液のSAXS（Bertin）、対イオン凝縮を考えたシミュレーション（Moller）、配布されている1CPN という互いに独立な結果と整合する。
- 13 kT程度という値は、Debye–Hückel近似（Moller 2019の補正前、3SPN-AICG）や、ファイバー中の積み重なりのエネルギー（Kruithof）から来ている。前者は静電相互作用の過大評価、後者は測っている量の定義の違い（鎖のつながりやリンカーDNAの効果を含む）で説明できる可能性がある。
- B₂* が −1 〜 −2 程度ということは、ばらばらのヌクレオソームの溶液が単独で気液相分離するほど強い引力ではない、ということになる。向きによって引力の強さが変わる粒子では臨界点がさらに負の側にずれるので、なおさらそう言える。クロマチンが凝縮するには、**鎖としてつながっていること**（隣どうしの局所濃度が高く保たれること）や多価イオンなどが効いている、という筋で話せる。
- テールを除くと B₂ が正のままになることは、引力がヒストンテールを介していることを示す直接の証拠として使える。

---

## 7. 注意点と未解決の点

- 実験は5 °C、モデルは300 K。kT単位で比べているので、エネルギーに直すと約1.55 kcal/molになる。
- 分子量 M は論文から確認できなかった（式が画像のため）。B₂は M² に比例するが、M が ±5% ずれても ε₀ は約 0.1 kT しか変わらない。
- 実験値は図を目で読んだもの。図中の剛体球の線は約5×10⁻⁸ に描かれていて、本文の 3.8×10⁻⁸ と食い違う。ただし、B₂の絶対値で比べる上では影響しない。
- 1CPNのポテンシャルは塩濃度で変わらないので、モデルと比べられるのは 150 mM 付近だけ。B₂の塩濃度依存を議論するには、Moller 2019（Debye–Hückelのみ／対イオン凝縮あり）や、イオンを陽に扱うモデル（Lin 2024、Sun et al. 2022）のポテンシャルが必要になる。
- Lin 2024の約9 kTは、もともと別の形のポテンシャルでの深さ。ここでの比較は「1CPNと同じ形で深さが9 kTなら」という仮定になる。
- 1CPNのポテンシャルの向き依存の形は、Debye–Hückel近似の3SPN-AICGから来ている。もし実際の向き依存がこれと違えば（例えば面どうしの配置にもっと強く偏っていれば）、一致する ε₀ はもっと大きくなる。
- Mangenot 2002（天然のヌクレオソーム、SAXS）とBertin 2004（トリプシンでテールを除いたもの）の数値は、全文が取得できず使っていない。どちらも定性的には同じ傾向（50 mM以上で負になる）を報告している。

---

## 8. 次にできること

- Moller 2019の2本のポテンシャル（補正前・補正後）で、それぞれ向きで平均したB₂を計算し、塩濃度依存の曲線と重ねる。
- Lin 2024の、イオンを陽に扱ったポテンシャルの形そのものでB₂を計算する。
- Mangenot 2002 / Bertin 2004 のPDFが手に入れば、天然ヌクレオソームのデータも加える。
- 配布されているLAMMPSのパラメータファイルで、H4テールを除いた場合のパラメータを確認する。

---

## 参考文献

- Funke, J. J. et al. (2016). Uncovering the forces between nucleosomes using DNA origami. *Sci. Adv.* 2, e1600974. https://doi.org/10.1126/sciadv.1600974
- Moller, J., Lequieu, J. & de Pablo, J. J. (2019). The free energy landscape of internucleosome interactions and its relation to chromatin fiber structure. *ACS Cent. Sci.* 5, 341. https://doi.org/10.1021/acscentsci.8b00836
- Lequieu, J., Córdoba, A., Moller, J. & de Pablo, J. J. (2019). 1CPN: A coarse-grained multi-scale model of chromatin. *J. Chem. Phys.* 150, 215102（本文とSI）. https://doi.org/10.1063/1.5092976
- Bertin, A. et al. (2007). H3 and H4 histone tails play a central role in the interactions of recombinant NCPs. *Biophys. J.* 92, 2633. https://doi.org/10.1529/biophysj.106.093815
- Mangenot, S. et al. (2002). Salt-induced conformation and interaction changes of nucleosome core particles. *Biophys. J.* 82, 345.（全文未読）https://doi.org/10.1016/S0006-3495(02)75399-X
- Bertin, A. et al. (2004). Role of histone tails in the conformation and interactions of nucleosome core particles. *Biochemistry* 43, 4773.（全文未読）https://doi.org/10.1021/bi036210g
- Kruithof, M. et al. (2009). Single-molecule force spectroscopy reveals a highly compliant helical folding for the 30-nm chromatin fiber. *Nat. Struct. Mol. Biol.* 16, 534.（全文未読）https://doi.org/10.1038/nsmb.1590
- Cui, Y. & Bustamante, C. (2000). Pulling a single chromatin fiber reveals the forces that maintain its higher-order structure. *PNAS* 97, 127.（全文未読）https://doi.org/10.1073/pnas.97.1.127
- Lin, X. & Zhang, B. (2024). Explicit ion modeling predicts physicochemical interactions for chromatin organization. *eLife*.（全文未読）https://doi.org/10.7554/eLife.90073.3
- Sun, T. et al. (2022). A bottom-up coarse-grained model for nucleosome–nucleosome interactions with explicit ions. *J. Chem. Theory Comput.* 18, 3948.（全文未読）https://doi.org/10.1021/acs.jctc.2c00083
- Noro, M. G. & Frenkel, D. (2000). Extended corresponding-states behavior for particles with variable range attractions. *J. Chem. Phys.* 113, 2941. https://doi.org/10.1063/1.1288684
- Vliegenthart, G. A. & Lekkerkerker, H. N. W. (2000). Predicting the gas–liquid critical point from the second virial coefficient. *J. Chem. Phys.* 112, 5364. https://doi.org/10.1063/1.481106
