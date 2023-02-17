線形連立方程式 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ を解く方法は複数ある. また,アルゴリズムも係数行列Aの特性に応じて幾通りもある.
+ 加減法
+ 行基本変形(掃き出し法)
+ クラメルの公式
+ 逆行列法 $\boldsymbol{A}\boldsymbol{x}=\boldsymbol{b}$ -> $\boldsymbol{A}^{-1}\boldsymbol{A}\boldsymbol{x}= \boldsymbol{A}^{-1}\boldsymbol{b}$ -> $\boldsymbol{x}=\boldsymbol{A}^{-1}\boldsymbol{b}$ つまり, 逆行列を求める.
+ 最小二乗法 $||\boldsymbol{A}\boldsymbol{x}-\boldsymbol{b}||^{2}$ の最小値を求める問題に帰着させる

### 解法と係数行列Aの特性に応じたアルゴリズム一覧(Eigen実装)
| 解法 | カテゴリ | 手法名 | 計算コスト | 数値精度 | 使用条件 | Eigenのクラス |
| :-- | | :-- | :-- | :-- | :-- | :-- | :-- |
| 行基本変形? | LU分解 | 部分ピポット | 小 | 低 | Aが正方行列の場合 | Eigen::PartialPivLU\<Eigen::MatrixXd\> |
| - | - | 完全ピポット | 大 | 高 | - | Eigen::FullPivLU\<Eigen::MatrixXd\> |
| 行基本変形? | Cholesky分解 | LLT | 小 | 低 | Aが実対称行列, または自己随伴行列で正定値であることが分かっている場合 | Eigen::LLT\<Eigen::MatrixXd\> |
| - | - | LDLT | 小 | 高 | - | Eigen::LDLT\<Eigen::MatrixXd\> |
| 最小二乗法 | QR分解 | ハウスホルダー変換 | 小 | 低 | 最小二乗法による解法で, Aが矩形の場合 | Eigen::HouseholderQR/<Eigen::MatrixXd/> |
| - | - | 未調査 | 中 | 中 | - | Eigen::ColPivHouseholderQR/<Eigen::MatrixXd/> |
| - | - | 未調査 | 大 | 高 | - | Eigen::FullPivHouseholderQR/<Eigen::MatrixXd/> |
| 未調査 | 固有値分解 | 実行列固有値分解 | 小 | 未調査 | Aが実行列の場合 | Eigen::EigenSolver/<Eigen::MatrixXd/> |
| - | - | 複素数行列固有値分解 | 大 | 未調査 | Aが複素行列の場合 | Eigen::ComplexEigenSolver/<Eigen::MatrixXd/> |
| - | - | 実対称or自己随伴行列固有値分解 | 小 | 未調査 | Aが実対称or自己随伴行列(実対称行列の複素数拡張版=エルミート行列)の場合 | Eigen::SelfAdjointEigenSolver/<Eigen::MatrixXd/> |
| - | 一般固有値分解 | 未調査 | 未調査 | 未調査 | Aが実行列の場合 | Eigen::GeneralizedEigenSolver/<Eigen::MatrixXd/> |
| -| - | 未調査 | 未調査 | 未調査 | Aが実対称or自己随伴行列の場合 | Eigen::GeneralizedSelfAdjointEigenSolver/<Eigen::MatrixXd/> |
| 最小二乗法 | 特異値分解 | Jacobi法 | 行列のサイズが増えると非常に大 | 高 | Aが列の数と同じランクを持っていない場合 | Eigen::JacobiSVD/<Eigen::MatrixXd/> |
| - | - | 未調査(BDC法?) | 小 | 低 | - | Eigen::BDCSVD/<Eigen::MatrixXd/> |


### 参考
+ https://qiita.com/MusicScience37/items/13fefa6bed25ab8fb6e9
+ 
