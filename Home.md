Welcome to the Descent2D wiki!

- [環境構築](#----)
  * [Gitセットアップ](#git------)
  * [Unityのセッティング](#unity-------)
  * [ブランチを作って作業の始める](#--------------)
- [Gitコマンドリファレンス](#git----------)
  * [ログを見る](#-----)
  * [リポジトリのクローンを作る](#-------------)
  * [ファイルの変更を確認](#----------)
  * [ファイルの追加](#-------)
  * [ローカルリポジトリにコミット](#--------------)
  * [ローカルリポジトリの内容をグローバルリポジトリにコミット(プッシュ)](#----------------------------------)
  * [pull, fetch, merge について](#pull--fetch--merge-----)
  * [リモートブランチを消しても、git branch -a で出てくるリモート追跡ブランチを消す](#--------------git-branch--a-------------------)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 環境構築

## Gitセットアップ

1. GitHubにユーザ登録
2. Git for Windowsをインストール<br>
    https://git-for-windows.github.io/
3. Git Bushを起動したらすぐに使える。(GitHubのユーザとパスワード入力が必要だったような)

一応書いたけど下のサイト見るのが手っ取り早い。  
http://qiita.com/ay3/items/8d758ebde41d256a32dc

## Unityのセッティング

1. リポジトリのクローンをローカルに作成する。<br>
　　```$ git clone https://github.com/Haru-186/Descent2D```
2. クローンを Unity を開く。<br>
    Unity起動後、右上の open を選択。「Desent2D」フォルダを選択すると、プロジェクトのインポートが始まる。
3. メニュー「Edit」→「Project Settings」→「Editor」<br>
    Inspectorビューの Editor Settings を設定する<br>
    Version Control の Mode を Visible Meta Files に変更する<br>
    Asset Serialization の Mode を Force Text に変更する

## ブランチを作って作業の始める

1. ローカルにブランチを作成する。(ブランチ名はわかりやすく)<br>
    ```git checkout -b <ブランチ名>```
2. リモートに作成したブランチをプッシュする。<br>
　　　　```git push origin <ブランチ名>```
3. ブランチで構成管理する。(commit -> push -> commit -> push -> ...)
4. ローカルのmasterブランチにマージ<br>
    ```git checkout master```<br>
    ```git merge <ブランチ名>```
5. ローカルのmasterブランチをリモートにプッシュ<br>
    ```git push origin master```
6. ローカルのブランチを削除<br>
    ```git branch -d <ブランチ名>```
7. リモートのブランチを削除<br>
    ```git push origin :<ブランチ名>```


# Gitコマンドリファレンス

## ログを見る
```git log <num>```

numで個数を指定可能。

##　diffを見る。
```git diff```

diff表示中は、矢印キーでスクロール可。
「:q」+Enter で終了。

## リポジトリのクローンを作る
```git clone <リポジトリのURL>```

cloneを作ると構成管理が始まる。
.gitフォルダを削除すると構成管理をやめられる。

## ファイルの変更を確認
```git status -s```

どのファイルを変更したか確認できる。

## ファイルの追加
```git add <ファイル名>```

ファイル名を 「*」 とすると、そのフォルダ以下のファイルすべてを追加する。

## ローカルリポジトリにコミット
```git commit -a```

直ぐにコメントの入力モードに移行する。
「i」キーを押すと入力可能になる。
入力が完了したら、Esc -> 「:wq」 -> Enter とすると、コミットが完了。

## ローカルリポジトリの内容をグローバルリポジトリにコミット(プッシュ)
```git push origin <ブランチ名>```

これをやると他の人に見えるようになる。

## pull, fetch, merge について
http://qiita.com/osamu1203/items/cb94ef9da02e1ec3e921

pullは基本使う必要なし。(pull = fetch + merge)

## リモートブランチを消しても、git branch -a で出てくるリモート追跡ブランチを消す
```git fetch --prune```