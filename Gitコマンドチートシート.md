# コマンドライン構文
``` gitattributes
git [スイッチ] <コマンド> <args>
```

## 例
``` gitattributes
git -p config --global user.name "taro"
```

# gitの設定
## バージョン
``` gitattributes
git --version
```

## コミットに付加される名前を設定
``` gitattributes
git config --global user.name <user_name>
```

## コミットに付加されるメールアドレスを設定
``` gitattributes
git config --global user.email <user_email>
```

## コマンドラインの出力を見やすくる色を設定
``` gitattributes
git config --global color.ui auto
```

## 設定値の一覧
``` gitattributes
git config --list
```

## デフォルトエディタの設定
``` gitattributes
git config --global core.editor 'code --wait'
```

## エディタを起動
``` gitattributes
git config --local --edit
```

``` gitattributes
git config --global --edit
```

``` gitattributes
git config --system --edit
```

# リポジトリの設定

## リポジトリを作成
``` gitattributes
git init
```

## 指定した名前でローカルリポジトリを作成
``` gitattributes
git init <project_name
```

## リモートリポジトリの設定を指定した名前で追加
``` gitattributes
git remote add <name\> <url\>
```

## リモートリポジトリの設定を変更
``` gitattributes
git remote rename <old_name\> <new_name\>
```

## 指定したURLのリポジトリをローカルリポジトリとして複製
※destination_dirを省略した場合ソースリポジトリをベースとしたディレクトリを作成する
``` gitattributes
git clone <source_url\> <destination_dir\>
```


# 変更履歴の登録

## リポジトリの状態とステージングエリアの状態を確認
``` gitattributes
git status
```

## ワーキングディレクトリの変更をステージングエリアに追加
``` gitattributes
git add <file\>
```

## ワーキングディレクトリの変更をステージングエリアに追加（予行演習）
``` gitattributes
git add --dry-run .
```

## ワーキングディレクトリの全ての変更をステージングエリアに追加
``` gitattributes
git add --all
```

## ワーキングディレクトリの全ての変更をhunk毎､対話的に追加
``` gitattributes
git add --patch <file\>
```

## ワーキングディレクトリの変更をコミットしたバージョンに戻す
``` gitattributes
git checkout -- <file\>
```

## ステージングエリアから削除､ファイルへの変更は残す
``` gitattributes
git reset <file\>
``` 

## ステージングエリアから削除､ファイルへの変更内容は全て破棄
``` gitattributes
git reset --hard
```

## ワーキングディレクトリとステージングエリアの差分を表示
``` gitattributes
git diff <file\>
```

## ステージングされた変更をコミット(簡易)
``` gitattributes
git commit -m "initial commit."
```

## ステージングされた変更をコミット
※詳細､テキストエディタが起動されるので､ミットメッ-ジを入力､保存

``` gitattributes
git commit
```

## 特定のコミットを指定してそれをコミット
``` gitattributes
git cherry-pick <commit_id\>
```

## 直近のコミットメッセエージを修正する
``` gitattributes
git commit --amend
``` 


# ブランチの操作

## リポジトリ上のローカルブランチの一覧を標示
``` gitattributes
git branch
```

``` gitattributes
git branch --column
```

## ローカルブランチとリモート追跡ブランチの一覧を表示
``` gitattributes
git branch -a
```

## ローカルブランチとリモート追跡ブランチの一覧､SHA1-IDを表示
``` gitattributes
git branch -v
``` 


## 新規ブランチを作成
※現在のHEADが指し示すブランチから作成､チェックアウトは行われていない  

``` gitattributes
git branch <branch_name\>
```

## 指定したブランチに切り替え
※コミットしていない変更内容はそのまま  
``` gitattributes
git checkout <branch_name\>
``` 

## 指定したブランチの作成と切り替えを同時に行う
``` gitattributes
git checkout -b <branch_name\>
``` 

## 指定したブランチの履歴を現在のブランチにマージ
``` gitattributes
git merge <branch_name\>
```

## マージの中止
``` gitattributes
git merge --abort
``` 

## 指定したローカルブランチを削除(未コミット､チェックアウト中は不可)
``` gitattributes
git branch -d <branch_name\>
```


## 指定したローカルブランチを削除(未コミットでも強制削除)
``` gitattributes
git branch -D <branch_name\>
``` 

## 指定したブランチ名を変更
``` gitattributes
git branch -m <branch_name\>
```

## ステージングエリアの変更内容をワーキングディレクトリに上書き
``` gitattributes
git checkout <file\>
```

## 特定のコミットを指定しチェックアウト
``` gitattributes
git checkout <commit_id\>
``` 

## 特定のコミットを指定しチェックアウトした後に何かしら作業､で本来の HEAD (master) に戻る
``` gitattributes
git checkout -f master
``` 

## タグを作成（現在のブランチ）
``` gitattributes
git tag <tag_name\>
``` 

## タグを作成（現在のブランチ､注釈付き､エディタが立ち上がるのでメッセージを入力）
``` gitattributes
git tag -a <tag_name\>
``` 

## タグを作成（後から指定したブランチに対して､注釈付き）
``` gitattributes
git tag -a <tag_name\> -m <message\> <commit_id\>
``` 

## タグの削除
``` gitattributes
git tag -d <tag_name\>
```


## タグの一覧(コメントも同時)
``` gitattributes
git tag -n
``` 

## リベース(ローカルブランチの開始地点を変更)
``` gitattributes
git rebase <branch_name>
```


# ファイルの移動と削除

## ファイルの削除(ワーキングディレクトリにあるファイルを削除､ステージングエリアに追加)
``` gitattributes
git rm <file\>
``` 

