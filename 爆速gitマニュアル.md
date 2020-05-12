# clone
レポジトリ（コレ: https://github.com/bababax11/brutus-reignforcement ）を手元のPCにダウンロード + git で使える状態にする

`git clone https://github.com/bababax11/brutus-reignforcement.git`

# branch
ブランチを作成（独立に作業を進めていくため）

`git checkout -b ブランチ名`

作成済みのブランチには，

`git checkout ブランチ名`

で切り替えできる．

# commit
作業を行ったあと，ファイルの変更をGitHubに送るために，変更されたファイルをコミットに加える

`git add .`

ここの`.`は「すべてのファイル」の意．

コミットメッセージをつけてコミットを作成．メッセージには，作業内容を簡潔に書く．

`git commit -m "コミットメッセージ"`

# fetch & rebase
コミットの送信前に，リモートの変更内容を手元に反映される

`git fetch`

で，リモートに変更があった場合は内容がダウンロードされる（まだ手元のファイルには反映されない）

`git rebase origin/master`

で，変更内容を手元のファイルに反映する．

このとき，リモートの更新箇所と自分の作業箇所が被るとconflictが起きるので，そのときは修正してからもういちどcommitする．

# push

変更内容をリモートに送信する．

`git push origin ブランチ名`

これで，リモートの当該ブランチに作業内容が送信される．
まだリモートにブランチが存在しない場合は

`git push -u origin ブランチ名`

とする．

# pull request

GitHubから，コミットが所望のブランチに送信できたことを確認したのち，pull request を作成する．他の人がpull requestを出しているのを見つけたら，内容に問題がないかみて，問題があればコメント，問題がなければ承認してあげよう．

承認を受けたら or 承認したら，pull requestをmergeする．これにより，masterブランチに自分の作業内容が反映される．

# 詰まったら
まずはSlackで質問してください．都度教えます．

最終手段は，自分が変更したファイル全てを避難してから

`git reset --hard`

これで，手元のファイルが現在のリモートの状態で上書きされる．学びにならないので，ほんとうにぐちゃぐちゃになったときや，時間的に切羽詰まっているとき以外は非推奨．