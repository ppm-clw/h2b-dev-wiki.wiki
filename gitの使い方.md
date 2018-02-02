# gitの使い方
## サルでもわかるGit入門
https://backlog.com/ja/git-tutorial/

## GithubへのPush方法
#### 1. ローカルリポジトリ作成（init）
sampleというフォルダを作成して、gitリポジトリを作成する
```
# mkdir sample
# cd sample
# git init
```

#### 2. ローカルリポジトリにコミット(commit)
適当なファイルを作成して、commitすることで、ローカル環境で差分管理ができる。
```
# cd sample
# vi README.md
適当に何か記入
# git add .
# git commit -m "first commit"
```

#### 3. リモートリポジトリ作成(リポジトリが現存する場合は不要）
githubでリポジトリを作成する。「new repository」ボタン  
READMEファイルをローカルで作成済みの場合は、「Initialize this repository with a README」はチェックしないこと。  

#### 4. リモートリポジトリにプッシュ（push）
ローカルのファイルをリモートリポジトリにプッシュして反映する。
```
# git remote add origin http://xxxx ←origin変数にgithub-urlを保存
# git push origin master ←masterブランチへのpush
```

## 便利コマンド
https://qiita.com/konweb/items/621722f67fdd8f86a017

## PullRequest方法
https://qiita.com/samurairunner/items/7442521bce2d6ac9330b

## GitFlowの使い方
https://qiita.com/KosukeSone/items/514dd24828b485c69a05




