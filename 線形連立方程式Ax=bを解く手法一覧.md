### 参考
+ https://eigen.tuxfamily.org/dox/group__TopicLinearAlgebraDecompositions.html
+ https://qiita.com/MusicScience37/items/13fefa6bed25ab8fb6e9
+ https://mathwords.net/lubunkai
+ http://www.slis.tsukuba.ac.jp/~fujisawa.makoto.fu/cgi-bin/wiki/index.php?%CF%A2%CE%A91%BC%A1%CA%FD%C4%F8%BC%B0%A1%A7%BB%B0%B3%D1%CA%AC%B2%F2
+ https://ja.wikipedia.org/wiki/固有値分解
+ https://decafish.blog.ss-blog.jp/2013-12-11-1
+ https://qiita.com/fukushima1981/items/643aa4ced546dca1fe2a
+ https://www.slideshare.net/wosugi/ss-79624897
+ https://ja.wikipedia.org/wiki/条件数

線形連立方程式 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ を解く方法は複数ある. また,アルゴリズムも係数行列Aの特性に応じて幾通りもある.

係数行列Aの特性
+ 正方行列 or 非正方行列(特異行列)
+ ランク数, ランク落ちしてないか？
+ 正則行列(フルランク)
+ 実数行列 or 複素行列
+ 対称行列 or　非対称行列
+ 条件数 (良条件or悪条件)

連立1次方程式を解く方法のカテゴライズ
+ 加減法
+ ガウスの消去法 (行基本変形,掃き出し法)
+ クラメルの公式
+ 逆行列法 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ -> $\boldsymbol{x}=\boldsymbol{A}^{-1}\boldsymbol{b}$ つまり, 逆行列を求める. 逆行列を求める操作が遅すぎるので基本使わない.
+ 最小二乗法 $||\boldsymbol{A}\boldsymbol{x}-\boldsymbol{b}||^{2}$ の最小値を求める問題に帰着させる

### 解法対象と係数行列Aの特性に応じたアルゴリズム一覧(Eigen実装)
| 逆行列| 連立1次方程式 | 最小二乗法 | 固有値分解 | 特異値分解 | 使い勝手 | カテゴリ | 手法名 | 計算コスト | 数値精度 | 係数行列Aの条件 | Eigenのクラス |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| ◯ | ◎ | × | × | × | ◎ | LU分解 | 部分ピポット | 小 | 低 | 正則行列の場合 | PartialPivLU |
| ◯ | ◯ | × | × | × | ◯ | - | 完全ピポット | 大 | 高 | なし | FullPivLU | △ |
| △ | △ | × | × | × | × | Cholesky分解 | コレスキー | 小小 | Aの条件数次第 | 実対称or自己随伴で正定値の場合 | LLT |
| △ | △ | × | × | × | × | - | 修正コレスキー | 小小 | 高 | 実対称or自己随伴で半正定値or半負定値の場合 | LDLT |
| × | ◯ | ◯　| × | × | △ | QR分解 | ハウスホルダー | 小 | Aの条件数次第(下記2派生種を推奨) | 正方の場合 | HouseholderQR |
| × | ◯ | ◯　| × | × | ◎ | - | 列ピポットハウスホルダー | 小 | 中 (推奨) | なし | ColPivHouseholderQR |
| × | △ | △ | × | × | △ | - | 完全ピポットハウスホルダー | 大 | 高 | なし | FullPivHouseholderQR |
| × | △ | ◯ | × | × | 未 | 直交化 | 完全直交化分解 | 小 | 中 | なし | CompleteOrthogonalDecomposition |
| △ | △ | × | ◯ | × | △ | 固有値分解(EVD) | 実固有値 | 大 | 未 | 実正方の場合 | EigenSolver |
| △ | △ | × | △ | × | × | - | 複素数固有値 | 大大 | 未調査 | 正方の場合 | ComplexEigenSolver |
| ◯ | ◯ | × | ◎ | × | ◎ | - | 実対称or自己随伴固有値 | 小 | 中 | 実対称or自己随伴行列(実対称の複素数拡張版=エルミート)の場合 | SelfAdjointEigenSolver |
| × | △ | × | ◯ | × | △ | 一般固有値分解 | 未 | 未 | 未 | 実行列の場合 | GeneralizedEigenSolver |
| × | △ | × | ◯ | × | ◯ | - | 一般実対称or自己随伴固有値分解 | 未 | 未 | 実対称or自己随伴の場合 | GeneralizedSelfAdjointEigenSolver |
| ◯ | ◯ | ◎ | ◯ | ◯ | ◎ | 特異値分解(SVD) | Jacobi法 | 行列のサイズが10を超えだすと非常に大 | 高 | Aがランク落ちの場合でも可能 | JacobiSVD |
| ◯ | ◯ | ◎ | ◯ | ◯ | ◎ | 未(BDC法?) | 中(推奨. 大きな行列にも使える) | 中 | - | BDCSVD |

### 勘所
+ 逆行列を求める計算はコスト大なのでなんとしても避けたい
+ 連立方程式を解く場合の計算コスト(逆行列法 > 最小二乗法 > ガウスの消去法) -> LU分解が第一候補. しかし, LU分解は数値的安定性が保証できない. 第二候補はQR分解or特異値分解(SVD). 係数行列が特殊ならCholesky分解 (計算コスト Cholesky分解 < QR分解(ハウスホルダー法))
+ Cholesky分解は使用する場面は殆どない. QR分解or特異値分解(SVD)で事足りる.
+ 最小二乗法で連立方程式を解く場合の選択肢は, 固有値分解(EVD) or QR分解 or 特異値分解(SVD). 第一候補は特異値分解(SVD)orQR分解. 固有値分解(EVD)は基本使わない.
+ 係数行列Aのランクが列数と異なる場合(係数行列Aが矩形も含まれる)の連立方程式を解く選択肢は, QR分解 or 特異値分解(SVD).
+ QR分解(Eigen::ColPivHouseholderQR)使っとけば安心.

### 余談
+ 最小二乗法では, ムーア・ペンローズの擬似逆行列(一般逆行列)を求めることができる. 
+ 一般逆行列は $\boldsymbol{A}^{+}=(\boldsymbol{A}^{T}\boldsymbol{A})^{-1}\boldsymbol{A}^{T}$ で求まるが, 逆行列の計算が入るため計算コスト大. しかも数値計算も安定しない.
+ 特異値分解(SVD)で $\boldsymbol{A}^{+}=\boldsymbol{V}\boldsymbol{Σ}^{-1}\boldsymbol{U}^{T}$ と逆行列計算を回避する.
+ 方程式の数に対して求める解の個数が少ない場合(優決定形, 工学あるある)では, 最小二乗法&特異値分解(SVD)で尤もらしい解を求めるのが第一候補.

