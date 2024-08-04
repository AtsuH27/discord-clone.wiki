# 完成品

![image](https://github.com/user-attachments/assets/156c19c0-112b-45d3-9d71-2961496294b6)

# コミットル―ル

feat/issue番号-"ブランチ名"
feat : ”コメント”
githubにてマージする。

## rebase　手順


1. git check out "ブランチ名"
2. git rebase main
3. git status （もしくは手動でコンフリクトを解消？）
4. git log --oneline（mainの内容が最新であることを確認する。）
5. git push -f（内容をプッシュする。）
6. git push --force-with-lease origin ブランチ名(mainブランチ)

# デプロイURL
https://discord-clone-7c4d6.web.app/
