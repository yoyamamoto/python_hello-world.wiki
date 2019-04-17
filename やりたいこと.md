# PythonとGithubを適当に覚えるはろーわーるど
はろーわーるど

## やりたい
- ０１） 人物が映った写真をアップロードすると、自動で人物を自動判別して切り抜いてくれる。fork元サービス：https://www.remove.bg/
- ０２） スマホで写真を撮ると自動で釣った魚が何か判別してくれる。

## ざっくりとした流れ
０１）
1. OpenCVをインストールします。https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html
1. JPG or PNGファイルをアップロードします。
1. OpenCVが良い感じに色々やってくれます。
1. 切り抜かれた画像が出力・保存されます。

０２）
1. TensorFlowで画像認識させます。https://www.tensorflow.org/
1. チュートリアル通りに作ります。
1. なんかいい感じにできます。

※ TensorFlowで画像認識「〇〇判別機」を作る
https://qiita.com/too-ai/items/4fad0239b8b3c465fe6d
