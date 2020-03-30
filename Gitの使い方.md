# Gitメモ
## Gitコマンド
- git init                      ：空のリポジトリを作成
- git branch                    ：ブランチの一覧
- git branch -r                 ：リモートブランチの一覧
- git branch ブランチ名          ：ブランチの作成
- git branch -d ブランチ名       ：ブランチの削除
- git branch -m ブランチ名       ：ブランチ名の変更
- git checkout ブランチ名        ：ブランチへ移動
- git checkout -b ローカルに作成するブランチ名 origin/作成元のリモートのブランチ名：リモートブランチからローカルブランチを作成
- git add ファイル名             ：ファイル名をステージング
- git add -u                    ：変更したファイルをすべてステージング
- git rm --cached ファイル名     ：ステージング上（リモートブランチ）にあるファイルを削除
- git commit -m 'メッセージ'     ：ステージングしたファイルにメッセージを付けてコミット
- git commit -a -m 'メッセージ'  ：変更したファイルをステージングしてメッセージを付けてコミット（add+commit）
- git reset --soft HEAD~2       ：コミット履歴のみ2件バックデート
- git reset --hard HEAD~2       ：コミット履歴とファイルを2件バックデート
- git rebase -i HEAD~2          ：コミット履歴2件分のメッセージを編集 or 削除してバックデート
- git rebase --continue         ：リベースした後はコンテニューしとく？？？？←なんで？
- git push                      ：コミットをリモートブランチへ登録
- git push -f origin ブランチ名  ：強制的にコミットをリモートブランチへ登録
- git push --delete ブランチ名   ：リモートブランチを削除
- git pull origin ブランチ名     ：リモートブランチの最新データをダウンロードして同名のローカルブランチへマージ
- git fetch                     ：fetch＋merge ＝ pull リモートブランチから、ブランチ、タグなどを取得
- git merge ブランチ名           ：masterブランチに移動した状態で行う。マージ後はリモート origin/masterへpushする
- git push origin master        ：masterブランチをチェックアウトした状態で、origin/masterへpush
- git merge --abort             ：マージをいったん取り消す
- git diff ファイル名とかブランチ名とか：差分ファイルの確認色々。Githubを使っている場合はオンラインGUI上で確認できる
- git log                       ：コミットログを見る。Github(以降 同上)
- git mv 変更前ファイル名 変更後  ：ファイル名の変更。
- git clean -xn ディレクトリ     ：追跡対象となっていないファイルを削除。-nオプションで実際には実行されない。-xで.gitignoreも対象に。

## Gitの七不思議
- ローカル・リモートブランチdevelopを消して、新たに同名のローカルブランチdevelopを作り直すと、消したはずのファイルが復活している。なんで？？？？？？？
- rebase -i HEAD~10 とかのrebaseコマンドでコミット履歴 だけ を削除したいのにファイルまで戻る。reset soft をたたくとエラーがです。なんで？？？？？？？？？？


## 有用なリンク
https://note.nkmk.me/git-config-setting/