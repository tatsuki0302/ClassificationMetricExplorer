# Classification Metric Explorer

予測モデルの分類指標の挙動を、閾値、クラス比率、スコア分布と対応させて確認するローカル実行用の学習用アプリです。

## Features

- 閾値を動かして混同行列と指標を即時更新
- Accuracy, Precision, Recall, Specificity, F1 を表示
- ROC曲線とPR曲線を表示
- 陽性率、総サンプル数、陽性と陰性の分布を調整可能
- 良好なモデル、不良なモデル、陽性が希少なデータのシナリオ切り替え
- ライトモードとダークモード

## 使い方

### 方法1: `index.html` を直接開く

このフォルダ内の `index.html` をダブルクリックすると、ブラウザでアプリが開きます。

### 方法2: ローカルサーバーで開く

ターミナルで、まず `index.html` が入っているフォルダへ移動します。

```bash
cd "/path/to/ClassificationMetricExplorer"
```

その場所でローカルサーバーを起動します。

```bash
python3 -m http.server 8000
```

その後、ブラウザで次のURLを開きます。

```text
http://localhost:8000/
```

別の場所から実行する場合は、`--directory` でアプリのフォルダを指定します。

```bash
python3 -m http.server 8000 --directory "/path/to/ClassificationMetricExplorer"
```
