Gitのコマンドをメモしておこう！  
#### リモートからチェックアウト  
`git clone [URL]`  
  
#### ローカルからリモート(Github)へのコミット  
`git add [ファイル名]` (ファイル名の代わりに"."や"*.txt"でもOK!その場合、該当するファイルがすべて対象となる)  
`git commit -m "コミットログ"`  
`git push`  
#### リモートにあるファイルを削除  
`git rm [ファイル名]` (ファイル名の代わりに"."や"*.txt"でもOK!その場合、該当するファイルがすべて対象となる)  
`git commit -m "コミットログ"`  
`git push`  
#### リモートからローカルへのアップデート  
`git pull`  
#### Appendix  
`git status` (ローカルリポジトリの状態を確認)  
`git log` (コミットログを確認、終了は"q")  
`git commit --amend` (コミットログの修正)  
`git commit --am [コミットログ]` (addとcommitを同時に行う)  
`git checkout [ファイル名]`(add前の削除したファイルを戻す)  
#
### Link
* [Command 1](https://www.yoheim.net/blog.php?q=20140104)