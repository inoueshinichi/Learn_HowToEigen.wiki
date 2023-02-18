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


