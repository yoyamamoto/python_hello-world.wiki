## Pythonの基本
- 公式チュートリアル：参考書購入するより公式見た方が早い
https://docs.python.org/ja/3/tutorial/  
- Pythonビギナーズガイド（導入編）
https://qiita.com/egoa56/items/d39463ee9d8ba032666b
- Pythonビギナーズガイド（変数・配列編）
https://qiita.com/egoa56/items/a74e1aa64bec603d15cd
- Pythonビギナーズガイド（関数編）
https://qiita.com/egoa56/items/03a9ce47ac46981d9e8b
- Pythonのコードをきれいに書くコツ
https://qiita.com/yinawekuky/items/28d973a653e9825ed582
- Pythonの公式ドキュメント 9. クラス
https://docs.python.org/ja/3/tutorial/classes.html#class-definition-syntax
- お気楽 Python プログラミング入門
http://www.nct9.ne.jp/m_hiroi/light/index.html#python
- tkinter GUI モジュール
https://docs.python.org/ja/3.6/library/tkinter.html#tkinter-modules
- PythonのGUI Toolkit比較(Tkinter, PyQt5, wxPython) パーティクルのアニメーション
https://pid123.blogspot.com/2017/08/python-gui-toolkit.html
- PythonのTkinterを使ってみる
https://qiita.com/nnahito/items/ad1428a30738b3d93762
- __new__と__init__とメタクラスと
https://qiita.com/FGtatsuro/items/49f907a809e53b874b18
- Python の __new__ と__init__ ってなに？
https://python.ms/sub/misc/init/#_1-init-%E3%81%A3%E3%81%A6%E3%81%AA%E3%81%AB%EF%BC%9F

## 仮想環境構築 インストール
- python 3.3以上から、vertualenvはpythonに組み込まれ、venvという仮想環境を構築できる。

### 仮想環境構築まで
    # python 3.6.8をインストール
    # Powershellで仮想環境を一時的に実行する方法
    Set-ExecutionPolicy RemoteSigned -Scope Process
    # 仮想環境ENV（*任意）を構築する ← tensorflowを使うにはpython 3.6.6以下でないといけないのでversion指定をする
    $ python -m venv ./ENV
    # 仮想環境を起動
    $ ./ENV/Scripts/activate
    # 仮想環境を終了
    (ENV)$ deactivate
    # 仮想環境（ENV）へパッケージのインストール
    (ENV)$ pip install --upgrade pip
    (ENV)$ pip list
    (ENV)$ pip install パッケージ
    (ENV)$ pip install --upgrade tensorflow
    (ENV)$ python -c "import tensorflow as tf; tf.enable_eager_execution(); print(tf.reduce_sum(tf.random_normal([1000, 1000])))"

https://www.tensorflow.org/install/pip

## 進捗
- python標準機能venvで仮想環境を構築し、無事tensorflowをインストールできたとおもったら、アクセスが拒否されましたとエラーが出てきてオコ。
- 201904016：tensorflowまでインストール。GUIモジュールtkinterでGUIのウィンドウを作成。

## 問題点20190412
- Win10 64bit、Python3.6.8のインストール時に、全ユーザ共通フォルダ/root/"program file"/へインストールすると、pipでパッケージをインストールした際に環境Pathが設定されない。
- Win10 64bit、python3.6.8でvirtualenvをpipでインストールすると環境構築後の./ENV/Scripts/フォルダ内にactivateが生成されない。

## pythonのアレコレ
    # if __name__ == "__main__" という if文を使うことで、「この hello.py は python hello.py のように実行された（== importされたことで動作したのではない）」
    if __name__ == "__main__":