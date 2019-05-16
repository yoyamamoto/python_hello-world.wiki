SSL通信用の証明書を作成する手順。

1) サーバ用の秘密鍵/公開鍵を作成する。
openssl genrsa -rand rand.dat -des3 -o secret.key 2048

2) サーバ側で証明書署名要求を作成する。

3) 証明書署名要求を認証局に送付する。

4) 認証局が証明書を作成し、要求者に返送する。

5) 証明書と秘密鍵をサーバ側に組み込む


> LPIC3 対策 OpenSSLメモ
> https://qiita.com/sesame/items/fe91a93f37c4bb645a98

> 自己証明書のhttpsサイトで証明書エラーを非表示にする手順
> https://qiita.com/tukiyo3/items/f6592f9f99e363ed14bb

> XAMPP for WindowsでSSLを有効にする
> https://qiita.com/sutara79/items/21a068494bc3a08a4803

> ローカル環境で SSL を有効にする（for XAMPP）←これが上手くいく
> https://laraweb.net/environment/3722/

### こんな感じで使う
```
$ openssl req -newkey rsa:2048 -keyout server.key -x509 -nodes -out ./server.crt -reqexts SAN -extensions SAN-config openssl-san.cnf -days 3650
$ openssl req -new -key ./server.key -out ./server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/O=triple-h-inc/OU=Web/CN=localhost"

```

## opensslコマンド

```
openssl [サブコマンド] [オプション]
openssl [オプション]
```

| サブコマンド | 説明 |
----|---- 
| ca | 認証局の証明書を管理 |
| dgst | メッセージダイジェストを計算 |
| genrsa | RSA秘密鍵を生成 |
| req | Xn.509形式のCSRを管理 |
| s_client | SSL/TLSプロトコルを使用して指定サーバに接続 |
| s_server | SSL/TLSプロトコルを使用したサーバ動作 |
| x509 | X.509 証明書データ管理 |

### openssl reqのオプション
| オプション | 説明 |
----|---- 
| -days 日数 | 証明書の有効期限 |
| -in ファイル名 | 入力するCSRのファイル名 |
| -key ファイル名 | 入力する秘密鍵のファイル名 |
| -new | 新規のCSRファイルを作成 | 
| -out ファイル名 | 出力するCSRのファイル名 |
| -text | 証明書要求をテキスト形式で表示 |
| -x509 | X.509形式の証明書要求ファイルを作成 |

## 秘密鍵の生成
```
openssl genrsa [args] [numbit]
```

| 引数 | 説明 |
---- | ----
| -rand file:file:... | ファイルもしくはディレクトリの中のファイル群をランダムな数字を生成するために読み込む |
| -out file | 秘密鍵を指定したファイル名で出力する |
| -des | 暗号化にDESを使用 |
| -des3 | 暗号化にTripleDESを使用 |
| -idea | 暗号化にIDEAを使用。Debianのopensslコマンドにはない? |