## ファイルの削除(ステージングエリアにあるファイルのみを削除)
``` gitattributes
git rm --cached <file\>
``` 

## ワーキングディレクトリのファイル名(ディレクトリ名)を変更､ステージングエリアに追加
``` gitattributes
git mv <file-original\> <file-renamed\>
``` 


## 指定したファイルをcommit_idの内容に戻し､かつステージングエリアに追加される
``` gitattributes
git checkout <commit_id\> <file_name\>
``` 

## .gitignore で指定する前に登録したファイルを削除
``` gitattributes
git rm --cached <target_file\>
``` 

## .gitignore で指定する前に登録したディレクトリを削除(物理ファイルは削除されず､インデックスからのみ削除)
``` gitattributes
git rm -r --cached <target_dir\>
``` gitattributes

## ワーキングディレクトリの追跡対象外のファイルをもとに戻す(削除対象を確認)
``` gitattributes
git clean -n
``` 

## ワーキングディレクトリの追跡対象外のファイルをもとに戻す(強制削除)
``` gitattributes
git clean -f
``` 


# 一時的な変更の記録

## 作業途中でのブランチの切り替え(stash)
``` gitattributes
git stash # 一時待避
``` 

``` gitattributes
git stash save "message" # メッセージを付けて一時退避
``` 

``` gitattributes
git stash pop　# 最新のスタッシュを適用し、削除
``` 

``` gitattributes
git stash pop stash@{N}　# N番目のスタッシュを削除
``` 

``` gitattributes
git stash apply	 # 最新のスタッシュを適用し、残す
``` 

``` gitattributes
git stash apply stash@{N} #N番目のスタッシュを適用し、残す
``` 

``` gitattributes
git stash clear # 全削除
```

``` gitattributes
git stash list #リスト標示
```

``` gitattributes
git stash drop # 最新のスタッシュを削除
```

``` gitattributes
git stash drop stash@{N} # N番目のスタッシュを削除
``` 

``` gitattributes
git stash clear # 全削除
``` 


# 履歴の確認

## 現在のブランチのバージョン履歴を一覧で表示
``` gitattributes
git log
``` 

## 現在のブランチのバージョン履歴を一覧で表示(各履歴を一行で表示)
``` gitattributes
git log --oneline
``` 

## 2つのブランチ間の差分を表示
``` gitattributes
git diff <first_branch\> <second_branch\>
``` 

## ステージングエリアと最新のコミットの差分を表示
``` gitattributes
git diff --cached
```

<br>または<br>
``` gitattributes
git diff --staged
``` 


## 指定されたコミットのメタ情報と変更内容を表示
``` gitattributes
git show <commit_id\>
``` 

## 指定されたファイルの各行毎に､最終変更の情報を表示
``` gitattributes
git blame <file\>
```

## 指定コミットのリビジョンの内容をワーキングディレクトリに反映(全てのファイルをcommit_idの状態に戻す)
``` gitattributes
git checkout <commit_id\>
``` 

# 履歴の修正

## 指定コミットによって加えられた変更をもとに戻す新しいコミットを作成､適用(コミットを打ち消すコミット)
``` gitattributes
git revert <commit_id\>
```

## 現在のブランチのHEADを指定コミットまで移動､ステージングされた内容をクリアし､ワーキングディレクトリの変更状態を保つ  
※ワーキングディレクトリの作業内容は保持される   
``` gitattributes
git reset <commit_id\>
```

## 現在のブランチのHEADを指定コミットまで移動､ステージングエリアとワーキングディレクトリの状態をクリア
※ワーキングディレクトリの作業内容は保持されない  
``` gitattributes
git reset --hard <commit_id\>
```

## コミット履歴を修正(rebasee -i)
``` gitattributes
git rebase -i <commit_id\>
``` 

|コマンド|説明|
|---|:---|
|pick|コミットを利用する|
|reword|コミットを利用するが､コミットコメントを編集する|
|edit|コミットを利用するが､amend刷るために､そのコミットでHEADがを止める|
|squash|コミットの内容は利用するが､直前のコミットに内容を融合する|
|fixup|squashに似ているが，コミットメッセージを放棄する|
|exec|シェルを使ってコマンドを実行|
|コミットの行を消す|該当のコミットを消す|
|コミットの行を入れ替える|コミットの順番を入れ替える|


# リモートリポジトリの変更の同期

## リモートリポジトリから全てのブランチの更新履歴をリモート追跡ブランチに取り込む
``` gitattributes
git fetch <remote\>
``` 

## リモート追跡ブランチを指定ブランチに統合
``` gitattributes
git merge <remote_torack_brancch\> <branch\>
``` 

## リモートの変更をダウンロードし、すぐに現在の作業ブランチにマージ
``` gitattributes
git pull
``` 

``` gitattributes
git pull <remote_branch> <branch>
``` 

## リモートリポジトリが .git/config に指定されている場合､現在のブランチのリモートの履歴を更新
``` gitattributes
git push
```

## <refspec\>として指定した名前をローカルリポジトリから探し､指定したリモートリポジトリの同名の参照を更新
※ブランチ名を指定した場合､ブランチ名を含む参照をローカルリポジトリから検索し､リモートリポジトリをの同名の参照を更新  
``` gitattributes
git push <remote_repository\> <refspec\>
```

## リモートブランチの更新履歴をリモート追跡ブランチに取り込み､リモート追跡ブランチを現在のブランチにマージ
``` gitattributes
git push <remote_repository\>
``` 



# その他

## ワーキングディレクトリから圧縮ファイルを作成
``` gitattributes
git archive --format=zip HEAD -o backup.zip
``` 

## グラフィカル標示
``` gitattributes
git --graph --decorate --oneline
```


