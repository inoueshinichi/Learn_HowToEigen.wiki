### 参考
+ https://qiita.com/MusicScience37/items/13fefa6bed25ab8fb6e9
+ https://hirokuma.blog/?p=1691

### autoによる型推論は使わない


### 動的でないEigen型を含むクラスを定義するときは, publicにEIGEN_MAKE_ALIGNED_OPERATOR_NEWマクロを定義する 
Eigen型・・・Matrix3d, Vector3dなど
Eigenでは計算を効率化させるためにメモリ配置が連続になっている必要がある. その際, メモリアライメントが問題になる.
``` 
class MyMatrix3
{
  Eigen::Matrix3f mMat;
public:
  EIGEN_MAKE_ALIGNED_OPERATOR_NEW
};
```

### Eigen型が持つメモリをstlのコンテナにコピーするときは専用のAllocatorを使用する
※動的型Eigen::VectorXdなどはアロケータ指定は必要ない.
Eigen::Vector4f -> std::map
```
Eigen::Vector4f eigen_vec;
eigen_vec << 1.f, 2.f, 3.f, 4.f;

std::map<int, Eigen::Vector4f, std::less<int>, 
  Eigen::aligned_allocator<std::pair<const int, Eigen::Vector4f>>> mapInt2EigenVector4f;

mapInt2EigenVector4f[0] = eigen_vec;
```
std::vectorに挿入する際は, 専用の#include <Eigen/StdVector>が必要.
```
#incude <Eigen/StdVector>

Eigen::Vector3d eigen_vec;
eigen_vec << 1., 2., 3.;

std::vector<Eigen::Vector3d, Eigen::aligned_allocator<Eigen::Vector3d>> arrayEigenVector3d;
arrayEigenVector3d.emplace_back(eigen_vec);
```

### Eigen型の関数引数は参照型orConst参照型のみ, 戻り値は値渡しでOK
動的な行列やベクトルでは問題ないが、動的にするようなサイズのデータを値渡しするのは無駄なコピーを生成するためおすすめしない.

